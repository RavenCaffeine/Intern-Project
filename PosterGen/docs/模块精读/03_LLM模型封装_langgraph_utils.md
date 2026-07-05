# 03 LLM 模型封装：langgraph_utils.py

文件位置：`utils/langgraph_utils.py`

这个模块负责把不同厂商的大模型包装成统一调用方式。Parser、Curator、Color、Font、Balancer 等 Agent 都依赖它调用 LLM。

## 1. 这个模块负责什么

主要功能：

1. 根据 `ModelConfig` 创建不同 provider 的模型客户端。
2. 用 `LangGraphAgent` 统一封装文本和视觉调用。
3. 记录 token 和 API 调用信息。
4. 从模型输出里提取 JSON。
5. 加载 prompt 模板。

## 2. create_model

核心函数：

```python
def create_model(config: ModelConfig):
    if config.provider == 'openai':
        return ChatOpenAI(...)
    elif config.provider == 'anthropic':
        return ChatAnthropic(...)
    elif config.provider == 'google':
        return ChatGoogleGenerativeAI(...)
```

新手理解：

```text
ModelConfig 告诉系统用哪个模型
create_model 根据 provider 创建对应客户端
```

例如：

```json
{
  "model_name": "gpt-4.1-2025-04-14",
  "provider": "openai"
}
```

会创建：

```python
ChatOpenAI(model_name="gpt-4.1-2025-04-14", api_key=os.getenv("OPENAI_API_KEY"))
```

## 3. base_url 的作用

代码会读取：

```python
OPENAI_BASE_URL
ANTHROPIC_BASE_URL
GOOGLE_BASE_URL
ZHIPU_BASE_URL
```

如果你用的是第三方兼容接口，就可以在 `.env` 配置 base url。

## 4. LangGraphAgent

虽然名字叫 `LangGraphAgent`，但它不是 LangGraph 节点本身，而是一个 LLM 调用包装器。

创建方式：

```python
agent = LangGraphAgent(
    "expert poster designer",
    state["text_model"],
    state,
    "curator"
)
```

调用方式：

```python
response = agent.step(prompt)
```

返回：

```python
AgentResponse(response.content, input_tokens, output_tokens)
```

## 5. step 的逻辑

`step()` 做：

```text
判断是否是视觉输入
追加 HumanMessage
控制历史长度
调用模型
统计 token
写入 timing_metrics.api_calls
返回 AgentResponse
```

伪代码：

```python
self.history.append(HumanMessage(content=message))
response = self.model.invoke(self.history)
self.state["timing_metrics"].add_api_call(...)
return AgentResponse(response.content, input_tokens, output_tokens)
```

## 6. 视觉调用怎么识别

如果 message 是 JSON list，并且里面有 `image_url`，就走 `_step_vision()`。

ColorAgent 中有类似输入：

```python
messages = [
    {"type": "text", "text": prompt},
    {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
]
```

这就是机构 logo 主题色提取的调用方式。

## 7. extract_json

LLM 常返回：

```text
```json
{"key": "value"}
```
```

`extract_json()` 会先去掉 Markdown 代码块，再用 `json_repair` 修复：

```python
return json_repair.loads(json_content)
```

这很重要，因为 Agent 后续依赖结构化 JSON。如果模型输出不是合法 JSON，系统就没法继续。

## 8. load_prompt

```python
def load_prompt(path: str) -> str:
    with open(path, 'r', encoding='utf-8') as f:
        return f.read()
```

各 Agent 会加载 `config/prompts/` 里的 prompt。例如 Parser 加载：

```text
extract_title_authors.txt
extract_structured_sections.txt
classify_visuals.txt
```

## 9. 一次生成中的例子

Curator 调用 LLM 的简化流程：

```python
prompt = Template(self.spatial_planning_prompt).render(...)
agent.reset()
response = agent.step(prompt)
story_board = extract_json(response.content)
```

输入是 prompt，输出是 story_board JSON。

## 10. 如何判断你掌握了这个模块

你能做到这些就算掌握：

1. 能解释 `create_model()` 如何根据 provider 创建模型。
2. 能解释 `LangGraphAgent.step()` 做了哪些事情。
3. 能说出文本调用和视觉调用的区别。
4. 能解释为什么需要 `extract_json()` 和 `json_repair`。
5. 能知道 prompt 模板在哪里。

面试回答模板：

> `langgraph_utils.py` 是项目的大模型调用适配层。它把 OpenAI、Anthropic、Google、智谱等模型封装成统一接口，并通过 `LangGraphAgent` 管理对话历史、模型调用、token 统计和 JSON 解析。这样上层 Agent 不需要关心具体 provider，只要传入 prompt 并解析结构化结果。