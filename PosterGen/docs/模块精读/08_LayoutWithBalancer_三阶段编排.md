# 08 LayoutWithBalancer：三阶段布局编排

文件位置：`src/agents/layout_with_balancer.py`

这是 PosterGen 最适合面试讲的模块。它体现了“LLM 决策 + 规则代码 + 反馈纠错”的工程设计。

## 1. 负责什么

它不是直接计算坐标，而是编排两个子模块：

```text
LayoutAgent
BalancerAgent
```

三阶段流程：

```text
1. LayoutAgent 生成初始布局
2. BalancerAgent 根据列利用率优化故事板
3. LayoutAgent 生成最终布局
```

## 2. 主流程代码

```python
initial_state = self.layout_agent(state, mode="initial")

balancer_result = self.balancer_agent(
    initial_layout_data=initial_state["initial_layout_data"],
    column_analysis=initial_state["column_analysis"],
    state=initial_state
)

initial_state["optimized_story_board"] = balancer_result["optimized_story_board"]
initial_state["balancer_decisions"] = balancer_result["balancer_decisions"]

final_state = self.layout_agent(initial_state, mode="final")
```

新手理解：

```text
先排一版
看哪里挤、哪里空
让 Balancer 调整内容分配
再排最终版
```

## 3. 第一阶段：initial layout

输入：

```text
story_board
images
tables
section_title_design
poster_width/poster_height
```

输出：

```text
initial_layout_data
column_analysis
```

`initial_layout_data` 是初始坐标，`column_analysis` 是三列空间使用率。

## 4. 第二阶段：balancer optimization

Balancer 读取 `column_analysis`。

示例：

```json
{
  "columns": {
    "left": {"utilization_rate": 0.80, "status": "balanced"},
    "middle": {"utilization_rate": 1.12, "status": "overflow"},
    "right": {"utilization_rate": 0.55, "status": "underutilized"}
  }
}
```

它会告诉 LLM：

```text
中间列太满，右列太空，请重新调整 story_board。
```

## 5. 第三阶段：final layout

输入：

```text
optimized_story_board
```

输出：

```text
design_layout
final_column_analysis
optimized_layout
```

最终 Renderer 会使用 `design_layout` 或后续 `styled_layout`。

## 6. 为什么这是工程亮点

如果只让 LLM 一次性生成海报，容易出现：

```text
元素重叠
某列溢出
某列太空
图片比例错误
坐标不稳定
```

这个模块的策略是：

```text
LLM 负责调整语义内容
代码负责精确计算坐标
column_analysis 负责给 LLM 可解释反馈
```

## 7. 落盘文件

```text
initial_layout_data.json
column_analysis.json
optimized_story_board.json
balancer_decisions.json
final_design_layout.json
final_column_analysis.json
optimized_layout.json
```

## 8. 如何判断你掌握了这个模块

你能做到这些就算掌握：

1. 能背出三阶段流程。
2. 能解释 `column_analysis` 为什么重要。
3. 能说明 Balancer 优化的是 `story_board`，不是直接改坐标。
4. 能解释为什么最终还要重新跑 LayoutAgent。
5. 能把它讲成一个有限纠错闭环。

练习：

```text
如果 final_column_analysis 仍然 overflow，你认为下一步该怎么优化？
参考答案：可以增加一个自动修复循环，让 final validation 失败时再次调用 Balancer，或者缩短文本、降低图片尺寸、重新分配 section。
```

面试回答模板：

> LayoutWithBalancer 是布局优化编排器。它先让 LayoutAgent 根据 story_board 生成初始布局和列利用率，再让 BalancerAgent 根据 overflow 或 underutilized 指标优化故事板，最后再次调用 LayoutAgent 生成最终坐标。这个模块体现了 LLM 与确定性代码的结合，是项目的核心工程亮点。