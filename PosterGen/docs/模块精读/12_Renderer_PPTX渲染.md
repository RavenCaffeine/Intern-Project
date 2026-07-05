# 12 Renderer：PPTX 渲染

文件位置：`src/agents/renderer.py`

Renderer 是最后一个 Agent。前面所有 Agent 都在生产结构化方案，Renderer 负责把方案画成真正的 PowerPoint 文件。

## 1. 负责什么

输入：

```text
styled_layout 或 design_layout
images
tables
logo_path
aff_logo_path
color_scheme
poster_width/poster_height
```

输出：

```text
<poster_name>.pptx
<poster_name>.png
```

## 2. 主流程

```python
self.styling_interfaces = self._load_styling_interfaces(state)
output_path = Path(state["output_dir"]) / f"{state['poster_name']}.pptx"
self._render_presentation(state, output_path)
png_path = self._convert_to_png(output_path)
```

新手理解：

```text
读取 styled_layout
创建一页超大 PPT
按元素 type 一个个画出来
保存 PPTX
尝试转 PNG
```

## 3. 创建画布

```python
prs = Presentation()
prs.slide_width = Inches(state["poster_width"])
prs.slide_height = Inches(state["poster_height"])
slide = prs.slides.add_slide(prs.slide_layouts[6])
```

也就是说：

```text
海报 = 一页很大的 PowerPoint slide
```

## 4. 按 type 分发渲染

核心代码：

```python
renderer_map = {
    "title": self._render_title,
    "section_title": self._render_section_title,
    "title_accent_block": self._render_title_accent_block,
    "conf_logo": self._render_conf_logo,
    "aff_logo": self._render_aff_logo,
    "section_container": self._render_section_container,
    "text": self._render_text,
    "visual": self._render_visual,
    "mixed": self._render_mixed,
}
```

如果元素是：

```json
{"type": "visual", "visual_id": "figure_2", "x": 19, "y": 8, "width": 16, "height": 6}
```

就走 `_render_visual()`。

如果元素是：

```json
{"type": "text", "content": "...", "x": 1, "y": 10, "width": 16, "height": 3}
```

就走 `_render_text()`。

## 5. 渲染文本

Renderer 会把 FontAgent 的标记切成 run。

例如：

```text
The method uses <color:#8a4d1e>neural decoding</color> and **latent representation**.
```

会被切成：

```json
[
  {"text": "The method uses ", "bold": false, "color": null},
  {"text": "neural decoding", "bold": true, "color": "#8a4d1e"},
  {"text": " and ", "bold": false, "color": null},
  {"text": "latent representation", "bold": true, "color": null}
]
```

然后每一段创建一个 PPT run。

## 6. 渲染图片

Renderer 根据 visual_id 找路径：

```python
if visual_id.startswith("figure"):
    return images.get(vid, {}).get("path")
if visual_id.startswith("table"):
    return tables.get(vid, {}).get("path")
```

然后：

```python
slide.shapes.add_picture(visual_path, left, top, width=final_width, height=final_height)
```

注意：图片尺寸已经由 LayoutAgent 算好，Renderer 只负责照着画。

## 7. PPTX 转 PNG

```python
cmd = [
    lo_path, "--headless", "--convert-to", "png",
    "--outdir", str(output_dir), str(pptx_path)
]
```

需要 LibreOffice。如果没安装，PPTX 仍然存在，但 PNG 可能没有。

## 8. 如何判断你掌握了 Renderer

你能做到这些就算掌握：

1. 能解释 Renderer 为什么优先用 `styled_layout`。
2. 能说出 `renderer_map` 的作用。
3. 能解释文本标记如何变成 PPT run。
4. 能解释 visual_id 如何找到图片文件。
5. 能说明 PNG 依赖 LibreOffice。

练习：

```text
如果 PPTX 有但 PNG 没有，可能是什么问题？
答案：LibreOffice 没安装、没有加入 PATH，或 headless 转换失败。
```

面试回答模板：

> Renderer 是最终渲染模块。它读取 styled_layout，根据每个元素的 type 分发到不同渲染函数，用 python-pptx 创建文本框、图片、矩形和 logo。文本高亮通过解析 FontAgent 生成的标记并拆成多个 PPT run 实现。最后它保存 PPTX，并尝试调用 LibreOffice 转 PNG。