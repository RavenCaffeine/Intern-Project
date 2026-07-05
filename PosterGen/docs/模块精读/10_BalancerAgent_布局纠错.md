# 10 BalancerAgent：布局纠错与故事板优化

文件位置：`src/agents/balancer_agent.py`

BalancerAgent 是布局阶段的纠错器。它不直接改坐标，而是根据列利用率调整故事板。

## 1. 负责什么

输入：

```text
initial_layout_data
column_analysis
story_board
structured_sections
```

输出：

```text
optimized_story_board
balancer_decisions
```

## 2. 主流程

```python
columns = column_analysis['columns']
left_rate = columns['left']['utilization_rate']
middle_rate = columns['middle']['utilization_rate']
right_rate = columns['right']['utilization_rate']

variables = {
    "current_story_board": json.dumps(story_board, indent=2),
    "column_analysis": json.dumps(column_analysis, indent=2),
    "left_utilization": f"{left_rate:.1%}",
    "middle_utilization": f"{middle_rate:.1%}",
    "right_utilization": f"{right_rate:.1%}",
}

response = agent.step(prompt)
optimized_story_board = extract_json(response.content)
```

新手理解：

```text
看三列使用率
告诉 LLM 哪里太满哪里太空
让 LLM 重排 story_board
```

## 3. column_analysis 例子

```json
{
  "columns": {
    "left": {
      "utilization_rate": 0.82,
      "status": "balanced"
    },
    "middle": {
      "utilization_rate": 1.12,
      "status": "overflow"
    },
    "right": {
      "utilization_rate": 0.58,
      "status": "underutilized"
    }
  }
}
```

Balancer 看到这个，会倾向于：

```text
减少 middle 内容
把部分 section 移到 right
增加 right 的内容密度
减少 middle 的 visual 或文本长度
```

## 4. 为什么优化 story_board 而不是直接改坐标

因为问题通常不是坐标算错，而是内容分配不合理。

例如：

```text
middle 列放了两个大图 + 三个 section
right 列只有一个短 section
```

这时直接改坐标很难解决，应该重新分配 section。

## 5. validation

Balancer 会校验 LLM 返回的故事板：

```python
if "spatial_content_plan" not in story_board:
    return False
if "sections" not in scp or not isinstance(scp["sections"], list):
    return False
if section["column_assignment"] not in ["left", "middle", "right"]:
    return False
```

如果失败会重试，最多 3 次。

## 6. balancer_decisions

它会从模型回复文本中提取一些优化说明：

```json
{
  "text_adjustments": [],
  "section_additions": [],
  "section_removals": [],
  "optimizations": []
}
```

这个文件帮助你理解 Balancer 为什么这么改。

## 7. 如何判断你掌握了 Balancer

你能做到这些就算掌握：

1. 能解释 Balancer 的输入是 `column_analysis` 和 `story_board`。
2. 能解释它输出 `optimized_story_board`，不是直接输出 PPT 坐标。
3. 能读懂 `utilization_rate`、`overflow`、`underutilized`。
4. 能说明为什么它是局部纠错循环。
5. 能知道 Balancer 失败时会 fallback 回原 story_board。

练习：

```text
如果 right 列 utilization_rate=0.45，你希望 Balancer 做什么？
参考答案：移动一个 section 到 right，增加 right 列文字内容，或把一个辅助 visual 放到 right。
```

面试回答模板：

> BalancerAgent 是布局反馈优化模块。LayoutAgent 先生成初始布局和三列利用率，Balancer 根据 column_analysis 判断哪些列 overflow 或 underutilized，再让 LLM 调整 story_board。它优化的是内容分配和故事板结构，最后还需要 LayoutAgent 重新计算坐标。