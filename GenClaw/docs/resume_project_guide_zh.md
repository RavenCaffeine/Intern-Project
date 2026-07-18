# 如何把 GenClaw 写进简历项目经历

本文帮你把这个项目整理成简历上的项目经历。重点是：不要只写“调用大模型生成图片”，而要突出它是一个多工具、多阶段、可追踪的图像生成 Agent。

## 1. 先明确你的真实参与方式

写简历前先判断自己属于哪一种情况。

### 情况 A：你只是学习、复现、运行和分析项目

不要写“提出了 GenClaw 方法”或“发表论文”。可以写：

```text
复现并深入分析 GenClaw 代码驱动图像生成 Agent，梳理其工具调用链、数据流、配置方式和运行产物管理，并完成本地部署与案例验证。
```

### 情况 B：你在此基础上做了二次开发

可以写你实际做的部分，例如：

```text
在 GenClaw 基础上扩展图像生成后端、优化工具调度策略、完善中文长文本海报生成流程，并补充运行文档与调试工具。
```

### 情况 C：你是核心贡献者或论文作者

才可以写“设计/提出/实现该框架”。如果不是，简历里不要过度归功。

## 2. 项目名称写法

中文简历：

```text
GenClaw 代码驱动的多模态图像生成 Agent
```

英文简历：

```text
GenClaw: Code-Driven Multimodal Image Generation Agent
```

如果是个人复现项目，可以加：

```text
论文复现与工程解析
```

## 3. 一句话项目描述

适合简历项目第一行：

```text
基于 OpenAI-compatible LLM、Chainlit、Playwright 和图像生成模型，复现并分析一个“先推理、再用代码画草图、最后图像模型渲染”的多工具图像生成 Agent。
```

更偏工程岗位：

```text
构建/复现了一个工具调用式图像生成 Agent，将用户请求拆解为感知、搜索、推理、SVG/HTML 草图、图像生成和 VLM 复核等步骤，并通过 trace/artifacts 机制保存完整中间产物。
```

更偏算法/多模态岗位：

```text
围绕代码作为中间视觉表示的图像生成范式，分析并实践了 LLM 负责结构推理、图像模型负责像素真实化的多阶段生成流程。
```

## 4. 技术栈写法

可以写：

```text
Python, Chainlit, OpenAI-compatible API, Tool Calling, Playwright, SVG/HTML/CSS, Pillow, Pydantic, YAML, Tavily Search
```

如果你更关注 Agent：

```text
LLM Agent, Function Calling, ReAct Loop, Tool Orchestration, Multimodal Reasoning, Image-to-Image Generation
```

如果你更关注工程：

```text
Session Trace, Artifact Manifest, Config Management, Runtime Hooks, UI Event Streaming
```

## 5. 简历项目经历模板

### 模板 1：复现与解析版

```text
GenClaw 代码驱动的多模态图像生成 Agent | Python, Chainlit, Playwright, OpenAI-compatible API
- 复现并部署 GenClaw 图像生成 Agent，完成 config.yaml、图像模型网关、Playwright Chromium、Chainlit Web UI 等本地运行链路配置。
- 梳理 Agent 主循环的数据流：用户请求经 perception 感知层生成 painter notes，再由 LLM 在 loop.py 中基于 tool calling 调用 search、reason、code_scene_draft、code_text_draft、t2i/i2i 等工具。
- 分析并整理代码草图生成机制：对复杂构图任务使用 SVG/HTML 锁定数量、空间位置和层级关系，再通过 i2i 将结构草图自然化为最终图像。
- 总结长文本图像生成流程：使用 HTML/CSS 和 Playwright 确定性渲染中文/英文文本，降低图像模型直接生成文字时的错字和排版不稳定问题。
- 编写项目快速开始、源码解析、论文解析、简历与面试材料，帮助新手理解代码结构、数据流转和核心模块职责。
```

### 模板 2：二次开发版

如果你确实改过代码，可以这样写：

```text
GenClaw 图像生成 Agent 二次开发 | Python, Chainlit, LLM Tool Calling, Playwright
- 基于 GenClaw 实现多工具图像生成链路，支持普通文生图、参考图生图、SVG 构图草图、HTML 长文本渲染、搜索增强生成和 VLM 审核。
- 优化工具结果传递方式，将上游工具返回的 final_path、draft_png_path、reference_paths 等字段作为下游 i2i/format_prompt 的显式输入，减少 LLM 编造路径导致的失败。
- 完善 session 产物追踪能力，通过 trace.jsonl 与 artifacts.jsonl 记录每轮消息、工具调用和中间图片，便于调试、复现和 UI 展示。
- 扩展 Chainlit 前端步骤展示，将 search 参考图、code_text_draft 背景/最终图、code_scene_draft 草图等产物按工具维度可视化展示。
- 针对复杂文字和空间构图场景沉淀 Prompt/工具链策略，提升生成过程的可解释性和稳定性。
```

### 模板 3：偏算法/研究版

```text
代码驱动图像生成 Agent 论文复现与分析 | Multimodal Agent, SVG/HTML, Image Generation
- 研究 GenClaw 提出的 Conceptualize -> Sketch -> Color 生成范式，分析其相比传统 prompt rewriting 在复杂构图、长文本渲染和物理关系表达上的优势。
- 将论文三层架构映射到工程实现：Cognitive Structuring 对应 perception/search/reason，Executable Canvas 对应 code_scene_draft/code_text_draft，Visual Generation 对应 t2i/i2i/vlm_review。
- 对比端到端图像生成与代码中间表示方案，归纳代码草图在计数、空间布局、文本可读性和失败定位方面的工程价值。
- 基于项目代码总结多模态 Agent 的工具调用协议、状态注入、上下文压缩、产物追踪和最终结果守卫机制。
```

## 6. 简历项目亮点怎么讲

### 亮点 1：不是一次性 prompt，而是 Agent 工具链

面试官可能看到“图像生成”就以为只是调用 API。你要强调：

```text
项目重点不是调一次图像接口，而是把图像生成拆成多阶段 Agent 流程。LLM 根据任务类型选择搜索、推理、代码草图、文字渲染、图生图和审核工具。
```

### 亮点 2：代码作为中间视觉表示

可以说：

```text
对于数量、空间、文字这类自然语言不稳定的约束，我分析了项目如何用 SVG/HTML/CSS 把结构显式写出来，再交给图像模型做真实化。
```

### 亮点 3：可追踪产物

可以说：

```text
每次工具调用都会写入 session 目录，并通过 trace.jsonl 和 artifacts.jsonl 保存消息、事件和图片产物，因此可以复现和定位错误。
```

### 亮点 4：工程防线

可以说：

```text
i2i 工具会校验 image_path 必须是上游结果里的绝对路径，避免 LLM 编造路径；completion guard 会防止 Agent 只输出文字解释却没有生成图片。
```

## 7. 不同岗位的包装方向

### AI Agent / LLM 应用岗位

突出：

- Tool Calling
- ReAct Loop
- Agent 状态管理
- 多工具编排
- Hook 和 completion guard

简历关键词：

```text
LLM Agent, Tool Orchestration, OpenAI Function Calling, Runtime Hooks, Multi-step Planning
```

### 多模态算法岗位

突出：

- 视觉中间表示
- SVG/HTML 结构草图
- 多模态推理
- 文本渲染
- 图像编辑一致性

简历关键词：

```text
Multimodal Generation, Code-as-Brush, Visual Sketch, Image-to-Image, VLM Review
```

### Python 后端 / AI 工程岗位

突出：

- 配置管理
- 文件产物管理
- Chainlit UI
- Trace 日志
- 异步事件展示

简历关键词：

```text
Python Backend, Chainlit, Session Logging, Artifact Manifest, Config Management
```

## 8. 可量化描述怎么写

如果你只是复现，不能把论文指标写成自己的优化成果。可以写：

```text
论文报告中，GenClaw 在 GenEval++ Overall 达到 0.878，在 LongText-Bench 中文长文本达到 0.988；本人基于源码复现并整理其工程实现路径。
```

如果你自己做了实验，才写自己的数据，例如：

```text
在本地 20 条测试 prompt 上完成链路验证，覆盖普通文生图、复杂构图、长文本海报、搜索增强和上传图编辑 5 类场景。
```

或者：

```text
整理 5 篇中文项目文档，覆盖论文解析、源码数据流、快速开始、简历写法和面试问答。
```

## 9. 面试自我介绍版本

30 秒版：

```text
我最近复现并分析了 GenClaw，一个代码驱动的图像生成 Agent。它的核心不是单次 prompt 生图，而是让 LLM 先理解和推理，再用 SVG/HTML 生成结构草图或文字层，最后用图像模型自然化渲染。我重点梳理了它的 Agent loop、工具调用协议、session 产物追踪和 Chainlit UI 展示流程。
```

1 分钟版：

```text
这个项目解决的是复杂图像生成里自然语言不够精确的问题，比如计数、空间关系、长文本和物理关系。GenClaw 把流程拆成 Conceptualize、Sketch、Color 三层：perception/search/reason 负责理解和补知识，code_scene_draft/code_text_draft 用 SVG/HTML/Playwright 生成可执行草图，t2i/i2i 负责最终图像渲染。工程上我重点看了 runtime/agent_runner.py 如何装配配置、工具、Hook 和 Session，loop.py 如何把 LLM tool_calls 执行成工具结果，再喂回模型继续下一轮。最终所有中间文件会进入 runs 目录，通过 trace.jsonl 和 artifacts.jsonl 记录，方便调试和复现。
```

## 10. 简历避坑

不要写：

```text
提出 GenClaw 算法并达到 SOTA
```

除非你真是作者或核心贡献者。

不要写：

```text
使用 ChatGPT 生成图片
```

这会把项目说得太浅。

不要只写：

```text
调用 API 完成图像生成
```

应该写工具链、状态管理、代码草图、产物追踪。

不要把论文指标写成个人成果。可以写“论文报告”或“复现分析”。

## 11. 推荐最终简历版本

如果你是学习复现者，最稳妥版本：

```text
GenClaw 代码驱动图像生成 Agent 复现与源码解析 | Python, Chainlit, OpenAI-compatible API, Playwright
- 本地部署并分析 GenClaw 多工具图像生成 Agent，完成模型网关、Playwright、Chainlit UI 和运行配置链路梳理。
- 梳理 Agent 主循环与工具调用数据流：perception 生成画师笔记，loop.py 执行 LLM tool_calls，工具结果以 JSON 形式回流，session 目录保存 trace 与 artifacts。
- 分析代码草图和长文本渲染模块：通过 SVG/HTML/CSS 显式锁定空间布局、对象数量和文字内容，再结合 t2i/i2i 完成最终图像生成。
- 输出中文论文解析、源码解析、快速开始、简历写法和面试准备文档，沉淀项目学习与讲解材料。
```
