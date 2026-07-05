# 04 Parser Agent：PDF 解析与结构化抽取

文件位置：`src/agents/parser.py`

Parser 是整条流水线的信息入口。它决定了后面所有 Agent 能拿到什么材料。

## 1. Parser 负责什么

Parser 做 5 件事：

1. 把 PDF 解析成 Markdown 文本。
2. 抽取论文中的图片和表格。
3. 提取标题和作者。
4. 生成论文叙事内容。
5. 分类视觉元素并抽取结构化章节。

输入：

```text
paper.pdf
```

输出：

```text
raw.md
figures.json
tables.json
narrative_content.json
classified_visuals.json
structured_sections.json
```

## 2. Parser 的入口

核心代码：

```python
def parser_node(state: PosterState) -> PosterState:
    return Parser()(state)
```

`Parser().__call__(state)` 才是真正逻辑。

## 3. __call__ 主流程

简化版：

```python
raw_text, raw_result = self._extract_raw_text(state["pdf_path"], content_dir)
figures, tables = self._extract_assets(raw_result, state["poster_name"], assets_dir)
title, authors = self._extract_title_authors(raw_text, state["text_model"], state)
narrative_content, inp_tok, out_tok = self._generate_narrative_content(raw_text, state["text_model"], state)
classified_visuals, inp_tok2, out_tok2 = self._classify_visual_assets(figures, tables, raw_text, state["text_model"], state)
structured_sections = self._extract_structured_sections(raw_text, state["text_model"], state)
```

然后写入 state：

```python
state["raw_text"] = raw_text
state["structured_sections"] = structured_sections
state["narrative_content"] = narrative_content
state["classified_visuals"] = classified_visuals
state["images"] = figures
state["tables"] = tables
```

## 4. _extract_raw_text

这一步使用 Marker/Surya 解析 PDF：

```python
document = self.converter.build_document(pdf_path)
renderer = self.converter.resolve_dependencies(MarkdownRenderer)
rendered = renderer(document)
text, _, images = text_from_rendered(rendered)
```

新手理解：

```text
PDF 页面
-> Marker 文档结构
-> Markdown 文本
-> 图片对象
```

输出文件：

```text
output/<paper>/content/raw.md
```

如果最终海报内容错了，第一步看 `raw.md`。

## 5. _extract_assets

这一步把 PDF 中的图片和表格保存成 PNG，并记录 caption 和宽高比。

简化结果：

```json
{
  "1": {
    "caption": "Figure 1: Model overview",
    "path": "output/.../assets/figure-1.png",
    "width": 1200,
    "height": 800,
    "aspect": 1.5
  }
}
```

`aspect` 很重要，后面的 LayoutAgent 会用它计算图片高度：

```text
visual_height = visual_width / aspect
```

## 6. _extract_title_authors

Parser 会把 `raw_text` 交给 LLM：

```python
agent = LangGraphAgent("expert academic paper parser", config, state, "parser")
prompt = Template(self.title_authors_prompt).render(markdown_document=text)
response = agent.step(prompt)
result = extract_json(response.content)
```

期望输出：

```json
{
  "title": "Neural Encoding and Decoding at Scale",
  "authors": "Author A, Author B"
}
```

## 7. _generate_narrative_content

它生成 ABT 叙事：

```json
{
  "and": "The field has large-scale neural recordings...",
  "but": "Existing decoding methods struggle...",
  "therefore": "This paper proposes..."
}
```

新手理解：

```text
and = 背景和已有条件
but = 问题或矛盾
therefore = 本文贡献
```

Curator 后面会用这个帮助组织海报故事线。

## 8. _classify_visual_assets

先把所有图片和表格整理成列表：

```json
[
  {"id": "figure_1", "type": "figure", "caption": "...", "aspect_ratio": 1.5},
  {"id": "table_1", "type": "table", "caption": "...", "aspect_ratio": 2.0}
]
```

再让 LLM 分类：

```json
{
  "key_visual": "figure_1",
  "problem_illustration": ["figure_2"],
  "method_workflow": ["figure_3"],
  "main_results": ["table_1"],
  "comparative_results": [],
  "supporting": ["figure_4"]
}
```

这个结果会影响 Curator 选择哪些图放到海报上。

## 9. _extract_structured_sections

输出类似：

```json
{
  "paper_sections": [
    {
      "section_name": "Introduction",
      "section_type": "foundation",
      "content": "..."
    },
    {
      "section_name": "Method",
      "section_type": "method",
      "content": "..."
    }
  ]
}
```

它还会校验：

```python
if "paper_sections" not in structured_sections:
    return False
if not isinstance(sections, list) or len(sections) < 3:
    return False
```

## 10. 一次生成中 Parser 的数据流

```text
paper.pdf
  -> raw.md
  -> figures.json / tables.json
  -> title/authors
  -> narrative_content.json
  -> classified_visuals.json
  -> structured_sections.json
  -> state 中的 images/tables/narrative_content/classified_visuals/structured_sections
```

## 11. 如何判断你掌握了 Parser

你能做到这些就算掌握：

1. 能说出 Parser 的 5 个输出文件。
2. 能解释 `raw.md` 的调试价值。
3. 能解释 `figures.json` 里的 `aspect` 为什么重要。
4. 能解释 `classified_visuals.json` 对 Curator 的作用。
5. 能解释 Parser 如何用 LLM 生成结构化章节。

练习：

```text
如果最终海报没有放重要结果图，你先看哪个文件？
答案：先看 classified_visuals.json，看 main_results/key_visual 是否分类正确；再看 story_board.json，看 Curator 是否选用了这个 visual。
```

面试回答模板：

> Parser 是信息抽取 Agent。它用 Marker/Surya 把 PDF 解析成 Markdown、图片和表格，再用 LLM 提取标题作者、论文叙事、结构化章节和视觉元素分类。它的输出会写入 PosterState，并保存为 JSON，因此后续内容规划和布局都建立在 Parser 的结果上。