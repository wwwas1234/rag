# RAG 文档问答

上传文本资料，在浏览器中围绕文档连续提问。系统使用 Chroma 召回候选片段，再由 JEV 判断每段能否支持回答，最后将筛选后的正文、来源和会话历史交给对话模型，流式返回结果。

后端使用 FastAPI 和 LangChain，前端使用原生 HTML、CSS 和 JavaScript，无需单独构建。

## 本地运行

需要 Python 3.12+、uv，以及可用的向量、对话和 JEV 重排服务。

```bash
git clone https://github.com/wwwas1234/rag.git
cd rag
uv sync --locked
```

在仓库根目录创建 `key.env`，填入各服务的密钥。默认配置使用 SiliconFlow 的 BGE-M3、OpenCode 的对话模型和 OpenRouter 的 JEV 服务。

```dotenv
api_key_emb=
api_key_chat=
api_key_jev=
```

向量和对话服务可以分别通过 `base_url_emb`、`model_emb` 和 `base_url_chat`、`model_chat` 切换。JEV 客户端在 [rag.py](py/rag.py) 导入时读取密钥，当前使用固定端点和模型 `jev-1.13`，启动前需设置三个键。

```bash
uv run python -m uvicorn py.api:app --host 127.0.0.1 --port 8000
```

打开 [资料管理](http://127.0.0.1:8000/data.html)，上传 TXT、Markdown 或 CSV 文件，再到 [问答页](http://127.0.0.1:8000/) 提问。CSV 按文本处理。接口参数见本地 [Swagger UI](http://127.0.0.1:8000/docs)。

可以先上传一份只含“周会改到周四下午三点，地点为南楼 302”的通知，依次问“周会什么时候开？”和“谁主持？”。第二个问题用于观察模型在缺少依据时是否明确说明资料不足。

## 检索与生成

```mermaid
flowchart LR
    A[文档] --> B[分块与去重] --> C[(Chroma)]
    Q[问题] --> C
    C -->|最多 32 段| D[JEV 相关性判断]
    D -->|最多 6 段| E[构建提示词]
    H[会话历史] --> E
    Q --> E
    E --> F[流式回答]
```

- **增量入库**。按段落和标点递归切分，单块上限 500 字符，目标重叠 80 字符。文件名和内容摘要共同标识文本块，未变化的块可以复用向量。
- **候选筛选**。JEV 读取每段的前 400 字符，判断其能否支持回答。按分数降序保留至少 0.5 分的候选。请求异常时使用原向量排序的前 6 段。正常返回但全部低于阈值时，提示词会标记资料不足。
- **多轮问答**。检索使用当前问题，生成时再加入历史消息、片段正文和来源元数据。含代词的追问可能需要补全主题才能召回相关资料。

## HTTP 接口

| 方法 | 路径 | 参数 |
| --- | --- | --- |
| POST | `/api/upload` | 上传文件，表单字段为 `file` |
| GET | `/api/new_session` | 获取新的 `session_id` |
| POST | `/api/chat` | 表单字段 `question` 和 `session_id`，流式返回回答 |
| GET | `/api/history` | 查询参数 `session_id` |

## 测试

在仓库根目录运行。离线测试仍需设置三个环境变量，可使用非空占位值。

```bash
uv run python -m unittest discover -s cs -v
```

[测试目录](cs/) 包含 15 个用例，覆盖配置检查、分块更新、重排阈值和异常降级。测试使用内存向量库和模拟服务，不评估线上模型的回答准确率。

## 数据与限制

- 向量索引保存在本地 `data/`。文本、问题和对话上下文会按处理步骤发送到相应的外部服务。请使用脱敏资料，勿提交 `key.env` 或数据目录。
- 同名文件仅删除整块且没有新增块时，当前入库逻辑可能提前返回，导致旧块残留。不同文件名下的相同文本会分别入库。
- 当前面向本地单用户使用。会话 ID 用于区分对话历史，知识库由服务共享。
