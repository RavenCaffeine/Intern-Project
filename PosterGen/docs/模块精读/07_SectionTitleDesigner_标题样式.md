# 07 SectionTitleDesigner：标题样式设计

文件位置：`src/agents/section_title_designer.py`

这个模块负责给每个 section 标题生成统一样式。它不像 Parser/Curator 那样大量依赖 LLM，更偏规则生成。

## 1. 负责什么

输入：

```text
story_board
color_scheme
```

输出：

```text
section_title_design.json
state["section_title_design"]
```

## 2. 主流程

```python
story_board = state.get("story_board")
color_scheme = state.get("color_scheme")
title_design = self._generate_colorblock_design(story_board, color_scheme)
state["section_title_design"] = title_design
```

新手理解：

```text
读取有哪些 section
读取主题色
给每个 section 生成标题样式
```

## 3. 当前使用的模板

代码中固定使用：

```python
"selected_template": "rectangle_left"
```

也就是标题左边放一个主题色矩形块。

## 4. 颜色映射

```python
def _map_rectangle_colors(self, color_scheme):
    return {
        "theme_color": theme_color,
        "mono_light": mono_light,
        "mono_dark": mono_dark,
        "title_text_color": "#000000",
        "accent_rectangle_color": theme_color,
        "background_color": "#FFFFFF"
    }
```

这里把 ColorAgent 的结果转成标题模板需要的颜色。

## 5. 为每个 section 生成应用配置

```python
for section in sections:
    application = {
        "section_id": section["section_id"],
        "section_title": section.get("section_title", ""),
        "title_styling": {...},
        "accent_styling": {...}
    }
```

示例输出：

```json
{
  "section_id": "method",
  "section_title": "Method",
  "title_styling": {
    "font_family": "Helvetica Neue",
    "font_size": 48,
    "font_weight": "bold",
    "color": "#000000",
    "alignment": "left"
  },
  "accent_styling": {
    "type": "rectangle",
    "color": "#1E3A8A",
    "dimensions": {
      "width": "golden_ratio_based_on_height",
      "height": "title_height"
    },
    "position": "same_row"
  }
}
```

## 6. 下游如何使用

LayoutAgent 会读取：

```python
title_design = state.get("section_title_design", {}).get("section_title_design", {})
```

然后创建两个元素：

```text
title_accent_block：左侧彩色矩形
section_title：标题文字
```

## 7. 如何判断你掌握了这个模块

你能做到这些就算掌握：

1. 能说明它读取 `story_board` 和 `color_scheme`。
2. 能解释 `rectangle_left` 是什么。
3. 能知道它不直接渲染 PPT，只生成样式 JSON。
4. 能指出 LayoutAgent 如何使用这个设计。
5. 能设计一个新模板，比如 `underline`。

练习：

```text
如果你想让标题变成下划线风格，应该怎么改？
答案：新增一个类似 _generate_underline_design 的函数，输出 selected_template=underline；再在 LayoutAgent 中根据模板生成 title_accent_line。
```

面试回答模板：

> SectionTitleDesigner 是标题样式生成模块。它读取 story_board 中的 section 列表和 ColorAgent 的配色方案，为每个 section 生成统一的标题样式配置。当前模板是 rectangle_left，即标题左侧主题色矩形块。它不直接渲染，而是把样式交给 LayoutAgent 和 Renderer 使用。