# 13 WebUI 后端：FastAPI

文件位置：`webui/backend/main.py`

Web 后端把命令行 pipeline 包装成 HTTP 服务。它没有重新实现生成逻辑，而是复用 `create_state()` 和 `create_workflow_graph()`。

## 1. 负责什么

主要功能：

```text
上传 PDF/logo
aff_logo
选择模型
创建后台任务
轮询任务状态
查看日志
下载结果 zip
查看 PNG 预览
查看中间 JSON
```

## 2. FastAPI 初始化

```python
app = FastAPI(title="PosterGen WebUI API")
```

并配置 CORS：

```python
allow_origins=["http://localhost:3000"]
```

意思是只允许本地前端访问后端。

## 3. jobs 和 job_logs

```python
jobs: Dict[str, Dict[str, Any]] = {}
job_logs: Dict[str, list] = {}
```

新手理解：

```text
jobs 保存任务状态
job_logs 保存日志
```

注意：这是内存存储，服务重启会丢失，不适合生产环境。

## 4. /generate 接口

核心接口：

```python
@app.post("/generate", response_model=JobStatus)
async def generate_poster(...):
```

它接收：

```text
text_model
vision_model
poster_width
poster_height
pdf_file
logo_file
aff_logo_file
```

然后：

```python
job_id = str(uuid.uuid4())
jobs[job_id] = {"status": "pending", "progress": 0}
background_tasks.add_task(run_poster_generation, job_id, config, files)
```

新手理解：

```text
接口立刻返回 job_id
真正耗时生成放到后台跑
```

## 5. run_poster_generation

后台任务里做：

```python
state = create_state(...)
graph = create_workflow_graph()
workflow = graph.compile()
final_state = workflow.invoke(state)
```

这和 CLI 运行的是同一条核心流水线。

## 6. 输出 zip

生成完成后，后端会把 output 目录打包：

```python
with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zipf:
    for file_path in output_dir.rglob("*"):
        zipf.write(file_path, arcname)
```

下载接口：

```python
@app.get("/download/{job_id}")
```

## 7. 其他接口

```text
GET /models：返回模型列表
GET /status/{job_id}：返回状态
GET /logs/{job_id}：返回日志
GET /download/{job_id}：下载 zip
GET /poster/{job_id}：查看 PNG
GET /files/{job_id}：查看中间 JSON
```

## 8. 如何判断你掌握了后端

你能做到这些就算掌握：

1. 能解释 `/generate` 为什么要用后台任务。
2. 能说明 WebUI 和 CLI 共用同一个 pipeline。
3. 能说出 job_id 的作用。
4. 能解释 jobs/job_logs 的局限性。
5. 能指出生产环境应该用 Redis/任务队列替代内存字典。

练习：

```text
如果页面一直显示 processing，你会查什么？
答案：先看 /logs/{job_id}，再看后端控制台和 jobs[job_id]["error"]。
```

面试回答模板：

> WebUI 后端用 FastAPI 把生成流程封装成服务。`/generate` 接收上传文件和模型配置，创建 job_id，并用 BackgroundTasks 在后台执行同一个 LangGraph pipeline。前端通过 status 和 logs 接口轮询进度，生成完成后可以下载 zip、查看 PNG 和中间 JSON。