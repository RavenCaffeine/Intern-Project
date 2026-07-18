# GenClaw 项目快速开始教程

本文帮助你从零跑起 GenClaw。默认你已经在项目根目录：

```bash
D:\ImageGeneration\GenClaw
```

## 1. 环境要求

需要：

- Python 3.9 或更高，推荐 Python 3.11。
- 一个 OpenAI-compatible Chat Completion 网关。
- 一个能返回图片的图像模型，项目默认通过 Gemini Interactions API 调 Gemini 图像模型。
- Playwright Chromium，用于把 SVG/HTML 渲染成 PNG。
- 可选：Tavily API Key，用于 `search` 工具。

## 2. 安装依赖

### 方式 A：venv + pip

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e .
playwright install chromium
```

如果在 Linux 上运行，还可能需要：

```bash
playwright install-deps
```

### 方式 B：conda

```bash
conda env create -f environment.yml
conda activate cc-genclaw
playwright install chromium
```

## 3. 创建配置文件

复制示例配置：

```bash
copy config.example.yaml config.yaml
```

然后编辑 `config.yaml`。

最少需要配置：

```yaml
OPENAI_BASE_URL: "https://your-openai-compatible-gateway/v1"
OPENAI_API_KEY: "你的 key"
OPENAI_MODEL_NAME: "你的主 LLM 模型名"

CC_GENCLAW_IMAGE_PROVIDER: "gemini_openai"
GEMINI_I2I_MODEL_NAME: "gemini-3.1-flash-image"
```

如果要使用搜索工具，再配置：

```yaml
TAVILY_API_KEY: "你的 Tavily key"
```

如果使用 Google 官方 Gemini API，额外配置：

```yaml
GEMINI_BASE_URL: "https://generativelanguage.googleapis.com/v1beta"
GEMINI_API_KEY: "你的 Gemini API Key"
```

## 4. 启动 Web UI

运行：

```bash
chainlit run src/cc_genclaw/ui/chainlit_app.py -w
```

浏览器打开 Chainlit 给出的地址，通常是：

```text
http://localhost:8000
```

## 5. 试几个典型 Prompt

### 5.1 普通文生图

```text
画一张电影感的未来城市夜景，雨后的街道，霓虹灯反射在地面上。
```

预期工具链：

```text
todo_write -> t2i
```

### 5.2 精确数量和空间关系

```text
画 5 个红色气球在画面左侧，3 个蓝色气球在画面右侧，下面是一片草地，整体写实风格。
```

预期工具链：

```text
todo_write -> code_scene_draft -> i2i
```

### 5.3 精确文字海报

```text
做一张中文海报，标题必须写“春江花月夜”，正文必须包含“春江潮水连海平，海上明月共潮生”，水墨风，竖版构图。
```

预期工具链：

```text
todo_write -> code_text_draft
```

如果系统判断需要自然化，可能继续：

```text
format_prompt -> i2i
```

### 5.4 需要搜索的知识海报

```text
做一张 2026 年世界杯信息海报，包含举办地和核心视觉元素，要求文字准确。
```

预期工具链：

```text
todo_write -> search -> format_prompt -> code_text_draft 或 i2i
```

注意：这个例子需要 `TAVILY_API_KEY`。

### 5.5 上传图片后编辑

在 Chainlit 上传一张图片，然后输入：

```text
保持主体不变，把背景改成雪山日出，整体更像旅行杂志封面。
```

预期工具链：

```text
perception 读取用户图 -> i2i
```

## 6. 查看输出文件

每次运行都会生成一个目录：

```text
runs/YYYYMMDD-HHMMSS-XXXXXX/
```

里面常见文件：

```text
trace.jsonl               完整消息和事件记录
artifacts.jsonl           工具产物索引
uploads/                  上传图片
search/                   搜索结果和参考图
code_scene_draft/         SVG/HTML 草图和截图
code_text_draft/          HTML 文字渲染结果
image_gen/                最终生成图片
```

最终图片路径一般会出现在工具结果的：

```json
{
  "final_path": "..."
}
```

## 7. Python 调用方式

也可以不使用 Chainlit，直接在 Python 中调用：

```python
from cc_genclaw.runtime.agent_runner import (
    prepare_agent_run,
    initialize_perception,
    run_prompt,
)

run = prepare_agent_run()
prompt = "Draw 5 red balloons and 3 blue balloons over grass, photorealistic."

initialize_perception(prompt, user_image_path=None, session=run.session)
run_prompt(prompt, run)

print("artifacts in:", run.session.dir)
```

运行后在 `run.session.dir` 对应目录查看结果。

## 8. 常见问题

### 8.1 `config.yaml not found`

你还没有复制配置文件：

```bash
copy config.example.yaml config.yaml
```

或者设置：

```bash
set GENCLAW_CONFIG_PATH=D:\your\path\config.yaml
```

### 8.2 `OPENAI_API_KEY not set`

检查 `config.yaml`：

```yaml
OPENAI_API_KEY: "..."
```

也可以用环境变量覆盖。

### 8.3 Playwright 报错找不到 Chromium

执行：

```bash
playwright install chromium
```

### 8.4 search 工具失败

检查：

```yaml
TAVILY_API_KEY: "..."
```

如果没有 Tavily Key，避免使用需要实时知识或图片搜索的任务。

### 8.5 i2i 报 `image_path is not an absolute path`

`i2i` 要求图片路径必须来自上游工具结果，并且必须是绝对路径。不要手写相对路径。

正确来源示例：

```text
code_scene_draft.draft_png_path
code_text_draft.final_path
search.reference_paths[0]
t2i.final_path
```

### 8.6 生成结果没有图片

正常情况下 `completion_guard` 会提醒 Agent 继续生成。如果仍然没有图片，通常是：

- 图像模型接口没有返回 base64 图片。
- 网关模型名不正确。
- API Key 或 base_url 配错。
- 上游服务超时或限额。

优先检查 `runs/<session>/trace.jsonl` 和 Chainlit 的工具错误信息。

## 9. 推荐学习路径

第一次跑通后，建议按顺序尝试：

1. 普通 `t2i`。
2. `code_scene_draft -> i2i`。
3. `code_text_draft`。
4. `search -> format_prompt -> i2i`。
5. 上传图片后的 `i2i`。

这样可以逐步理解项目为什么要把图像生成拆成多个阶段。
