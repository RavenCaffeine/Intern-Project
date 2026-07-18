# GenClaw 项目代码详细解析

本文面向新手，目标是把项目的代码结构、数据流转和核心功能讲清楚。读完后，你应该能知道一次图像生成请求从 Chainlit 界面进入后，会经过哪些 Python 模块、哪些工具、哪些中间文件，最后如何得到图片。

## 1. 项目整体定位

GenClaw 是一个 Python 实现的图像生成 Agent。它不是简单调用一次文生图接口，而是让 LLM 在一个工具循环里自主选择工具：

- 普通图像：直接调用 `t2i`。
- 精确数量、位置、构图：先 `code_scene_draft` 生成 SVG/HTML 草图，再 `i2i` 美化。
- 精确长文本：调用 `code_text_draft` 用 HTML/CSS 渲染文字。
- 需要知识：先 `search` 查事实和参考图，再 `format_prompt` 汇总，最后 `t2i` 或 `i2i`。
- 需要数学、物理、图像理解：先 `reason` 推理，再进入生成。
- 生成后需要复核：可用 `vlm_review`。

核心思想可以概括成：

```text
用户需求
  -> 感知/理解
  -> Agent 循环
  -> 工具调用
  -> 中间产物
  -> 最终图片
  -> trace 和 artifacts 记录
```

## 2. 目录结构

项目主要代码在 `src/cc_genclaw/`。

```text
src/cc_genclaw/
  agent.py                  有状态 Agent 封装
  loop.py                   Agent 工具循环核心
  config.py                 读取 config.yaml 并写入环境变量
  llm.py                    OpenAI-compatible LLM 客户端
  messages.py               内部消息和 OpenAI 协议互转
  types.py                  消息、工具、事件等基础类型
  session.py                trace.jsonl 会话日志

  runtime/
    agent_runner.py         统一装配入口：配置、工具、Hook、Session
    session_dir.py          runs/ 输出目录管理
    artifacts.py            工具产物 manifest/artifacts.jsonl
    attachment.py           每轮注入 perception/todo 提醒
    completion_guard.py     防止 Agent 没出图就结束
    perception_state.py     保存感知层输出
    todo_state.py           保存 todo 进度
    tool_discovery.py       工具发现状态

  perception/
    core.py                 调用感知子 LLM
    schema.py               感知结果结构
    prompts.py              感知提示词加载

  tools/
    __init__.py             default_tools() 注册工具
    base.py                 BaseTool 抽象基类
    t2i.py                  文生图工具
    i2i.py                  图生图工具
    code_scene_draft.py     SVG/HTML 构图草图工具
    code_text_draft.py      精确文字渲染工具
    search.py               Tavily 搜索和图片参考检索
    reason.py               多模态推理工具
    format_prompt.py        汇总事实、草图、参考图为最终提示词
    vlm_review.py           多模态结果审核工具
    todo_write.py           Agent todo 计划工具
    tool_search.py          延迟工具描述发现机制

    _image_gen/             t2i/i2i 底层生成实现
    _code_scene_draft/      SVG/HTML 草图生成、渲染、审核、修复
    _code_text_draft/       长文本 HTML 渲染三条管线
    _search/                Tavily web/image search 封装
    _reason/                推理工具底层实现
    _format_prompt/         prompt 汇总底层实现

  ui/
    chainlit_app.py         Web UI
    step_config.yaml        UI 展示配置
```

## 3. 一次请求的完整数据流

以 Web UI 为例，入口在 `src/cc_genclaw/ui/chainlit_app.py` 的 `on_message()`。

### 3.1 用户输入进入 UI

流程：

```text
用户在 Chainlit 输入 prompt
  -> on_message()
  -> prepare_agent_run()
  -> save_upload()
  -> render_perception_step()
  -> run_with_chainlit_events()
```

`on_message()` 做了几件事：

1. 读取用户文本。
2. 创建一次新的 AgentRun。
3. 如果用户上传图片，将图片保存到本次 run 的 `uploads/`。
4. 先运行感知层。
5. 再启动主 Agent 循环。
6. 最后把最终图片作为 Chainlit 消息展示。

### 3.2 prepare_agent_run() 装配运行环境

`runtime/agent_runner.py` 中的 `prepare_agent_run()` 是非常关键的装配函数。

它做的事情包括：

```text
reset_todo_state()
reset_perception_state()
reset_completion_state()
load_genclaw_config()
LLMConfig.from_env()
reset_session_dir()
Session(...)
default_tools()
attach_descriptions_to_tools()
render_system_prompt()
LoopConfig(...)
注册 hooks
```

新手可以把它理解成“开一局新任务”：

- 重置状态。
- 读取配置。
- 准备 LLM 客户端。
- 创建 `runs/<时间戳>/` 输出目录。
- 注册所有工具。
- 创建系统提示词。
- 把 perception、todo、completion guard、compaction 等 Hook 接到循环上。

### 3.3 感知层 initialize_perception()

`initialize_perception()` 会调用 `perception/core.py` 的 `run_perception()`。

它的作用不是直接决定工具，而是给主 Agent 一份“画师笔记”：

- 用户想画什么。
- 哪些视觉约束很重要。
- 有没有需要搜索、推理、精确文字、空间布局的问题。
- 如果有上传图，也会把图像内容纳入感知。

感知结果会保存进 `PerceptionState`，之后 `runtime/attachment.py` 会在每一轮 LLM 调用前，把它作为 `<system-reminder>` 注入。

这意味着主 Agent 每一轮都能看到同一份创作上下文。

### 3.4 run_prompt() 进入 Agent 循环

`run_prompt()` 会调用 `loop.py` 的 `run_agent_loop()`。

核心数据结构是：

```text
AgentContext:
  system_prompt: 主系统提示词
  messages: 历史消息
  tools: 工具列表

LoopConfig:
  llm_driver: LLMClient.create
  hooks: transform/before/after hooks
  max_turns: 最大轮数
  get_followup_messages: completion guard 等
```

### 3.5 run_agent_loop() 怎么工作

`loop.py` 是整个项目的发动机。

简化流程：

```text
1. 把用户消息加入上下文
2. 注入 steering messages，例如 perception/todo reminder
3. convert_to_llm() 转成 OpenAI chat 格式
4. convert_tools_to_llm() 转成 OpenAI tools 格式
5. LLMClient.create() 调用模型
6. parse_llm_response() 解析 assistant 文本和 tool_calls
7. 如果有工具调用，_execute_tool_calls()
8. 工具结果变成 ToolResultMessage 再喂回模型
9. 重复，直到没有工具调用或达到 max_turns
10. completion_guard 检查是否真的生成了图片
```

这里的关键是：工具结果不是只给 UI 看，而是会作为 `role=tool` 的消息继续喂给 LLM。LLM 可以读取上一步工具返回的 JSON，比如 `draft_png_path` 或 `final_path`，再决定下一步。

## 4. 消息和工具协议

### 4.1 内部消息类型

`types.py` 定义了四类消息：

- `UserMessage`
- `AssistantMessage`
- `ToolResultMessage`
- `SystemMessage`

Assistant 的内容可以包含：

- `TextContent`
- `ToolCallContent`

所以一次 Assistant 回复可以同时包含文本和多个工具调用。

### 4.2 OpenAI 协议转换

`messages.py` 负责把内部消息转成 OpenAI chat/completions 接口需要的格式。

例如：

```text
ToolCallContent
  -> {"type": "function", "function": {"name": ..., "arguments": ...}}

ToolResultMessage
  -> {"role": "tool", "tool_call_id": ..., "content": ...}
```

反过来，模型返回的 `tool_calls` 会被解析成 `ToolCallContent`。

### 4.3 工具基类

所有工具都继承 `tools/base.py` 的 `BaseTool`，核心字段是：

```python
name: str
description: str
parameters_schema: dict
execute(args) -> ToolResult
```

这和 OpenAI function calling 的概念基本一致：工具给模型暴露名字、说明和 JSON Schema，模型返回参数，Python 负责执行。

## 5. 工具注册

`tools/__init__.py` 里的 `default_tools()` 返回默认工具集：

```text
todo_write
tool_search
t2i
i2i
search
reason
format_prompt
code_scene_draft
code_text_draft
vlm_review
```

注册后，`attach_descriptions_to_tools()` 会从 `prompts/tool_cards/` 读取更详细的工具说明，填充到每个工具的 `description` 中。

## 6. 核心工具详解

### 6.1 t2i：文生图

文件：`tools/t2i.py`

输入：

```json
{
  "prompt": "图像描述",
  "quality": "best"
}
```

实际执行：

```text
T2ITool.execute()
  -> _image_gen.generate_image(prompt)
  -> 根据 providers.yaml 选择后端
  -> 保存 PNG
  -> 返回 {"status": "success", "final_path": "..."}
```

适合普通、直接可画的请求。

### 6.2 i2i：图生图 / 图像参考生成

文件：`tools/i2i.py`

输入核心字段：

```json
{
  "image_path": "必须是已存在的绝对路径",
  "prompt": "基于参考图的生成说明",
  "reference_image_paths": ["其他参考图"]
}
```

`i2i` 特别严格：`image_path` 必须来自上游工具结果，不能凭空编。代码会检查：

- 是否提供了 `image_path`
- 是否是绝对路径
- 文件是否存在

合法来源包括：

- `search.reference_paths[i]`
- `code_scene_draft.draft_png_path`
- `code_text_draft.final_path`
- `t2i.final_path`
- `i2i.final_path`
- 用户上传图路径

### 6.3 _image_gen：底层图像生成

文件：`tools/_image_gen/core.py`

`t2i` 和 `i2i` 底层都调用：

```python
generate_image(prompt, reference_images=None) -> str
```

如果没有参考图，就是文生图；如果有参考图，就是图生图。

后端配置在 `tools/_image_gen/providers.yaml`，默认是：

```yaml
default: gemini_openai
providers:
  gemini_openai:
    protocol: gemini_interactions
    base_url: ${GEMINI_BASE_URL}
    api_key: ${GEMINI_API_KEY}
    model: ${GEMINI_I2I_MODEL_NAME}
```

也就是说，项目默认把 Gemini 图像模型接到 Gemini Interactions API，输入 prompt 和可选参考图，返回 base64 图片后保存成本地 PNG。

### 6.4 code_scene_draft：代码构图草图

文件：`tools/code_scene_draft.py`

适用场景：

- 数量精确
- 1 1我理解这个项目的关键价值是把图像生成从黑盒 prompt 调用变成可追踪的 Agent 工具链。LLM 不再只写提示词，而是通过搜索、推理和代码草图先把视觉结构显式化；图像模型则负责真实感渲染。工程上，它用统一的 loop、tool schema、session trace 和 artifact manifest，把每一步都记录下来，所以更容易调试、复现和扩展。text
- 物体排列复杂
- 层级遮挡明显
- 构图比风格更重要

执行链路：

```text
CodeSceneDraftTool.execute()
  -> _code_scene_draft.draft_scene()
    -> generate() 让 LLM 写 SVG/HTML
    -> render_to_png() 用 Playwright 截图
    -> review() 用视觉模型审核草图
    -> 如果 OPTIMIZE，裁剪 viewBox
    -> 如果 FAIL，revise() 让 LLM 修正代码
    -> 输出 draft_png_path 和 svg_description
```

注意：这个工具只生成结构草图，不负责最终真实化。通常下一步要调用：

```text
i2i(image_path = draft_png_path)
```

### 6.5 code_text_draft：精确长文本渲染

文件：`tools/code_text_draft.py`

适用场景：

- 海报
- 菜单
- 课程表
- 牌匾
- 记分牌
- 任何需要文字逐字准确的图片

输入核心字段：

```json
{
  "prompt": "版式、背景、风格需求",
  "expected_long_texts": ["必须出现的原文"],
  "category": "poster",
  "gen_backend": "gemini"
}
```

底层入口是 `tools/_code_text_draft/core.py` 的 `render_text_image()`。

它会走三条路径之一：

```text
pure_code:
  HTML/CSS 直接设计并截图，最终图就是代码渲染图

layered:
  先生成无文字背景，再用 HTML/CSS 叠加精确文字，截图成最终图

embedded_svg:
  生成文字/结构参考图，后续需要 format_prompt -> i2i 做自然化
```

核心价值是：文字由浏览器确定性渲染，而不是让图像模型在像素里猜字。

### 6.6 search：搜索事实和图片参考

文件：`tools/search.py`

输入：

```json
{
  "text_queries": ["要查的事实"],
  "image_queries": ["要找的视觉参考"],
  "final_count": 1,
  "user_intent": "原始用户需求"
}
```

输出包含：

- `facts`：事实摘要
- `reference_paths`：下载到本地的参考图片绝对路径
- `image_results`：排序后的图片记录
- `candidate_image_results`：候选图片池
- `out_dir`：搜索产物目录

设计重点：`search` 不做复杂二次推理，它只忠实执行主 LLM 传入的查询。多跳搜索要由主 Agent 读取上一次 facts 后再发起下一次 search。

### 6.7 reason：推理工具

文件：`tools/reason.py`

适用场景：

- 几何、物理、数学推导
- 需要理解上传图片
- 需要先决定画面中的关键事实
- 需要把抽象关系转换成视觉约束

底层 `tools/_reason/core.py` 会调用 LLM，并要求输出 JSON 形式的 `reasoning_knowledge`。

### 6.8 format_prompt：合成最终生成提示词

文件：`tools/format_prompt.py`

它用于把多种上游信息整合成最后给 `t2i` 或 `i2i` 的 prompt：

- 原始用户需求
- 感知层笔记
- search facts
- reason 输出
- draft_png_path
- text_template_path
- reference_image_paths
- svg_description

输出会包含：

- `final_prompt`
- `target_tool`
- `i2i_image_path_hint`
- `i2i_extra_reference_paths_hint`
- `reference_bindings`

如果模型调用失败，底层会用 fallback 逻辑拼出一个可用 prompt。

### 6.9 todo_write：计划锚点

文件：`tools/todo_write.py`

Agent 每个任务都应该先开 todo。它不是普通用户可见计划，而是帮助模型在多轮工具调用中保持状态。

规则：

- 最多一个 `in_progress`。
- 已完成的步骤要及时标记。
- 最终图像工具成功后，要把剩余任务全部标记完成。

### 6.10 vlm_review：视觉审核

文件：`tools/vlm_review.py`

用于审核最终图像是否满足用户需求。如果发现问题，可以返回是否需要重试、修复策略、具体反馈等。

## 7. 中间文件和输出目录

每次请求会创建一个 session 目录：

```text
runs/YYYYMMDD-HHMMSS-XXXXXX/
```

常见文件：

```text
trace.jsonl          消息和事件日志
artifacts.jsonl      所有工具产物索引
uploads/             用户上传文件
search/              搜索事实、参考图、meta.json
code_scene_draft/    SVG/HTML、草图 PNG、layout.json
code_text_draft/     HTML、背景图、最终图、dom_text.txt、log
image_gen/           t2i/i2i 生成的 PNG
ui_assets/           UI 辅助展示图
```

`runtime/artifacts.py` 会尽力给每个产物记录：

- path
- kind
- role
- label
- size_bytes
- metadata

UI 会读取这些记录，把图片展示在每个 Chainlit Step 里。

## 8. Hook 机制

这个项目的 Hook 很关键。

### 8.1 transform_context

在每次 LLM 调用前修改消息列表。

已注册的 Hook 包括：

- perception reminder：把画师笔记注入。
- todo reminder：把当前 todo 注入。
- compaction：上下文过长时压缩老旧工具结果。

### 8.2 after_tool_call

工具调用后执行。

`completion_guard` 会在这里检查是否有最终图片产生。若 `t2i`、`i2i` 或合适的 `code_text_draft` 返回成功 `final_path`，就标记任务已经产出图片。

### 8.3 get_followup_messages

Agent 准备结束时执行。如果还没有最终图片，completion guard 会注入一条提醒，要求 Agent 继续调用图像工具或解释为什么无法生成。

## 9. Chainlit UI 如何展示过程

UI 文件：`ui/chainlit_app.py`

核心事件流：

```text
run_prompt(..., emit=emit)
  -> loop.py 产生 AgentEvent
  -> persist_event() 写 trace
  -> queue.put(event)
  -> handle_event()
```

当工具开始时：

```text
ToolExecutionStartEvent
  -> 创建 cl.Step
  -> 显示 Running
```

当工具结束时：

```text
ToolExecutionEndEvent
  -> 解析 ToolResult JSON
  -> 从 artifacts.jsonl 找图
  -> step.elements 附上图片
  -> 如果是最终图，加入 state.final_images
```

最后 `on_message()` 会把最新最终图作为最终回复发送给用户。

## 10. 典型任务的数据流示例

### 10.1 普通图片

```text
用户：画一只赛博朋克风格的猫
  -> perception 识别为直接可画
  -> todo_write
  -> t2i
  -> _image_gen.generate_image
  -> final_path
  -> UI 展示最终图
```

### 10.2 精确数量和位置

```text
用户：画 5 个红球在左边，3 个蓝球在右边
  -> perception 标记 spatial_layout_fidelity
  -> todo_write
  -> code_scene_draft
      -> LLM 写 SVG
      -> Playwright 截图
      -> VLM 审核
      -> draft_png_path
  -> i2i
      -> 基于草图自然化
      -> final_path
```

### 10.3 长文本海报

```text
用户：生成一张包含指定诗句的中文海报
  -> perception 标记 verbatim_text_fidelity
  -> code_text_draft
      -> classify_text_render_type
      -> pure_code/layered/embedded
      -> HTML/CSS 渲染文字
      -> final_path 或 text_structure_reference
  -> 如需自然化，再 format_prompt -> i2i
```

### 10.4 需要外部知识

```text
用户：给某个真实事件做信息海报
  -> search(text_queries)
  -> search(image_queries)
  -> format_prompt 汇总 facts 和 reference_paths
  -> i2i 或 t2i
  -> final_path
```

### 10.5 需要物理推理

```text
用户：画镜子里小球的反射关系
  -> reason 推导反射/位置关系
  -> code_scene_draft 或 t2i
  -> 如果有草图，再 i2i
```

## 11. 代码设计亮点

### 11.1 工具是原子能力

每个工具只做自己的事情：

- `search` 只搜索，不擅自做推理。
- `code_scene_draft` 只产出草图，不直接最终渲染。
- `format_prompt` 只汇总，不生成图。
- `t2i/i2i` 只调用图像生成后端。

这样 Agent 的多步链路更清楚。

### 11.2 路径必须来自工具结果

`i2i.py` 明确校验图片路径，避免 LLM 编造文件名。这是 Agent 工具系统里非常重要的工程防线。

### 11.3 所有工具结果都回到 LLM

工具返回 JSON 字符串，LLM 读取后继续下一步。比如 `code_scene_draft` 返回 `draft_png_path`，LLM 下一步才能调用 `i2i`。

### 11.4 输出产物可追踪

`trace.jsonl` 记录消息和事件，`artifacts.jsonl` 记录文件产物。这让 UI、调试和复现都更容易。

### 11.5 completion guard 防止“只说不做”

很多 Agent 容易在推理后直接文字回复“我建议这样生成”。本项目用 completion guard 检查是否真的有图片 `final_path`，没有就提醒模型继续调用生成工具。

## 12. 新手阅读源码顺序

建议按这个顺序看：

1. `README.md`：理解项目目标和工具链。
2. `config.example.yaml`：理解需要哪些模型和 Key。
3. `runtime/agent_runner.py`：看一次任务怎么装配。
4. `loop.py`：看 Agent 如何循环调用 LLM 和工具。
5. `types.py` + `messages.py`：看内部消息怎么转 OpenAI 协议。
6. `tools/__init__.py` + `tools/base.py`：看工具体系。
7. `tools/t2i.py` + `tools/i2i.py` + `_image_gen/core.py`：看最终图像生成。
8. `tools/code_scene_draft.py` + `_code_scene_draft/core.py`：看代码草图。
9. `tools/code_text_draft.py` + `_code_text_draft/core.py`：看长文本渲染。
10. `tools/search.py`、`tools/reason.py`、`tools/format_prompt.py`：看知识和推理链路。
11. `ui/chainlit_app.py`：看前端如何展示工具事件。

## 13. 用一句话讲项目架构

这个项目是一个基于 OpenAI-compatible Chat Completion 和工具调用协议的图像生成 Agent：主 LLM 在 `loop.py` 中不断决定下一步工具，工具把搜索事实、推理结果、代码草图、HTML 文字层和图像生成结果写入 session 目录，再把 JSON 结果返回给 LLM，最终由 Chainlit UI 展示完整过程和最终图片。
