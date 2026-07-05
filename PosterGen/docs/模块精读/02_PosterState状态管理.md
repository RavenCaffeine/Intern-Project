# 02 PosterState 状态管理

文件位置：`src/state/poster_state.py`

如果说 `pipeline.py` 是总导演，那么 `PosterState` 就是所有 Agent 共用的“资料夹”。每个 Agent 从资料夹里拿材料，处理后再把新材料放回去。

## 1. 这个模块负责什么

`poster_state.py` 定义了：

1. 模型配置 `ModelConfig`。
2. token 统计 `TokenUsage`。
3. API 调用记录 `APICall`。
4. 耗时统计 `TimingMetrics`。
5. 全局状态 `PosterState`。
6. 初始状态创建函数 `create_state()`。

## 2. ModelConfig

```python
@dataclass
class ModelConfig:
    model_name: str
    provider: str
    temperature: float = 0.7
    max_tokens: int = 4096
```

它描述一个模型来自哪里，比如：

```json
{
  "model_name": "gpt-4.1-2025-04-14",
  "provider": "openai",
  "temperature": 0.7,
  "max_tokens": 4096
}
```

新手理解：

```text
model_name = 具体模型名
provider = 供应商，用于决定读取哪个 API Key
```

## 3. TokenUsage

```python
@dataclass
class TokenUsage:
    input_text: int = 0
    output_text: int = 0
    input_vision: int = 0
    output_vision: int = 0
```

每次 LLM 调用后，Agent 会把 token 用量加进去：

```python
state["tokens"].add_text(inp_tok, out_tok)
state["tokens"].add_vision(inp_tok, out_tok)
```

作用：最后可以统计成本和调用规模。

## 4. TimingMetrics

`TimingMetrics` 记录每个 Agent 花了多久：

```python
parser_time: float = 0.0
curator_time: float = 0.0
layout_optimizer_time: float = 0.0
color_agent_time: float = 0.0
font_agent_time: float = 0.0
renderer_time: float = 0.0
```

它还记录 API 调用：

```python
def add_api_call(self, agent, call_type, input_tokens, output_tokens):
    self.api_calls.append(APICall(...))
```

## 5. PosterState 核心字段

简化版：

```python
class PosterState(TypedDict):
    pdf_path: str
    output_dir: str
    poster_name: str

    text_model: ModelConfig
    vision_model: ModelConfig

    images: Optional[Dict[str, Any]]
    tables: Optional[Dict[str, Any]]
    structured_sections: Optional[Dict[str, Any]]
    narrative_content: Optional[Dict[str, Any]]
    classified_visuals: Optional[Dict[str, Any]]
    story_board: Optional[Dict[str, Any]]
    design_layout: Optional[List[Dict[str, Any]]]
    color_scheme: Optional[Dict[str, str]]
    keywords: Optional[Dict[str, Any]]
    styled_layout: Optional[List[Dict[str, Any]]]

    tokens: TokenUsage
    timing_metrics: TimingMetrics
    errors: List[str]
```

你应该按阶段记：

```text
输入字段：pdf_path, logo_path, aff_logo_path, poster_width, poster_height
Parser 产物：images, tables, structured_sections, narrative_content, classified_visuals
Curator 产物：story_board
Layout 产物：design_layout
Color 产物：color_scheme
Font 产物：keywords, styled_layout
系统字段：tokens, timing_metrics, errors
```

## 6. create_state 示例

运行示例论文时：

```python
poster_name = Path(pdf_path).parent.name
output_dir = f"output/{poster_name}"
```

如果输入是：

```text
data/Neural_Encoding_and_Decoding_at_Scale/paper.pdf
```

则：

```json
{
  "poster_name": "Neural_Encoding_and_Decoding_at_Scale",
  "output_dir": "output/Neural_Encoding_and_Decoding_at_Scale"
}
```

## 7. _get_model_config

这个函数把命令行传入的字符串转成 `ModelConfig`：

```python
"gpt-4.1-2025-04-14": ModelConfig("gpt-4.1-2025-04-14", "openai")
"claude-sonnet-4-20250514": ModelConfig("claude-sonnet-4-20250514", "anthropic")
"glm-4.6": ModelConfig("glm-4.6", "zhipu")
```

如果传入未知模型，会默认回退：

```python
return configs.get(model_id, configs["gpt-4.1-2025-04-14"])
```

## 8. 如何判断你掌握了这个模块

你能做到这些就算掌握：

1. 能解释 `PosterState` 为什么是多 Agent 的数据总线。
2. 能说出 Parser、Curator、Layout、Font 分别写入哪些字段。
3. 能根据 `paper_path` 推导输出目录。
4. 能解释 `tokens` 和 `timing_metrics` 的作用。
5. 能知道新增一个 Agent 时应该往 `PosterState` 加什么字段。

练习：

```text
问题：如果你想新增一个“quality_checker” Agent，用来检查最终海报质量，你会在 PosterState 里新增什么？
参考答案：quality_report 或 layout_validation_result，并让 Agent 写入 state["quality_report"]。
```

面试回答模板：

> `PosterState` 是项目的共享上下文。它把输入路径、模型配置、Parser 产物、故事板、布局、配色、字体样式、token 和错误统一管理。每个 Agent 只需要从 state 读取上游结果，再把自己的产物写回 state。这种设计降低了 Agent 之间的直接耦合，也让调试变得清晰。