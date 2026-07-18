# GenClaw 简历项目经历与面试应对教程

这篇文档帮助你把 GenClaw 写成简历项目，并准备面试中关于项目架构、技术难点、数据流、工程取舍的回答。内容偏实战，你可以按自己的真实参与程度删改。

## 1. 项目如何定位

GenClaw 可以定位为：

```text
一个基于 LLM Agent 的代码驱动图像生成系统。
```

它的重点不是“我调用了图像生成 API”，而是：

- 用 Agent 编排多种工具完成复杂图像生成。
- 用 SVG/HTML/CSS 作为可控视觉中间层，提高空间布局、数量控制和长文本准确性。
- 用搜索、推理、视觉复审组成可追踪、可迭代的生成流水线。
- 用 Chainlit 展示中间步骤，让生成过程可解释、可调试。

面试时可以用一句话介绍：

```text
我做的是一个智能图像生成 Agent。用户输入图像需求后，系统不会直接把 prompt 发给图像模型，而是先做意图理解，然后由主 LLM 选择搜索、推理、代码草图、文本渲染、图生图和视觉复审等工具，最终生成图片，并把完整过程和中间产物记录下来。
```

## 2. 简历项目标题

可以根据求职方向选一个标题。

### 2.1 偏 AI Agent

```text
GenClaw：基于 LLM Agent 的多工具图像生成系统
```

### 2.2 偏 AIGC 应用

```text
代码驱动的 AIGC 图像生成与自动复审平台
```

### 2.3 偏全栈

```text
基于 Chainlit + Python Agent 的可视化图像生成 Web 应用
```

### 2.4 偏工程架构

```text
可追踪、可扩展的多模态 Agent 工具编排框架
```

## 3. 简历项目描述模板

下面给几个版本，你可以按真实情况选择。

### 3.1 简洁版

```text
GenClaw 是一个基于 Python 和 Chainlit 的智能图像生成 Agent 系统。系统通过 OpenAI-compatible Chat Completions 接入主 LLM，并将图像生成拆分为意图理解、任务规划、搜索、推理、代码草图、长文本渲染、图生图和视觉复审等工具链。项目使用 SVG/HTML/CSS + Playwright 生成可验证的视觉中间稿，再通过图像模型进行自然化渲染，提升复杂场景中的空间布局、数量控制和文本准确性。
```

### 3.2 面向后端/Agent 岗位

```text
负责实现和维护一个多工具 LLM Agent 图像生成系统。设计 Agent loop、消息格式转换、工具注册与 JSON Schema 调用机制，支持主模型在多轮对话中动态调用 t2i/i2i、search、reason、code_scene_draft、code_text_draft、vlm_review 等工具。通过 session JSONL、artifact manifest 和 Chainlit event stream 实现过程追踪、产物归档和实时 UI 展示。
```

### 3.3 面向全栈/应用岗

```text
基于 Chainlit 构建可视化图像生成 Web 应用，前端实时展示 Agent 的意图理解、任务计划、工具调用、中间草图、搜索参考图和最终结果。后端使用 Python 自研 Agent loop 编排多模态工具，支持用户上传图片、图生图编辑、长文本海报渲染、参考图检索和视觉复审，所有中间产物自动保存到 session 目录便于调试和复盘。
```

## 4. 简历 bullet 写法

简历 bullet 建议遵循：

```text
动词 + 技术动作 + 解决的问题 + 结果或价值
```

如果没有真实量化指标，不要编造数字。可以用“提升可解释性”“降低调试成本”“支持多模型切换”等工程价值表达。

### 4.1 可直接使用的 bullet

```text
- 设计并实现基于 Python 的 LLM Agent 主循环，支持消息上下文管理、OpenAI-compatible tool calling、工具执行、错误回传和多轮续跑。
- 构建 t2i/i2i、search、reason、format_prompt、code_scene_draft、code_text_draft、vlm_review 等工具体系，通过 JSON Schema 暴露参数约束，让主 LLM 动态规划图像生成工具链。
- 使用 SVG/HTML/CSS + Playwright 生成结构草图和长文本渲染稿，将数量、空间布局和文字准确性从不可控 prompt 转为可执行、可复审的中间产物。
- 实现 session 级 trace.jsonl 与 artifacts.jsonl 产物记录机制，自动归档搜索参考图、草图、HTML、PNG 和复审结果，提升复杂 Agent 流程的可观测性。
- 基于 Chainlit 搭建交互式 Web UI，将后端 AgentEvent 实时渲染为步骤卡片、任务清单、参考图和最终图片，改善用户对生成过程的理解与调试体验。
- 封装 OpenAI-compatible LLM client 和图像 provider 配置，支持 Gemini/OpenAI-compatible 网关与 OpenAI Images API 后端切换，降低模型接入成本。
- 增加 perception、todo reminder 和 completion guard 等运行时 hook，减少 Agent 早停、漏调用图像工具、忘记任务计划等问题。
```

### 4.2 如果你主要负责配置和接入

```text
- 接入 OpenAI Images API 图像生成 provider，基于 providers.yaml 增加 openai_image 后端，使 t2i/i2i 可在 Gemini OpenAI-compatible 和 OpenAI 官方 Images API 之间切换。
- 梳理项目配置体系，完善 config.example.yaml 和 README 中的图像后端配置说明，降低新用户配置模型网关的上手成本。
```

### 4.3 如果你想突出前端

```text
- 基于 Chainlit 自定义 Agent 交互界面，使用 step_config.yaml 将不同工具结果映射为可读字段和图片展示，并通过 CSS/JS 优化欢迎页、步骤卡片和复审结果展示。
- 设计事件驱动 UI 更新流程，将后端 ToolExecutionStart/End、MessageEnd 等事件转化为实时任务进度和中间产物展示。
```

### 4.4 如果你想突出后端架构

```text
- 抽象 AgentMessage、ToolResult、AgentEvent 等内部数据结构，并在 messages.py 中完成内部消息与 OpenAI Chat Completions 协议的双向转换，降低模型协议与业务逻辑耦合。
- 通过 hook 机制实现 perception 注入、todo 状态注入、completion guard 和上下文压缩，保持主循环简洁并提升扩展性。
```

## 5. 简历项目完整示例

下面是一个可以直接放进简历的版本，建议根据你的真实贡献删改。

```text
GenClaw：基于 LLM Agent 的代码驱动图像生成系统
技术栈：Python, Chainlit, OpenAI-compatible API, Playwright, SVG/HTML/CSS, Pydantic, YAML

- 设计并实现多工具 LLM Agent 图像生成流程，将用户请求拆解为意图理解、任务规划、搜索、推理、代码草图、图像生成和视觉复审等阶段。
- 基于 OpenAI Chat Completions tool calling 封装工具系统，支持 t2i/i2i、search、reason、format_prompt、code_scene_draft、code_text_draft、vlm_review 等工具动态编排。
- 使用 SVG/HTML/CSS + Playwright 生成可验证中间稿，解决复杂图像任务中数量、空间布局和长文本渲染不稳定的问题。
- 构建 Chainlit 可视化界面，将 Agent 事件实时展示为工具步骤、任务清单、搜索参考图、中间草图和最终图片。
- 实现 session trace 与 artifact manifest，完整记录每轮消息、工具调用和生成产物，便于问题定位、结果复盘和后续扩展。
- 支持多图像后端配置，新增 OpenAI Images API provider，使系统可在 Gemini OpenAI-compatible 后端和 OpenAI 官方图像模型之间切换。
```

## 6. 面试项目介绍模板

### 6.1 30 秒版本

```text
这个项目是一个智能图像生成 Agent。普通图像生成通常是把 prompt 直接给图像模型，但复杂任务里数量、空间关系、长文本和外部知识很容易出错。所以我把生成流程拆成多个工具：先用 perception 理解意图，再由主 LLM 规划工具链；需要精确布局时用 SVG/HTML 生成草图，需要长文本时用 HTML/CSS 渲染文字，需要外部知识时调用搜索，最后用 t2i/i2i 生成图片，并用视觉模型复审。前端用 Chainlit 展示每个工具步骤和中间产物，后端用 Python 自研 agent loop 管理 LLM 和工具调用。
```

### 6.2 2 分钟版本

```text
GenClaw 的目标是提升复杂图像生成的可控性。它不是单次 prompt 生成，而是一个多工具 Agent。

前端使用 Chainlit。用户输入图像需求或上传参考图后，Chainlit 的 on_message 会创建一次 AgentRun，保存上传文件，先运行 perception 子模型得到画家笔记，然后启动后端 agent loop。

后端核心是 loop.py。它维护 AgentContext，把内部消息转成 OpenAI Chat Completions 格式，调用主模型。如果模型返回 tool_calls，就执行对应工具，把 ToolResult 再作为 tool message 放回上下文，继续下一轮。整个过程通过 AgentEvent 事件流回传给 Chainlit UI。

工具层是项目重点。t2i/i2i 负责最终图像生成；code_scene_draft 会让 LLM 写 SVG/HTML，再用 Playwright 渲染成草图并用视觉模型复审，适合数量和布局任务；code_text_draft 用 HTML/CSS 保证长文本准确；search 负责外部事实和参考图；format_prompt 汇总上下文；vlm_review 对最终图做结构化复审。

工程上，我还做了 session trace、artifact manifest、todo reminder、perception reminder 和 completion guard。这样既能让 Agent 不容易漏步骤，也能把每个中间产物保存下来，方便调试和复盘。
```

## 7. 高频面试问题与回答

### 7.1 这个项目解决了什么问题

回答思路：

```text
传统图像生成对复杂约束不稳定，尤其是精确数量、空间关系、长文本和知识型视觉元素。这个项目把这些隐式要求拆成显式工具链：能用代码确定的先用代码确定，能用搜索确认的先搜索，能用复审发现的问题再修复。最终目标是提升复杂图像生成的可控性、可解释性和可调试性。
```

### 7.2 为什么要用 Agent，而不是直接 prompt

回答思路：

```text
直接 prompt 的优点是简单，但复杂任务需要多个中间步骤。比如用户要求画某个真实角色、包含准确文字、还要满足空间关系，单个图像模型很难一次完成。Agent 可以根据任务动态决定是否搜索、是否生成草图、是否做长文本渲染、是否复审和重试。这样系统从一次性调用变成可规划、可观察、可迭代的流程。
```

### 7.3 前后端是怎么通信的

回答思路：

```text
它不是传统 REST API 前后端分离，而是 Chainlit 应用。用户消息进入 Chainlit 的 on_message 后，后端启动 AgentRun。Agent loop 在执行过程中不断 emit AgentEvent，比如 MessageEnd、ToolExecutionStart、ToolExecutionEnd。Chainlit 侧用 asyncio.Queue 消费这些事件，把它们渲染成 UI step、图片和最终消息。所以通信模型是同进程内的事件流，而不是浏览器直接调用一堆后端接口。
```

### 7.4 Agent loop 是怎么实现的

回答思路：

```text
loop.py 维护一个 AgentContext，里面有 system prompt、历史消息和工具列表。每轮先通过 hook 注入 perception 和 todo reminder，然后把内部消息转换成 OpenAI messages，工具转换成 OpenAI tools，调用主 LLM。如果返回 tool_calls，就逐个执行工具，把结果转成 ToolResultMessage 放回上下文，再进入下一轮。如果没有工具调用，就检查 followup hook，例如 completion guard。如果已经生成最终图片，就结束。
```

### 7.5 工具系统怎么设计

回答思路：

```text
每个工具都是一个继承 BaseTool 的 Python 类，包含 name、description、parameters_schema 和 execute。parameters_schema 是 JSON Schema，会转成 OpenAI tools 参数，让 LLM 知道怎么调用。execute 返回 ToolResult，错误也通过 ToolResult.is_error 表达，避免异常直接中断 Agent。工具说明放在 prompts/tool_cards 的 YAML 中，运行时注入到工具 description，做到代码逻辑和提示词说明分离。
```

### 7.6 为什么要用 SVG/HTML/CSS 做中间层

回答思路：

```text
因为很多视觉约束其实适合用代码表达，比如“左边 5 个红气球，右边 3 个蓝气球”，或者“菜单文字必须逐字准确”。图像模型直接生成这些细节容易出错。用 SVG/HTML/CSS 可以先生成一个确定的结构或准确文本，再用 Playwright 渲染成图片，最后交给图像模型自然化。这相当于把一部分不可控采样问题变成可执行、可检查的程序问题。
```

### 7.7 code_scene_draft 和 code_text_draft 的区别

回答思路：

```text
code_scene_draft 解决空间结构、数量、相对位置问题。它让 LLM 写 SVG/HTML，渲染成草图，再复审和修正，最后通常需要 i2i 变成自然图片。

code_text_draft 解决长文本准确性问题。它会根据任务分类为 pure_code、layered 或 embedded_svg。pure_code 直接用 HTML/CSS 产出最终图，layered 是先生成背景再叠加准确文字，embedded_svg 则产出一个文本结构参考图，后续再 format_prompt -> i2i。
```

### 7.8 search 工具为什么不是一个子 Agent

回答思路：

```text
项目里 search 被设计成忠实执行器，不再让它自己解释或改写问题。主 LLM 决定查什么，search 只负责按 text_queries 和 image_queries 分别执行搜索并返回事实和参考图。这样可以减少子 Agent 自己脑补造成的确认偏差，也让多跳搜索更清晰：主 LLM 看完第一轮事实后再决定下一跳查询。
```

### 7.9 如何保证最终真的生成图片

回答思路：

```text
系统里有 completion guard。after_tool_call hook 会记录 t2i、i2i 或 code_text_draft 是否成功返回 final_path。如果 Agent 想结束但没有最终图片，followup hook 会注入一条系统提醒，让它继续调用合适的图像工具，或者明确说明为什么不能完成。这样可以避免 LLM 只做了推理或搜索就直接结束。
```

### 7.10 如何做可观测性和调试

回答思路：

```text
每次运行都会创建 runs/<session_id>/ 目录。trace.jsonl 记录消息和事件，artifacts.jsonl 记录产物索引。每个工具还有自己的 turn 目录，里面存 meta.json、log.json、草图、HTML、PNG、搜索事实和参考图。Chainlit UI 也会实时展示这些步骤。所以出现问题时可以从 UI、trace 和具体工具目录三个层面排查。
```

## 8. 技术难点怎么讲

### 8.1 难点一：LLM 工具调用不可控

可以这样讲：

```text
LLM 有时会漏步骤、传错参数或提前结束。项目通过三层方式约束：第一，工具参数用 JSON Schema 描述；第二，i2i 等工具在 execute 内严格校验路径；第三，用 todo reminder、perception reminder 和 completion guard 在每轮调用前注入状态提醒。这样不是完全依赖 prompt，而是用运行时机制兜底。
```

### 8.2 难点二：复杂图像约束难以一次生成

可以这样讲：

```text
对于数量和空间关系，我没有直接把要求塞给图像模型，而是让 code_scene_draft 先产出 SVG/HTML 草图，再渲染成 PNG。这个草图可以被视觉模型复审和修正，最后再通过 i2i 自然化。这个设计把复杂视觉约束拆成结构确定和风格渲染两个阶段。
```

### 8.3 难点三：长文本生成不稳定

可以这样讲：

```text
图像模型天然不擅长长文本，容易错字漏字。项目用 HTML/CSS 渲染文字，把需要逐字准确的内容放在 DOM 文本节点里，再用 Playwright 截图。同时还会做 DOM 文本抽取、几何检查和复审，确保文字存在、可读、不溢出。
```

### 8.4 难点四：中间产物多，调试复杂

可以这样讲：

```text
多工具 Agent 的问题是中间状态很多，如果没有记录很难定位。所以项目设计了 session 目录、trace.jsonl 和 artifact manifest。工具既返回给 LLM 必要的 JSON，也把完整产物落盘给人类调试。UI 再基于事件流展示关键产物，减少黑盒感。
```

## 9. 如果面试官问缺点和改进

不要说“没有缺点”。可以说得专业一点。

### 9.1 当前缺点

```text
- 当前工具调用主要是顺序执行，部分互不依赖的工具还可以并行化。
- 对不同模型网关的兼容性依赖 OpenAI-compatible 协议，但不同网关对 tool calling、图片返回格式、参数支持可能不完全一致。
- 视觉复审仍然依赖模型判断，不能保证所有细节都 100% 准确。
- 长文本渲染虽然能保证 DOM 文本准确，但如果后续 i2i 自然化过强，仍可能损失文字清晰度。
- 目前 session 状态是单进程内全局状态，更适合本地或单用户 PoC，多用户生产化需要更严格的隔离和持久化状态管理。
```

### 9.2 后续改进

```text
- 引入任务 DAG，把搜索、推理、草图生成等可并行步骤并行执行。
- 增加更严格的 schema validator 和工具参数自动修复层。
- 对图像复审加入 OCR、目标检测或规则校验，降低纯 VLM 判断的不确定性。
- 把 session 状态存储从本地文件升级到数据库或对象存储，支持多用户和任务恢复。
- 增加评测集，分别评估数量准确率、文本准确率、参考图一致性和复审通过率。
- 给 provider 层增加能力探测，自动判断当前图像后端支持 t2i、i2i、尺寸、格式等参数。
```

## 10. 面试时可以画的架构图

你可以在白板上画这个简化版：

```text
Browser / Chainlit UI
        |
        v
chainlit_app.py
        |
        v
agent_runner.py
  - load config
  - create session
  - build tools
  - register hooks
        |
        v
loop.py Agent loop
  - LLM call
  - parse tool calls
  - execute tools
  - append tool results
        |
        +-------------------------------+
        |                               |
        v                               v
tools/                              runtime/
  t2i/i2i                             trace.jsonl
  search                              artifacts.jsonl
  reason                              runs/<session>/
  code_scene_draft
  code_text_draft
  vlm_review
```

再补一张数据流：

```text
用户 prompt
  -> perception 生成 painter notes
  -> 主 LLM 读取 prompt + notes + tool cards
  -> todo_write 建计划
  -> 调用一个或多个工具
  -> 工具产物写入 runs/
  -> 工具 JSON 结果回到 LLM
  -> 继续规划或生成最终图
  -> vlm_review 检查
  -> Chainlit 展示最终图片
```

## 11. STAR 法项目讲述

如果面试官让你讲“你做过最有挑战的项目”，可以用 STAR。

### Situation 背景

```text
普通图像生成在复杂任务里经常不稳定，比如数量不对、文本错字、参考图特征丢失，且生成过程黑盒，失败后很难定位原因。
```

### Task 任务

```text
我希望构建一个可解释、可追踪、可扩展的图像生成 Agent，让系统能根据任务动态选择搜索、推理、草图、文字渲染、图生图和复审工具。
```

### Action 行动

```text
我用 Python 实现 Agent loop 和工具系统，用 Chainlit 做可视化 UI；把工具参数通过 JSON Schema 暴露给 LLM；引入 SVG/HTML/CSS + Playwright 作为可验证中间层；设计 session trace 和 artifact manifest 保存完整过程；通过 perception reminder、todo reminder 和 completion guard 提升多轮执行稳定性。
```

### Result 结果

```text
最终系统能把复杂图像需求拆成多步骤工具链，实时展示中间结果，并保存完整产物用于复盘。相比单次 prompt，它在空间布局、长文本、参考图一致性和调试可观测性上更可控。
```

## 12. 面试前复习清单

面试前至少能回答这些问题：

```text
1. 用户消息从 Chainlit 到 Agent loop 的完整路径是什么？
2. AgentContext、AgentMessage、ToolResult、AgentEvent 分别是什么？
3. 内部消息如何转换成 OpenAI Chat Completions 格式？
4. 工具是如何注册、描述和执行的？
5. t2i 和 i2i 最终如何调用图像后端？
6. providers.yaml 里的 openai 和 openai_chat 有什么区别？
7. perception 为什么只是 hints，不直接决定工具链？
8. todo reminder 和 completion guard 解决了什么问题？
9. code_scene_draft 为什么能改善空间和数量控制？
10. code_text_draft 为什么能改善长文本准确性？
11. search 为什么设计成忠实执行器，而不是子 Agent？
12. 产物如何保存，如何调试一次失败任务？
13. 如果要新增一个工具，要改哪些文件？
14. 如果生产化部署，你会改进哪些地方？
```

## 13. 你可以准备的项目 Demo

建议准备三个 demo，不要只演示普通文生图。

### Demo 1：空间数量控制

输入：

```text
Draw 4 green cubes on the left and 2 yellow spheres on the right, all on a white table.
```

讲解重点：

- 为什么可能调用 `code_scene_draft`。
- 草图如何约束数量和位置。
- `i2i` 如何把草图自然化。

### Demo 2：长文本海报

输入：

```text
Create a cafe menu poster with exact text:
Coffee $4
Latte $5
Blueberry Muffin $6
Open 8 AM - 6 PM
```

讲解重点：

- HTML/CSS 渲染保证文字存在。
- DOM 文本抽取和几何检查。
- 为什么不能直接依赖图像模型写字。

### Demo 3：参考图或外部知识

输入：

```text
Create a poster about the creator of Minecraft holding an iconic block from the game.
```

讲解重点：

- `search` 先获取事实和参考图。
- `format_prompt` 合并事实和视觉要求。
- `vlm_review` 检查最终图是否符合关键约束。

## 14. 简历注意事项

### 14.1 不要过度包装

不要写：

```text
实现了业界领先的图像生成系统，准确率提升 90%
```

除非你真的有评测数据。

更稳妥：

```text
通过代码草图、文本渲染和视觉复审，将复杂图像生成拆解为可追踪的多阶段流程，提升结果可控性和调试效率。
```

### 14.2 写清你的真实贡献

如果你只是接入配置，就写接入和文档。

如果你改了核心 loop，就写 Agent loop。

如果你主要做 UI，就写 Chainlit 和事件展示。

面试官追问细节时，最怕的是简历写得很大但讲不清楚。

### 14.3 把代码路径记熟

你至少要记住：

```text
src/cc_genclaw/ui/chainlit_app.py
src/cc_genclaw/runtime/agent_runner.py
src/cc_genclaw/loop.py
src/cc_genclaw/messages.py
src/cc_genclaw/tools/
src/cc_genclaw/tools/_image_gen/core.py
src/cc_genclaw/tools/_image_gen/providers.yaml
```

如果能在面试中准确说出这些文件的职责，会显得你真的读过和做过。

## 15. 最终准备话术

最后给一个自然一点的结尾话术：

```text
这个项目对我最大的收获是，我意识到多模态生成系统不能只靠一个强模型，工程上更重要的是把问题拆成可验证的中间步骤。GenClaw 里用 Agent 做规划，用代码草图和 HTML 渲染处理可确定部分，用图像模型处理风格和自然化，再用复审和 trace 保证过程可观测。这个思路也可以迁移到很多复杂 Agent 应用里。
```
