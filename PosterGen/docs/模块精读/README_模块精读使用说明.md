# 模块精读使用说明

这套文档按模块拆解 PosterGen，每个文件都包含：

```text
模块职责
关键代码
一次生成中的数据例子
新手常见理解方式
练习题
掌握标准
面试回答模板
```

建议阅读顺序：

1. `00_学习路线与总览.md`
2. `01_LangGraph工作流_pipeline.md`
3. `02_PosterState状态管理.md`
4. `03_LLM模型封装_langgraph_utils.md`
5. `04_ParserAgent_PDF解析.md`
6. `05_CuratorAgent_故事板生成.md`
7. `06_ColorAgent_配色生成.md`
8. `07_SectionTitleDesigner_标题样式.md`
9. `08_LayoutWithBalancer_三阶段编排.md`
10. `09_LayoutAgent_坐标计算.md`
11. `10_BalancerAgent_布局纠错.md`
12. `11_FontAgent_关键词样式.md`
13. `12_Renderer_PPTX渲染.md`
14. `13_WebUI后端_FastAPI.md`
15. `14_WebUI前端_React.md`
16. `15_ConfigPrompts_配置与提示词.md`

学习方法：

```text
先读文档
再打开对应源码
再打开 output/Neural_Encoding_and_Decoding_at_Scale/content 里的 JSON
最后用自己的话复述一遍数据流
```

判断你能把它作为面试项目的标准：

1. 能 1 分钟讲清项目整体。
2. 能 3 分钟讲清 Parser -> Curator -> Layout -> Renderer 的数据流。
3. 能解释 LangGraph 和 PosterState 的作用。
4. 能讲清 LayoutWithBalancer 的纠错闭环。
5. 能根据一个生成问题定位该看哪个 JSON。
6. 能说出至少 3 个可改进点。

最重要的面试主线：

> 这个项目不是单纯调用大模型，而是把复杂的论文海报生成任务拆成多 Agent 流水线。LLM 负责论文理解、内容规划和局部决策；规则代码负责坐标、文本高度、图片比例和 PPT 渲染；JSON 中间产物让整个过程可观测、可调试。