# 09 LayoutAgent：坐标计算与版面生成

文件位置：`src/agents/layout_agent.py`

LayoutAgent 是几何排版工程师。Curator 只说“放中间列”，LayoutAgent 负责算出真实的 `x/y/width/height`。

## 1. 负责什么

输入：

```text
story_board 或 optimized_story_board
poster_width/poster_height
images/tables
section_title_design
config/poster_config.yaml
```

输出：

```text
initial_layout_data.json
column_analysis.json
final_design_layout.json
final_column_analysis.json
optimized_layout.json
```

## 2. 两种模式

```python
def __call__(self, state, mode="initial"):
    if mode == "initial":
        return self._generate_initial_layout(state)
    else:
        return self._generate_final_layout(state)
```

区别：

```text
initial：使用原始 story_board
final：使用 Balancer 优化后的 optimized_story_board
```

## 3. 三栏布局怎么算

核心公式：

```python
effective_height = poster_height - 2 * poster_margin
title_region_height = effective_height * title_height_fraction
available_height = effective_height - title_region_height
column_width = (poster_width - 2 * poster_margin - 2 * column_spacing) / 3
```

假设：

```text
poster_width = 54
poster_height = 36
poster_margin = 1
column_spacing = 1
```

则：

```text
column_width = (54 - 2 - 2) / 3 = 16.67 英寸
```

三列 x 坐标大致是：

```text
left: 1.00
middle: 1.00 + 16.67 + 1.00 = 18.67
right: 18.67 + 16.67 + 1.00 = 36.34
```

## 4. _create_precise_layout

这是把 section 变成元素列表的核心函数。

它会生成：

```text
title
conf_logo
aff_logo
section_container
title_accent_block
section_title
visual
text
```

示例元素：

```json
{
  "type": "text",
  "x": 19.0,
  "y": 14.9,
  "width": 16.0,
  "height": 2.5,
  "content": "bullet 1\nbullet 2",
  "font_family": "Arial",
  "font_size": 44,
  "id": "method_text"
}
```

## 5. section 如何生成

`_create_section_elements()` 的顺序是：

```text
section title
visual assets
text content
```

也就是视觉元素通常在文字前面。

## 6. 图片高度怎么算

核心代码思想：

```python
original_height = visual_width / aspect_ratio
if original_height > available_height * 0.4:
    scale_factor = 0.8
final_width = visual_width * scale_factor
final_height = original_height * scale_factor
```

例子：

```text
列宽 16 英寸
图片 aspect = 2
图片高度 = 16 / 2 = 8 英寸
```

如果图片太高，就缩小到 80%。

## 7. 文本高度怎么算

LayoutAgent 调用：

```python
measure_text_height(
    text_content=combined_text,
    width_inches=column_width - 2 * text_padding,
    font_name="Arial",
    font_size=44,
    line_spacing=1.0
)
```

`measure_text_height` 会用 PowerPoint 临时文本框二分搜索合适高度。

## 8. column_analysis

LayoutAgent 会统计每列使用率：

```json
{
  "available_height": 27.88,
  "columns": {
    "left": {
      "utilization_rate": 0.83,
      "status": "balanced",
      "available_space": 4.7,
      "excess_height": 0
    }
  }
}
```

状态判断：

```text
> 1.0 = overflow
< 0.7 = underutilized
否则 = balanced
```

## 9. layout validation

`_validate_precise_layout()` 会检查：

```text
元素是否超出右边界
元素是否超出底边界
元素之间是否重叠
整体空间利用率
```

当前项目没有把 validation 作为强力自动修复循环，但它是很好的扩展点。

## 10. 如何判断你掌握了 LayoutAgent

你能做到这些就算掌握：

1. 能手算三栏宽度。
2. 能解释 `story_board` 如何变成 `final_design_layout`。
3. 能读懂一个 layout element 的 `x/y/width/height`。
4. 能解释图片高度为什么用 aspect ratio。
5. 能解释 `column_analysis` 怎么计算。
6. 能判断排版溢出时看哪个 JSON。

练习：

```text
如果某个 visual 出现在 PPT 上太高，你会看哪里？
答案：先看 assets/figures.json 的 aspect，再看 final_design_layout.json 中该 visual 的 width/height 和 scale_factor，最后看 _calculate_visual_height。
```

面试回答模板：

> LayoutAgent 是确定性排版模块。它根据海报尺寸、边距、列间距、标题区域比例和 story_board 计算每个元素的坐标。图片高度通过宽高比计算，文本高度通过 PowerPoint 文本框测量估算。它还生成 column_analysis，用于后续 Balancer 判断三列是否溢出或过空。