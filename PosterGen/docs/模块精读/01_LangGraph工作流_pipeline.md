# 01 LangGraph 工作流：pipeline.py

文件位置：`src/workflow/pipeline.py`

这个文件是 PosterGen 的主入口。你可以把它理解成“总导演”：它不亲自解析 PDF，也不亲自画 PPT，而是把每个 Agent 按顺序安排好。

## 1. 这个模块负责什么

`pipeline.py` 主要做四件事：

1. 解析命令行参数。
2. 校验输入，比如 API Key、PDF 路径、海报比例。
3. 创建初始 `PosterState`。
4. 创建并执行 LangGraph 工作流。

## 2. 核心代码：创建工作流

重点看 `create_workflow_graph()`：

```python
def create_workflow_graph() -> StateGraph:
    graph = StateGraph(PosterState)

    graph.add_node("parser", create_timing_wrapper(parser_node, "parser"))
    graph.add_node("curator", create_timing_wrapper(curator_node, "curator"))
    graph.add_node("color_agent", create_timing_wrapper(color_agent_node, "color_agent"))
    graph.add_node("section_title_designer", create_timing_wrapper(section_title_designer_node, "section_title_designer"))
    graph.add_node("layout_optimizer", create_timing_wrapper(layout_optimizer_node, "layout_optimizer"))
    graph.add_node("font_agent", create_timing_wrapper(font_agent_node, "font_agent"))
    graph.add_node("renderer", create_timing_wrapper(renderer_node, "renderer"))

    graph.add_edge(START, "parser")
    graph.add_edge("parser", "curator")
    graph.add_edge("curator", "color_agent")
    graph.add_edge("color_agent", "section_title_designer")
    graph.add_edge("section_title_designer", "layout_optimizer")
    graph.add_edge("layout_optimizer", "font_agent")
    graph.add_edge("font_agent", "renderer")
    graph.add_edge("renderer", END)

    return graph
```

新手理解：

```text
add_node = 注册一个 Agent
add_edge = 指定执行顺序
StateGraph(PosterState) = 每个节点都读写同一个 state
```

## 3. create_timing_wrapper 是什么

每个 Agent 外面包了一层计时器：

```python
def create_timing_wrapper(node_func, component_name):
    def wrapper(state):
        start_time = time.time()
        result = node_func(state)
        elapsed = round(time.time() - start_time, 2)
        result["timing_metrics"].parser_time = elapsed
        return result
    return wrapper
```

实际代码会根据 `component_name` 写入不同字段，比如：

```text
parser_time
curator_time
layout_optimizer_time
renderer_time
```

这就是为什么最后能生成 `timing_cost_log.json`。

## 4. 一次运行的例子

命令：

```powershell
uv run python -m src.workflow.pipeline --poster_width 54 --poster_height 36 --paper_path .\data\Neural_Encoding_and_Decoding_at_Scale\paper.pdf --text_model gpt-4.1-2025-04-14 --vision_model gpt-4.1-2025-04-14 --logo .\data\Neural_Encoding_and_Decoding_at_Scale\logo.png --aff_logo .\data\Neural_Encoding_and_Decoding_at_Scale\aff.png
```

`main()` 会做：

```python
state = create_state(...)
graph = create_workflow_graph()
workflow = graph.compile()
final_state = workflow.invoke(state)
```

对应流程：

```text
创建 state
编译 graph
执行 workflow
检查 final_state 是否有 errors
检查 story_board/design_layout/color_scheme/styled_layout 是否存在
保存 timing_cost_log.json
```

## 5. 新手常见误解

### 误解 1：LangGraph 自动决定下一步

当前项目不是自由规划型 Agent。边是固定的：Parser 之后一定是 Curator，Curator 之后一定是 ColorAgent。

### 误解 2：pipeline.py 负责所有业务逻辑

不是。`pipeline.py` 只负责调度。真正的解析、布局、渲染在各个 Agent 文件里。

### 误解 3：运行失败就是 pipeline.py 错了

不一定。`pipeline.py` 只是把错误收集到 `state["errors"]`。实际失败可能来自 Parser、LLM、布局或 Renderer。

## 6. 如何判断你掌握了这个模块

你能做到这些就算掌握：

1. 能画出 Agent 执行顺序。
2. 能解释 `add_node` 和 `add_edge` 的区别。
3. 能说明 `workflow.invoke(state)` 做了什么。
4. 能解释为什么每个 Agent 外面要包 `create_timing_wrapper`。
5. 能说出最终检查了哪些关键输出。

面试回答模板：

> `pipeline.py` 是项目的工作流入口。它用 LangGraph 的 `StateGraph` 注册多个 Agent 节点，并通过 `add_edge` 固定执行顺序。每个节点读写同一个 `PosterState`。执行时先调用 `create_state()` 初始化输入，再 `graph.compile()` 编译工作流，最后 `workflow.invoke(state)` 依次执行 Agent。这个设计让复杂生成任务模块化，也方便记录每个 Agent 的耗时和错误。