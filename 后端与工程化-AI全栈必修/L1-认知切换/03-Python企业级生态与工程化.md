# 03 Python 企业级生态与工程化

> 本章目标：建立 **Python 企业级生态的全景地图**——CPython 执行模型对并发与部署形态的影响、Web 框架与应用服务器、数据访问、配置与依赖注入、任务队列、AI 与数据生态、以 uv 为核心的工程化工具链、研发规范与流程；能**看懂一个陌生的 FastAPI / Django 项目**，评审 AI 生成的 Python 后端代码，并设计好 Python AI 服务与 Java 主站的协作方式。
>
> 版本基线（2026 年 11 月核实）：
> - **Python**：3.14（2025 年 10 月）为新项目推荐基线；最新版本 3.15（2026 年 10 月 9 日发布）；3.10 已于 2026 年 10 月停止支持
> - **Web**：FastAPI 0.162.x（Starlette 1.x、Pydantic 2.14）、Django 6.1（5.2 LTS 支持至 2028 年 4 月）、Flask 3.1、Litestar 2.x；Uvicorn 0.54、Gunicorn 27.0
> - **数据与任务**：SQLAlchemy 2.1（2.0.x 仍在维护）、Alembic 1.20、psycopg 3.3、Celery 5.7
> - **工具链**：uv 0.13、Ruff 0.17、mypy 2.x、Pyright 1.1.41x、ty（Beta）、Pyrefly 1.x、pytest 9.x
> - 其他库的版本与维护状态见各节表格；所有版本以 PyPI 与官方发布页为准
>
> 边界：GIL 与 asyncio 的原理见 [00 章 3.5](./00-前端到后端的思维切换.md#35-pythonasyncio--多进程-worker)；Java 生态见 [02 章](./02-Java企业级生态与研发流程.md)，本章多处与它对照；AI 框架的用法见 [LangChain 系列](../../LangChain-LangGraph入门到进阶/README.md) 与 [企业级 AI 系列](../../企业级AI应用开发实战/01-全景地图与技术选型.md)；数据库、消息、部署等细节在后续各章展开。

---

## 一、Python 在企业中的位置

### 1.1 为什么 AI 与数据领域以 Python 为主

| 原因 | 说明 |
|---|---|
| AI 的"母语" | PyTorch、Transformers、vLLM 等核心项目以 Python 为主接口；论文参考实现、模型厂商 SDK、评测工具通常先出 Python 版 |
| 胶水语言 | 性能敏感的部分用 C / C++ / Rust 写成扩展（NumPy、PyTorch、Polars、Pydantic 的校验核心），Python 负责编排；"Python 慢"在这类场景里不是瓶颈 |
| 研究与工程同语言 | 算法、数据、后端工程师共用一套语言与库，从 Notebook 到服务的迁移成本低 |
| 开发效率 | 语法简洁、动态类型 + 渐进式类型注解，适合快速迭代的 AI 应用 |

代价同样明确：**单进程受 GIL 限制、运行时比 JVM 慢、动态特性让大型工程更依赖类型检查与测试、原生依赖（CUDA、C 扩展）让打包与镜像更复杂**。

**在后端主站中的位置**：国内大中型企业的业务主站以 Java（以及部分 Go）为主，Python 更常见于 **AI 服务、数据平台、运维与内部平台、爬虫与数据采集**。海外有大规模的 Python 主站（Instagram 的 Python 代码库达 2000 万行级别，Meta 自研的 Pyrefly 是它的默认类型检查器），AI 原生的创业团队也常整套后端用 Python。开源 LLM 应用平台大多是 Python 后端，例如 Dify 的 API 服务采用 Flask + Gunicorn（gevent worker）+ Celery + Flask-Migrate（基于 SQLAlchemy 与 Alembic）的组合——这本身就是一份很好的企业级 Python 工程样本。

### 1.2 版本现状与发布节奏

Python 每年 10 月发布一个特性版本（PEP 602），每个版本约 **2 年 bugfix + 3 年安全修复，共 5 年**。Python **没有 LTS 概念**，企业通常选"最新版本减一"：新版本发布后，要等主要依赖（尤其是 C 扩展、PyTorch、推理框架）发布对应的 wheel（预编译二进制包）再升级。

| 版本 | 发布 | 状态（2026-11） | 企业提示 |
|---|---|---|---|
| 3.10 | 2021-10 | **已 EOL**（2026-10） | 存量镜像需升级；Django 6、SQLAlchemy 2.1 均已不支持 |
| 3.11 | 2022-10 | 安全修复至 2027-10 | Faster CPython 带来明显提速的起点版本 |
| 3.12 | 2023-10 | 安全修复至 2028-10 | Django 6.x 的最低要求 |
| 3.13 | 2024-10 | 安全修复至 2029-10 | 首次提供实验性 free-threaded 构建与 JIT |
| **3.14** | 2025-10 | bugfix，至 2030-10 结束支持 | **新项目推荐基线**：注解延迟求值、t-string、free-threaded 官方支持（可选）、子解释器进入标准库 |
| 3.15 | 2026-10 | 最新 bugfix，至 2031-10 | 显式惰性导入（`lazy import`）、`frozendict`、默认 UTF-8 编码、`profiling` 包（含 Tachyon 采样分析器）；生态适配需要时间 |
| 3.16 | 计划 2027-10 | 开发中 | — |

> ⚠️ **注意**：3.14 起，Linux 上 `multiprocessing` 与 `ProcessPoolExecutor` 的默认启动方式由 `fork` 改为 `forkserver`。依赖"子进程继承父进程全局变量"的旧代码（AI 很常写）在新版本上可能拿不到数据，或因对象无法 pickle 而报错；需要 `fork` 语义时要显式指定 `mp_context`。

### 1.3 CPython 执行模型直觉

> 📖 **术语**：**CPython** 是官方的 C 语言实现，也是生产中几乎唯一使用的实现。源码先编译为**字节码**（缓存为 `.pyc`），再由解释器逐条执行；3.11 起的"特化自适应解释器"会针对热点字节码做类型特化。

| 概念 | 一句话 | 对部署与排障意味着什么 |
|---|---|---|
| **GIL** | 同一进程内同一时刻只有一个线程执行 Python 字节码 | 多线程只对 IO 等待有效；利用多核靠**多进程** |
| **free-threaded 构建** | 去掉 GIL 的可选构建（`python3.14t`）；3.14 起官方支持但非默认，单线程约有 5%~10% 开销；3.15 新增面向它的稳定 ABI（abi3t） | 任一 C 扩展不支持时会重新启用 GIL；生产仍按"asyncio + 多进程"设计 |
| **JIT** | 3.13 起的实验性 JIT；3.15 大幅升级，官方基准在 x86-64 Linux 上几何平均提速约 7%~8% | 默认构建不启用；业务服务暂不需要考虑 |
| **子解释器** | 3.14 标准库提供 `concurrent.interpreters` 与 `InterpreterPoolExecutor`：同一进程内多个隔离的解释器 | C 扩展需要逐步适配，目前多用于实验 |
| **内存管理** | 引用计数 + 循环垃圾回收；释放的内存不一定归还操作系统 | worker 常驻内存随时间缓慢上涨，生产用"处理 N 个请求后重启 worker"兜底（9.2 节） |

> 🔭 **先锋视角**：free-threaded 与 JIT 是 CPython 近几年最重要的两条演进路线。前者有望让 CPU 密集的模型前后处理在线程中真正并行，后者持续提升纯 Python 代码性能。何时值得在生产中尝试，取决于依赖清单里的 C 扩展是否都已发布 free-threaded wheel，可以先在 CI 中加一条 `3.14t` 的测试矩阵观察。

### 1.4 对并发与部署形态的影响

一个 Python Web 服务在容器里的典型进程拓扑：

```mermaid
graph TB
    subgraph pod["API Pod（容器）"]
        PM["进程管理器<br/>Gunicorn master 或 Uvicorn supervisor"]
        PM --> W1["worker 进程 1"]
        PM --> W2["worker 进程 2"]
        W1 --> EL1["事件循环<br/>async def 路由"]
        W1 --> TP1["线程池（默认 40）<br/>def 路由 · to_thread"]
    end
    subgraph wk["Worker Pod"]
        CW["Celery / Taskiq worker<br/>解析 · 切片 · 向量化"]
    end
    subgraph inf["推理 Pod（GPU）"]
        VLLM["vLLM 等推理服务"]
    end
    BEAT["调度器 beat<br/>只部署 1 个副本"] --> MQ
    EL1 -- "投递任务" --> MQ[("Redis / RabbitMQ")]
    MQ --> CW
    EL1 -- "HTTP（OpenAI 兼容接口）" --> VLLM
```

| 负载类型 | 放在哪里 | 说明 |
|---|---|---|
| 大量并发 IO（调模型、调下游、查库） | `async def` + 异步客户端 | 前提是整条调用链都是异步库 |
| 只有同步 SDK 的 IO | `def` 路由，或 `await asyncio.to_thread(...)` | 占用线程池，注意 40 个线程的默认上限 |
| 短小的 CPU 密集计算 | 进程池（`ProcessPoolExecutor`） | 参数与结果需可 pickle；进程启动有开销 |
| 长耗时或批量任务（文档解析、向量化） | **任务队列 + 独立 worker** | 可重试、可观测、可单独扩容（第五节） |
| GPU 推理 | **独立推理服务** | 模型不要加载进每个 API worker（9.2 节） |

利用多核靠多个 worker 进程或多个副本：K8s 中倾向**每个 Pod 1~2 个 worker、靠副本数扩容**（[14 章 3.3](../L4-工程与部署/14-Docker与Compose.md#33-pythonuv--slim)）。这和 Java 的"一个 JVM 进程用满多核"是根本差异，也决定了后面连接池、内存、指标采集的算法。

---

## 二、Web 框架全景

### 2.1 生态全景图

```mermaid
graph LR
    subgraph web["Web 框架"]
        FA["FastAPI<br/>Starlette + Pydantic"]
        DJ["Django<br/>+ DRF / Django Ninja"]
        FL["Flask"]
        LS["Litestar"]
    end
    subgraph srv["应用服务器"]
        UV["Uvicorn"]
        GU["Gunicorn"]
        GR["Granian"]
    end
    subgraph data["数据与任务"]
        SA["SQLAlchemy 2 + Alembic"]
        DORM["Django ORM + migrations"]
        CEL["Celery / Dramatiq / Taskiq"]
    end
    subgraph ai["AI 与数据"]
        SDK["模型 SDK"]
        ORC["LangGraph · Pydantic AI<br/>OpenAI Agents SDK 等"]
        DATA["pandas · Polars · Ray"]
    end
    subgraph tool["工程化"]
        UVT["uv · Ruff · mypy / Pyright · pytest"]
    end
    srv --> web
    FA --> SA
    FL --> SA
    DJ --> DORM
    web --> CEL
    FA --> SDK & ORC
    CEL --> DATA
    tool -.-> web
```

### 2.2 框架对照

| 框架 | 定位 | 同步 / 异步 | 内置能力 | 适合场景 | 现状（2026 年 11 月） |
|---|---|---|---|---|---|
| **FastAPI** | 基于 Starlette（ASGI 工具集）+ Pydantic 的 API 框架 | ASGI；`async def` 与 `def` 路由混用 | 类型驱动的校验、自动 OpenAPI 3.1 文档、`Depends` 依赖注入、内置 SSE（0.135 起）；**无 ORM、Admin、用户体系** | **AI 服务、模型服务、微服务 API**，Python AI 后端最常见的选择 | 0.162.x，仍是 0.x：**次版本号也可能有破坏性变更**；要求 Python 3.10+，已移除对 Pydantic v1 的支持 |
| **Django** | "电池全包"的全栈框架 | WSGI 为主；ASGI 下支持异步视图 | ORM、迁移、Admin 后台、认证、会话、CSRF、表单、模板；REST 用 DRF 或 Django Ninja | 业务系统、内容与运营后台、需要现成 Admin 与权限的项目 | 6.1（2026-08）；5.2 LTS 支持至 2028-04；6.2 LTS 计划 2027-04；**2028 年起改为年份版本号**，每年 1 月发布，每个版本支持 3 年 |
| **Flask** | 微框架 | WSGI，同步为主 | 路由与请求上下文，其余靠扩展（Flask-SQLAlchemy、Flask-Migrate 等） | 小服务、存量项目、需要高度自定义的平台 | 3.1.x，发版节奏慢、稳定 |
| **Litestar** | ASGI 全功能 API 框架 | 异步 | 内置 DI、DTO、OpenAPI、插件体系 | 想要比 FastAPI 更"有主见"、内置能力更多的团队 | 2.x 活跃，社区规模明显小于 FastAPI |
| 其他 | Quart（Flask 的异步版）、Sanic、Tornado | — | — | 存量或特定场景 | 新项目少见 |

Django 的 REST 层有两个主流选择：**DRF**（Django REST framework，3.18.x）是存量项目的标准，Serializer + ViewSet + 权限类，生态最全；**Django Ninja**（1.8.x）用类型注解 + Pydantic 声明接口，写法接近 FastAPI，自动生成 OpenAPI，适合新项目。

> 🎯 **落地要点**：FastAPI 的定位是"API 框架"而不是"全家桶"——ORM、迁移、认证、任务队列、配置都要自己组合，这正是本章后面各节要回答的问题。团队需要 Admin 后台、复杂权限和大量 CRUD 时，Django 的总成本往往更低；纯 AI 服务（流式对话、Agent、RAG）选 FastAPI 更顺手。

### 2.3 FastAPI 要点

- **签名即声明**：路由函数的参数类型注解同时决定了请求校验（Pydantic）、OpenAPI 文档和依赖注入；返回值用 `response_model` 或返回类型注解过滤输出字段
- **`async def` 还是 `def`**：`def` 路由在线程池执行，`async def` 在事件循环执行；写成 `async def` 却在里面调用同步库，是 FastAPI 代码最常见的性能事故（[00 章 3.7](./00-前端到后端的思维切换.md#37-阻塞事件循环ai-最常写错的代码)）
- **生命周期**：进程级资源（数据库引擎、HTTP 客户端、模型 SDK 客户端）在 `lifespan` 中创建与关闭；旧的 `@app.on_event("startup")` 仍可用但已不推荐
- **依赖注入**：`Depends` 支持 `yield`，适合"每请求一个数据库会话"这类需要清理的资源；测试中用 `app.dependency_overrides` 替换依赖
- **流式输出**：0.135 起内置 `fastapi.sse`，旧项目常见 `StreamingResponse` 手写或第三方 sse-starlette（[01 章 6.4](./01-网络与HTTP-服务端视角.md#64-sse-服务端实现spring-与-fastapi)）
- **行为变化**：0.132 起默认严格检查 JSON 请求的 `Content-Type`，0.160 调整了参数模型 `extra` 配置的作用范围，0.162 调整了表单布尔字段缺省时的处理。**锁定版本，升级前读 release notes**
- **生产配置**：`/docs`、`/openapi.json` 在生产关闭（`docs_url=None`）或只在内网暴露；`fastapi[standard]` 附带 Uvicorn 与 `fastapi dev` / `fastapi run` 命令行

下面是 AI 生成 FastAPI 代码时同时踩中多个坑的典型写法（知识库"新增文档"接口）：

```python
# ❌ 反例
engine = create_engine(DB_URL)
db = Session(engine)                          # 模块级全局 Session：所有并发请求共享同一个事务上下文
llm = OpenAI()                                # 同步客户端，默认超时 10 分钟

@app.post("/kb/{kb_id}/docs")
async def add_doc(kb_id: int, body: dict, bg: BackgroundTasks):     # 裸 dict：没有校验，也看不出契约
    db.execute(text(f"INSERT INTO docs(kb_id, name) VALUES ({kb_id}, '{body['name']}')"))  # SQL 拼接
    db.commit()                               # async def 里的同步数据库调用，阻塞事件循环
    summary = llm.responses.create(model=MODEL, input=body["text"])   # 同步调用 10~60 秒，整个 worker 停摆
    bg.add_task(embed_and_index, kb_id)       # 进程内后台任务：发版、重启、OOM 即丢失，没有重试
    return {"summary": summary.output_text}   # 没校验知识库归属：任何登录用户都能往别人的库里写

# ✅ 正例：每请求一个异步 session、校验入参与归属、耗时工作交给持久化队列
SessionLocal = async_sessionmaker(create_async_engine(DB_URL, pool_size=5, max_overflow=5),
                                  expire_on_commit=False)

async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:     # 请求结束自动关闭、归还连接
        yield session

class DocIn(BaseModel):
    name: str = Field(min_length=1, max_length=200)
    object_key: str                           # 文件已由前端直传对象存储（11 章 8.2），这里只登记元数据

@app.post("/kb/{kb_id}/docs", status_code=202)
async def add_doc(kb_id: int, body: DocIn, user: CurrentUser,
                  session: Annotated[AsyncSession, Depends(get_session)]) -> DocOut:
    await ensure_kb_owner(session, kb_id, user.id)                     # 资源归属检查（07 章 5.2）
    async with session.begin():
        doc = Document(kb_id=kb_id, name=body.name, object_key=body.object_key, status="pending")
        session.add(doc)
        await session.flush()                                          # 拿到自增 id
        session.add(Outbox(topic="doc.ingest", payload={"doc_id": doc.id}))   # 与业务写入同一事务（08 章 Outbox）
    return DocOut.model_validate(doc)          # 摘要、切片、向量化由 worker 完成，前端轮询或订阅进度
```

> ⚠️ **注意**：FastAPI 的 `BackgroundTasks` 只是"响应发出后在同一进程里接着执行"，与 Spring 的 `@Async` 一样**不是队列**：没有持久化、没有重试、不能跨实例。发通知、记埋点这类丢了也无妨的工作可以用；计费、入库、向量化必须进持久化队列（第五节、[08 章 2.2](../L2-核心能力/08-异步任务与消息队列.md#22-选型表)）。

### 2.4 Django 要点

- **项目结构**：一个项目（`settings.py`、`urls.py`、`asgi.py` / `wsgi.py`）由多个 app 组成，每个 app 自带 `models.py`、`views.py`、`admin.py`、`migrations/`；按业务拆 app 是天然的模块边界
- **Admin**：几行代码就有一套可用的后台，是 Django 的核心生产力；同时也是攻击面——修改默认路径、只在内网或 VPN 暴露、强制强密码与二次验证
- **异步支持的边界**：ASGI 下可写 `async def` 视图，ORM 提供 `aget()`、`acreate()`、`async for` 等异步接口；但官方文档明确**事务尚不支持异步模式**（需要事务的代码写成同步函数再用 `sync_to_async` 调用），异步模式下也应关闭持久连接 `CONN_MAX_AGE`，改用数据库后端自带的连接池（PostgreSQL 自 Django 5.1 起支持 psycopg 连接池）
- **6.0 的新能力**：内置 CSP（内容安全策略）支持；内置 **Tasks 框架**（`django.tasks`）统一了任务定义与入队 API，但内置后端只用于开发和测试，**执行任务需要第三方后端与独立 worker**
- **6.1 的新能力**：模型字段的**获取模式**（`FETCH_PEERS` 可把大部分 N+1 查询变成两次查询，`FETCH_RAISE` 让意外的懒加载直接报错）；`on_delete` 支持数据库级的级联与置空
- **版本策略变化**：6.2（2027-04）是旧策略下的最后一个 LTS；2028 年起版本号为年份（如 2028），每年 1 月发布，每个版本统一 3 年支持

### 2.5 ASGI / WSGI 与应用服务器

> 📖 **术语**：**WSGI** 是 Python Web 应用与服务器之间的同步接口标准，一个请求占用一个线程或进程；**ASGI** 是它的异步继任者，支持 async、WebSocket、长连接与流式响应。应用服务器负责监听端口、解析 HTTP、管理 worker 进程，作用相当于 Java 里的内嵌 Tomcat。

| 服务器 | 协议 | 进程模型 | 现状（2026 年 11 月） | 提示 |
|---|---|---|---|---|
| **Uvicorn** | ASGI | 单进程；`--workers N` 以 spawn 方式启动子进程并监控、重启 | 0.54，FastAPI 默认搭配 | 自带的 `uvicorn.workers.UvicornWorker` 已弃用，配合 Gunicorn 时改用独立的 `uvicorn-worker` 包 |
| **Gunicorn** | WSGI；24.0 起内置原生 ASGI worker，25.1 起转为稳定 | **pre-fork**：master 进程预先 fork 出多个 worker，支持 `--preload` | 27.0（2026-11）；2026 年发版活跃，新增 HTTP/2（Beta）、PROXY 协议 v2，移除 eventlet worker | Django / Flask 生产标配；FastAPI 可用 `-k uvicorn_worker.UvicornWorker` 或内置的 `-k asgi` |
| **Granian** | ASGI / WSGI / RSGI | Rust 实现，多 worker + 阻塞线程池 | 2.8.x，活跃 | 吞吐高、单二进制；生态与排障资料少于前两者 |
| Hypercorn | ASGI，支持 HTTP/2、HTTP/3 | 多 worker | 0.18（2025-11），更新频率低 | Quart 的默认服务器 |
| Daphne | ASGI | — | — | Django Channels（WebSocket）场景 |
| uWSGI | WSGI 等 | pre-fork | **官方声明处于维护模式**，只修 bug | 存量项目常见，新项目不选 |

> 🎯 **落地要点**：容器中跑 FastAPI，最简单的形态是 `uvicorn --workers 1~2` 加副本扩容；需要 pre-fork 的内存共享、成熟的 worker 管理与钩子（如 `post_fork`）时用 Gunicorn。Django / Flask 继续用 Gunicorn。无论哪种，反向代理与超时配置见 [16 章第三节](../L4-工程与部署/16-部署架构与云.md#三反向代理nginx-与-caddy)。

---

## 三、数据访问

### 3.1 方案对照

| 方案 | 风格 | 同步 / 异步 | 迁移工具 | 现状与提示 |
|---|---|---|---|---|
| **SQLAlchemy 2.x** | Core（类型安全的 SQL 构建）+ ORM（Data Mapper + 工作单元） | 同步 `Session` 与异步 `AsyncSession` | **Alembic** | Python 数据访问的事实标准。**2.1（2026-09）**要求 Python 3.11+，异步所需的 greenlet 不再默认安装（要装 `sqlalchemy[asyncio]`），PostgreSQL 默认驱动改为 psycopg 3；2.0.x 仍在维护 |
| **SQLModel** | SQLAlchemy + Pydantic 合一，一个类同时是表与 schema | 同 SQLAlchemy | Alembic | FastAPI 作者出品，仍为 0.0.x 版本号；复杂查询与关系仍要落回 SQLAlchemy |
| **Django ORM** | Active Record，`Model.objects.filter(...)` | 同步为主，`a` 前缀异步接口 | Django migrations | 与 Django 绑定；6.1 的获取模式缓解 N+1 |
| Tortoise ORM | 类 Django ORM 的原生异步 ORM | 异步 | Aerich | 1.x，社区较小 |
| 直接用驱动 | 手写 SQL | — | 任一迁移工具 | PostgreSQL：**psycopg 3**（同步 + 异步，配 `psycopg_pool`）、**asyncpg**（纯异步、性能高）；MySQL：PyMySQL、mysqlclient（同步），aiomysql（异步，发版频率低） |

Python 没有 MyBatis 那样"SQL 写在 XML 里再映射"的主流方案。习惯手写 SQL 的团队通常用 **SQLAlchemy Core 或 `text()` + 绑定参数**，既保留 SQL 的可控性，又复用连接池与类型映射。无论哪种，**参数必须绑定，不能用 f-string 拼接**。

### 3.2 SQLAlchemy 的对象生命周期

| 对象 | 生命周期 | 常见错误 |
|---|---|---|
| `Engine` / `AsyncEngine` | **进程级单例**，内含连接池 | 每个请求 `create_engine`，连接池形同虚设 |
| `Session` / `AsyncSession` | **每请求或每任务一个**，用完关闭 | 模块级全局 session：不是并发安全的，事务互相串扰 |
| ORM 对象 | 依附于创建它的 session | 跨 session、跨请求传递 ORM 对象；异步模式下访问未加载的关联触发懒加载，报 `MissingGreenlet` |

- 事务边界**显式写出**：`async with session.begin():` 退出时提交、异常时回滚。Python 没有 Spring 那样的代理式 `@Transactional`，不会出现"注解静默失效"，但也意味着漏写就没有事务
- 异步场景通常设 `expire_on_commit=False`，关联数据用 `selectinload()` 预加载；陷阱细节见 [05 章 8.4](../L2-核心能力/05-数据库与数据建模.md#84-pythonsqlalchemy-2x) 与 [05 章第十节](../L2-核心能力/05-数据库与数据建模.md#十orm-陷阱)
- **fork 与连接池**：使用 Gunicorn `--preload` 或 `multiprocessing` 时，父进程创建的连接不能被子进程继续使用；在子进程中调用 `engine.dispose(close=False)` 或在 fork 之后再创建引擎

### 3.3 连接池与迁移

**连接数要按进程算**。SQLAlchemy 默认 `pool_size=5`、`max_overflow=10`，每个 worker 进程各有一个池，因此：**总连接上限 = 副本数 × 每副本 worker 数 ×（pool_size + max_overflow）+ 各 Celery worker 进程的池**。

10 个 Pod × 2 个 worker × 15 = 300，已经超过 PostgreSQL 默认的 `max_connections = 100`。这与 Java 服务"一个进程一个 HikariCP"的算法不同，AI 生成的配置几乎从不考虑这一点。估算方法与 PgBouncer 见 [05 章第九节](../L2-核心能力/05-数据库与数据建模.md#九连接池)。

| 迁移工具 | 用法 | 评审要点 |
|---|---|---|
| **Alembic** | `alembic revision --autogenerate` 生成脚本，`alembic upgrade head` 执行 | autogenerate 只是草稿：**列重命名会被识别为"删列 + 加列"**，部分类型与约束变化检测不到；多人并行开发产生多个 head 时要 `alembic merge`；CI 中用 `alembic check` 检查模型与迁移是否一致 |
| **Django migrations** | `makemigrations` 生成、`migrate` 执行 | CI 中跑 `makemigrations --check` 防止漏提交；数据迁移（`RunPython`）要写反向操作 |

迁移脚本必须入库并经过评审，零停机迁移（expand-contract）与发布顺序见 [05 章第十一节](../L2-核心能力/05-数据库与数据建模.md#十一schema-迁移) 与 [17 章第五节](../L4-工程与部署/17-CICD与发布策略.md#五数据库迁移如何随发布执行)。

---

## 四、配置、校验与依赖注入

### 4.1 Pydantic v2 与 pydantic-settings

**Pydantic** 是 Python 生态的"运行时类型系统"：用类型注解声明模型，运行时校验与转换数据。v2 的校验核心由 Rust 实现（pydantic-core），当前为 2.14.x。FastAPI、SQLModel、Pydantic AI、各家模型 SDK 的响应模型都建立在它之上——对前端工程师来说，可以把它理解为 **"zod + TS 类型"合二为一**。

AI 的训练数据中混有大量 v1 写法，评审时要认得：

| 用途 | v2 写法 | v1 旧写法 |
|---|---|---|
| 校验输入 | `Model.model_validate(data)` | `Model.parse_obj(data)` |
| 导出 | `model.model_dump()`、`model_dump_json()` | `.dict()`、`.json()` |
| 字段校验器 | `@field_validator`、`@model_validator` | `@validator`、`@root_validator` |
| 模型配置 | `model_config = ConfigDict(extra="forbid")` | 内部 `class Config:` |
| ORM 对象转模型 | `ConfigDict(from_attributes=True)` | `orm_mode = True` |
| 配置类 | `from pydantic_settings import BaseSettings` | `from pydantic import BaseSettings` |

**pydantic-settings**（2.16.x）把环境变量、`.env` 文件、密钥文件目录读入一个带校验的 `Settings` 类，对应 Spring 的 `@ConfigurationProperties` + `@Validated`：

- **启动即校验**：缺配置、类型不对时进程直接退出，而不是运行到某个请求才报错（[17 章 4.2](../L4-工程与部署/17-CICD与发布策略.md#42-12-factor-配置原则)）
- 敏感字段用 `SecretStr`，打印对象时自动脱敏；嵌套配置用 `env_nested_delimiter="__"` 映射 `LLM__TIMEOUT` 这类环境变量
- **多环境**：企业里通常是"同一镜像 + 环境变量注入"，由 K8s ConfigMap / Secret 或密钥管理服务提供；`.env` 只用于本地开发，不进仓库、不进镜像
- 已经使用 Nacos 的 Java 团队，Python 服务可以用官方的 nacos-sdk-python（3.x）读取配置；但更推荐由部署平台把配置注入环境变量，Python 服务保持对配置中心无感知
- Django 项目的配置在 `settings.py` 中，常用 django-environ 或直接读环境变量；按环境拆分 `settings/base.py`、`prod.py` 是常见约定

### 4.2 依赖注入

Python 没有 Spring 那样的全局 IoC 容器，依赖注入有三种层级：

| 方式 | 说明 | 适合 |
|---|---|---|
| **FastAPI `Depends`** | 按请求解析依赖树，支持 `yield` 清理、同一请求内缓存、测试时覆盖 | 绝大多数 FastAPI 项目，够用 |
| **DI 容器** | dependency-injector（4.49，2026 年仍在发版）、dishka（1.x）、svcs 等：声明 provider，按作用域管理单例与请求级对象 | 大型项目、需要在 Web 之外（worker、CLI）复用同一套装配 |
| 模块级对象 + 工厂函数 | 在模块中创建对象、通过函数参数传递 | Django、脚本与小服务 |

> ⚠️ **注意**：模块级对象在 import 时就会创建。AI 常把数据库引擎、模型客户端写在模块顶部：测试无法替换、导入即连网、Gunicorn `--preload` 时在 fork 之前就建好连接。进程级资源应在 `lifespan` 或 worker 的初始化钩子中创建。

### 4.3 从 Spring 迁移概念

已经读过 [02 章](./02-Java企业级生态与研发流程.md) 的读者，可以用下表把 Spring 的知识迁移过来：

| Spring 概念 | FastAPI 生态 | Django 生态 | 差异提示 |
|---|---|---|---|
| IoC 容器、`@Bean` | `Depends` + `lifespan` 中的单例；或 DI 容器 | 无容器，模块级对象 + `settings` | 没有代理与类路径扫描，装配关系都写在代码里 |
| `@ConfigurationProperties` + `@Validated` | pydantic-settings `BaseSettings` | `settings.py` + django-environ | 都应启动即失败 |
| Bean Validation（`@Valid`） | Pydantic 模型 | DRF Serializer、Django Forms、Ninja Schema | Pydantic 同时承担类型与校验 |
| `@RestControllerAdvice` | `@app.exception_handler` | DRF `EXCEPTION_HANDLER`、中间件 | 统一错误模型见 [04 章 3.4](../L2-核心能力/04-API设计.md#34-全局异常处理java-与-python-生态) |
| Filter / Interceptor | ASGI 中间件、路由级 `Depends` | Middleware | — |
| `@Transactional` | `async with session.begin()` | `transaction.atomic()`、`ATOMIC_REQUESTS` | 显式边界，没有自调用失效问题，但容易漏写 |
| Spring Data JPA / MyBatis | SQLAlchemy、SQLModel | Django ORM | — |
| Flyway / Liquibase | Alembic | Django migrations | — |
| Spring Security | `Depends` 实现鉴权 + Authlib / PyJWT | `django.contrib.auth` + DRF 权限类 | FastAPI 没有现成的完整安全框架，鉴权逻辑由团队自己组合，评审要更仔细 |
| `@Async` | `BackgroundTasks` | Django Tasks | 都不是可靠队列 |
| `@Scheduled` / XXL-Job | APScheduler（进程内）、Celery beat | Celery beat + django-celery-beat | 多副本重复执行问题相同（[08 章 7.1](../L2-核心能力/08-异步任务与消息队列.md#71-分布式环境下的重复执行)） |
| Actuator | 自写 `/healthz`、prometheus-client | django-health-check 等 | Python 没有统一的运维端点框架 |
| springdoc | 内置 OpenAPI | drf-spectacular、Ninja 内置 | — |
| Maven + BOM + 私服 | uv + `pyproject.toml` + `uv.lock` + 私有 PyPI 源 | 同左 | 见第七节 |

---

## 五、异步任务与中间件生态

### 5.1 任务队列选型

| 方案 | 依赖 | 特点 | 现状（2026 年 11 月） | 选型提示 |
|---|---|---|---|---|
| **Celery** | RabbitMQ / Redis / SQS 等 | 功能最全：重试、定时（beat）、任务编排（chain / group / chord）、结果存储；监控用 Flower | 5.7.0（2026-11-05），Flower 2.2 | Python 生态的默认选择；**默认值需要逐项调整**（5.2 节） |
| **Dramatiq** | RabbitMQ / Redis | API 简洁，默认行为更安全 | 2.2.x | 不需要 Celery 全部能力时的好选择 |
| **RQ** | Redis | 最简单，一个函数就是一个任务 | 3.0（2026-10） | 小项目、内部工具 |
| **Taskiq** | Redis、RabbitMQ、NATS 等 | **asyncio 原生**，与 FastAPI 依赖注入集成 | 0.13，0.x 迭代中 | 全异步技术栈的 AI 服务 |
| arq | Redis | asyncio 原生，轻量 | 0.28；**官方声明仅维护模式** | 新项目不选 |
| Procrastinate | PostgreSQL | 任务与业务写入同库同事务 | 3.10 | 已有 PostgreSQL、量不大 |
| Django Tasks | 由后端决定 | Django 6.0 内置的任务 API | 内置后端仅供开发测试 | 搭配第三方后端与 worker 使用 |
| APScheduler | 无（进程内） | 定时调度 | 3.11.x；4.0 仍为 alpha | 多副本部署会重复执行，生产慎用 |

队列的投递语义、幂等消费、Outbox、死信与重试等通用知识见 [08 章](../L2-核心能力/08-异步任务与消息队列.md)，这里只讲 Python 侧的特有问题。

### 5.2 Celery 的默认值陷阱

| 配置 | 默认值 | 风险 | 建议 |
|---|---|---|---|
| `task_acks_late` | 关闭（**执行前**确认） | worker 被 OOM kill 或重启时，正在执行的任务直接丢失 | 需要可靠执行的任务开启，并保证任务**幂等**（[08 章第四节](../L2-核心能力/08-异步任务与消息队列.md#四投递语义与幂等消费重点)） |
| `worker_prefetch_multiplier` | 4（每个并发进程预取 4 条） | 长任务被先启动的 worker 囤积，其他 worker 空闲 | 长任务（文档解析、批量向量化）设为 1 |
| Redis broker 的 `visibility_timeout` | 1 小时 | 任务超过该时间未确认会被**重新投递给另一个 worker**，长任务与 ETA 任务会重复执行 | 大于最长任务耗时；同时依赖幂等兜底 |
| `task_time_limit` / `task_soft_time_limit` | 不限 | 卡死的任务永远占着 worker | 按任务类型设置，软超时先抛异常让任务清理 |
| `worker_max_tasks_per_child` | 不限 | C 扩展、模型推理导致的内存缓慢增长 | 设置上限，定期回收子进程 |
| 序列化 | JSON（Celery 4 起） | 改成 pickle 意味着队列里的消息可以执行任意代码 | 保持 JSON，`accept_content` 只允许 JSON |
| beat | — | 部署多个 beat 副本会重复投递定时任务 | **只部署 1 个副本** |

> ⚠️ **注意**：Celery worker 默认使用 prefork 进程池，与 Gunicorn 一样会 fork 子进程，3.2 节的数据库连接与 9.2 节的 OTel 初始化问题同样存在。Celery 任务以同步函数为主，AI 常在任务里 `asyncio.run(...)` 调用异步 SDK：可以工作，但每次都新建事件循环与客户端，连接无法复用。全异步技术栈优先考虑 Taskiq，或在任务中复用 worker 级别的客户端。

### 5.3 消息与工作流客户端

| 中间件 | Python 客户端 | 现状与提示 |
|---|---|---|
| Kafka | **confluent-kafka**（基于 librdkafka，Confluent 官方）、aiokafka（asyncio） | confluent-kafka 2.16.x；aiokafka 0.15。消费者的提交位点与重平衡要自己处理好 |
| RabbitMQ | aio-pika（异步，10.x）、pika（同步） | 也可直接通过 Celery / Dramatiq 使用 |
| RocketMQ | rocketmq-python-client（Apache 官方 5.x 客户端） | 对接 Java 主站已有的 RocketMQ 时使用；功能覆盖面不如 Java 客户端，接入前验证事务消息、顺序消息等所需特性 |
| 多 broker 统一抽象 | **FastStream**（Kafka、RabbitMQ、NATS、Redis） | 0.7.x；类 FastAPI 的声明式消费者，可生成 AsyncAPI 文档 |
| 持久化工作流 | **Temporal Python SDK**（1.36） | 长流程、人机协同、跨步骤补偿；工作流代码在沙箱中运行，有确定性约束 |
| 数据管道编排 | Apache Airflow 3.x、Prefect 3.x | 面向批处理与 ETL，不是在线业务的任务队列 |

---

## 六、AI 与数据生态

本节只讲**定位与选型**，框架用法见 [LangChain 系列](../../LangChain-LangGraph入门到进阶/README.md)，多语言框架对比见 [企业级 01 章第四节](../../企业级AI应用开发实战/01-全景地图与技术选型.md#四多语言生态对照) 与 [企业级 06 章第九节](../../企业级AI应用开发实战/06-Agent工程化-从Loop到生产.md#九框架选型多语言)。

### 6.1 模型 SDK 与编排框架

| 类别 | 代表项目（2026 年 11 月版本） | 定位 |
|---|---|---|
| 模型厂商 SDK | `openai` 3.x、`anthropic` 2.x、`google-genai` 3.x | 官方 API 客户端，自带重试、流式与类型化响应。**OpenAI 与 Anthropic 的 SDK 已改用 HTTPX2**（Pydantic 团队接手维护的 httpx 后续项目），不再间接安装 `httpx` 与 `certifi`，并改用操作系统证书库 |
| 多模型网关 | LiteLLM | 统一调用多家模型；作为代理服务部署时要按安全公告及时升级（7.3 节） |
| 编排与 Agent 框架 | LangChain 1.4 / **LangGraph** 1.2 | LangGraph 以状态图编排 Agent，内置持久化、流式与人机协同，是 Python 生态最常用的 Agent 运行时 |
| | **Pydantic AI** 2.x | 强类型、结构化输出优先，依赖注入风格与 FastAPI 一致 |
| | OpenAI Agents SDK 0.x、**Claude Agent SDK** 0.2.x、Google ADK 2.x、Microsoft Agent Framework 1.x | 厂商主导的 Agent SDK；Claude Agent SDK 把 Claude Code 的 Agent 运行时作为库提供 |
| RAG 与数据接入 | LlamaIndex 0.14、Haystack | 文档加载、切片、索引与检索管线 |
| 提示优化 | DSPy 3.x | 用程序化方式优化提示与少样本示例 |
| 工具协议 | `mcp` 2.x（MCP 官方 Python SDK） | 把 Python 能力暴露为 Agent 工具，见 [企业级 05 章](../../企业级AI应用开发实战/05-MCP与Agent互操作协议.md) |

> ⚠️ **注意**：SDK 换用 HTTPX2 后，有三处容易出问题：精简镜像或企业 TLS 代理环境中缺少系统 CA 证书导致握手失败；代码里 `import httpx` 却没有声明依赖（以前靠 SDK 间接安装）；基于 httpx 的 mock 工具（如 respx）能否拦截 SDK 请求需要实测。升级模型 SDK 主版本前先读它的迁移指南。

### 6.2 数据处理与分布式计算

| 库 | 定位 | 现状与提示 |
|---|---|---|
| NumPy | 数组计算的基础 | 2.5.x；2.0 起有 ABI 变化，老的 C 扩展需重新编译 |
| pandas | 表格数据处理 | **3.x**（3.0 于 2026-01 发布）：默认写时复制（Copy-on-Write），链式赋值不再修改原数据；默认字符串类型变化。AI 按 pandas 2 写的代码要回归测试 |
| **Polars** | Rust 实现的 DataFrame，支持惰性查询与多线程 | 2.x（2026-10 发布 2.0）；大数据量 ETL 比 pandas 快且省内存 |
| DuckDB、PyArrow | 进程内分析型数据库、列式内存格式 | 在服务内直接对 Parquet / CSV 做 SQL 分析 |
| **Ray** | 分布式计算：Ray Data（批处理）、Ray Serve（模型服务）、Ray Train | 2.x；大规模 embedding 与离线推理常用 |
| PySpark | Spark 的 Python 接口 | 数据平台已有 Spark 集群时使用 |

### 6.3 向量、embedding 与推理服务

- **embedding**：sentence-transformers（6.x）、FlagEmbedding（BGE 系列）用于本地模型；生产中也常直接调用模型厂商或自建推理服务的 embedding 接口
- **向量检索客户端**：pgvector-python、qdrant-client、pymilvus（3.x）、FAISS；检索策略见 [企业级 07 章](../../企业级AI应用开发实战/07-企业级RAG落地.md)，pgvector 的运维视角见 [05 章第十二节](../L2-核心能力/05-数据库与数据建模.md#十二postgres-生态)
- **推理服务**：vLLM（0.33，仍为 0.x）、SGLang（0.5.x）提供 OpenAI 兼容接口，作为**独立服务**部署，业务服务通过 HTTP 调用；选型与调优见 [企业级 03 章 3.3](../../企业级AI应用开发实战/03-模型层-选型私有化推理与微调.md#33-推理引擎选型) 与 [3.6](../../企业级AI应用开发实战/03-模型层-选型私有化推理与微调.md#36-vllm-深入架构部署与调优重点)

> 🎯 **落地要点**：AI 服务的镜像很容易膨胀到数 GB（PyTorch + CUDA）。把"**API 服务**（FastAPI，轻量、多副本）"与"**推理 / 批处理服务**（GPU、模型常驻）"拆成两类镜像和两类部署，API 服务里不 import torch，是控制体积、启动时间与扩容成本最有效的一步。

---

## 七、工程化工具链

### 7.1 包与环境管理的演进

| 阶段 | 工具 | 特点 | 现状 |
|---|---|---|---|
| 1 | pip + venv + `requirements.txt` | 标准库自带；`requirements.txt` 不区分直接与间接依赖 | 仍是最低公约数；pip 26.x |
| 2 | pip-tools（`pip-compile`） | 由 `requirements.in` 生成锁定的 `requirements.txt` | 存量项目常见 |
| 3 | **Poetry**、PDM、Hatch | `pyproject.toml` 声明依赖 + 锁文件 + 构建发布 | Poetry 2.5（2.0 起支持标准的 `[project]` 表）；PDM 2.29 |
| 并行 | conda / mamba / pixi | 能管理非 Python 依赖（CUDA、编译器、系统库） | 数据科学与 GPU 环境常用 |
| 4 | **uv** | Rust 实现：依赖解析与安装、锁文件、虚拟环境、Python 版本、命令行工具、构建发布、workspace，一个工具全包；官方基准称安装速度比 pip 快 10~100 倍 | 0.13.x，仍是 0.x 版本号；Astral 出品（2026 年 3 月宣布加入 OpenAI，官方表示继续开源维护）；新增 `uv audit` 漏洞扫描（预览） |

> 🎯 **落地要点**：新项目直接用 **uv**；存量 Poetry 项目运行良好就不必为迁移而迁移；需要 CUDA 等非 Python 依赖的训练环境可以用 conda / pixi，但**线上服务镜像**仍建议用 uv + 官方 Python 基础镜像。uv 仍为 0.x，团队要在 CI 与 Dockerfile 中固定 uv 版本（[14 章 3.3](../L4-工程与部署/14-Docker与Compose.md#33-pythonuv--slim)）。

### 7.2 pyproject.toml 与锁文件

`pyproject.toml` 是 Python 项目的统一配置入口（相当于 `package.json` + 各类工具的配置文件），`uv.lock` 是跨平台的锁文件（相当于 `pnpm-lock.yaml`），**两者都必须提交**。

```toml
[project]
name = "chat-ai-service"
version = "1.4.0"
requires-python = ">=3.14,<3.15"          # 与 Dockerfile 的基础镜像保持一致
dependencies = [
    "fastapi[standard]>=0.162,<0.163",    # 0.x：次版本也可能有破坏性变更，范围收紧
    "pydantic-settings>=2.16",
    "sqlalchemy[asyncio]>=2.1,<2.2",      # 2.1 起异步所需的 greenlet 需通过 extra 安装
    "psycopg[binary,pool]>=3.3",
    "alembic>=1.20",
    "openai>=3.40",
    "celery[redis]>=5.7,<5.8",
]

[dependency-groups]                        # PEP 735：开发依赖不进生产镜像
dev = ["pytest>=9.2", "pytest-asyncio>=1.4", "pytest-cov>=7.1", "ruff>=0.17", "mypy>=2.4"]

[build-system]
requires = ["uv_build>=0.13,<0.14"]
build-backend = "uv_build"

[tool.uv]
exclude-newer = "7 days"                   # 依赖冷静期：不解析发布不足 7 天的版本，躲开刚被投毒的新版本

[[tool.uv.index]]
name = "corp"
url = "https://artifactory.example.com/api/pypi/pypi-virtual/simple"
default = true                             # 只走公司私服（由私服代理 PyPI），不直连公网

[tool.ruff]
target-version = "py314"
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "ASYNC", "S", "SIM"]   # ASYNC：async 中的阻塞调用；S：bandit 安全规则

[tool.mypy]
strict = true
plugins = ["pydantic.mypy"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
addopts = "--strict-markers"
```

- **声明范围，锁定精确版本**：`pyproject.toml` 写兼容范围，`uv.lock` 记录精确版本与哈希；CI 和镜像构建用 `uv sync --locked`，锁文件与声明不一致即失败（[17 章第八节](../L4-工程与部署/17-CICD与发布策略.md#八供应链安全)）
- **`requirements.txt` 的位置**：只作为导出物（`uv export`）提供给只认它的平台，不再是事实来源；PEP 751 定义了标准锁文件格式 `pylock.toml`，工具支持仍在推进
- **应用与库的区别**：服务（应用）锁定全部依赖、产物是镜像；内部公共库只声明兼容范围、产物是 wheel，发布到私服

### 7.3 私有源、monorepo 与依赖安全

- **私有源**：企业用 JFrog Artifactory、Nexus（支持 PyPI 代理仓库与私有仓库）或 devpi 托管内部包并代理 PyPI，CI 只从私服拉取；个人开发可用清华、阿里云等国内镜像加速。私服凭据通过环境变量注入（uv 为 `UV_INDEX_<NAME>_USERNAME` / `UV_INDEX_<NAME>_PASSWORD`），不写进 `pyproject.toml`
- **依赖混淆**：pip 的 `--extra-index-url` 会在所有源中**选版本最高的同名包**，攻击者只需在公网 PyPI 发布一个与内部包同名的高版本包。uv 默认的 `index-strategy = "first-index"` 只使用第一个包含该包的源，并可用 `[tool.uv.sources]` 把内部包固定到私服——这是从 pip 迁到 uv 的一个安全收益
- **monorepo**：uv workspace（`[tool.uv.workspace] members = ["services/*", "libs/*"]`）让多个服务与内部库共用一个 `uv.lock`，内部库以 `{ workspace = true }` 引用，类似 pnpm workspace
- **打包与发布**：`uv build` 生成 wheel 与 sdist，`uv publish` 发布到私服或 PyPI（公开发布推荐 PyPI 的 Trusted Publishing，免长期令牌）

> ⚠️ **注意**：PyPI 上的投毒事件在 AI 生态中已真实发生：2026 年 3 月，LiteLLM 因 CI 中使用的 Trivy 被攻破、发布令牌泄露，被上传了两个带凭据窃取程序的版本（1.82.7、1.82.8），**导入即执行**；2026 年 10 月的 1.107.0 版本再次被注入恶意代码，通过 `.pth` 文件在**任何 Python 解释器启动时**触发，不 import 也会中招（OSV：PYSEC-2026-2、MAL-2026-2144）。锁文件 + 哈希校验、冷静期、私服代理、`uv audit` / pip-audit 扫描、最小权限的 CI 令牌，缺一不可。

### 7.4 代码质量：格式、Lint 与类型检查

| 工具 | 作用 | 现状（2026 年 11 月） | 企业用法 |
|---|---|---|---|
| **Ruff** | Lint + 格式化，替代 Flake8、isort、Black、pyupgrade 及大量插件 | 0.17.x，Astral 出品 | 新项目的默认选择；规则集可开启 `ASYNC`（异步阻塞）、`S`（安全）、`B`（常见缺陷） |
| Black | 格式化 | 稳定 | 存量项目常见，可平滑切到 `ruff format` |
| **mypy** | 类型检查，最老牌 | 2.x（2026-05 发布 2.0） | 插件生态最全（Pydantic、Django stubs）；`strict` 模式 |
| **Pyright** | 类型检查，微软出品，Pylance 的内核 | 1.1.41x | 速度快、推断强；社区分支 basedpyright 规则更严 |
| ty | Astral 的 Rust 类型检查器与语言服务器 | **Beta**（2025-12 起），0.0.x 版本 | 速度极快；与 uv 的集成（`uv check`）处于预览 |
| Pyrefly | Meta 的 Rust 类型检查器 | **1.x 稳定版**（2026-05 发布 1.0） | 超大代码库场景；Instagram 默认使用 |
| pre-commit / prek | 提交前运行检查 | pre-commit 4.7；prek 是兼容其配置的 Rust 实现 | 本地快速反馈，CI 中再跑一遍 |
| import-linter | 约束模块依赖方向 | 2.x | 见 [10 章 7.2](../L3-架构与分布式/10-架构模式.md#72-三栈的架构约束工具) |
| bandit、Semgrep、SonarQube | 安全与质量静态分析 | — | Ruff 的 `S` 规则覆盖了 bandit 的大部分检查 |

**类型检查在 Python 里是"额外步骤"**：不跑就没有。企业中的常见做法是渐进式——新模块 `strict`、存量代码按目录逐步收紧，CI 中类型检查**阻断合并**。评审 AI 代码时，大面积的 `Any`、`# type: ignore`、`# noqa` 往往意味着它在绕过问题而不是解决问题。

### 7.5 测试

| 层次 | Python 生态常用方案 |
|---|---|
| 单元测试 | pytest 9.x + fixture + `parametrize`；异步用 pytest-asyncio 1.x；属性测试用 Hypothesis |
| API 测试 | FastAPI `TestClient` 或 httpx 的 `AsyncClient` + ASGI 传输；Django 的 `APIClient` |
| 集成测试 | testcontainers-python（真实 PostgreSQL / Redis）；外部 HTTP 依赖用 respx、pytest-httpserver 模拟 |
| 覆盖率 | coverage.py 7.x / pytest-cov，在 CI 与 Sonar 中设门禁 |

依赖覆盖（`app.dependency_overrides`）让 FastAPI 的测试替身很方便，但也容易测成"全是 mock"。测试分层、Testcontainers 示例与 AI 时代的测试策略见 [19 章](../L4-工程与部署/19-测试策略.md)。

### 7.6 常用命令

```bash
uv python pin 3.14                            # 固定解释器版本（写入 .python-version，uv 可自动下载）
uv init --package chat-ai-service              # 新建 src 布局项目
uv add "fastapi[standard]" "sqlalchemy[asyncio]"   # 加依赖：同时更新 pyproject.toml 与 uv.lock
uv add --group dev pytest ruff mypy            # 开发依赖
uv lock --upgrade-package fastapi              # 只升级一个包，其余保持锁定
uv sync --locked                               # CI / 镜像构建：锁文件与声明不一致即失败
uv tree --invert --package urllib3             # 谁引入了这个包（类似 mvn dependency:tree）
uv audit                                       # 依赖漏洞扫描（预览功能）；也可用 pip-audit
uv run ruff check --fix && uv run ruff format  # Lint 与格式化
uv run mypy src                                # 类型检查
uv run pytest --cov=src --cov-report=term-missing
uv run alembic upgrade head                    # 执行迁移
uv export --format requirements.txt --no-dev -o requirements.txt   # 给只认 requirements 的平台
```

---

## 八、企业研发规范与流程

### 8.1 编码规范

国内没有类似《Java 开发手册》那样通行的 Python 行业规范，企业通常以 **PEP 8**（代码风格）+ **Google Python 风格指南** + 内部补充规范为基础，并把能自动化的部分全部交给工具：

- **风格**：交给 `ruff format` 与 Ruff 规则，不在人工评审中讨论缩进和引号
- **类型注解**：公共函数、方法参数与返回值必须注解；新代码使用现代语法（`list[str]`、`X | None`、3.12 起的泛型语法 `def first[T](items: list[T]) -> T`）；3.14 起注解延迟求值，前向引用不再需要加引号
- **命名**：模块与函数 `snake_case`、类 `PascalCase`、常量 `UPPER_SNAKE`；以 `_` 开头表示内部使用
- **异常**：不写裸 `except:`，不 `except Exception: pass`；转换异常时用 `raise ... from e` 保留原因链
- **接口文档**：FastAPI 与 Django Ninja 从代码生成 OpenAPI，DRF 用 drf-spectacular；以 OpenAPI 文件为唯一来源，导入 Apifox 等平台协作，契约优先的做法见 [04 章第八节](../L2-核心能力/04-API设计.md#八契约优先)

### 8.2 项目结构

典型的 FastAPI AI 服务（**src 布局 + 按业务模块分包**）：

```text
chat-ai-service/
├── pyproject.toml / uv.lock / .python-version
├── alembic.ini
├── migrations/versions/              # Alembic 迁移脚本，随代码评审
├── src/chat_ai/
│   ├── main.py                       # create_app()：lifespan、中间件、异常处理、挂载各模块路由
│   ├── core/                         # config.py（Settings）、logging、security（鉴权依赖）、errors
│   ├── db/                           # 引擎、session 依赖、声明式 Base
│   ├── modules/
│   │   ├── conversation/
│   │   │   ├── api.py                # APIRouter：只做入参校验、调用 service、组装响应
│   │   │   ├── schemas.py            # Pydantic 请求 / 响应模型（对应 Java 的 DTO / VO）
│   │   │   ├── service.py            # 业务逻辑与事务边界
│   │   │   ├── repository.py         # 数据访问
│   │   │   └── models.py             # SQLAlchemy ORM 模型（对应 DO）
│   │   ├── knowledge/
│   │   └── billing/
│   ├── integrations/                 # 模型网关、对象存储、Java 主站客户端（由 OpenAPI 生成）
│   └── workers/                      # celery_app.py 与 tasks/：不经过 API 的入口
├── tests/                            # unit/、integration/、conftest.py
├── gunicorn.conf.py
└── Dockerfile
```

- **src 布局**：包放在 `src/` 下，测试必须针对"安装后的包"运行，避免"本地能 import、打包后找不到模块"
- **按业务模块分包**优于按技术层分包（`routers/`、`models/`、`services/` 各放一堆），模块间依赖方向用 import-linter 约束（[10 章 2.4](../L3-架构与分布式/10-架构模式.md#24-按技术分层-vs-按业务模块分包)）
- **ORM 模型不直接作为接口返回值**：`schemas.py` 与 `models.py` 分开，这与 Java 的"DO 不出 dao 层"是同一条规则
- Django 项目则按 app 拆分，每个 app 是一个业务模块

### 8.3 从开发到上线

```mermaid
graph TD
    D["技术方案评审<br/>接口契约 · 表结构 · 新增依赖"] --> DEV["feature 分支开发<br/>uv sync · pre-commit"]
    DEV --> MR["提交合并请求<br/>含 uv.lock 与迁移脚本的 diff"]
    MR --> CI["CI：uv sync --locked<br/>ruff · mypy / pyright · pytest + 覆盖率<br/>alembic check · uv audit / pip-audit · 密钥扫描"]
    CI --> CR["Code Review<br/>依赖变更 · 迁移脚本 · 异步阻塞 · 鉴权"]
    CR -->|"不通过"| DEV
    CR -->|"通过"| IMG["构建镜像<br/>uv 多阶段构建 · 镜像扫描 · SBOM"]
    IMG --> REG["推送镜像仓库<br/>Harbor / 云厂商仓库"]
    REG --> TEST["测试环境：迁移 Job → 部署 → 联调回归"]
    TEST --> PRE["预发验证<br/>同一镜像晋级"]
    PRE --> GRAY["灰度发布<br/>观察错误率 · 延迟 · 内存 · 模型调用"]
    GRAY -->|"异常"| RB["回滚镜像<br/>迁移保持向后兼容"]
    GRAY -->|"正常"| FULL["全量"]
```

### 8.4 与 Java 团队的流程差异

| 环节 | Java 团队 | Python 团队 | 评审提示 |
|---|---|---|---|
| 构建产物 | 编译为 jar，再打镜像 | **没有编译**，产物就是"解释器 + 锁定的依赖 + 源码"组成的镜像；内部库才打 wheel | 镜像是唯一制品，同一镜像在各环境晋级 |
| 编译期检查 | `javac` 强类型检查是构建的一部分 | 类型检查是**额外步骤**，不配置就没有 | CI 中必须阻断 |
| 依赖锁定 | Maven 没有锁文件，靠 BOM 与 `dependencyManagement` 固定版本 | 必须提交锁文件，`uv sync --locked` | 看到只有 `requirements.txt` 且没有版本号，就是不可复现的构建 |
| 依赖冲突 | 运行时 `NoSuchMethodError` | 多在解析期失败；**C 扩展的 ABI、CUDA 版本不匹配**会在运行时报错 | GPU 依赖的版本组合要写进团队基线 |
| 原生依赖与平台 | 很少 | 二进制 wheel 区分 Python 版本、CPU 架构（x86 / arm64）、libc（glibc / musl） | 基础镜像选 slim，慎用 alpine（[14 章 4.2](../L4-工程与部署/14-Docker与Compose.md#42-基础镜像选择)） |
| 镜像体积 | JRE 镜像约数百 MB | API 服务数百 MB；带 PyTorch + CUDA 的可达数 GB | API 与推理分镜像 |
| 启动与扩容 | JVM 启动慢、需预热 | 解释器启动快，**模型加载**慢 | 加载模型的服务要配 `startupProbe` |
| 依赖安全 | Maven Central 发布后不可修改 | PyPI 发布后可删除，新版本可能被投毒 | 冷静期 + 私服 + 扫描 |
| 规范落地 | 《Java 开发手册》+ Checkstyle / Sonar | PEP 8 + Ruff + 类型检查 | Python 的动态特性（`**kwargs` 透传、猴子补丁、隐式 `None`）更依赖评审 |

---

## 九、部署与运行时

### 9.1 镜像

生产镜像的标准做法是 **`python:3.x-slim` + uv 多阶段构建 + 非 root 运行**，依赖层与代码层分开以命中缓存，完整 Dockerfile 见 [14 章 3.3](../L4-工程与部署/14-Docker与Compose.md#33-pythonuv--slim)。要点：运行阶段与构建阶段使用同一基础镜像（虚拟环境里的解释器路径才有效）；不安装 dev 依赖；`PYTHONUNBUFFERED=1` 让日志实时输出；GPU 服务基于 CUDA 基础镜像，并固定 PyTorch 与 CUDA 的版本组合。

### 9.2 worker 数、内存与 fork

```python
# gunicorn.conf.py：Django / Flask 直接用默认 worker；FastAPI 用 Uvicorn worker 或内置 ASGI worker
import os

bind = "0.0.0.0:8000"
workers = int(os.environ.get("WEB_CONCURRENCY", "2"))  # 显式配置；cpu_count() 看到的是宿主机核数
worker_class = "uvicorn_worker.UvicornWorker"          # Gunicorn 25.1+ 也可用内置的 "asgi"
timeout = 60                                            # 异步 worker 的心跳超时（同步 worker 近似单请求超时），超时即被 master 重启
graceful_timeout = 30                                   # 收到 SIGTERM 后等待在途请求完成，需小于 K8s 的终止宽限期
max_requests = 2000                                     # 每个 worker 处理 N 个请求后重启，兜底内存缓慢增长
max_requests_jitter = 200                               # 随机抖动，避免所有 worker 同时重启
preload_app = False                                     # True 可共享只读内存，但 fork 前不得创建连接、线程与客户端

def post_fork(server, worker):
    from chat_ai.observability import init_telemetry    # OTel 的后台导出线程不是 fork 安全的，在每个 worker 内初始化
    init_telemetry()
```

- **内存 = worker 数 × 单 worker 常驻内存**。每个 worker 都会各自加载一份模型、向量索引、大词表，4 个 worker 就是 4 份。大模型与索引放进独立的推理服务，或者只在少数进程中加载
- **预加载与写时复制**：Gunicorn `--preload` 在 master 中导入应用再 fork，子进程共享只读内存页；但 CPython 的引用计数会写对象头，共享页会逐渐被复制，收益通常不如预期（可在 fork 前调用 `gc.freeze()` 缓解）。Uvicorn `--workers` 用 spawn 启动子进程，不共享内存
- **fork 安全**：fork 之前创建的数据库连接池、HTTP 客户端、gRPC channel、后台线程（OTel 导出器、Prometheus 推送）在子进程中都不可靠，一律在 worker 启动后创建
- **多进程指标**：prometheus-client 在多 worker 下要开启 multiprocess 模式（设置 `PROMETHEUS_MULTIPROC_DIR`），否则每次抓取只拿到其中一个 worker 的数据

> 🔭 **先锋视角**：Gunicorn 25 新增了 **dirty arbiters**（Beta）：为加载大模型、重计算这类阻塞操作单独维护一组常驻进程，HTTP worker 通过它调用，模型只需加载在少数进程中。对"API 服务里顺带跑一个本地 embedding 模型"的场景值得关注，成熟度以官方文档为准。

### 9.3 可观测与性能分析

| 需求 | Python 生态方案 | 说明 |
|---|---|---|
| 链路追踪 | OpenTelemetry：`opentelemetry-instrument` 零代码埋点，覆盖 FastAPI、Django、SQLAlchemy、httpx、Celery 等 | [18 章 4.3](../L4-工程与部署/18-可观测性与线上排障.md#43-自动埋点三栈零代码接入)；多 worker 时在 `post_fork` 中初始化 |
| 结构化日志 | structlog（26.x）+ contextvars 按协程隔离 traceId | [18 章 2.3](../L4-工程与部署/18-可观测性与线上排障.md#23-traceid-贯穿三栈写法) |
| 错误追踪 | Sentry SDK（2.x 稳定，3.0 处于 Beta） | 注意请求体与局部变量中的敏感信息脱敏 |
| LLM 可观测 | Logfire（Pydantic 出品，基于 OTel）、Langfuse 等 | 见 [企业级 09 章](../../企业级AI应用开发实战/09-LLMOps-可观测评测与AI网关.md) |
| 指标 | prometheus-client（多进程模式）或 OTel Metrics | — |
| 线上性能分析 | **py-spy**（`dump` 看卡在哪一行、`record` 出火焰图）；3.15 内置采样分析器 `profiling.sampling`；内存用 `tracemalloc`、memray | [13 章 7.3](../L4-工程与部署/13-Linux与排障命令.md#73-python) |

---

## 十、与 Java 主站协作

### 10.1 典型分工与调用链

最常见的企业形态是"**Java 业务主站 + Python AI 服务**"：Java 管用户、权限、订单、计费，Python 提供对话、Agent、RAG 与文档处理（组合方式见 [02 章 11.2](./02-Java企业级生态与研发流程.md#112-常见组合)）。一次 AI 对话的跨语言调用链：

```mermaid
sequenceDiagram
    participant FE as 前端
    participant GW as 网关
    participant J as Java 主站
    participant P as Python AI 服务
    participant M as 模型 / 推理服务
    FE->>GW: POST /chat（用户 Token）
    GW->>J: 校验身份，附带 traceparent
    J->>J: 权限检查、额度预占（短事务）
    J->>P: 内部调用：服务间凭证 + 用户上下文 + 剩余超时预算
    P->>P: 校验内部凭证，构造 Agent
    P->>J: 工具调用：查订单（携带同一用户上下文）
    J-->>P: 只返回该用户有权访问的数据
    P->>M: 流式调用模型
    M-->>P: token 流
    P-->>J: SSE 流 + 最终用量
    J-->>FE: SSE 透传
    J->>J: 按实际用量结算额度
```

关键原则：**Python 服务不自行判断"用户是谁、能看什么"**，身份由网关或主站确认后以可验证的形式传下来（签名的内部 JWT 或 mTLS + 受信头部），工具调用回到 Java 时仍以该用户的权限执行。计费以主站为准，Python 只上报用量。

### 10.2 通信、契约与类型共享

| 关注点 | 做法 | Python 侧实现 |
|---|---|---|
| 同步调用 | **REST + OpenAPI**（默认）；内部高频、强类型、流式用 gRPC | FastAPI 自动导出 OpenAPI；gRPC 用 grpcio + grpcio-tools（或 buf）生成代码 |
| 契约与类型共享 | **契约优先**：OpenAPI / proto 文件放在独立仓库或主站仓库，双方生成代码 | Java 侧用 openapi-generator 生成 Python 服务的客户端；Python 侧用 openapi-python-client 或 datamodel-code-generator 由主站的 OpenAPI 生成客户端与 Pydantic 模型；CI 中用 oasdiff 等工具检查破坏性变更 |
| 异步消息 | 消息队列 + 明确的消息 schema（JSON Schema / Avro / proto） | Celery 消息格式与 Java 不通用，**跨语言不要用 Celery 协议**，用原生 Kafka / RabbitMQ / RocketMQ 消息 |
| 鉴权透传 | 内部 JWT（网关签发、短有效期）或 mTLS | PyJWT / Authlib 校验签名、受众与过期时间（[07 章](../L2-核心能力/07-认证授权与Web安全.md)） |
| 错误模型 | 统一 RFC 9457（`application/problem+json`） | 全局异常处理器统一输出（[04 章第三节](../L2-核心能力/04-API设计.md#三统一错误模型)） |
| 超时预算 | 上游把剩余时间传下来，下游据此设置超时 | [01 章 7.2](./01-网络与HTTP-服务端视角.md#72-用剩余预算代替固定超时) |
| 可观测 | W3C `traceparent` 贯穿，两侧日志字段统一（traceId、userId、tenantId） | OTel 自动埋点会自动提取与注入 |
| 数据类型 | 金额用整数分或十进制字符串，时间统一 UTC 的 ISO 8601，长整型 ID 以字符串传给前端 | Pydantic 的 `Decimal`、带时区的 `datetime` |

TS 补充：前端或 BFF 可以用 openapi-typescript 等工具从同一份 OpenAPI 生成类型，三端共享一个契约。

### 10.3 何时整个后端都用 Python

| 适合全 Python | 不适合 |
|---|---|
| AI 原生产品，核心价值在模型、Agent、RAG，业务逻辑相对简单 | 交易、支付、库存等高并发强一致的核心系统，团队有成熟的 Java 能力 |
| 团队主力是 Python / 数据背景，规模较小 | 需要深度依赖 Java 生态的中间件能力（Seata、ShardingSphere、Dubbo 等），Python 客户端缺失或薄弱 |
| 内部平台、数据平台、运营后台（Django 的 Admin 与 ORM 很高效） | 已有大规模 Java 存量与规范体系 |

与 [02 章 11.1](./02-Java企业级生态与研发流程.md#111-选型) 的结论一致：**团队已有主力栈是第一判断条件**。选全 Python 时，要用工程化手段补齐动态语言在大型协作中的短板：严格类型检查、模块边界约束、契约测试与较高的测试覆盖。

---

## 十一、读懂 Python 项目的速查

### 11.1 与 TS 对照的最小语法

| 语法 | 示例 | 对照 TS / 说明 |
|---|---|---|
| 类型注解 | `def get(uid: int, tags: list[str] \| None = None) -> User:` | 同 TS 注解，但**运行时不强制**；只有 Pydantic、FastAPI 等库会读取并校验 |
| `dataclass` | `@dataclass(frozen=True, slots=True) class Usage: input: int; output: int` | 类似带构造器的 class，自动生成 `__init__` / `__eq__`；不做类型校验 |
| Pydantic 模型 | `class ChatIn(BaseModel): message: str = Field(max_length=4000)` | 类似 zod schema + 推导类型，运行时校验 |
| `TypedDict` / `Protocol` | `class Msg(TypedDict): role: str` | 结构化类型，类似 TS 的 interface |
| `Literal` | `role: Literal["user", "assistant"]` | 字面量联合类型 |
| 装饰器 | `@router.post("/chat")`、`@lru_cache`、`@app.task` | 函数包装器，**在模块导入时执行**，常用于注册路由与任务 |
| 上下文管理器 | `with open(p) as f:`、`async with session.begin():` | 类似 `try/finally` 或 TS 的 `using`，保证资源释放 |
| `async` / `await` | `a, b = await asyncio.gather(f(), g())` | 类似 `Promise.all`；**忘记 `await` 时协程根本不会执行**（TS 中的 Promise 仍会执行） |
| 生成器 | `def stream(): yield chunk`；`async for x in agen:` | 类似 generator；FastAPI 的 `yield` 依赖、流式响应都基于它 |
| `*args` / `**kwargs` | `def call(*args, **kwargs): return f(*args, **kwargs)` | 类似 rest / spread；透传会掩盖参数名拼错 |
| 默认参数 | `def f(items=[])` | **默认值只在定义时创建一次**，所有调用共享同一个列表 |
| 真值判断 | `if not items:` | 空列表、空字典、`0`、`""`、`None` 都为假；与 JS 不同，`[]` 为假 |
| 模式匹配 | `match event: case {"type": "delta", "text": t}: ...` | 3.10+ 结构化模式匹配，类似可辨识联合的 switch |
| 包与模块 | `__init__.py`、`from .service import X` | 类似 `index.ts` 与相对导入 |

### 11.2 阅读顺序

拿到一个陌生的 Python 后端项目（包括 AI 刚生成的），按这个顺序读：

1. **`pyproject.toml` 与锁文件**：Python 版本、框架、ORM、任务队列、AI 框架——依赖列表就是技术栈清单；没有锁文件本身就是一个发现
2. **启动方式**：Dockerfile 的 `CMD`、`gunicorn.conf.py`、Procfile、K8s 的启动命令——看用哪个服务器、几个 worker、什么 worker 类型
3. **应用入口与配置**：FastAPI 的 `create_app()` / `lifespan`、`Settings` 类；Django 的 `settings.py`、`urls.py`、`INSTALLED_APPS`
4. **横切逻辑**：中间件、异常处理器、鉴权依赖（`Depends(get_current_user)`）或 DRF 权限类——它们决定每个请求的行为
5. **一条主链路**：挑一个核心接口，从路由 → service → repository / ORM → 迁移脚本中的表结构完整走一遍，关注事务边界、外部调用与超时
6. **隐藏入口**：Celery 任务与 beat 调度、Django 的 management command 与 **signals**（模型保存时自动触发的逻辑）、`lifespan` 中启动的后台任务、`asyncio.create_task` 的调用点——它们不经过路由，最容易被忽略
7. **测试**：`conftest.py` 中的 fixture 与依赖覆盖，看测试是否使用真实数据库

本地运行后，FastAPI 的 `/docs` 能快速列出全部接口；`uv tree` 看依赖关系；Django 项目可以用 django-extensions 的 `show_urls` 列出路由。

---

## 十二、AI 代码审查清单

### 12.1 异步与并发

- [ ] `async def` 中没有同步阻塞调用：`requests`、`time.sleep`、同步数据库驱动与 `Session`、同步模型 SDK 客户端、大文件同步读写、CPU 密集计算（Ruff 的 `ASYNC` 规则可辅助发现）
- [ ] 没有忘记 `await` 的协程；`asyncio.create_task` 创建的任务保存了引用并处理了异常，没有"发出去就不管"
- [ ] 计费、入库、向量化等重要工作没有放进 `BackgroundTasks` 或 `create_task`，而是进入持久化队列，有重试与幂等
- [ ] 进程内的锁、缓存、计数器没有被当作跨 worker、跨副本共享的状态（[09 章 2.3](../L2-核心能力/09-并发与可靠性.md#23-python-asyncio同样的问题外加阻塞调用)）
- [ ] 依赖 `fork` 继承全局变量的 `multiprocessing` 代码已适配 3.14 起的 `forkserver` 默认值

### 12.2 资源生命周期与外部调用

- [ ] SQLAlchemy `Session` / `AsyncSession` 每请求或每任务创建，不是模块级全局对象；`Engine`、HTTP 客户端、模型 SDK 客户端是进程级单例，在 `lifespan` 中创建与关闭
- [ ] 所有外部调用都有按调用链预算设置的显式超时：`requests` 默认不超时；httpx 默认 5 秒（对 LLM 流式往往过短，AI 常直接改成 `timeout=None`）；OpenAI SDK 默认超时 10 分钟（[01 章 7.3](./01-网络与HTTP-服务端视角.md#73-llm-长请求的超时陷阱)）
- [ ] 函数与类属性没有使用可变默认值（`def f(items=[])`、`def f(cfg={})`）；dataclass 的列表字段用 `field(default_factory=list)`
- [ ] fork 之前没有创建连接池、线程、gRPC channel、OTel 导出器，使用 `--preload` 时尤其注意
- [ ] 连接池总量按"副本数 × worker 数 × 每池上限 + Celery 进程"核算，不超过数据库 `max_connections`

### 12.3 数据与安全

- [ ] 🔴 SQL 使用参数绑定：没有用 f-string、`%`、`.format()` 拼接进 `text()`、`cursor.execute()`、Django 的 `raw()` / `extra()`；动态排序列与表名经过白名单
- [ ] 🔴 不对不可信数据使用 `pickle.loads`、`yaml.load`（非 `safe_load`）、`eval` / `exec`；`torch.load` 没有为"加载成功"改回 `weights_only=False`；Celery 没有启用 pickle 序列化（[07 章 8.4](../L2-核心能力/07-认证授权与Web安全.md#84-反序列化与-webhook)）
- [ ] 🔴 请求体通过 Pydantic 模型、DRF Serializer 或 Ninja Schema 校验，不接收裸 `dict` 后直接写库；用户身份、租户、价格从服务端上下文获取，资源操作前检查归属
- [ ] 🔴 跨服务调用中，Python 服务校验内部凭证的签名与有效期，不信任请求头里未经验证的 `user_id`
- [ ] 🔴 密钥不在代码、仓库、镜像中；`.env` 不入库；配置中的密钥字段使用 `SecretStr`，日志与异常信息不输出配置对象
- [ ] 🔴 Django 生产环境 `DEBUG=False`、`SECRET_KEY` 来自外部、`ALLOWED_HOSTS` 明确；Admin 与 FastAPI `/docs` 不暴露在公网
- [ ] 🔴 `subprocess` 调用不使用 `shell=True` 拼接外部输入
- [ ] 🔴 自动生成的迁移脚本经过人工审查，没有把列重命名生成为"删列 + 加列"等会丢数据的操作
- [ ] 使用 Pydantic v2 写法（`model_validate`、`model_dump`、`field_validator`、`model_config`），没有 v1 遗留 API

### 12.4 依赖与工程化

- [ ] 锁文件（`uv.lock` 或 `poetry.lock`）已提交，CI 与镜像构建使用 `uv sync --locked`；没有不带版本约束的 `requirements.txt`
- [ ] 私有源配置不会引入依赖混淆：内部包固定到私服，没有用 pip `--extra-index-url` 混合公网源
- [ ] 新增依赖检查了维护状态（如 arq、uWSGI 处于维护模式）、许可证、目标平台是否有 wheel；依赖扫描（`uv audit` / pip-audit）进入 CI
- [ ] FastAPI 等 0.x 依赖的版本范围收紧，升级时阅读了 release notes
- [ ] Ruff、类型检查、pytest 在 CI 中阻断合并；没有大面积的 `Any`、`# type: ignore`、`# noqa`
- [ ] 业务模块之间的依赖方向受 import-linter 等工具约束，ORM 模型不直接作为接口返回值

### 12.5 部署与运行

- [ ] worker 数通过环境变量显式配置，没有使用 `cpu_count() * 2 + 1`；"worker 数 × 单 worker 内存（含模型与索引）"在容器内存限额之内
- [ ] 设置了 `max_requests`（或 Uvicorn 的 `--limit-max-requests`），Celery 设置了 `worker_max_tasks_per_child` 与任务时间限制
- [ ] Celery：需要可靠执行的任务开启 `acks_late` 且幂等；长任务 `worker_prefetch_multiplier=1`；Redis broker 的 `visibility_timeout` 大于最长任务；beat 只有一个副本
- [ ] 多 worker 下 Prometheus 指标使用 multiprocess 模式，OTel 在 worker 启动后初始化
- [ ] 镜像不含 dev 依赖与构建工具，以非 root 运行；API 服务镜像没有引入不需要的 PyTorch / CUDA

---

## 本章小结

- Python 是 AI 与数据的"母语"，在国内企业中多承担 AI 服务、数据与内部平台；新项目基线 **Python 3.14**，3.15 已发布但生态适配需要时间，3.10 已 EOL
- CPython 的 GIL 决定了"**asyncio 处理 IO + 多进程利用多核**"的部署形态；free-threaded 与 JIT 仍是可选与实验阶段。连接池、内存、指标都要**按进程**核算
- Web 框架：**FastAPI**（AI 服务首选，0.x 版本要锁定）、**Django**（全家桶与 Admin，6.1；5.2 LTS；2028 年起年份版本号）、Flask（存量）；服务器用 Uvicorn 或 Gunicorn（已内置 ASGI worker），uWSGI 进入维护模式
- 数据访问以 **SQLAlchemy 2.x + Alembic** 为主（2.1 起异步需 `sqlalchemy[asyncio]`）；session 每请求一个、引擎进程级单例、事务边界显式写出；自动生成的迁移必须人工审查
- **Pydantic v2** 是生态的运行时类型系统，pydantic-settings 承担配置校验；`Depends` 承担大部分依赖注入
- 任务队列首选 **Celery**（逐项调整默认值）或更轻的 Dramatiq / Taskiq；arq 仅维护模式；`BackgroundTasks` 不是队列
- 工程化以 **uv + pyproject.toml + uv.lock** 为核心，Ruff 负责 Lint 与格式化，mypy / Pyright 负责类型检查（ty Beta、Pyrefly 1.x 是新选择）；私服防依赖混淆，冷静期与扫描防投毒
- 与 Java 主站协作：契约优先生成客户端、身份以可验证凭证透传、计费以主站为准、`traceparent` 贯穿、跨语言消息不用 Celery 协议

## 练习

1. 让 AI 生成一个"知识库文档入库"服务：FastAPI 接口登记文档元数据，Celery worker 完成解析、切片、向量化并写入 pgvector。按第十二节清单逐条评审，重点检查异步阻塞、session 生命周期、Celery 默认值、连接池总量与入库幂等，列出问题并按严重度排序
2. 用 uv 初始化一个项目：配置公司私服（可用本地 devpi 模拟）为默认源、开启 7 天冷静期、按 7.2 节配置 Ruff 与 mypy。在私服发布一个名为 `corp-utils` 的内部包，再在另一个源放一个同名的高版本包，分别用 `pip install --extra-index-url` 与 `uv lock` 解析，观察两者选中了哪个版本
3. 在 FastAPI 中写两个等价接口：一个在 `async def` 里调用同步模型 SDK，一个使用异步客户端。用 k6 或 Locust 以 50 并发压测（模型接口用延迟 5 秒的 mock 服务代替），对比吞吐与健康检查延迟，并用 `py-spy dump` 找到阻塞事件循环的那一行
4. 为"Java 主站 + Python AI 服务"写一份 ADR（[10 章 8.3](../L3-架构与分布式/10-架构模式.md#83-adr-模板与示例)）：同步调用用 REST 还是 gRPC、契约放在哪里、如何生成双方客户端、用户身份如何透传与校验、超时预算与 SSE 透传如何处理、用量如何回传计费，写清备选方案与取舍理由
5. 阅读 Dify 的 `api/` 目录（Flask + Gunicorn + Celery），按 11.2 节的顺序画出一条对话请求的处理链路，列出所有不经过路由的入口（Celery 任务、定时任务、命令行），并检查它的 Gunicorn 与 Celery 配置分别如何处理了 9.2 节与 5.2 节提到的问题
