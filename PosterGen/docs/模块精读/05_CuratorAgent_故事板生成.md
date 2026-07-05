# 05 Curator Agent：故事板生成

文件位置：`src/agents/curator.py`

Curator 是内容导演。Parser 给它论文材料，它决定海报该讲哪些内容、每块内容放在哪一列、配哪些图。

## 1. Curator 负责什么

输入：

```text
structured_sections
narrative_content
classified_visuals
images
tables
poster_width/poster_height
```

输出：

```text
story_board.json
state["story_board"]
```

## 2. 主流程

核心代码：

```python
structured_sections = state.get("structured_sections")
narrative_content = state.get("narrative_content")
classified_visuals = state.get("classified_visuals")
visual_context = self._prepare_visual_context_for_curator(state)

story_board, inp, out = self._create_story_board(
    structured_sections,
    narrative_content,
    classified_visuals,
    state.get("images", {}),
    state.get("tables", {}),
    visual_context,
    state["text_model"],
    state
)
```

新手理解：

```text
Parser 给 Curator 原材料
Curator 输出故事板
故事板告诉 Layout 后面怎么排版
```

## 3. visual_context 是什么

Curator 不是盲选图片，它会先估算每张图放进某一列会占多少高度。

核心计算：

```python
visual_height = effective_width / aspect_ratio
height_percentage = (visual_height / available_height) * 100
```

示例：

```json
{
  "figure_1": {
    "height_inches": 8.4,
    "height_percentage": "30%",
    "type": "figure",
    "aspect_ratio": 1.5
  }
}
```

这会告诉 LLM：某张图太高，不适合同时放很多张。

## 4. story_board 长什么样

简化示例：

```json
{
  "spatial_content_plan": {
    "sections": [
      {
        "section_id": "motivation",
        "section_title": "Motivation",
        "column_assignment": "left",
        "vertical_priority": "top",
        "text_content": [
          "Large-scale neural recordings are becoming increasingly available.",
          "Existing decoding methods struggle with scale and generalization."
        ],
        "visual_assets": [
          {"visual_id": "figure_1"}
        ],
        "importance_level": 1
      }
    ]
  }
}
```

你要把它看成：

```text
内容地图，不是坐标地图
```

它还没有 `x/y/width/height`。

## 5. _validate_story_board

Curator 会校验 LLM 输出：

```python
required_fields = ["section_id", "section_title", "column_assignment", "vertical_priority", "text_content"]
```

它会检查：

```text
是否有 spatial_content_plan
section 数量是否在 5 到 8 个之间
column_assignment 是否是 left/middle/right
vertical_priority 是否是 top/middle/bottom
section_title 是否太长
text_content 是否是列表
key_visual 是否放在合理位置
是否选择了太多超高图片
```

这就是局部纠错机制：LLM 输出不合格，就重试。

## 6. Curator 输出如何被下游使用

下游 LayoutAgent 读取：

```python
sections = story_board["spatial_content_plan"]["sections"]
```

然后按列分组：

```text
left column sections
middle column sections
right column sections
```

再转成具体坐标。

## 7. 一次生成中的数据流

```text
structured_sections.json
narrative_content.json
classified_visuals.json
figures.json/tables.json
  -> Curator
  -> story_board.json
  -> LayoutAgent
```

## 8. 如何判断你掌握了 Curator

你能做到这些就算掌握：

1. 能解释 `story_board` 是语义规划，不是最终坐标。
2. 能读懂一个 section 的 `section_id`、`column_assignment`、`visual_assets`。
3. 能解释 `visual_context` 为什么要提前估算图片高度。
4. 能说出 Curator 的校验规则。
5. 能判断一个海报内容组织问题应该看 `story_board.json`。

练习：

```text
如果你想把 Method 固定放中间列顶部，应该检查哪个字段？
答案：story_board.json 里的 Method section，查看 column_assignment 是否是 middle，vertical_priority 是否是 top。
```

面试回答模板：

> Curator 是内容规划 Agent。它读取 Parser 生成的结构化章节、论文叙事和视觉分类，然后生成 story_board。story_board 描述每个 section 的标题、列分配、优先级、bullet 内容和使用的图表。它是语义层面的海报规划，下游 LayoutAgent 再把它转成真实坐标。