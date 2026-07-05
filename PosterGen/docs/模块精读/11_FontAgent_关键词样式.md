# 11 FontAgent：关键词样式与文本高亮

文件位置：`src/agents/font_agent.py`

FontAgent 是文字强调设计师。它负责找出每个 section 里值得强调的关键词，并把这些关键词转换成 Renderer 能识别的样式标记。

## 1. 负责什么

输入：

```text
design_layout
color_scheme
story_board
text_model
```

输出：

```text
keywords.json
styled_layout.json
styling_interfaces.json
state["keywords"]
state["styled_layout"]
```

## 2. 主流程

```python
design_layout = state.get("design_layout", [])
color_scheme = state.get("color_scheme", {})
story_board = state.get("story_board", {})

keywords = self._identify_keywords(story_board, state)
styled_layout = self._apply_styling(design_layout, color_scheme, keywords, state)

state["styled_layout"] = styled_layout
state["keywords"] = keywords
```

新手理解：

```text
design_layout 是没有精细文字样式的布局
FontAgent 给它加字体、颜色和关键词高亮
生成 styled_layout
```

## 3. _identify_keywords

FontAgent 会用 LLM 从故事板里抽关键词：

```python
agent = LangGraphAgent(
    "expert at identifying key terms for visual highlighting",
    state["text_model"],
    state,
    "font_agent"
)

response = agent.step(prompt)
result = extract_json(response.content)
```

期望输出：

```json
{
  "section_keywords": {
    "method": {
      "bold_contrast": ["neural decoding", "latent representation"],
      "bold": ["scalable"],
      "italic": ["cross-session"]
    }
  }
}
```

## 4. 三种样式

```python
style_functions = {
    "bold_contrast": lambda text: f"<color:{highlight_color}>{text}</color>",
    "bold": lambda text: f"**{text}**",
    "italic": lambda text: f"*{text}*"
}
```

意思是：

```text
bold_contrast：彩色 + 自动加粗
bold：普通加粗
italic：斜体
```

例如原文：

```text
The method improves neural decoding across sessions.
```

处理后可能变成：

```text
The method improves <color:#8a4d1e>neural decoding</color> across *sessions*.
```

## 5. _apply_styling

它遍历 layout 中每个元素：

```python
for element in layout:
    if element.get("type") == "title":
        self._apply_title_styling(styled_element, colors)
    elif element.get("type") == "section_container":
        self._apply_section_container_styling(styled_element, colors)
    elif element.get("type") in ["text", "visual", "mixed"]:
        self._apply_content_styling(styled_element, colors, section_keywords)
```

文本元素会被设置：

```text
font_family = Arial
font_color = #000000
font_size = 44
```

## 6. 如何找到当前 text 属于哪个 section

FontAgent 通过 element id 判断：

```python
if element_id.endswith("_text"):
    return element_id[:-5]
```

例如：

```text
method_text -> method
motivation_text -> motivation
```

然后用 section id 去 `keywords["section_keywords"]` 里找对应关键词。

## 7. styling_interfaces

这个文件告诉 Renderer 如何解释标记：

```json
{
  "bold_start_tag": "**",
  "bold_end_tag": "**",
  "italic_start_tag": "*",
  "italic_end_tag": "*",
  "color_start_tag": "<color:",
  "color_end_tag": "</color>",
  "font_sizes": {
    "title": 100,
    "authors": 72,
    "section_title": 64,
    "body_text": 44
  }
}
```

## 8. 如何判断你掌握了 FontAgent

你能做到这些就算掌握：

1. 能解释为什么 FontAgent 在 LayoutAgent 之后运行。
2. 能说出 `keywords.json` 和 `styled_layout.json` 的区别。
3. 能解释 `<color:#xxxxxx>text</color>` 是给 Renderer 看的标记。
4. 能说明 FontAgent 如何判断文本属于哪个 section。
5. 能知道关键词高亮异常时该看哪些文件。

练习：

```text
如果 Method 部分没有关键词高亮，你会查什么？
答案：先看 keywords.json 中 method 有没有关键词；再看 final_design_layout/styled_layout 里该文本元素 id 是否是 method_text；最后看 _apply_keyword_highlighting。
```

面试回答模板：

> FontAgent 负责文本样式和关键词高亮。它先基于 story_board 用 LLM 抽取每个 section 的关键词，再把 design_layout 中的文本改写成带样式标记的 styled_layout。Renderer 会解析这些标记，把关键词渲染成粗体、斜体或彩色高亮。