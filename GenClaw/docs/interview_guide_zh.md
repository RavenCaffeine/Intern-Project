# GenClaw 面试应对教程

本文帮你准备围绕 GenClaw 项目的面试表达。重点不是背代码，而是能讲清楚“为什么这样设计、数据怎么流、模块怎么协作、如果出问题怎么排查”。

## 1. 面试官最可能问什么

面试官通常会从这几类问题切入：

- 这个项目解决什么问题？
- 为什么要用代码草图，而不是直接 prompt 生图？
- 一次用户请求的数据流是什么？
- Agent loop 怎么执行工具？
- `code_scene_draft` 和 `code_text_draft` 有什么区别？
- `t2i` 和 `i2i` 底层怎么调用模型？
- 中间产物怎么保存和展示？
- 如何避免 LLM 编造路径或编造事实？
- 项目有什么局限，如何优化？

## 2. 项目介绍标准答案

可以这样回答：

```text
GenClaw 是一个代码驱动的多模态图像生成 Agent。它不是把用户请求直接交给图像模型，而是让 LLM 在工具循环中先理解需求，必要时搜索或推理，然后用 SVG/HTML/CSS 等代码生成可执行草图或精确文字层，最后调用 t2i/i2i 图像模型完成真实化渲染。工程上，它用 Python 实现 Agent loop、工具协议、session trace、artifact manifest，并用 Chainlit 展示每一步工具调用和图片产物。
```

## 3. 核心思想怎么讲

### 问：为什么不用更好的 prompt？

答：

```text
因为 prompt 本质上还是自然语言，表达精确数量、坐标、层级、遮挡和长文本时不稳定。比如“左边 5 个、右边 3 个”很容易被图像模型漏掉或属性绑定错误。GenClaw 把这些结构写进 SVG/HTML 代码里，先生成可执行草图，再让图像模型负责纹理和真实感。这样 LLM 负责逻辑和结构，图像模型负责像素和质感。
```

### 问：代码作为画笔是什么意思？

答：

```text
LLM 本来擅长读写结构化文本和代码，所以项目不让它模拟鼠标画画，而是让它写 SVG、HTML 或 Three.js。代码可以明确表示对象数量、位置、尺寸、文字、图层和布局，并且可以渲染检查。它相当于图像生成前的中间画布。
```

### 问：GenClaw 和普通图像生成 Agent 有什么区别？

答：

```text
很多图像 Agent 主要做搜索、提示词改写和结果审核，中间状态仍然是自然语言。GenClaw 的关键区别是把中间状态物化为可执行视觉代码。它不是只优化 prompt，而是先构造可检查的视觉结构。
```

## 4. 数据流必背版本

### 4.1 Chainlit UI 路线

```text
用户输入
  -> ui/chainlit_app.py:on_message()
  -> prepare_agent_run()
  -> save_upload()
  -> initialize_perception()
  -> run_prompt()
  -> loop.py:run_agent_loop()
  -> LLM 返回 tool_calls
  -> _execute_tool_calls()
  -> 工具写入 runs/session 子目录
  -> ToolResultMessage 回流给 LLM
  -> 最终 t2i/i2i/code_text_draft 返回 final_path
  -> Chainlit 展示最终图
```

### 4.2 主循环路线

```text
AgentContext + UserMessage
  -> transform_context hooks 注入 perception/todo
  -> convert_to_llm()
  -> convert_tools_to_llm()
  -> LLMClient.create()
  -> parse_llm_response()
  -> ToolCallContent
  -> tool.execute(args)
  -> ToolResultMessage
  -> 下一轮 LLM
```

一句话解释：

```text
主 LLM 每一轮都能看到历史消息、工具结果、perception 笔记和 todo 状态，然后决定下一步工具；工具执行后返回 JSON，继续喂回模型，直到生成最终图片。
```

## 5. 关键模块问答

### 问：`runtime/agent_runner.py` 做什么？

答：

```text
它是统一装配入口。prepare_agent_run() 会重置状态、读取 config.yaml、创建 LLMClient、创建 session 目录、注册默认工具、加载工具描述、生成系统提示词、创建 LoopConfig，并注册 perception reminder、todo reminder、completion guard 和 compaction 等 hook。
```

### 问：`loop.py` 做什么？

答：

```text
loop.py 是 Agent 的核心执行循环。它负责把消息转成 OpenAI 协议，调用 LLM，解析 tool_calls，执行工具，把工具结果作为 tool message 放回上下文，并持续循环直到没有工具调用或达到最大轮数。
```

### 问：`messages.py` 有什么作用？

答：

```text
它做协议适配。项目内部使用 UserMessage、AssistantMessage、ToolResultMessage 等 dataclass，但 OpenAI 接口需要 role/content/tool_calls 格式。messages.py 负责双向转换，并把模型返回的 function calls 解析成内部 ToolCallContent。
```

### 问：`tools/base.py` 怎么定义工具？

答：

```text
每个工具都有 name、description、parameters_schema 和 execute(args)。description 和 schema 暴露给 LLM，execute 在 Python 里真正运行。工具返回 ToolResult，错误也以 ToolResult.is_error 形式返回，避免异常直接打断 Agent loop。
```

## 6. 工具链问答

### 问：什么时候用 `t2i`？

答：

```text
当用户请求直接可画，没有精确空间、长文本、外部事实或参考图要求时，用 t2i。它只需要 prompt，底层调用 _image_gen.generate_image(prompt)。
```

### 问：什么时候用 `i2i`？

答：

```text
当已经有上游图片作为参考或画布时用 i2i，例如用户上传图、search 返回参考图、code_scene_draft 返回 draft_png_path、code_text_draft 返回 final_path，或者前一次 t2i/i2i 的结果。i2i 会严格要求 image_path 是已存在的绝对路径。
```

### 问：`code_scene_draft` 做什么？

答：

```text
它用于精确构图。底层会让 LLM 写 SVG/HTML，使用 Playwright 渲染成 PNG，再用视觉模型审核。如果草图太小会裁剪 viewBox，如果结构错误会让 LLM 根据反馈重写。它只输出结构草图，通常后续还要 i2i 自然化。
```

### 问：`code_text_draft` 做什么？

答：

```text
它用于精确长文本。图像模型直接生成文字容易错字，所以项目用 HTML/CSS 和浏览器确定性渲染文本。它有 pure_code、layered、embedded 三条路径：纯代码直接生成最终图，layered 先生成无字背景再叠文字，embedded 输出文字结构参考图再交给 i2i。
```

### 问：`search` 为什么不自己做复杂推理？

答：

```text
代码注释里明确说 search 是“手”，主 LLM 是“脑”。search 只忠实执行传入的 text_queries 和 image_queries，避免内部子 Agent 擅自补全实体造成确认偏差。多跳查询应由主 LLM 读取 facts 后再发起下一次 search。
```

### 问：`format_prompt` 的价值是什么？

答：

```text
当有搜索事实、多个参考图、草图路径、文字模板或 reasoning 输出时，直接把这些全部塞给 i2i 容易混乱。format_prompt 会把轨迹上下文整理成 final_prompt、reference_bindings、i2i_image_path_hint 和 extra refs，帮助下游生成更稳定。
```

## 7. 配置和模型问答

### 问：项目如何接入不同模型？

答：

```text
主 LLM 通过 config.yaml 中的 OPENAI_BASE_URL、OPENAI_API_KEY、OPENAI_MODEL_NAME 配置。图像模型通过 tools/_image_gen/providers.yaml 选择 provider，默认 gemini_openai，会使用 GEMINI_BASE_URL/GEMINI_API_KEY 和 GEMINI_I2I_MODEL_NAME 调 Gemini Interactions API。
```

### 问：为什么 config.py 要把 YAML 写入 os.environ？

答：

```text
因为很多底层模块直接从环境变量读取模型名、base_url、api_key。load_genclaw_config() 统一读取 config.yaml，然后把大写键写入 os.environ，保证各模块看到同一套配置。
```

## 8. 产物追踪问答

### 问：一次运行的文件保存在哪里？

答：

```text
runs/YYYYMMDD-HHMMSS-XXXXXX/。里面有 trace.jsonl 记录消息和事件，artifacts.jsonl 记录工具产物，另外按工具名分目录保存搜索结果、草图、HTML、最终图等。
```

### 问：UI 怎么知道每个工具产生了哪些图片？

答：

```text
工具执行时会进入 tool_artifact_context，工具内部用 record_artifact 或 record_artifacts_in_dir 写 manifest.json 和 artifacts.jsonl。Chainlit UI 在工具结束事件里读取 artifacts.jsonl，再把匹配的图片作为 cl.Image 挂到对应 Step。
```

### 问：trace.jsonl 和 artifacts.jsonl 区别？

答：

```text
trace.jsonl 是消息和事件日志，记录用户消息、assistant 消息、tool result 和事件。artifacts.jsonl 是文件索引，记录每个工具产生的图片、HTML、JSON、文本等文件路径和元数据。
```

## 9. 稳定性和安全问答

### 问：如何避免 LLM 编造文件路径？

答：

```text
i2i 工具会校验 image_path 必须存在、必须是绝对路径。系统提示词也要求路径只能来自用户消息、painter notes 或前一个 tool_result.content。如果找不到真实路径，就应该退回 t2i。
```

### 问：如何避免 Agent 没有生成图就结束？

答：

```text
runtime/completion_guard.py 会在 after_tool_call 中记录是否有 t2i、i2i 或合格的 code_text_draft 返回 final_path。如果 Agent 准备结束但还没图片，它会注入 followup reminder，要求继续生成或解释无法生成。
```

### 问：搜索结果可能有 prompt injection 怎么办？

答：

```text
系统提示词要求如果怀疑工具结果里有 prompt injection，要先标记给用户。工程上更完整的做法是对搜索内容做来源隔离、只提取事实字段、限制外部页面对工具调用策略的影响。
```

## 10. 局限性怎么讲

可以从三个层面讲。

### 10.1 底层模型依赖

```text
代码草图只是抽象结构，最终真实感取决于图像模型的条件生成能力。模型不够强时，可能保留扁平 SVG 风格，或者不能很好遵守草图。
```

### 10.2 成本和延迟

```text
多步 Agent 比单次 t2i 慢。对于简单请求，复杂工具链收益不大，应该直接 t2i。
```

### 10.3 LLM 写代码仍可能出错

```text
SVG/HTML 可能出现坐标偏差、比例失衡、遮挡关系错误。项目用 review/revise、geometry inspection、completion guard 等机制缓解，但不能完全消除。
```

## 11. 优化方向怎么讲

如果面试官问“你会怎么改”，可以答：

1. 工具路由更明确：训练或规则化一个轻量 router，减少主 LLM 误选工具。
2. 草图验证更强：对 SVG 对象数量、文本完整性、bbox、遮挡关系做程序化检查。
3. 结果复核闭环：让 `vlm_review` 和修复策略更自动化，减少无效重试。
4. 缓存搜索和参考图：减少重复 Tavily 调用和下载。
5. 并行化独立工具：文本搜索和图片搜索、多个参考图下载可以并发。
6. 更好的后端抽象：支持更多 image provider，不改 Python 代码只改 YAML。
7. Demo 数据集：沉淀一组典型 prompt 做回归测试。

## 12. 现场讲解 Demo 的顺序

面试时可以这样演示：

1. 先展示普通 `t2i`，说明最短链路。
2. 再展示一个精确数量 prompt，说明 `code_scene_draft -> i2i`。
3. 展示 `runs/<session>/`，指出 `trace.jsonl`、`artifacts.jsonl`、草图 PNG 和最终图。
4. 展示 `loop.py`，说明工具循环。
5. 展示 `i2i.py` 的路径校验，说明工程防线。
6. 展示 `code_text_draft.py`，说明长文本为什么用 HTML/CSS。

## 13. 常见追问与短答案

### Q1：这个项目是 RAG 吗？

不是传统文档问答 RAG，但 `search` 工具承担了外部知识检索，检索事实会进入后续 prompt 或图像生成流程。更准确地说是 search-augmented multimodal generation。

### Q2：它是 ReAct 吗？

有 ReAct 风格。主 LLM 在循环中观察工具结果，再决定下一步工具调用。但项目没有强制输出 Thought 文本，而是通过 tool calling 和 todo 状态驱动。

### Q3：为什么需要 `todo_write`？

多步工具链容易丢状态。todo 作为跨轮锚点，告诉模型当前完成了什么、下一步是什么，并且 UI 可以展示进度。

### Q4：为什么 `code_scene_draft` 不直接生成最终图？

因为它的职责是锁定结构，不是生成真实感。真实纹理、光照和材质更适合交给图像模型，所以后续用 `i2i`。

### Q5：`code_text_draft` 为什么有时不需要 i2i？

如果任务本身就是海报、菜单、卡片等平面设计，HTML/CSS 渲染结果可以直接作为最终图。只有当用户要求复杂自然场景中的文字时，才更可能需要 embedded reference 再 i2i。

### Q6：如果 search 没有返回图片怎么办？

如果有 facts，可以用 facts 走 `t2i`。如果没有真实图片路径，就不能调用 `i2i`，因为 `i2i.image_path` 不能编造。

### Q7：如何保证文字准确？

把必须出现的文字放进 `expected_long_texts`，由 HTML/CSS 直接渲染，并通过 DOM 文本提取和 VLM review 检查，而不是让图像模型自由生成文字。

### Q8：如何定位失败？

看 Chainlit step，再看 `runs/<session>/trace.jsonl` 和对应工具目录。比如草图错看 `code_scene_draft/final.svg` 和 `layout.json`，文字错看 `code_text_draft/code.html` 和 `dom_text.txt`，图像后端错看工具错误内容。

### Q9：这个项目和普通 ComfyUI 工作流有什么区别？

ComfyUI 更偏视觉节点管线和模型推理图，GenClaw 更偏 LLM Agent 自动规划工具链。它的重点是让 LLM 根据任务动态决定搜索、推理、代码草图和生成步骤。

### Q10：如果让你上线这个系统，会补什么？

会补鉴权、任务队列、异步后台执行、成本预算、模型超时重试、用户项目隔离、产物清理策略、敏感内容过滤、可观测性和评测集。

## 14. 最后总结话术

面试最后可以这样收束：

```text
我理解这个项目的关键价值是把图像生成从黑盒 prompt 调用变成可追踪的 Agent 工具链。LLM 不再只写提示词，而是通过搜索、推理和代码草图先把视觉结构显式化；图像模型则负责真实感渲染。工程上，它用统一的 loop、tool schema、session trace 和 artifact manifest，把每一步都记录下来，所以更容易调试、复现和扩展。
```
