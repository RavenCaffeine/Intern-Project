# 14 WebUI 前端：React + TypeScript

文件位置：`webui/frontend/src/App.tsx`、`webui/frontend/src/api.ts`

前端负责把 PosterGen 包装成可操作页面：上传文件、选择模型、提交任务、查看进度、预览和下载。

## 1. 负责什么

前端主要做：

```text
文件上传
模型下拉框
海报宽高输入
表单校验
提交生成任务
轮询任务状态和日志
展示下载按钮
展示 PNG 预览
展示 JSON 中间产物
```

## 2. api.ts

统一封装 HTTP 请求：

```typescript
const API_BASE = 'http://localhost:8000';

export const apiService = {
  async getModels(): Promise<string[]> {
    const response = await api.get('/models');
    return response.data.models;
  },

  async generatePoster(config, files): Promise<JobStatus> {
    const formData = new FormData();
    formData.append('text_model', config.text_model);
    formData.append('vision_model', config.vision_model);
    ...
    const response = await api.post('/generate', formData);
    return response.data;
  }
}
```

新手理解：

```text
api.ts 是前端和后端沟通的统一入口
```

## 3. App.tsx 的核心状态

```typescript
const [availableModels, setAvailableModels] = useState<string[]>([]);
const [config, setConfig] = useState<PosterConfig>({...});
const [files, setFiles] = useState<UploadedFiles>({...});
const [currentJob, setCurrentJob] = useState<JobStatus | null>(null);
const [error, setError] = useState<string | null>(null);
const [logs, setLogs] = useState<string[]>([]);
const [jsonFiles, setJsonFiles] = useState<Record<string, any>>({});
```

对应页面：

```text
availableModels -> 模型下拉框
config -> 模型和尺寸配置
files -> 上传文件
currentJob -> 当前任务状态
logs -> 进度日志
jsonFiles -> 中间 JSON 展示
```

## 4. 加载模型列表

页面打开时：

```typescript
useEffect(() => {
  const loadModels = async () => {
    const models = await apiService.getModels();
    setAvailableModels(models);
    setConfig(prev => ({...prev, text_model: models[0], vision_model: models[0]}));
  };
  loadModels();
}, []);
```

## 5. 表单校验

```typescript
if (!files.pdf_file) return 'Please upload a PDF paper';
if (!files.logo_file) return 'Please upload a conference logo';
if (!files.aff_logo_file) return 'Please upload an affiliation logo';

const ratio = config.poster_width / config.poster_height;
if (ratio < 1.4 || ratio > 2.0) {
  return `Poster ratio ${ratio.toFixed(2)} is out of range`;
}
```

## 6. 提交任务

```typescript
const jobStatus = await apiService.generatePoster(config, files);
setCurrentJob(jobStatus);
```

后端会返回：

```json
{
  "job_id": "...",
  "status": "pending",
  "progress": 0,
  "message": "Job started..."
}
```

## 7. 轮询状态

```typescript
const pollInterval = setInterval(async () => {
  const [status, logs] = await Promise.all([
    apiService.getJobStatus(currentJob.job_id),
    apiService.getJobLogs(currentJob.job_id)
  ]);

  setCurrentJob(status);
  setLogs(logs);
}, 2000);
```

新手理解：

```text
每 2 秒问一次后端：任务完成了吗？有新日志吗？
```

## 8. 如何判断你掌握了前端

你能做到这些就算掌握：

1. 能解释 `config`、`files`、`currentJob` 三个状态。
2. 能说明 FormData 如何上传 PDF 和 logo。
3. 能解释为什么需要轮询。
4. 能知道下载链接如何生成。
5. 能说明前端如何展示 JSON 中间产物。

练习：

```text
如果你想把轮询间隔从 2 秒改成 1 秒，改哪里？
答案：App.tsx 中 setInterval 的 2000 改为 1000。
```

面试回答模板：

> 前端用 React 管理上传文件、模型配置和任务状态。用户提交后，前端用 FormData 调用 `/generate`，拿到 job_id 后每 2 秒轮询 `/status` 和 `/logs`。任务完成后展示下载按钮、PNG 预览和中间 JSON。它是典型的 AIGC 长任务交互模式。