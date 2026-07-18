# GenClaw 项目代码详细解析

面向读者：第一次接触这个项目的新手同学。你不需要先懂 Agent 框架，只要能读 Python、知道 Web 请求和 API key 的基本概念，就可以按这篇文档把项目跑通并理解核心代码。

## 1. 项目一句话说明

GenClaw 是一个“代码驱动的智能图像生成 Agent”。它不是简单地把用户一句提示词直接丢给图像模型，而是让一个 LLM 先理解任务，再根据任务选择工具链，例如：

- 普通画图：直接调用 `t2i` 文生图。
- 有参考图：调用 `i2i` 图生图。
- 有精确数量、空间关系：先用代码生成 SVG/HTML 草图，再用 `i2i` 升级成自然图像。
- 有长文本、菜单、海报文字：用 HTML/CSS 渲染准确文字，再生成最终图。
- 需要外部知识：先搜索事实和参考图，再把事实、参考图和原始需求合并成最终生成提示词。
- 需要检查结果：调用视觉复审工具 `vlm_review`，必要时再修图。

它的核心思想是：先计划，必要时用代码搭建可验证的视觉结构，最后再交给图像模型渲染。

## 2. 技术栈总览

项目不是传统的“前端 React 项目 + 后端 REST 服务”分层，而是一个 Python 进程里同时跑 Web UI 和 Agent 后端。

| 层 | 主要技术 | 代码位置 | 作用 |
|---|---|---|---|
| Web UI | Chainlit | `src/cc_genclaw/ui/chainlit_app.py` | 接收用户输入、展示步骤、展示图片 |
| UI 样式 | CSS/JS | `public/genclaw.css`, `public/genclaw.js` | 定制 Chainlit 外观和交互 |
| Agent 后端 | Python dataclass + 自研 loop | `src/cc_genclaw/loop.py` | 管理 LLM 调用、工具调用、循环停止 |
| LLM 接入 | OpenAI-compatible Chat Completions | `src/cc_genclaw/llm.py` | 调用主模型和子模型 |
| 工具系统 | Python Tool 类 + JSON Schema | `src/cc_genclaw/tools/` | 搜索、文生图、图生图、代码草图、复审 |
| 运行时状态 | JSONL + session dir | `src/cc_genclaw/runtime/`, `src/cc_genclaw/session.py` | 保存 trace、产物、todo、perception |
| 渲染工具 | Playwright + Chromium | `_code_scene_draft`, `_code_text_draft` | 把 SVG/HTML 截图成 PNG |

入口命令通常是：

```bash
chainlit run src/cc_genclaw/ui/chainlit_app.py -w
```

## 3. 代码目录结构

下面是最重要的目录，不需要一开始读完所有文件。

```text
src/cc_genclaw/
  ui/
    chainlit_app.py          # Web UI 入口，接收消息，展示 agent 事件
    step_config.yaml         # 不同工具在 UI 中怎么显示

  runtime/
    agent_runner.py          # 把 config、LLM、tools、session、hooks 组装成一次运行
    session_dir.py           # 为每次任务创建 runs/<session_id>/ 目录
    artifacts.py             # 记录图片、HTML、JSON 等产物索引
    attachment.py            # 每轮 LLM 调用前注入 todo/perception 提醒
    perception_init.py       # 开局运行一次感知模型
    perception_state.py      # 保存感知结果
    todo_state.py            # 保存 todo_write 的任务状态
    completion_guard.py      # 防止 agent 没有产出图片就结束

  perception/
    core.py                  # 调用感知子模型
    schema.py                # 感知输出的 Pydantic schema
    prompts.py               # 加载感知 prompt

  tools/
    base.py                  # 工具基类
    __init__.py              # default_tools 注册所有工具
    t2i.py                   # 文生图工具
    i2i.py                   # 图生图工具
    search.py                # 搜索事实和参考图
    reason.py                # 复杂推理工具
    format_prompt.py         # 合成最终图像提示词
    code_scene_draft.py      # 生成结构草图
    code_text_draft.py       # 精确文本渲染
    vlm_review.py            # 视觉质量复审
    _image_gen/              # 图像生成后端实现和 provider 配置
    _code_scene_draft/       # SVG/HTML 草图生成、渲染、复审、修正
    _code_text_draft/        # 长文本 HTML/CSS 渲染管线
    _search/                 # Tavily 搜索与图片下载
    _reason/                 # 推理 prompt 和调用逻辑

  prompts/
    system.md                # 主 agent 系统提示词
    tool_cards/              # 每个工具给 LLM 看的能力说明

  loop.py                    # Agent 主循环
  messages.py                # 内部消息和 OpenAI wire format 互转
  llm.py                     # OpenAI-compatible LLM client
  config.py                  # 读取 config.yaml 并写入环境变量
  session.py                 # trace.jsonl 持久化
```

## 4. 前端是如何实现的

### 4.1 前端不是独立 SPA，而是 Chainlit 应用

前端入口是 `src/cc_genclaw/ui/chainlit_app.py`。Chainlit 帮项目处理浏览器页面、聊天输入框、文件上传、消息显示等通用功能。项目自己写的逻辑主要是：

- 用户发消息时触发 `@cl.on_message`。
- 保存用户上传图片到本次 session 的 `uploads/` 目录。
- 开一个“理解意图”的 step。
- 启动后端 Agent。
- 后端每产生一个事件，就把它渲染成 Chainlit 的 step。
- 最后把生成的图片作为最终消息发给用户。

关键函数位置：

- `UIState`：`src/cc_genclaw/ui/chainlit_app.py:88`
- `handle_event`：`src/cc_genclaw/ui/chainlit_app.py:816`
- `run_with_chainlit_events`：`src/cc_genclaw/ui/chainlit_app.py:865`
- `render_perception_step`：`src/cc_genclaw/ui/chainlit_app.py:893`
- `@cl.on_message`：`src/cc_genclaw/ui/chainlit_app.py:924`

### 4.2 前端如何展示工具调用

后端 Agent 会发出事件，例如：

- `MessageEndEvent`：LLM 输出了一段文本，可能同时包含工具调用。
- `ToolExecutionStartEvent`：某个工具开始执行。
- `ToolExecutionEndEvent`：某个工具执行完成，返回结果。

`handle_event()` 根据事件类型更新 UI：

- 如果工具是 `todo_write`，就更新任务清单消息。
- 如果是其他工具，就创建一个 Chainlit `Step`。
- 工具结束后，`close_active_step()` 读取工具结果、查找产物图片，并展示在对应 step 里。

UI 展示哪些字段由 `src/cc_genclaw/ui/step_config.yaml` 控制。例如 `search` 会展示 `text_queries`、`image_queries`、`facts`、下载图片等；`i2i` 和 `t2i` 主要展示 `final_path` 对应的图片。

### 4.3 静态资源和 UI 定制

`public/genclaw.css` 修改 Chainlit 的欢迎页、背景、step 样式、复审卡片样式等。

`public/genclaw.js` 主要做两件小增强：

- 给浏览器剪贴板写入做 fallback。
- 隐藏 Chainlit 页面里一些 copy 按钮。

`.chainlit/config.toml` 里配置了：

- 应用名称 `GenClaw`
- 默认主题
- 自定义 CSS/JS
- 允许文件上传
- Chain of Thought 显示模式

## 5. 后端是如何实现的

### 5.1 后端总入口：agent_runner

`src/cc_genclaw/runtime/agent_runner.py` 是前端和后端核心之间的胶水层。它做四件事：

1. 读取 `config.yaml`。
2. 创建 LLM client。
3. 创建 session 目录和工具列表。
4. 注册各种 hook，然后调用 agent loop。

关键函数：

- `prepare_agent_run()`：`src/cc_genclaw/runtime/agent_runner.py:53`
- `initialize_perception()`：`src/cc_genclaw/runtime/agent_runner.py:126`
- `run_prompt()`：`src/cc_genclaw/runtime/agent_runner.py:144`
- `persist_event()`：`src/cc_genclaw/runtime/agent_runner.py:163`

一次新任务开始时，Chainlit 会调用 `prepare_agent_run()`。这个函数会重置 todo、perception、completion guard，然后加载配置，创建工具，渲染系统 prompt，最后返回一个 `AgentRun` 对象。

`AgentRun` 里有四个核心字段：

```text
context: AgentContext   # 系统提示词、历史消息、工具列表
config: LoopConfig      # LLM driver、hook、最大轮数、模型名
session: Session        # trace.jsonl 和产物目录
model: str              # 本次使用的主模型
```

### 5.2 配置读取：config.yaml 到 os.environ

项目使用 `config.yaml`，不是只依赖 `.env`。核心逻辑在 `src/cc_genclaw/config.py:92` 的 `load_genclaw_config()`。

它的作用：

- 找到项目根目录的 `config.yaml`。
- 读取 YAML。
- 把大写 key 写入 `os.environ`。
- 保留用户在进程启动前设置的环境变量优先级。
- 如果没有单独设置 `GEMINI_BASE_URL` 和 `GEMINI_API_KEY`，就让 Gemini 图像后端复用 `OPENAI_BASE_URL` 和 `OPENAI_API_KEY`。

这种设计的好处是：所有子模块都可以简单地从环境变量读取配置，不用到处传 config 对象。

### 5.3 LLM 接入层

LLM 封装在 `src/cc_genclaw/llm.py`。

关键类：

- `LLMConfig`：`src/cc_genclaw/llm.py:27`
- `LLMClient`：`src/cc_genclaw/llm.py:92`
- `LLMClient.create()`：`src/cc_genclaw/llm.py:106`

这个项目统一使用 OpenAI-compatible Chat Completions 协议。也就是说，只要一个服务兼容 OpenAI 的 `/chat/completions` 形状，就能作为主 LLM 或子 LLM 使用。

`LLMClient.create()` 会把：

- messages
- tools
- system prompt
- model name

拼成 OpenAI SDK 能调用的参数，然后执行：

```text
client.chat.completions.create(...)
```

返回值会被 `model_dump()` 变成普通 dict，方便后续逻辑不依赖 SDK 对象。

### 5.4 消息格式转换

项目内部有自己的消息类型，定义在 `src/cc_genclaw/types.py`：

- `UserMessage`
- `AssistantMessage`
- `ToolResultMessage`
- `SystemMessage`
- `TextContent`
- `ToolCallContent`
- `ToolResult`
- `AgentEvent`

但 OpenAI API 使用另一种 wire format。所以 `src/cc_genclaw/messages.py` 负责转换：

- `convert_to_llm()`：内部消息转 OpenAI messages，见 `src/cc_genclaw/messages.py:39`
- `parse_llm_response()`：OpenAI response 转内部 `AssistantMessage`，见 `src/cc_genclaw/messages.py:100`
- `convert_tools_to_llm()`：工具列表转 OpenAI tools schema，见 `src/cc_genclaw/messages.py:180`

这层很重要，因为它把“业务内部模型”和“外部 API 协议”隔离开了。

## 6. Agent 主循环

核心文件是 `src/cc_genclaw/loop.py`。

关键函数：

- `run_agent_loop()`：`src/cc_genclaw/loop.py:76`
- `_run_loop()`：`src/cc_genclaw/loop.py:109`
- `_stream_assistant_response()`：`src/cc_genclaw/loop.py:212`
- `_execute_tool_calls()`：`src/cc_genclaw/loop.py:256`

### 6.1 主循环做什么

简单理解，它不断重复下面几步：

```text
1. 把系统提醒、todo、perception 等上下文注入消息
2. 调用主 LLM
3. 解析 LLM 是否要调用工具
4. 如果要调用工具，按顺序执行工具
5. 把工具结果作为 tool message 放回上下文
6. 如果没有工具调用，检查是否可以结束
7. 如果完成守卫发现还没有图片，就注入提醒让 LLM 继续
```

可以画成这样：

```mermaid
flowchart TD
    A["用户输入"] --> B["run_agent_loop"]
    B --> C["transform_context hooks 注入提醒"]
    C --> D["LLMClient.create 调主模型"]
    D --> E["parse_llm_response 解析文本和工具调用"]
    E --> F{是否有工具调用}
    F -- 是 --> G["执行工具 BaseTool.execute"]
    G --> H["工具结果 ToolResultMessage"]
    H --> C
    F -- 否 --> I["completion guard 检查是否已有最终图片"]
    I -- 没有 --> C
    I -- 已完成 --> J["AgentEndEvent"]
```

### 6.2 为什么有 hook

hook 系统在 `src/cc_genclaw/hooks.py`。它让主循环保持简单，把“额外提醒、完成检查、工具后处理”拆出去。

当前项目主要用了三类 hook：

- `transform_context`：每次调 LLM 前修改消息列表。
- `after_tool_call`：工具结束后检查产物。
- `get_followup_messages`：agent 想结束时追加提醒消息。

实际注册发生在 `prepare_agent_run()`：

- `make_perception_reminder_hook()`：把感知结果注入每一轮。
- `make_todo_reminder_hook()`：把 todo 状态注入每一轮。
- `make_completion_after_tool_hook()`：记录是否已经产出最终图片。
- `make_completion_followup_hook()`：没有最终图片时阻止过早结束。
- `compact_hook()`：对过长上下文做压缩。

## 7. 一次请求的数据流转

下面按真实执行顺序讲完整数据流。

### 7.1 用户输入进入 Chainlit

用户在浏览器输入提示词，可能附带图片。Chainlit 调用：

```text
@cl.on_message
```

代码位置：`src/cc_genclaw/ui/chainlit_app.py:924`

主要动作：

1. 取出 `message.content`。
2. 调 `prepare_agent_run()` 创建本次运行。
3. 如果有上传文件，调用 `save_upload()` 保存到 `runs/<session>/uploads/`。
4. 调 `render_perception_step()` 做意图理解。
5. 调 `run_with_chainlit_events()` 启动 Agent。
6. 最后把 `state.final_images` 里的最后一张图发给用户。

### 7.2 创建运行上下文

`prepare_agent_run()` 会：

- `load_genclaw_config()`：读配置。
- `reset_session_dir()`：创建新 session 目录。
- `Session(...)`：创建 `trace.jsonl` 记录器。
- `default_tools()`：加载所有工具。
- `attach_descriptions_to_tools()`：把 `prompts/tool_cards/*.yaml` 的说明写进工具描述。
- `render_system_prompt()`：渲染主系统提示词。
- `LLMClient(...)`：创建 LLM client。
- 注册 hook。

### 7.3 感知阶段

`initialize_perception()` 会调用 `run_perception_init()`，后者最多尝试两次调用感知子模型。

关键文件：

- `src/cc_genclaw/perception/core.py:34`
- `src/cc_genclaw/perception/schema.py:74`
- `src/cc_genclaw/runtime/perception_init.py:17`
- `src/cc_genclaw/runtime/perception_state.py:28`

感知输出不是最终工具选择，只是“画家笔记”，包括：

- `painter_thoughts`：对用户意图的自然语言理解。
- `image_intent`：画面目标。
- `planning_needs`：可能需要空间控制、长文本、搜索、推理等。
- `notes_for_planner`：给主 LLM 的提醒。
- `user_image_path`：用户上传图片路径。

这些内容会进入 `PerceptionState`，之后每轮 LLM 调用前通过 `<system-reminder>` 注入。

### 7.4 主 LLM 规划工具链

主 LLM 会看到：

- system prompt
- 用户原始请求
- perception reminder
- todo reminder
- 工具列表和工具 schema
- 历史工具结果

它通常先调用 `todo_write` 建一个计划，再调用具体工具。

例如空间数量任务可能变成：

```text
todo_write
code_scene_draft
format_prompt
i2i
vlm_review
必要时 i2i 修复
```

### 7.5 工具执行与产物保存

工具都继承 `BaseTool`，核心接口是：

```text
execute(args: Dict[str, Any]) -> ToolResult
```

`_execute_tool_calls()` 会找到工具对象，调用 `tool.execute(...)`，并把返回结果包装成 `ToolResultMessage` 放回消息列表。

工具产物保存在：

```text
runs/<session_id>/<tool_name>/turn-<time>-<id>/
```

例如：

```text
runs/20260718-034512-a1b2c3/
  trace.jsonl
  artifacts.jsonl
  search/
    turn-034520-7f3a/
      facts.txt
      meta.json
      reference_0.png
  code_scene_draft/
    turn-034530-9c2b/
      step1.svg
      step2_draft.png
      final.svg
      layout.json
  i2i/
    turn-034600-1d4e/
      gen_abcd1234.png
```

产物登记逻辑在：

- `tool_output_dir()`：`src/cc_genclaw/runtime/session_dir.py:68`
- `record_artifact()`：`src/cc_genclaw/runtime/artifacts.py:128`
- `Session`：`src/cc_genclaw/session.py:28`

### 7.6 UI 实时显示

Agent 后端每次发事件时，Chainlit 侧 `emit()` 会做两件事：

1. `persist_event()` 把事件写进 trace。
2. 把事件放进 `asyncio.Queue`。

`consume_events()` 不断从队列取事件，调用 `handle_event()` 更新 UI。

因此后端不直接操作 UI，而是通过事件流驱动前端显示。

## 8. 工具系统详解

### 8.1 工具是怎么注册的

`src/cc_genclaw/tools/__init__.py:39` 的 `default_tools()` 返回默认工具列表：

```text
TodoWriteTool
ToolSearchTool
T2ITool
I2ITool
SearchTool
ReasonTool
FormatPromptTool
CodeSceneDraftTool
CodeTextDraftTool
VLMReviewTool
```

每个工具都有：

- `name`：LLM 调用时看到的名字。
- `description`：工具说明，通常从 `prompts/tool_cards/*.yaml` 注入。
- `parameters_schema`：JSON Schema，告诉 LLM 参数结构。
- `execute()`：真正执行业务逻辑。

### 8.2 t2i 和 i2i

文件：

- `src/cc_genclaw/tools/t2i.py:25`
- `src/cc_genclaw/tools/i2i.py:67`
- `src/cc_genclaw/tools/_image_gen/core.py:328`

`t2i` 接收文本提示词，调用 `generate_image(prompt)`。

`i2i` 接收已有图片路径和提示词，先校验：

- `image_path` 必须存在。
- 必须是绝对路径。
- 必须是文件。

然后调用：

```text
generate_image(prompt, reference_images=[...])
```

真正的图像后端在 `_image_gen/core.py`。它会读取 `providers.yaml`，根据 `CC_GENCLAW_IMAGE_PROVIDER` 选择后端。

目前支持两种协议：

- `openai`：调用 `images.generate` 或 `images.edit`。
- `openai_chat`：调用 `/chat/completions`，从模型返回文本里解析 base64 图片。

你之前新增的 `openai_image` 就是 `protocol: openai`，用于 OpenAI 官方 Images API。

### 8.3 code_scene_draft：空间和数量控制

入口工具：`src/cc_genclaw/tools/code_scene_draft.py:34`

内部管线：

- `draft_scene()`：`src/cc_genclaw/tools/_code_scene_draft/core.py:30`
- `generate()`：`src/cc_genclaw/tools/_code_scene_draft/generate.py:393`
- `review()`：`src/cc_genclaw/tools/_code_scene_draft/generate.py:441`
- `revise()`：`src/cc_genclaw/tools/_code_scene_draft/generate.py:503`
- `render_to_png()`：`src/cc_genclaw/tools/_code_scene_draft/render.py:131`

它的流程是：

```text
LLM 生成 SVG/HTML
-> Playwright 渲染成 PNG 草图
-> 视觉模型复审草图是否符合空间/数量要求
-> 如果只是画面太小，裁剪 viewBox 后重渲染
-> 如果结构错误，要求 LLM 修改 SVG/HTML 后再渲染
-> 输出 draft_png_path 和 svg_description
```

这个工具不会直接产出最终自然图。它只产出结构草图。最终通常要继续调用 `i2i`：

```text
code_scene_draft -> i2i
```

这样做的好处是：数量、相对位置、布局先由代码固定下来，再让图像模型负责质感和真实感。

### 8.4 code_text_draft：长文本准确渲染

入口工具：`src/cc_genclaw/tools/code_text_draft.py:43`

内部核心：

- `render_text_image()`：`src/cc_genclaw/tools/_code_text_draft/core.py:13`
- `classify_text_render_type()`：`src/cc_genclaw/tools/_code_text_draft/router.py:221`
- `run_pure_code()`：`src/cc_genclaw/tools/_code_text_draft/pipelines.py:277`
- `run_layered()`：`src/cc_genclaw/tools/_code_text_draft/pipelines.py:525`
- `run_embedded()`：`src/cc_genclaw/tools/_code_text_draft/pipelines.py:840`
- `run_single_case()`：`src/cc_genclaw/tools/_code_text_draft/pipelines.py:1082`

它解决的问题是：图像模型经常写错字，尤其是长菜单、海报、文章、榜单等。

它会先分类文本渲染类型：

- `pure_code`：整张图直接用 HTML/CSS 做，文字天然准确。
- `layered`：先生成背景，再把准确文字用 HTML 覆盖上去。
- `embedded_svg`：生成一个文字结构参考图，之后让主 agent 再走 `format_prompt -> i2i`。
- `direct_gen`：说明不适合代码渲染，建议回退到普通图像工具。

它还会做 DOM 文本抽取、几何检查、视觉复审、HTML 修复，尽量保证文字没有丢失、溢出、遮挡。

### 8.5 search：事实和参考图

入口工具：`src/cc_genclaw/tools/search.py:230`

`search` 不是一个嵌套 ReAct agent，而是一个忠实执行器。主 LLM 传入什么查询，它就分别执行：

- `text_queries`：做网页搜索，返回事实摘要和来源。
- `image_queries`：做图片搜索，下载候选图片，再用视觉模型重排，返回最合适的参考图路径。

它会把事实写到 `facts.txt`，把元数据写到 `meta.json`，把参考图登记到 `artifacts.jsonl`。

典型链路：

```text
search -> format_prompt -> i2i
```

### 8.6 reason：复杂推理

入口工具：`src/cc_genclaw/tools/reason.py:32`

当用户请求中有几何、物理、逻辑、多图理解等内容时，主 LLM 可以先调用 `reason`。它会返回 `reasoning_output`，后续再交给 `format_prompt`、`t2i` 或 `i2i`。

### 8.7 format_prompt：合成最终提示词

入口工具：`src/cc_genclaw/tools/format_prompt.py:13`

它把多来源信息整理成一个更适合图像模型的提示词，例如：

- 用户原始需求
- perception 的 image intent
- 搜索事实
- 推理结论
- 草图路径和草图说明
- 文本渲染模板
- 参考图路径

它不是图像生成工具，而是“上下文整理工具”。

### 8.8 vlm_review：最终图像复审

入口工具：`src/cc_genclaw/tools/vlm_review.py:230`

它把最终图和原始需求一起发给视觉模型，检查：

- 数量是否对。
- 颜色是否对。
- 空间关系是否对。
- 文字是否可读。
- 是否保留参考图的关键身份特征。
- 是否符合推理结论。

返回结构化 JSON：

```text
passed
verdict
issues
suggested_fix_prompt
repair_strategy
should_retry
```

如果 `should_retry` 为 true，主 LLM 可以再调用一次 `i2i` 修复。

## 9. Prompt 和工具说明

主系统提示词在：

```text
src/cc_genclaw/prompts/system.md
```

每个工具的详细说明在：

```text
src/cc_genclaw/prompts/tool_cards/
```

`capability_loader.py` 会把每个 YAML 文件渲染成工具 description，再塞进 OpenAI tools schema。

这种设计的好处是：

- 工具执行代码和工具使用说明分离。
- 修改工具调用策略时，不一定要改 Python 代码。
- LLM 看到的说明格式稳定。

## 10. 典型任务链路

### 10.1 普通图片

用户：

```text
画一只坐在窗边的橘猫，傍晚阳光，写实风格
```

可能链路：

```text
perception
todo_write
t2i
vlm_review
```

### 10.2 空间和数量精确

用户：

```text
画 5 个红气球和 3 个蓝气球，红气球在左边，蓝气球在右边
```

可能链路：

```text
perception
todo_write
code_scene_draft
i2i
vlm_review
```

原因：数量和位置先由代码草图约束，再由图像模型自然化。

### 10.3 长文本海报

用户：

```text
做一张菜单海报，必须完整展示这些菜名和价格：...
```

可能链路：

```text
perception
todo_write
code_text_draft
vlm_review
```

如果是文字嵌入真实物体表面，可能变成：

```text
code_text_draft
format_prompt
i2i
vlm_review
```

### 10.4 需要外部知识的图

用户：

```text
画出 Minecraft 作者拿着游戏标志性方块的纪念海报
```

可能链路：

```text
perception
todo_write
search
format_prompt
i2i 或 t2i
vlm_review
```

原因：需要搜索作者是谁、标志性视觉元素是什么，必要时找参考图。

## 11. 错误处理和稳定性设计

项目里有几个对新手很值得学习的设计。

### 11.1 工具错误是值，不是异常

工具执行失败时通常返回：

```text
ToolResult(is_error=True, content="...")
```

而不是让异常直接炸掉整个 loop。这样主 LLM 可以看到错误信息，并尝试换工具或修正参数。

### 11.2 i2i 严格校验路径

`i2i` 要求 `image_path` 必须是已有的绝对路径。这样可以避免 LLM 幻觉出一个不存在的文件名。

### 11.3 completion guard 防止空完成

图像任务的最终产物应该是图片。但 LLM 有时会在推理后直接说“完成了”，没有真正生成图片。`completion_guard.py` 会检测是否有最终图片，如果没有，就追加一次提醒，让 agent 继续调用图像工具。

### 11.4 产物全部落盘

每个工具的中间结果都会落到 `runs/`，包括：

- 搜索事实
- 搜索参考图
- SVG/HTML 草图
- PNG 截图
- 最终图像
- trace.jsonl
- artifacts.jsonl

这让调试和复盘很方便。

## 12. 如何阅读这个项目

建议新手按这个顺序读：

1. `README.md`：先知道项目目标和运行方式。
2. `src/cc_genclaw/ui/chainlit_app.py` 的 `@cl.on_message`：看用户请求从哪里进来。
3. `src/cc_genclaw/runtime/agent_runner.py` 的 `prepare_agent_run()`：看一次运行怎么被组装。
4. `src/cc_genclaw/loop.py` 的 `run_agent_loop()` 和 `_run_loop()`：看 Agent 循环。
5. `src/cc_genclaw/messages.py`：看消息怎么转成 OpenAI 格式。
6. `src/cc_genclaw/tools/base.py` 和 `tools/__init__.py`：看工具接口和注册方式。
7. `tools/t2i.py`、`tools/i2i.py`、`tools/_image_gen/core.py`：看最终图像生成。
8. `tools/code_scene_draft.py` 和 `_code_scene_draft/core.py`：看代码草图。
9. `tools/code_text_draft.py` 和 `_code_text_draft/pipelines.py`：看长文本渲染。
10. `runtime/artifacts.py` 和 `session.py`：看 trace 和产物怎么保存。

## 13. 如果你要扩展项目

### 13.1 添加一个新工具

一般步骤：

1. 在 `src/cc_genclaw/tools/` 下新建工具类，继承 `BaseTool`。
2. 定义 `name`、`parameters_schema`、`execute()`。
3. 在 `tools/__init__.py` 的 `default_tools()` 里注册。
4. 在 `src/cc_genclaw/prompts/tool_cards/` 新增同名 YAML。
5. 如果要在 UI 展示特殊字段，在 `src/cc_genclaw/ui/step_config.yaml` 里配置。

### 13.2 添加一个图像生成后端

如果是 OpenAI Images API 风格：

```yaml
provider_name:
  protocol: openai
  base_url: ${OPENAI_BASE_URL}
  api_key: ${OPENAI_API_KEY}
  model: gpt-image-1
```

如果是通过 chat completion 返回 base64 图片：

```yaml
provider_name:
  protocol: openai_chat
  base_url: ${SOME_BASE_URL}
  api_key: ${SOME_API_KEY}
  model: some-image-model
```

然后在 `config.yaml` 设置：

```yaml
CC_GENCLAW_IMAGE_PROVIDER: "provider_name"
```

### 13.3 修改工具选择策略

优先改这些地方：

- `src/cc_genclaw/prompts/system.md`
- `src/cc_genclaw/prompts/tool_cards/*.yaml`
- `src/cc_genclaw/runtime/attachment.py`
- `src/cc_genclaw/runtime/completion_guard.py`

不要一上来就改主循环。主循环只负责通用调度，工具选择策略大多来自 prompt 和 tool card。

## 14. 项目核心亮点总结

从工程角度看，这个项目的亮点不是“调用了某个图像模型”，而是把图像生成做成了可计划、可检查、可追踪的 Agent 流程：

- 用 Chainlit 做可视化交互和步骤展示。
- 用自研 agent loop 管理多轮 LLM 工具调用。
- 用统一 OpenAI-compatible client 接入不同模型网关。
- 用工具系统拆分搜索、推理、草图、文本渲染、图像生成、视觉复审。
- 用 SVG/HTML/Playwright 把空间布局和文字准确性变成可执行、可验证的代码产物。
- 用 session、trace、artifact manifest 保存完整过程，方便调试和复盘。
- 用 completion guard、路径校验、工具错误值等机制提升稳定性。

理解了这些，你就能从“会跑项目”进阶到“能解释项目为什么这样设计”。
