# 15 配置与 Prompt：可调参数和模型指令

相关位置：

```text
config/poster_config.yaml
config/prompts/*.txt
src/config/poster_config.py
```

这个模块不是单个 Agent，但它控制了很多 Agent 的行为。新手要知道：很多东西不用改代码，先改配置或 prompt。

## 1. poster_config.yaml 负责什么

它保存：

```text
布局参数
字体参数
颜色参数
文本高度测量参数
PDF 处理 batch size
渲染参数
列均衡阈值
validation 规则
LLM 参数
```

## 2. 加载配置

文件：`src/config/poster_config.py`

```python
def load_config():
    config_path = Path(__file__).parent.parent.parent / "config" / "poster_config.yaml"
    with open(config_path, 'r', encoding='utf-8') as f:
        return yaml.safe_load(f)
```

各 Agent 会调用：

```python
config = load_config()
```

## 3. 布局配置

```yaml
layout:
  poster_margin: 1.0
  column_spacing: 1.0
  title_height_fraction: 0.18
  section_spacing: 1.0
  element_spacing: 0.2
```

影响：

```text
poster_margin：海报边距
column_spacing：三栏之间的间距
title_height_fraction：标题区占高度比例
section_spacing：section 之间的垂直间距
```

如果你觉得海报太挤，可以先调 `column_spacing` 或 `section_spacing`。

## 4. 字体配置

```yaml
typography:
  fonts:
    title: "Helvetica Neue"
    authors: "Arial"
    section_title: "Helvetica Neue"
    body_text: "Arial"
  sizes:
    title: 100
    authors: 72
    section_title: 64
    body_text: 44
```

影响：

```text
LayoutAgent 测量文本高度
FontAgent 写入样式
Renderer 渲染 PPT 文本
```

## 5. 颜色配置

```yaml
colors:
  fallback_theme: "#1E3A8A"
  fallback_text: "#000000"
  fallback_background: "#FFFFFF"
  wcag_contrast_ratio: 4.5
```

影响 ColorAgent 的 fallback 和对比度计算。

## 6. 列均衡配置

```yaml
column_balancing:
  target_utilization: 0.9
  overflow_threshold: 1.0
  underuse_threshold: 0.7
```

含义：

```text
> 1.0：列溢出
< 0.7：列利用不足
目标：接近 0.9
```

## 7. validation 配置

```yaml
validation:
  max_section_count: 8
  min_section_count: 5
  max_title_words: 4
  min_text_content_items: 2
  max_llm_attempts: 3
```

影响 Curator 的 story_board 校验。

## 8. prompts 目录

常见 prompt：

```text
extract_title_authors.txt
extract_structured_sections.txt
classify_visuals.txt
narrative_abt_extraction.txt
spatial_content_planner.txt
layout_balancer.txt
extract_keywords.txt
extract_theme_from_logo.txt
extract_color_from_figure.txt
```

它们控制 LLM 的输出风格和 JSON 结构。

## 9. prompt 与 Agent 对应关系

```text
Parser:
  extract_title_authors.txt
  extract_structured_sections.txt
  classify_visuals.txt
  narrative_abt_extraction.txt

Curator:
  spatial_content_planner.txt

Balancer:
  layout_balancer.txt

FontAgent:
  extract_keywords.txt

ColorAgent:
  extract_theme_from_logo.txt
  extract_color_from_figure.txt
```

## 10. 如何安全改配置

优先级：

```text
先改 yaml
再改 prompt
最后改 Agent 代码
```

例子：

如果你想让 section 标题更短：

```yaml
validation:
  max_title_words: 3
```

如果你想让海报正文更小：

```yaml
typography:
  sizes:
    body_text: 40
```

## 11. 如何判断你掌握了配置和 Prompt

你能做到这些就算掌握：

1. 能说出 `poster_config.yaml` 控制哪些东西。
2. 能知道字体大小影响 Layout 和 Renderer。
3. 能知道 `validation` 会影响 Curator 重试。
4. 能把 prompt 文件和 Agent 对上号。
5. 能优先通过配置做小改动，而不是直接改代码。

练习：

```text
如果 Curator 总是生成 9 个 section，你怎么限制？
答案：检查 config/poster_config.yaml 的 validation.max_section_count，并检查 spatial_content_planner.txt 是否明确要求 5-8 个 section。
```

面试回答模板：

> PosterGen 把很多可调行为放在配置和 prompt 中。布局、字体、颜色、列均衡阈值和校验规则都在 `poster_config.yaml`；模型输出结构和任务要求放在 `config/prompts`。这让项目更容易调参和扩展，也避免把所有策略硬编码在 Agent 里。