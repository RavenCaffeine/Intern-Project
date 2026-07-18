# GenClaw 项目快速开始教程

这篇教程帮助你从零把 GenClaw 跑起来，并完成一次图片生成。推荐先按“最短路径”跑通，再回头看代码解析文档。

## 1. 你需要准备什么

### 1.1 本地环境

推荐环境：

- Python 3.11
- Git
- Conda 或 Python venv
- 能访问你的模型网关
- 一个可用的 OpenAI-compatible API key

项目依赖里包含：

- `openai`
- `pyyaml`
- `python-dotenv`
- `pillow`
- `numpy`
- `playwright`
- `chainlit`

### 1.2 API key

至少需要一个主 LLM 的 key：

```yaml
OPENAI_BASE_URL: "你的 OpenAI-compatible 网关地址"
OPENAI_API_KEY: "你的 key"
OPENAI_MODEL_NAME: "你的主模型名"
```

如果要用搜索，还需要：

```yaml
TAVILY_API_KEY: "你的 Tavily key"
```

如果只做普通图像生成，不用搜索，也可以先不填 `TAVILY_API_KEY`。

## 2. 安装项目

进入项目目录：

```powershell
cd D:\ImageGeneration\GenClaw
```

### 2.1 方式一：使用 Conda

```powershell
conda env create -f environment.yml
conda activate cc-genclaw
```

安装 Playwright Chromium：

```powershell
playwright install chromium
```

### 2.2 方式二：使用 venv + pip

Windows PowerShell：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
playwright install chromium
```

macOS 或 Linux：

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
playwright install chromium
```

Linux 如果 Playwright 缺系统依赖，可能还需要：

```bash
playwright install-deps
```

## 3. 配置 config.yaml

复制示例配置：

```powershell
Copy-Item .\config.example.yaml .\config.yaml
```

然后打开 `config.yaml` 填写配置。

### 3.1 使用 OpenAI 官方 Images API

如果你要用 OpenAI 官方图像生成模型，可以这样写：

```yaml
OPENAI_BASE_URL: "https://api.openai.com/v1"
OPENAI_API_KEY: "你的_OpenAI_API_Key"

OPENAI_MODEL_NAME: "你的主聊天模型"

CC_GENCLAW_IMAGE_PROVIDER: "openai_image"
GEMINI_I2I_MODEL_NAME: "gemini-3.1-flash-image-preview"

TAVILY_API_KEY: ""
```

说明：

- `OPENAI_MODEL_NAME` 是主 Agent 用的聊天/推理模型。
- `CC_GENCLAW_IMAGE_PROVIDER: "openai_image"` 会让 `t2i` 和 `i2i` 使用官方 Images API。
- `openai_image` 的默认图片模型在 `src/cc_genclaw/tools/_image_gen/providers.yaml` 中配置为 `gpt-image-1`。
- `GEMINI_I2I_MODEL_NAME` 在 `openai_image` 模式下默认不会被 `t2i`、`i2i` 或 `code_text_draft` 使用，可以先保留。

### 3.2 使用 Gemini OpenAI 兼容接口

如果你的图像模型是 Gemini OpenAI compatibility，可以类似这样写：

```yaml
OPENAI_BASE_URL: "https://generativelanguage.googleapis.com/v1beta/openai/"
OPENAI_API_KEY: "你的_Gemini_API_Key"

OPENAI_MODEL_NAME: "gemini-3.5-flash"

CC_GENCLAW_IMAGE_PROVIDER: "gemini_openai"
GEMINI_I2I_MODEL_NAME: "gemini-3.1-flash-image-preview"

TAVILY_API_KEY: ""
```

说明：

- `gemini_openai` 走 `openai_chat` 协议。
- 它会调用 `/chat/completions`，并从返回内容里解析 base64 图片。

### 3.3 主模型和图像模型使用不同网关

如果主 LLM 走一个网关，图像模型走另一个网关，可以设置：

```yaml
OPENAI_BASE_URL: "主模型网关"
OPENAI_API_KEY: "主模型 key"
OPENAI_MODEL_NAME: "主模型名"

CC_GENCLAW_IMAGE_PROVIDER: "gemini_openai"
GEMINI_BASE_URL: "图像模型网关"
GEMINI_API_KEY: "图像模型 key"
GEMINI_I2I_MODEL_NAME: "图像模型名"
```

## 4. 启动 Web UI

在项目根目录运行：

```powershell
chainlit run src/cc_genclaw/ui/chainlit_app.py -w
```

启动成功后，Chainlit 通常会给出一个本地地址，例如：

```text
http://localhost:8000
```

打开浏览器访问即可。

## 5. 第一次测试

可以先用一个简单任务测试：

```text
Draw 3 red balloons and 2 blue balloons over grass, photorealistic.
```

你应该能看到：

1. `Intent understanding`：项目先理解用户意图。
2. `todo_write`：Agent 创建任务计划。
3. 若任务涉及数量和布局，可能调用 `code_scene_draft`。
4. 调用 `t2i` 或 `i2i` 生成图片。
5. 可能调用 `vlm_review` 检查结果。
6. 最后返回一张图片。

## 6. 从 Python 直接调用

你也可以不启动 Web UI，直接在 Python 里调用：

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

运行结果会保存在：

```text
runs/<session_id>/
```

## 7. 运行结果在哪里

每次任务都会创建一个 session 目录：

```text
runs/YYYYMMDD-HHMMSS-XXXXXX/
```

里面常见文件：

```text
trace.jsonl        # Agent 消息和事件追踪
artifacts.jsonl    # 产物索引
uploads/           # 用户上传文件
t2i/               # 文生图产物
i2i/               # 图生图产物
search/            # 搜索事实和参考图
code_scene_draft/  # SVG/HTML 草图和截图
code_text_draft/   # 文本渲染 HTML、截图、日志
vlm_review/        # 视觉复审结果
```

如果生成失败，优先看：

- Chainlit 页面里的 tool error。
- `runs/<session_id>/trace.jsonl`。
- 对应工具目录里的 `meta.json` 或 `log.json`。

## 8. 常见问题

### 8.1 找不到 config.yaml

报错类似：

```text
GenClaw config.yaml not found
```

解决：

```powershell
Copy-Item .\config.example.yaml .\config.yaml
```

确认你是在项目根目录运行命令。

### 8.2 OPENAI_API_KEY 没有设置

报错类似：

```text
MAIN_LLM_API_KEY / OPENAI_API_KEY not set.
```

解决：打开 `config.yaml`，填写：

```yaml
OPENAI_API_KEY: "你的 key"
```

### 8.3 模型名不可用

报错里可能有：

```text
model_not_found
invalid model
```

解决：

- 确认 `OPENAI_MODEL_NAME` 是你的网关支持的聊天模型。
- 确认图像 provider 的模型名也被支持。
- 如果使用 `openai_image`，默认是 `gpt-image-1`。

### 8.4 Playwright 或 Chromium 报错

如果代码草图或文本渲染时报 Chromium 相关错误，运行：

```powershell
playwright install chromium
```

Linux 上可能还需要：

```bash
playwright install-deps
```

### 8.5 search 工具失败

如果只在 `search` 工具失败，通常是：

- `TAVILY_API_KEY` 没填。
- Tavily 服务不可用。
- 网络访问受限。

如果任务不需要外部知识，可以先不用搜索功能。

### 8.6 i2i 提示 image_path 不合法

`i2i` 要求 `image_path` 必须是：

- 绝对路径。
- 真实存在的文件。
- 来自上一个工具返回结果，例如 `code_scene_draft.draft_png_path`、`t2i.final_path` 或 `search.reference_paths[i]`。

这是为了防止 LLM 编造文件路径。

### 8.7 生成了草图但没有最终图

`code_scene_draft` 只产出结构草图，不算最终图。正常链路应继续调用：

```text
code_scene_draft -> i2i
```

如果 agent 没有继续调用图像工具，`completion_guard` 通常会提醒它继续。

## 9. 推荐测试用例

### 9.1 普通文生图

```text
Draw a cozy reading corner with warm sunlight, watercolor style.
```

预期：走 `t2i`。

### 9.2 空间数量控制

```text
Draw 4 green cubes on the left and 2 yellow spheres on the right, all on a white table.
```

预期：可能走 `code_scene_draft -> i2i`。

### 9.3 长文本渲染

```text
Create a cafe menu poster with the exact text:
Coffee $4
Latte $5
Blueberry Muffin $6
Open 8 AM - 6 PM
```

预期：走 `code_text_draft`。

### 9.4 参考图编辑

在 Chainlit 上传一张图片，然后输入：

```text
Turn this image into a cinematic poster, keep the main subject recognizable.
```

预期：感知阶段记录 `user_image_path`，后续可能走 `i2i`。

### 9.5 需要外部知识

```text
Create a poster about the creator of Minecraft holding an iconic block from the game.
```

预期：需要 `search`，前提是配置了 `TAVILY_API_KEY`。

## 10. 新手调试建议

1. 先跑简单 `t2i`，确认主模型和图像后端可用。
2. 再跑数量/空间任务，确认 Playwright 可用。
3. 再跑长文本任务，确认 HTML 渲染链路可用。
4. 最后配置 Tavily，测试搜索链路。
5. 每次失败都去 `runs/<session_id>/` 看 trace 和对应工具目录。

## 11. 最短路径总结

```powershell
cd D:\ImageGeneration\GenClaw
conda env create -f environment.yml
conda activate cc-genclaw
playwright install chromium
Copy-Item .\config.example.yaml .\config.yaml
```

编辑 `config.yaml`：

```yaml
OPENAI_BASE_URL: "https://api.openai.com/v1"
OPENAI_API_KEY: "你的 key"
OPENAI_MODEL_NAME: "你的主模型"
CC_GENCLAW_IMAGE_PROVIDER: "openai_image"
```

启动：

```powershell
chainlit run src/cc_genclaw/ui/chainlit_app.py -w
```

浏览器打开本地地址，输入图片生成任务即可。
