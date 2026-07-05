# 06 Color Agent：配色生成

文件位置：`src/agents/color_agent.py`

Color Agent 是视觉风格入口。它负责从机构 logo 或关键图中提取主题色，再生成海报使用的一组颜色。

## 1. Color Agent 负责什么

输入：

```text
aff_logo_path
classified_visuals
images
vision_model
```

输出：

```text
color_scheme.json
state["color_scheme"]
```

## 2. 主流程

核心代码：

```python
aff_logo_path = state.get("aff_logo_path")

if aff_logo_path and Path(aff_logo_path).exists():
    theme_color = self._extract_theme_from_logo(aff_logo_path, state)
else:
    theme_color = self._extract_theme_from_visuals(state)

color_scheme = self._generate_color_scheme(theme_color)
color_scheme = self._add_contrast_color(color_scheme)
state["color_scheme"] = color_scheme
```

新手理解：

```text
优先看机构 logo
没有 logo 就看关键图
再失败就用默认色
```

## 3. 从 logo 提取主题色

`_extract_theme_from_logo()` 会把图片转成 base64：

```python
with open(logo_path, "rb") as f:
    img_data = base64.b64encode(f.read()).decode()
```

然后构造 vision message：

```python
messages = [
    {"type": "text", "text": self.logo_extraction_prompt},
    {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{img_data}"}}
]
```

让视觉模型返回类似：

```json
{
  "extracted_color": "#1E3A8A",
  "color_name": "deep navy",
  "suitability_score": 0.9,
  "adjustment_made": "none"
}
```

## 4. 从关键图回退提取

如果 logo 不存在，代码会看：

```python
classified = state.get("classified_visuals", {})
key_visual = classified.get("key_visual")
```

如果 `key_visual = "figure_2"`，就从 `state["images"]["2"]["path"]` 找图片，再用视觉模型提取主题色。

## 5. 生成完整配色

`_generate_color_scheme()` 会从一个主题色生成多种颜色：

```python
return {
    "theme": theme_color,
    "mono_light": mono_light,
    "mono_dark": mono_dark,
    "text": "#000000",
    "text_on_theme": self._get_contrast_text_color(theme_color)
}
```

再通过互补色生成关键词高亮色：

```python
color_scheme["contrast"] = contrast_color
```

最终例子：

```json
{
  "theme": "#1E3A8A",
  "mono_light": "#eef0f5",
  "mono_dark": "#183166",
  "text": "#000000",
  "text_on_theme": "#FFFFFF",
  "contrast": "#8a4d1e"
}
```

## 6. 颜色算法怎么理解

你不需要一开始深挖所有 HSV 细节，只要知道：

```text
RGB -> HSV
调亮度和饱和度
HSV -> RGB
```

几个关键函数：

```text
_rgb_to_hsv：把颜色转成色相/饱和度/亮度
_hsv_to_rgb：转回 RGB
_generate_enhanced_light_variant：生成浅色背景
_generate_enhanced_dark_variant：生成深色变体
_generate_complementary_color：生成互补色
_calculate_contrast_ratio：检查对比度
```

## 7. 下游如何使用 color_scheme

```text
SectionTitleDesigner 用 theme 作为标题矩形色
FontAgent 用 contrast 做关键词高亮
Renderer 用 mono_light 给重要 section 背景
```

## 8. 如何判断你掌握了 Color Agent

你能做到这些就算掌握：

1. 能说出它优先从哪里提取主题色。
2. 能解释 `theme`、`mono_light`、`mono_dark`、`contrast` 的用途。
3. 能解释为什么需要 `text_on_theme`。
4. 能说明 logo 提取失败时如何 fallback。
5. 能知道配色不满意时优先看 `color_scheme.json`。

练习：

```text
如果海报关键词颜色太刺眼，你应该改哪里？
答案：优先看 color_scheme.json 的 contrast；代码层面看 _add_contrast_color 和 _reduce_saturation_brightness。
```

面试回答模板：

> ColorAgent 负责把外部视觉素材转成结构化配色。它优先用视觉模型从机构 logo 提取主题色，如果失败则从 key visual 提取，再生成浅色、深色、正文色、主题色文字色和关键词高亮色。这样后续标题、背景和关键词高亮都能保持统一视觉风格。