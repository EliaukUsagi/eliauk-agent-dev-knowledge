# 04 API 设计

> 本章目标：能为一个 AI 应用**选对 API 风格**，设计出语义正确的 REST 资源、**统一的错误模型**、可扩展的**分页**与**版本策略**；掌握**幂等键**与**长任务 API** 的实现流程；了解 Java / Python 生态中全局异常处理、参数校验、OpenAPI 文档与代码生成、gRPC、API 网关的企业做法，并能在 review 中识别 AI 生成接口的常见缺陷。
>
> 版本基线（2026 年 11 月核实）：
> - **规范**：HTTP 语义以 RFC 9110 为准；错误模型采用 **RFC 9457**（Problem Details，取代 RFC 7807）；**OpenAPI 3.2**（3.2.0 于 2025-09 发布，2026-09 发布 3.2.1 补丁版；SpringDoc、FastAPI 默认仍生成 3.1）；QUERY 方法已发布为 **RFC 10008**（2026-06）；`Deprecation` 头为 RFC 9745，`Sunset` 头为 RFC 8594
> - **草案**：**`Idempotency-Key` 头（draft -08，2026-10）与 `RateLimit` 头（draft -11，2026-05）仍是 IETF 草案**，业界已广泛采用，细节以最终标准为准
> - **框架**：Spring Boot 4.1 / Spring Framework 7（内置 `ProblemDetail` 与 API 版本化，Jakarta Validation 3.1 + Hibernate Validator 9）、SpringDoc 3.x；FastAPI 0.162 + Pydantic 2.14、DRF / Django Ninja；各框架版本详见 [02 章](../L1-认知切换/02-Java企业级生态与研发流程.md) 与 [03 章](../L1-认知切换/03-Python企业级生态与工程化.md)
>
> 边界：SSE 协议与服务端实现见 [01 章](../L1-认知切换/01-网络与HTTP-服务端视角.md)，AI 流式事件模型见 [企业级 04](../../企业级AI应用开发实战/04-AI交互层-流式协议与生成式UI.md)；限流算法见 [06 章](./06-缓存与Redis.md)；鉴权见 [07 章](./07-认证授权与Web安全.md)；队列与投递语义见 [08 章](./08-异步任务与消息队列.md)；网关在架构中的位置见 [10 章 4.1](../L3-架构与分布式/10-架构模式.md#41-api-网关与-bff)；契约测试见 [19 章](../L4-工程与部署/19-测试策略.md)。

---

## 一、API 风格选型

### 1.1 五种风格对比

| 维度 | REST | gRPC | GraphQL | tRPC | JSON-RPC 2.0 |
|---|---|---|---|---|---|
| 抽象 | 资源 + HTTP 方法 | 服务 + 方法（Protobuf 定义） | 单端点 + 查询语言 | TS 函数直接调用 | 方法名 + 参数 |
| 契约 | OpenAPI（可选） | `.proto`（强制） | Schema（强制） | TS 类型本身 | 无标准 schema |
| 传输 | HTTP/1.1、2、3 | HTTP/2，二进制 | 通常 HTTP POST | HTTP | 任意（HTTP、stdio、WebSocket） |
| 浏览器直连 | ✅ | ⚠️ 需 gRPC-Web 或 Connect | ✅ | ✅ | ✅ |
| HTTP 缓存 | ✅ GET 天然可缓存 | ❌ | ❌ 需专门方案 | ⚠️ 有限 | ❌ |
| 流式 | SSE / 分块 | ✅ 原生双向流 | Subscription | ✅ 订阅 | 取决于传输 |
| 跨语言 | ✅ 最好 | ✅ 代码生成 | ✅ | ❌ **仅 TS** | ✅ |
| 学习与调试成本 | 低（curl 即可） | 中（需工具） | 中高（N+1、复杂度限制、权限） | 低 | 低 |

> 📖 **术语**：**Protobuf**（Protocol Buffers）是 Google 的二进制序列化格式，用 `.proto` 文件声明消息结构，再生成各语言代码。**Connect** 是兼容 gRPC 协议、同时支持浏览器直接调用的 RPC 框架。**Dubbo** 是国内 Java 团队常用的 RPC 框架，3.x 的 Triple 协议兼容 gRPC。

### 1.2 按场景选

| 场景 | 推荐 | 理由 |
|---|---|---|
| **对外开放 API、前后端分离** | REST + OpenAPI | 生态最广，任何语言都能调用；可以生成 SDK 和文档；HTTP 缓存、网关、限流都现成 |
| **内部服务间** | REST（默认）或 gRPC / Dubbo | 内部高频、强类型、流式调用用 gRPC（如业务服务调推理、embedding、重排服务）；国内 Java 微服务存量多为 OpenFeign 或 Dubbo |
| 多端聚合、字段需求差异大 | GraphQL 或 BFF | GraphQL 要额外处理查询复杂度、N+1、字段级权限；团队没有经验时，BFF + REST 更稳 |
| 协议层 / 工具调用 | JSON-RPC 2.0 | MCP、LSP 都基于它；业务 API 很少直接用 |
| TS 补充：前后端同仓的 Next.js / Nuxt 全栈 | tRPC 或 REST + 共享 schema | 只服务自家 TS 前端；要开放给 Java / Python 服务、移动端或第三方时就要补 REST |

> 🎯 **落地要点**：AI 应用的典型组合是：**对外 REST + OpenAPI，流式输出用 SSE，内部重计算服务（推理、embedding、重排）可用 gRPC，Agent 工具层用 MCP**（JSON-RPC，见 [企业级 05](../../企业级AI应用开发实战/05-MCP与Agent互操作协议.md)）。不要为了"技术先进"在一个小团队里同时引入 GraphQL 和 gRPC。Java 主站与 Python AI 服务之间的调用方式见 [02 章 11.3](../L1-认知切换/02-Java企业级生态与研发流程.md#113-服务间通信)。

### 1.3 gRPC 生态与要点

| 关注点 | Java 生态 | Python 生态 | 选型提示 |
|---|---|---|---|
| 框架 | grpc-java；**Spring gRPC**（1.x，Boot 4.1 起纳入依赖管理与自动配置，`spring.grpc.*`）；国内存量多为 **Dubbo 3**（Triple 协议兼容 gRPC） | grpcio（含 `grpc.aio` 异步 API） | Spring 项目优先 Spring gRPC，配置、可观测、安全与 Boot 一致；已有 Dubbo 体系的继续用 Dubbo |
| 代码生成 | protoc + Maven / Gradle 插件 | grpcio-tools | `.proto` 放独立契约仓库或 monorepo 公共目录，用 **buf** 做 lint 与破坏性变更检查 |
| 超时 | 每次调用设置 deadline（`withDeadlineAfter`） | 每次调用传 `timeout=` | **gRPC 默认没有超时**；deadline 要沿调用链传递（[09 章 3.3](./09-并发与可靠性.md#33-deadline-传播)） |
| 负载均衡 | 客户端负载均衡或服务网格 | 同左 | HTTP/2 长连接让 L4 负载均衡（包括 K8s 普通 Service）只在建连时分配，流量会压在少数实例上；用 headless Service + 客户端 `round_robin`，或 L7 代理 / 服务网格 |
| 错误 | 状态码 + `google.rpc.Status` 详情 | 同左 | 业务错误码放进 `ErrorInfo` 等详情；只对 `UNAVAILABLE` 这类明确可重试的状态码重试 |
| 进程模型 | — | channel 不能跨 fork 复用，在 worker 启动后创建（[03 章 9.2](../L1-认知切换/03-Python企业级生态与工程化.md#92-worker-数内存与-fork)） | — |

`.proto` 的兼容规则与 REST 的字段规则同理：**字段编号一旦发布不能改、不能复用**，删除字段时用 `reserved` 占住编号；新增字段只能是可选的。

---

## 二、REST 资源建模

### 2.1 资源与 URL

REST 的核心是**把业务对象建模为资源**，用 HTTP 方法表达对资源的操作。

| 规则 | 正例 | 反例 |
|---|---|---|
| 名词复数表示集合 | `GET /conversations` | `GET /getConversationList` |
| 用 ID 定位单个资源 | `GET /conversations/{id}` | `GET /conversation?id=1` |
| 子资源表达从属关系，嵌套不超过两层 | `POST /conversations/{id}/messages` | `/tenants/{t}/users/{u}/conversations/{c}/messages/{m}` |
| 过滤、排序、分页用查询参数 | `GET /messages?role=user&limit=20` | `GET /messages/role/user/page/2` |
| 动词放进方法，而不是路径 | `DELETE /files/{id}` | `POST /files/{id}/delete` |
| 非 CRUD 动作建模为子资源或自定义方法 | `POST /tasks/{id}/cancel`、`POST /tasks/{id}:cancel` | `POST /cancelTask` |

非 CRUD 动作（取消任务、重新生成回答、发布文档）没有完美的 REST 表达，团队统一一种写法即可。`:cancel` 是 Google API 设计指南（AIP）中的"自定义方法"风格。国内不少 Java 项目习惯"全部 `POST` + 动词路径"（`/order/create`、`/order/query`），存量项目保持一致即可，新接口按资源风格设计。

> ⚠️ **注意**：URL 里的 ID 只是**定位**，不是**授权**。AI 生成的 `GET /conversations/{id}` 经常直接 `findById(id)` / `selectById(id)` 返回，任何登录用户换个 ID 就能读别人的对话（IDOR，越权访问）。查询必须带上当前用户或租户条件，详见 [07 章 5.2](./07-认证授权与Web安全.md#52-越权idor--bola)。

### 2.2 方法语义：安全性与幂等性

> 📖 **术语**：**安全（safe）**指请求不改变服务器状态；**幂等（idempotent）**指同一请求执行一次和执行多次，服务器最终状态相同（响应可以不同）。

| 方法 | 语义 | 安全 | 幂等 | 典型用法 |
|---|---|---|---|---|
| `GET` / `HEAD` | 读取 | ✅ | ✅ | 查询资源 |
| `QUERY`（RFC 10008） | 带请求体的查询 | ✅ | ✅ | 复杂检索条件放 body；框架、代理、浏览器支持仍在跟进 |
| `PUT` | 整体替换 | ❌ | ✅ | 已知 ID 的创建或全量更新 |
| `DELETE` | 删除 | ❌ | ✅ | 第二次删除返回 404 或 204 都可以，状态不变 |
| `PATCH` | 部分更新 | ❌ | ❌（取决于实现） | `{"title": "新标题"}` 是幂等的，`{"op": "increment"}` 不是 |
| `POST` | 创建 / 执行动作 | ❌ | ❌ | 发消息、创建任务、扣费，**需要幂等键**（第七节） |

幂等性决定了**谁可以安全重试**：网关、HTTP 客户端库、浏览器在超时后会自动重试幂等请求，对 `POST` 则不会（或不应该）。

> ⚠️ **注意**：**`GET` 绝不能有副作用**。浏览器预取、爬虫、链接预览、CDN 都会主动发 `GET`。AI 偶尔会写出 `GET /api/tasks/{id}/retry` 或 `GET /unsubscribe?token=...` 直接执行动作，一次链接预览就触发了重试或退订。

### 2.3 状态码选用

| 状态码 | 何时用 | 常见错用 |
|---|---|---|
| `200 OK` | 成功并返回内容 | 业务失败也返回 200 |
| `201 Created` | 创建成功，配合 `Location` 头 | 创建返回 200（不算错，但丢失语义） |
| `202 Accepted` | 已受理，异步处理中（第九节） | 同步阻塞几十秒再返回 200 |
| `204 No Content` | 成功且无响应体（删除） | 204 还带了 body |
| `400 Bad Request` | 请求格式错误：JSON 解析失败、缺必填字段 | — |
| `401 Unauthorized` | **未认证**：没登录、token 过期 | 和 403 混用 |
| `403 Forbidden` | **已认证但无权限** | — |
| `404 Not Found` | 资源不存在，**或不想暴露其存在**（无权访问的资源也可返回 404） | — |
| `409 Conflict` | 状态冲突：重复创建、版本冲突、任务已在运行 | 用 400 笼统表示 |
| `422 Unprocessable Content` | 格式正确但语义校验失败 | — |
| `429 Too Many Requests` | 限流或配额耗尽（第十节） | 用 500 或 403 |
| `500` | 服务端未预期错误 | 把业务错误抛成 500 |
| `502` / `503` / `504` | 上游错误 / 服务不可用 / 上游超时 | 调 LLM 超时返回 500，客户端无法判断能否重试 |

400 与 422 的划分各生态默认不同：**Spring 的参数校验失败默认返回 400**，DRF 也是 400，**FastAPI 默认返回 422**。Java 主站与 Python AI 服务并存时要在团队规范里统一，并在错误体中给出字段级详情。

### 2.4 "全部 200 + code 字段"的利弊

国内很多 Java 项目所有响应都返回 HTTP 200，用统一包装类 `Result<T>`（`{"code": ..., "msg": ..., "data": ...}`）表达成败，常配合 `ResponseBodyAdvice` 自动包装。

| | 优点 | 代价 |
|---|---|---|
| 前端 | 统一拦截器处理，`fetch` 不会进 catch | 必须解析 body 才知道成败 |
| 网关 / 监控 | — | **5xx 错误率、SLO 告警全部失效**，错误被"藏"进 200 |
| 重试与缓存 | — | 代理、CDN、客户端库无法据状态码判断是否重试，甚至**把错误响应缓存下来** |
| 生态 | — | OpenAPI 生成的 SDK、APM 工具、AI 网关都按状态码工作 |

> 🎯 **落地要点**：推荐**HTTP 状态码表达错误大类，body 中的业务错误码表达细分原因**（如 `429` + `QUOTA_EXCEEDED`）。存量项目已经全 200 时不必硬改，但至少保证**真正的服务端异常返回 5xx**，否则监控和告警是瞎的。用 `ResponseBodyAdvice` 统一包装时，要排除 `String`、文件下载、SSE 流和 Actuator 端点，AI 生成的包装器常把它们一起包坏。

---

## 三、统一错误模型

### 3.1 RFC 9457 Problem Details

RFC 9457 定义了标准错误响应格式，媒体类型为 `application/problem+json`：

```json
{
  "type": "https://api.example.com/problems/quota-exceeded",
  "title": "Quota exceeded",
  "status": 429,
  "detail": "本月 token 额度已用完，将于 12 月 1 日重置。",
  "instance": "/v1/conversations/c_01J.../messages",
  "code": "QUOTA_EXCEEDED",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": [{ "field": "model", "message": "当前套餐不支持该模型" }]
}
```

| 字段 | 含义 |
|---|---|
| `type` | 问题类型的 URI，**机器识别的主键**，可指向说明文档 |
| `title` | 该类型的简短概括，同一 `type` 下固定不变 |
| `status` | HTTP 状态码（冗余一份，便于日志和转发后识别） |
| `detail` | 本次出错的具体说明，面向人 |
| `instance` | 本次出错的具体位置 |
| 扩展字段 | 规范允许自定义，如 `code`、`traceId`、`errors` |

Spring Framework 6 起内置 `ProblemDetail` 类型；FastAPI 没有内置实现，用异常处理器自行输出即可。没有理由再自创一套错误格式。

### 3.2 业务错误码设计

- **用稳定的字符串码**（`QUOTA_EXCEEDED`、`CONVERSATION_NOT_FOUND`），比 `40001` 这类数字码可读、可搜索，不会冲突。《Java 开发手册》的错误码规约同样采用字符串：5 位，首字母表示来源（`A` 用户端、`B` 当前系统、`C` 第三方服务），如 `A0400`；已采用该规约的团队沿用即可，关键是**不按 HTTP 状态码硬编码含义**
- **错误码是 API 契约的一部分**：写进 OpenAPI 文档，发布后不改含义，只能新增
- **按"客户端能做什么"区分**：可重试（`UPSTREAM_TIMEOUT`）、需用户操作（`QUOTA_EXCEEDED`）、需修改请求（`VALIDATION_FAILED`）、不可恢复（`CONTENT_BLOCKED`）
- AI 场景常见错误码：`MODEL_UNAVAILABLE`、`CONTEXT_TOO_LONG`、`CONTENT_FILTERED`、`QUOTA_EXCEEDED`、`RATE_LIMITED`、`TOOL_EXECUTION_FAILED`

### 3.3 错误信息不泄漏内部细节

泄漏内容包括：SQL 与表结构、内网地址、依赖版本、堆栈、上游模型厂商的原始错误。正确做法是**完整信息写日志，响应只返回错误码和 `traceId`**，用户反馈问题时凭 `traceId` 查日志（[18 章](../L4-工程与部署/18-可观测性与线上排障.md)）。下面是 Spring 项目中 AI 高频的反例与企业常用的正例：

```java
// ❌ 反例：异常原文直接返回给客户端
@ExceptionHandler(Exception.class)
ResponseEntity<?> handle(Exception e) {
    return ResponseEntity.status(500).body(Map.of("error", e.getMessage()));
    // 客户端可能看到 duplicate key value violates unique constraint "users_email_key"、
    // Connection refused: 10.0.3.17:5432，或上游模型厂商的原始报错
}

// ✅ 正例：继承 ResponseEntityExceptionHandler，框架内置异常（校验失败、405、415 等）已按 ProblemDetail 输出
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(BizException.class)
    ProblemDetail handleBiz(BizException e) {                  // 业务异常的消息本来就是写给用户的
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(e.status(), e.getMessage());
        pd.setType(URI.create("https://api.example.com/problems/" + e.code().toLowerCase()));
        pd.setProperty("code", e.code());
        pd.setProperty("traceId", currentTraceId());
        return pd;
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail handleUnknown(Exception e) {
        log.error("unhandled exception", e);                    // 完整信息只进日志
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "服务内部错误");
        pd.setProperty("code", "INTERNAL_ERROR");
        pd.setProperty("traceId", currentTraceId());
        return pd;
    }
}
```

### 3.4 全局异常处理：Java 与 Python 生态

| 关注点 | Java 生态（Spring Boot 4） | Python 生态 | 选型提示 |
|---|---|---|---|
| 统一入口 | `@RestControllerAdvice` + 继承 `ResponseEntityExceptionHandler`；`spring.mvc.problemdetails.enabled` **默认为 `false`**，打开后框架自动注册一个同类处理器 | FastAPI `@app.exception_handler(...)`；DRF 配置 `REST_FRAMEWORK["EXCEPTION_HANDLER"]`；Django Ninja `api.exception_handler` | 一个服务只保留一个统一出口，不要在 Controller 里各自 `try/catch` 拼响应 |
| 校验异常 | `MethodArgumentNotValidException`（请求体）与 `HandlerMethodValidationException`（Spring 6.1 起参数上的约束）；默认 ProblemDetail 不含字段明细，需覆写处理方法补 `errors` | FastAPI 覆盖 `RequestValidationError`（默认 422 格式与全局不一致）；DRF 的 `ValidationError` 默认 400 | 字段级错误统一放进 `errors` 数组 |
| 框架层异常 | 路由不存在、方法不支持等由基类处理 | FastAPI 还要为 Starlette 的 `HTTPException` 注册处理器，否则 404 / 405 仍是 `{"detail": ...}` | — |
| 安全异常 | 过滤器链中的认证 / 授权异常**不经过** `@RestControllerAdvice`，需配置 `AuthenticationEntryPoint` 与 `AccessDeniedHandler`；方法级 `@PreAuthorize` 抛出的 `AccessDeniedException` 却会进入 Advice，兜底的 `Exception` 处理器要把它映射为 403，否则被吞成 500 | 鉴权依赖（`Depends(get_current_user)`）抛出的 `HTTPException` 走同一个处理器 | 401 / 403 的响应格式与其他错误保持一致 |
| 网关 | Spring Cloud Gateway 基于 WebFlux 时要实现 `ErrorWebExceptionHandler`，与服务内的 Advice 是两套 | — | 网关自身产生的错误（路由失败、限流）同样输出 Problem Details |

TS 补充：NestJS 用全局 `ExceptionFilter`，Fastify 用 `setErrorHandler`，结构相同。

> 🎯 **落地要点**：各生态的共同结构是 **"已知业务异常 → 映射为对应状态码和错误码；框架校验异常 → 统一格式；未知异常 → 记日志 + 通用 500"**。review 时重点看最后一个分支有没有把 `e.getMessage()` / `str(exc)` 透传出去，以及安全异常是否被兜底分支吞掉。

---

## 四、输入校验与输出 DTO

### 4.1 校验：Bean Validation 与 Pydantic

所有外部输入（body、query、path、header）都在**入口处**按 schema 校验，校验失败直接拒绝。

| 关注点 | Java 生态 | Python 生态 | 提示 |
|---|---|---|---|
| 标准与实现 | Jakarta Validation 3.1 + Hibernate Validator 9（`@NotBlank`、`@Size(max = 32000)`、`@Pattern`、`@Valid`） | Pydantic v2（`Field(min_length=1, max_length=32000)`、`Literal[...]`、`field_validator`）；Django 侧为 DRF Serializer、Ninja Schema | Pydantic 同时承担类型与校验，对前端来说相当于"zod + TS 类型" |
| 启用方式 | **需引入 `spring-boot-starter-validation`**，Web Starter 不含；请求体参数加 `@Valid` | FastAPI 按参数类型注解自动校验 | AI 生成的 Spring 代码常写了注解却没引入 Starter，约束全部不生效且不报错 |
| 嵌套与集合 | 嵌套对象字段要加 `@Valid`，集合元素用 `List<@NotBlank String>` | 嵌套模型自动递归校验 | 漏写嵌套 `@Valid` 是 Java 侧最常见的"校验形同虚设" |
| 未声明字段 | Jackson **默认忽略**未知字段（Jackson 3 默认 `FAIL_ON_UNKNOWN_PROPERTIES=false`，Boot 一向如此配置）；需要严格时设 `spring.jackson.deserialization.fail-on-unknown-properties=true` | Pydantic **默认忽略**（`extra="ignore"`）；敏感接口用 `model_config = ConfigDict(extra="forbid")` | 两边默认都不拒绝未知字段，防批量赋值的根本手段是**专用请求 DTO**（4.2 节） |
| 分组与场景 | 校验分组（`groups`）区分创建 / 更新 | 创建与更新拆成两个模型（`XxxCreate`、`XxxUpdate`） | 更新模型的字段全部可选，避免 PATCH 误清空 |

TS 补充：Node 服务或 BFF 常用 zod，同一份 schema 可在前端表单中复用。

| 校验层次 | 放在哪 | 例子 |
|---|---|---|
| 格式与边界 | 入口 schema | 类型、长度、枚举、数组上限、请求体大小 |
| 业务规则 | Service 层 | 余额是否足够、对话是否属于当前用户、模型是否在套餐内 |
| 数据完整性 | 数据库约束 | 唯一索引、外键、`CHECK`（[05 章](./05-数据库与数据建模.md)） |

> ⚠️ **注意**：AI 应用的输入特别需要**长度上限**：prompt 长度、附件数量、上传文件大小、批量 embedding 的条数。没有上限的接口就是"无界消耗"攻击入口（OWASP LLM Top 10 的 LLM10），一个请求就能烧掉大量 token。请求体总大小还要在网关或反向代理层限制。

### 4.2 输出 DTO 与实体分离

**AI 最常见的反例之一：直接把 ORM 实体返回给前端，或直接把请求体合并进实体。**

| 问题 | Java 生态中的典型写法 | Python 生态中的典型写法 | 后果 |
|---|---|---|---|
| **过度暴露** | Controller 直接返回 JPA 实体 / MyBatis-Plus 的 DO | FastAPI 不声明 `response_model` 直接返回 ORM 对象；DRF `ModelSerializer` 写 `fields = "__all__"` | `passwordHash`、`tenantId`、内部成本、`deletedAt` 全部返回；JPA 实体还可能触发懒加载与循环引用 |
| **批量赋值**（mass assignment） | `@RequestBody` 直接绑定实体后 `save()` / `updateById()` | `User(**body.model_dump())`、循环 `setattr(user, k, v)` | 客户端传 `{"role":"admin","credits":999999}` 就提权了 |

正确做法：

- **入参**：专用请求 DTO（Java `record`、Pydantic 模型）只声明允许客户端修改的字段，`userId`、`tenantId`、`role`、价格一律从服务端上下文取
- **出参**：显式映射到响应 DTO。Java 用 MapStruct 或手写映射（DTO / VO 的分层约定见 [02 章 6.2](../L1-认知切换/02-Java企业级生态与研发流程.md#62-多模块工程结构)）；FastAPI 用 `response_model` 或返回类型注解自动裁剪；DRF 显式列出 `fields`
- 实体加字段时，DTO 不加就不会泄漏，这是**默认安全**；反过来靠 `@JsonIgnore` 逐个屏蔽敏感字段属于"默认不安全"，新增字段时很容易漏

### 4.3 JSON 序列化的跨端细节

| 问题 | 规则 | 原因与生态做法 |
|---|---|---|
| 64 位整数 ID | **序列化为字符串** | JS `Number` 安全整数上限是 2^53−1，雪花 ID 超出后精度丢失。MyBatis-Plus 默认主键策略 `ASSIGN_ID` 生成的就是 19 位雪花 ID，Java 侧用 `ToStringSerializer` 或全局把 `Long` 序列化为字符串；Python 返回 `str` |
| 时间 | ISO 8601 带时区，统一 UTC：`2026-11-10T08:00:00Z` | 避免服务端本地时区泄漏进数据；Jackson 3 默认已输出 ISO 字符串而非时间戳 |
| 金额 | 整数分或十进制字符串 `"12.30"` | 浮点误差；Java 用 `BigDecimal`，Python 用 `Decimal` |
| 命名风格 | 全项目统一 camelCase 或 snake_case | Python 默认 snake_case、前端常要 camelCase：Pydantic 用 `alias_generator=to_camel` 转换，Java 用 Jackson 的 `PropertyNamingStrategies`，不要混用 |
| `null` 与缺省 | PATCH 中"字段缺省"表示不改，"显式 `null`"表示清空 | AI 常混淆，导致 PATCH 一个字段把其他字段清空；Pydantic 用 `model_dump(exclude_unset=True)` 区分 |

---

## 五、分页、过滤、排序与字段选择

### 5.1 offset 与 cursor

| | offset 分页 | cursor（keyset）分页 |
|---|---|---|
| 请求 | `?page=5&size=20` | `?limit=20&cursor=eyJ0Ijo...` |
| SQL | `LIMIT 20 OFFSET 80` | `WHERE (created_at, id) < ($1, $2) ORDER BY ... LIMIT 21` |
| 跳页 | ✅ | ❌ 只能上一页 / 下一页 |
| 深分页性能 | ❌ `OFFSET 100000` 要先扫过并丢弃 10 万行 | ✅ 走索引定位，与页数无关 |
| 数据变动时 | 新数据插入会导致重复或漏条 | 稳定 |
| 适合 | 后台管理表格、数据量小 | **消息列表、Feed、日志、无限滚动、对外 API** |

### 5.2 keyset 分页的正确写法

```sql
-- 对话的消息列表，按时间倒序。排序键必须唯一：created_at 可能重复，用 id 兜底
SELECT id, role, content, created_at
FROM messages
WHERE conversation_id = $1
  AND (created_at, id) < ($2, $3)          -- 上一页最后一条的 (created_at, id)
ORDER BY created_at DESC, id DESC
LIMIT 21;                                  -- 多取 1 条用于判断 hasMore
```

配套索引 `(conversation_id, created_at DESC, id DESC)`，原理见 [05 章第四节](./05-数据库与数据建模.md#四索引)；MySQL 8.0 起同样支持行构造器比较与降序索引。cursor 对客户端应是**不透明的**（base64 编码的 JSON），这样服务端可以随时改变内部排序键而不破坏契约；响应形如 `{"data": [...], "nextCursor": "eyJj...", "hasMore": true}`。

各生态的分页组件默认多为 offset 分页，并且**默认会额外执行一次 `COUNT`**：

| 生态 | 组件 | 注意 |
|---|---|---|
| Spring Data | `Pageable` + `Page`（带总数）、`Slice`（不查总数）、`ScrollPosition` / `Window`（keyset 滚动） | 大表列表用 `Slice` 或 keyset 滚动 |
| MyBatis-Plus | `Page` + 分页插件 `PaginationInnerInterceptor` | **没注册分页插件时 `selectPage` 不会分页**，直接查出全表；3.5.9 起分页插件需额外引入 `mybatis-plus-jsqlparser`；不需要总数时 `new Page<>(current, size, false)` |
| Django / DRF | `Paginator`、`PageNumberPagination`、`CursorPagination` | 对外列表优先 `CursorPagination` |
| FastAPI | 无内置，自己实现或用第三方库 | 记得限制 `limit` 上限 |

> ⚠️ **注意**：AI 生成分页时常犯三个错：只按 `created_at` 排序（同一毫秒的数据翻页时丢失或重复）；不限制 `limit` 上限（`?limit=1000000` 拖垮数据库）；每页都执行 `COUNT(*)`（大表上比查数据本身还慢）。总数确有需要时，单独接口提供或给近似值。

### 5.3 过滤、排序与字段选择

- **排序字段白名单**：`ORDER BY` 的列名不能用占位符参数化，AI 常把 `?sort=xxx` 直接拼进 SQL（MyBatis 里表现为 `ORDER BY ${sort}`），形成 SQL 注入。必须映射到白名单（`createdAt → created_at`），未知值回落到默认排序。Spring Data 的 `Sort` 会按实体属性校验，相对安全；手写 SQL 与 MyBatis 必须自己做
- **过滤条件**：简单场景用 `?status=active&model=gpt-5`；复杂查询考虑 `QUERY` 方法或 `POST /conversations/search`
- **字段选择**：`?fields=id,title,updatedAt` 减少大字段传输（如列表页不需要 `content`）；需要更灵活的字段选择时，才值得考虑 GraphQL

---

## 六、版本管理与向后兼容

### 6.1 版本策略

| 策略 | 形式 | 优点 | 缺点 | 代表 |
|---|---|---|---|---|
| **URL 路径** | `/v1/messages` | 直观、易路由、易缓存 | 大版本切换成本高 | 多数开放 API |
| 请求头 | `Api-Version: 2026-11-01` | URL 稳定，粒度细 | 调试不直观 | GitHub（`X-GitHub-Api-Version`） |
| 日期版本 + 账户锁定 | 首次调用时锁定版本，头可覆盖 | 可频繁演进而不破坏老用户 | 服务端要维护多版本转换层 | Stripe |
| 不做版本 | 只做兼容变更 | 最简单 | 需要严格的兼容纪律 | 内部 API、同仓前后端 |

框架支持：**Spring Framework 7 内置 API 版本化**，可从请求头、查询参数、媒体类型参数或路径段解析版本（Boot 中为 `spring.mvc.apiversion.*`），`@RequestMapping` 新增 `version` 属性，不必再手写版本路由；FastAPI 通常用带 `/v1` 前缀的 `APIRouter`；DRF 提供 `URLPathVersioning`、`AcceptHeaderVersioning` 等版本类。

> 🎯 **落地要点**：对外 API 用 **URL 主版本（`/v1`）+ 版本内只做兼容变更**，足以覆盖绝大多数团队。内部 API 和同仓前后端不需要版本号，靠契约检查（第八节）保证兼容。

### 6.2 兼容变更与破坏性变更

| ✅ 兼容（可在同一版本内发布） | ❌ 破坏性（需要新版本或废弃流程） |
|---|---|
| 新增可选请求字段、新增响应字段 | 删除或重命名字段 |
| 新增接口、新增可选查询参数 | 修改字段类型（数字 → 字符串）或格式 |
| 放宽校验（长度上限从 1000 到 2000） | 收紧校验、可选字段改为必填 |
| 新增错误码（客户端有兜底分支时） | **改变字段语义**（`amount` 从"元"改为"分"） |
| — | 改变默认行为（默认排序、默认分页大小） |

> ⚠️ **注意**：**新增枚举值**对前端可能是破坏性的。TS 里用穷尽 `switch` 处理 `status` 的代码，遇到新增的 `"paused"` 会落入意外分支；Java 客户端把它反序列化成枚举时，未知值默认直接报错。约定客户端必须容忍未知枚举值，并在文档中写明"该枚举可能扩展"。

### 6.3 废弃流程

1. **公告**：文档与变更日志标注废弃，给出迁移指南和下线日期
2. **响应头提示**：返回 `Deprecation`（RFC 9745，结构化字段日期，如 `Deprecation: @1793491200` 表示 2026-11-01）与 `Sunset`（RFC 8594，HTTP-date，不得早于 `Deprecation`），附 `Link: <迁移文档>; rel="deprecation"`。Spring Framework 7 的 `StandardApiVersionDeprecationHandler` 可以按版本自动输出这三个头
3. **监控存量调用**：按 API Key / 客户端统计仍在调用旧接口的用户，定向通知
4. **到期下线**：返回 `410 Gone`，而不是直接 404

---

## 七、幂等键（Idempotency-Key）

### 7.1 为什么需要

客户端发出 `POST /payments`，网络超时了。它不知道服务端是**没收到**、**处理到一半**还是**已经成功只是响应丢了**。重试可能重复扣款，不重试可能漏单。同类场景还有：用户双击发送、弱网自动重试、网关或 SDK 自动重试、消息队列至少一次投递（[08 章](./08-异步任务与消息队列.md)），以及 **Agent 持久化执行恢复时重放工具调用**（[企业级 06 第六节](../../企业级AI应用开发实战/06-Agent工程化-从Loop到生产.md#六人机协同与持久化执行)）。

幂等键的思路：**客户端为每个"逻辑操作"生成唯一 key，重试时带同一个 key；服务端保证同一 key 只执行一次，重复请求返回首次的结果。**

### 7.2 处理流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as API 服务
    participant S as 幂等记录表
    participant B as 业务逻辑
    C->>A: POST /payments（Idempotency-Key: k1）
    A->>S: 插入 k1，状态 processing（唯一约束）
    alt 插入成功（首次请求）
        A->>B: 执行扣费
        B-->>A: 结果
        A->>S: 保存状态码与响应体，状态 completed
        A-->>C: 201 Created
    else key 已存在且 completed，请求指纹一致
        A->>S: 读取保存的响应
        A-->>C: 原样返回首次响应
    else key 已存在且 processing
        A-->>C: 409 Conflict（稍后重试）
    else key 已存在但请求指纹不同
        A-->>C: 422（同一 key 用于不同请求）
    end
```

IETF 草案建议的错误语义：必需却缺失 key 返回 `400`，key 被复用于不同请求体返回 `422`，原请求仍在处理返回 `409`。

### 7.3 存储设计与占位 SQL

```sql
CREATE TABLE idempotency_keys (
    scope            text        NOT NULL,     -- 租户 / 用户 / API Key 维度，防止不同用户的 key 互相碰撞
    key              text        NOT NULL,
    request_hash     text        NOT NULL,     -- 方法 + 路径 + 规范化请求体的哈希
    status           text        NOT NULL CHECK (status IN ('processing', 'completed')),
    response_status  int,
    response_body    jsonb,
    locked_until     timestamptz NOT NULL,     -- processing 状态的租约，进程崩溃后可被接管
    created_at       timestamptz NOT NULL DEFAULT now(),
    expires_at       timestamptz NOT NULL,
    PRIMARY KEY (scope, key)
);
CREATE INDEX ON idempotency_keys (expires_at);   -- 定时清理过期记录

-- 占位：首次请求插入成功；已存在时只允许接管租约过期的 processing 记录
INSERT INTO idempotency_keys (scope, key, request_hash, status, locked_until, expires_at)
VALUES ($1, $2, $3, 'processing', now() + interval '30 seconds', now() + interval '24 hours')
ON CONFLICT (scope, key) DO UPDATE SET locked_until = EXCLUDED.locked_until
    WHERE idempotency_keys.status = 'processing' AND idempotency_keys.locked_until < now()
RETURNING request_hash;   -- 返回 0 行：再查出记录，指纹不同 → 422，processing → 409，completed → 回放首次响应
```

占位成功后，**业务写入与"标记 completed 并保存响应"放在同一个数据库事务**里；业务抛错时事务回滚，记录停留在 `processing`，租约过期后允许客户端用同一 key 重试。MySQL 没有 `RETURNING` 和带条件的 `ON CONFLICT DO UPDATE`，通常用"`INSERT` + 唯一键冲突异常"判断首次请求，再 `SELECT ... FOR UPDATE` 读取已有记录。

| 设计点 | 建议 |
|---|---|
| 存储介质 | 与业务同库的表最可靠（能和业务写入放进同一事务）；Redis `SET NX EX` 更快，但与业务数据不在同一事务里，只适合作为前置拦截 |
| 过期时间 | 覆盖客户端最长重试窗口；Stripe 的做法是 key 至少保留 24 小时，自建常取 24~72 小时 |
| 哪些结果要保存 | 业务**已开始执行**后的结果（包括业务失败）；校验失败、未开始执行的请求不保存，允许修正后重试 |
| key 的生成 | 客户端生成 UUID，**每个逻辑操作一个**，重试复用，新操作换新 key |

### 7.4 企业里的实现方式

| 方式 | Java 生态 | Python 生态 | 评价 |
|---|---|---|---|
| 通用幂等层 | 自定义 `@Idempotent` 注解 + AOP 或 `HandlerInterceptor`，背后是幂等表或 Redis | FastAPI 依赖（`Depends`）或中间件，背后是同库表或 Redis | 主流做法；注意 AOP 与 `@Transactional` 的顺序，"完成标记"必须落在业务事务内 |
| 业务唯一约束 | 唯一索引 + 捕获 `DuplicateKeyException` | 唯一索引 + 捕获 `IntegrityError` | **最可靠的兜底**，资金类接口必备 |
| 防重复提交 token | 国内常见：页面加载时领取一次性 token，提交时校验并删除（Redis） | 同左 | 只防表单重复提交，不能替代面向 API 调用方的幂等键 |
| 分布式锁 | Redisson `RLock` | redis-py `Lock` | **不能单独作为幂等手段**：锁过期或释放后重复请求照样执行（[06 章 6.3](./06-缓存与Redis.md#63-为什么锁不能保证正确性)） |

框架层面没有"开箱即用"的通用幂等组件，评审时看清它用的是哪一种，以及有没有唯一约束兜底。

### 7.5 结合场景

| 场景 | 做法 |
|---|---|
| **支付 / 扣费** | 幂等键 + **业务唯一约束双保险**：`usage_records` 上对 `request_id` 建唯一索引，即使幂等层失效也不会重复记账；调用支付渠道时把同一个 key 透传给下游（Stripe 等支付 API 都支持） |
| **创建任务**（文档解析、批量 embedding） | 重复请求返回同一个 `taskId`，而不是再创建一个任务 |
| **发送消息** | 前端为每条待发送消息生成 `clientMessageId`，作为幂等键；重试不会产生两条用户消息、触发两次 LLM 调用 |
| **Agent 工具调用** | 以 `run_id + tool_call_id` 作为幂等键，持久化恢复时重放不会重复执行退款、发邮件 |

> ⚠️ **注意**：幂等键只解决"同一请求重复执行"，不解决"两个不同请求并发修改同一数据"（如并发扣减余额），后者是并发控制问题，见 [05 章第六节](./05-数据库与数据建模.md#六事务与隔离级别) 与 [09 章](./09-并发与可靠性.md)。

---

## 八、契约优先

### 8.1 Code-first 与 Contract-first

| | Code-first | Contract-first |
|---|---|---|
| 流程 | 先写代码，从注解 / 类型生成 OpenAPI | 先写 OpenAPI，生成服务端接口骨架和客户端 |
| 优点 | 文档与代码天然同步，上手快 | 前后端可并行开发，评审先于实现 |
| 风险 | 契约随手被改，破坏性变更不易察觉 | 生成代码的维护成本 |
| 适合 | 多数团队、内部 API | 对外开放平台、多团队 / 跨语言协作（如 Java 主站与 Python AI 服务） |

不论哪种，**关键是 OpenAPI 文件要进仓库、在 CI 中做差异检查**：

```mermaid
graph LR
    A["后端代码 / OpenAPI 文件"] --> B["CI 生成 openapi.json"]
    B --> C{"与主干对比<br/>是否破坏性变更"}
    C -->|是| D["阻断合并<br/>或要求升版本"]
    C -->|否| E["生成各端客户端与类型"]
    E --> F["调用方编译 / 类型检查"]
```

### 8.2 OpenAPI 文档与代码生成：生态对照

| 关注点 | Java 生态 | Python 生态 | 选型提示 |
|---|---|---|---|
| 从代码生成文档 | **SpringDoc OpenAPI** 3.x（对应 Boot 4，默认输出 OpenAPI 3.1，自带 Swagger UI）；**Knife4j** 国内流行，但正式版停在 2024 年初，没有 Boot 4 Starter；SpringFox 早已停更 | **FastAPI 内置**（OpenAPI 3.1，`/docs`）；DRF 用 drf-spectacular；Django Ninja 内置 | Boot 4 新项目用 SpringDoc；看到 SpringFox 说明参考资料很旧（[02 章 7.5](../L1-认知切换/02-Java企业级生态与研发流程.md#75-接口文档)） |
| 生产暴露 | `springdoc.api-docs.enabled` / `springdoc.swagger-ui.enabled` 设为 `false`，或只在内网暴露 | `FastAPI(docs_url=None, redoc_url=None, openapi_url=None)` | 文档页暴露全部接口与模型，生产关闭或加鉴权 |
| 从契约生成代码 | **openapi-generator**（7.x，Java 实现，支持数十种语言）；`spring` 生成器配 `interfaceOnly` 只生成接口与模型，实现类手写；通过 Maven / Gradle 插件在构建时生成 | openapi-python-client（生成客户端）、datamodel-code-generator（生成 Pydantic 模型）；openapi-generator 也有 Python 生成器 | 生成代码不手改，放在独立目录或构建产物中；生成器版本锁定 |
| 破坏性变更检测 | oasdiff 等工具在 CI 中对比主干 | 同左 | 与 8.1 的流程图对应 |
| 团队协作 | 国内常把 OpenAPI 导入 Apifox 等平台做调试与 Mock | 同左 | 以仓库中的 OpenAPI 为唯一来源，不在平台里手工维护第二份 |

TS 补充：前端或 BFF 用 `openapi-typescript`（配合 `openapi-fetch`）生成类型，或用 orval、`@hey-api/openapi-ts` 生成带请求函数的 SDK；前后端都是 TS 时可以共享 zod schema 或用 tRPC。

> 🎯 **落地要点**：用 AI 写前后端时，**契约是给 AI 的最佳上下文**。把 OpenAPI 放进上下文让 AI 生成调用代码，比让它"看后端代码猜接口"准确得多；破坏性变更检测放进 CI，防止 AI 顺手改了字段名。Java 与 Python 服务之间的契约放置与生成方式见 [03 章 10.2](../L1-认知切换/03-Python企业级生态与工程化.md#102-通信契约与类型共享)，契约测试见 [19 章](../L4-工程与部署/19-测试策略.md)。

---

## 九、长任务 API

### 9.1 三种模式

文档解析、批量 embedding、Agent 长任务可能运行几十秒到几十分钟，不能在一个同步 HTTP 请求里等结果：反向代理、负载均衡、浏览器都有超时（[01 章第七节](../L1-认知切换/01-网络与HTTP-服务端视角.md#七超时链路)），服务重新部署也会切断连接。

| 模式 | 机制 | 优点 | 缺点 | 适合 |
|---|---|---|---|---|
| **202 + 轮询** | 提交返回任务 ID，客户端定时查询状态 | 最简单、最健壮，穿透任何代理 | 有延迟，空轮询浪费请求 | 默认选择，所有长任务的兜底 |
| **SSE 推进度** | 客户端订阅任务事件流 | 实时，可推中间结果 | 长连接占资源，需断线续传 | 用户正盯着页面等结果 |
| **Webhook 回调** | 完成后服务端主动 POST 到调用方 URL | 调用方无需轮询 | 调用方需公网可达，要处理签名、重试、重复 | 服务端对服务端、开放平台 |

三者通常组合使用：**任务资源 + 状态查询接口是底座**，SSE 和 Webhook 是在其之上的通知手段。

### 9.2 202 Accepted + 轮询

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as API 服务
    participant Q as 任务队列
    participant W as Worker
    C->>A: POST /documents/parse（Idempotency-Key）
    A->>Q: 写入任务（状态 queued）
    A-->>C: 202 Accepted，Location 指向 /tasks/t_123
    W->>Q: 领取任务，状态 running
    loop 每隔数秒
        C->>A: GET /tasks/t_123
        A-->>C: 200 状态 running，进度 12/30，Retry-After 3 秒
    end
    W->>Q: 写入结果，状态 succeeded
    C->>A: GET /tasks/t_123
    A-->>C: 200 状态 succeeded，附结果链接
```

任务资源的字段：

| 字段 | 示例 | 说明 |
|---|---|---|
| `id`、`type` | `t_123`、`document.parse` | 任务标识与类型 |
| `status` | `queued` / `running` / `succeeded` / `failed` / `cancelled` | 状态机，见下方要点 |
| `progress` | `{"done": 12, "total": 30}` | 进度，供轮询与 SSE 共用 |
| `result` / `error` | 结果链接；Problem Details 格式的错误 | 大结果只放引用 |
| `links` | `self`、`cancel`、`events` | 客户端据此发现取消与事件流地址，不必拼 URL |

设计要点：

- **状态机显式化**：`queued → running → succeeded / failed`，`queued / running` 可转 `cancelled`；终态不可再变，状态转换在数据库里用条件更新保证（`UPDATE ... WHERE status = 'running'`），任务状态建模见 [08 章第八节](./08-异步任务与消息队列.md#八任务状态建模进度取消与超时)
- **提交接口幂等**：重复提交返回同一个任务
- **可取消**：`POST /tasks/{id}/cancel`，Worker 在步骤间检查取消标记
- **结果存放**：大结果（解析后的全文、向量）放对象存储，任务里只放引用
- **用 `Retry-After` 引导轮询间隔**，或客户端指数退避，避免每 100ms 一次

### 9.3 SSE 推进度

SSE 的协议、代理缓冲与 Spring / FastAPI 的服务端实现见 [01 章第六节](../L1-认知切换/01-网络与HTTP-服务端视角.md#六sse-与-websocket-的服务端实现)，AI 事件模型见 [企业级 04](../../企业级AI应用开发实战/04-AI交互层-流式协议与生成式UI.md)。用于任务进度时的要点：

- 每个事件带递增 `id`，客户端断线重连时通过 `Last-Event-ID` 续传，服务端从任务事件表补发
- 事件流是**通知通道**，不是**数据源**：连接断开不影响任务执行，重连后可以先 `GET /tasks/{id}` 拿当前状态
- 任务在 Worker 里执行，SSE 连接所在的 API 实例通过 Redis Pub/Sub 或数据库通知获取进度，不要假设任务和连接在同一个进程

### 9.4 Webhook 回调

**发送方**的职责：签名、重试、记录投递日志。业界正在收敛到 **Standard Webhooks** 规范（OpenAI 的 Webhook 即按此规范投递）：请求头 `webhook-id`、`webhook-timestamp`、`webhook-signature`，对 `"{id}.{timestamp}.{原始请求体}"` 做 HMAC-SHA256，签名头形如 `v1,<base64>`，多个签名以空格分隔便于密钥轮换。规范官方提供 Java、Python、JS 等多语言校验库，优先直接使用。

**接收方**的校验步骤：

1. 三个头缺一即拒绝（400）
2. 时间戳与当前时间相差超过 5 分钟即拒绝，防重放
3. 对**原始请求体字节**计算 HMAC，与签名头中每个 `v1` 签名做**常量时间比较**（Java `MessageDigest.isEqual`，Python `hmac.compare_digest`），全部不匹配返回 401
4. 按 `webhook-id` 去重，快速返回 2xx，重活丢进队列

> ⚠️ **注意**：AI 写验签时最常见的错误是对"框架解析成对象后再序列化"的 JSON 计算签名，字段顺序或空白一变签名就不匹配，于是有人干脆注释掉验签。Spring 中用 `@RequestBody byte[]` / `String` 接收原始请求体，FastAPI 中用 `await request.body()`。

| 角色 | 必做 |
|---|---|
| 接收方 | 对原始请求体验签；常量时间比较；校验时间戳；按 `webhook-id` 去重；**快速返回 2xx，重活丢进队列** |
| 发送方 | 失败按指数退避重试（持续数小时到数天）；超过上限进入死信并告警；提供投递日志与手动重发；**校验回调 URL 防 SSRF**（不能是内网地址，见 [07 章 8.3](./07-认证授权与Web安全.md#83-ssrfai-应用的高发区)） |

### 9.5 AI 场景映射

| 场景 | 推荐组合 | 备注 |
|---|---|---|
| 用户上传文档解析入库 | 202 + 轮询 + SSE 进度 | 入库流水线设计见 [12 章](../L3-架构与分布式/12-系统设计案例.md)，解析策略见 [企业级 07](../../企业级AI应用开发实战/07-企业级RAG落地.md) |
| 批量 embedding / 批量推理 | 202 + 轮询 + Webhook | 按批次报告进度，部分失败要能单独重试 |
| Agent 长任务 | 任务资源 + SSE 事件流 | 暂停、审批、恢复由持久化执行引擎负责（[企业级 06](../../企业级AI应用开发实战/06-Agent工程化-从Loop到生产.md)） |
| 单轮对话生成 | 直接 SSE 流式响应 | 不需要任务资源；但要支持服务端感知客户端断开并中止模型调用 |

---

## 十、限流与配额的 API 表现

### 10.1 响应头与错误码

限流算法（令牌桶、滑动窗口）与 Redis 实现见 [06 章第七节](./06-缓存与Redis.md#七限流)，本节只讲**对调用方怎么表达**，以及限流放在哪一层。

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/problem+json
Retry-After: 30
RateLimit-Policy: "per-minute";q=60;w=60
RateLimit: "per-minute";r=0;t=30

{ "type": "https://api.example.com/problems/rate-limited", "status": 429, "code": "RATE_LIMITED",
  "detail": "每分钟最多 60 次请求，请 30 秒后重试。" }
```

| 头 | 含义 | 状态 |
|---|---|---|
| `Retry-After` | 多少秒后（或某个时间点后）再试 | RFC 9110 标准，429 / 503 都可以带 |
| `RateLimit-Policy` | 配额策略：`q` 配额、`w` 窗口秒数 | IETF 草案（-11），格式在各版本间变化过 |
| `RateLimit` | 当前剩余：`r` 剩余量、`t` 距重置秒数 | 同上 |
| `X-RateLimit-*` | 各厂商的私有头（如 `x-ratelimit-remaining-requests`） | 事实标准，格式不统一 |

| 情况 | 状态码 | 错误码 | 客户端行为 |
|---|---|---|---|
| 短时请求频率超限 | `429` | `RATE_LIMITED` | 按 `Retry-After` 退避重试 |
| Token 速率超限（TPM） | `429` | `TOKEN_RATE_LIMITED` | 退避重试，或减小请求 |
| 月度额度 / 余额耗尽 | `429`、`402` 或 `403`（团队统一） | `QUOTA_EXCEEDED` | **重试无用**，提示用户充值或升级 |
| 服务过载主动降级 | `503` | `OVERLOADED` | 退避重试 |

> 🎯 **落地要点**：关键是让客户端**区分"稍后重试会好"和"重试无用"**。AI 生成的前端代码常对所有 429 无脑重试，额度耗尽时就会变成对自家服务的持续轰炸。服务端在错误体中给出明确的 `code`，前端按 `code` 分支处理。AI 应用的配额通常按 **token 而非请求次数**计算，计费与额度的系统设计见 [12 章第四节](../L3-架构与分布式/12-系统设计案例.md#四案例-c计费与额度系统)，AI 网关层的配额见 [企业级 09](../../企业级AI应用开发实战/09-LLMOps-可观测评测与AI网关.md#五ai-网关控得住重点)。

### 10.2 API 网关：哪些事放在网关

企业里的对外 API 通常先经过 API 网关。网关的概念与 BFF 的区别见 [01 章第四节](../L1-认知切换/01-网络与HTTP-服务端视角.md#四代理负载均衡cdn-与网关) 与 [10 章 4.1](../L3-架构与分布式/10-架构模式.md#41-api-网关与-bff)，这里只讲与 API 设计相关的选型和职责划分。

| 方案 | 内核与生态 | 典型用法 | 提示 |
|---|---|---|---|
| **Spring Cloud Gateway** | Java，有 Server WebFlux 与 Server Web MVC 两种实现；常配 Nacos 动态路由、Sentinel 或内置的 `RequestRateLimiter`（基于 Redis） | Java 微服务体系内的业务网关 | 过滤器里不能有阻塞调用；网关自身的错误响应要单独对齐 Problem Details |
| **Higress** | 阿里开源，Istio + Envoy 内核，Wasm 插件 | 流量网关、微服务网关与 AI 网关（多模型代理、托管 MCP Server）；集成 Nacos、Dubbo、Sentinel，兼容大量 Ingress-NGINX 注解 | 国内云原生团队常见；社区版 Ingress-NGINX 退役后的迁移选项之一 |
| **Apache APISIX** | NGINX / OpenResty + etcd，Apache 顶级项目 | 高性能流量网关，插件丰富 | 3.x 持续发版 |
| Envoy Gateway 等 Gateway API 实现 | Envoy | K8s 集群入口 | 见 [15 章 3.3](../L4-工程与部署/15-Kubernetes核心与实践.md#33-集群入口ingress-与-gateway-api) |
| Kong、云厂商 API 网关 | OpenResty / 托管服务 | 对外开放 API、按调用计量与开发者门户 | Kong 开源版停留在 3.9.x 补丁线 |

| 放在网关 | 留在服务内 |
|---|---|
| TLS 终止、路由、灰度、请求体大小上限、CORS（只在一处配置） | **资源级授权**（这条对话是不是你的）与租户隔离 |
| 粗粒度认证：校验 token 签名与过期，向下游传递可验证的身份 | 业务校验、幂等、事务 |
| 按 API Key / IP / 用户的请求频率限流 | 按 token 计量的额度扣减（与计费数据强一致，[06 章 7.4](./06-缓存与Redis.md#74-ai-应用按-token-限流与额度扣减)） |
| 访问日志、traceId 注入 | 业务日志与审计 |

> ⚠️ **注意**：AI 设计的方案里常见"网关已经鉴权了，服务内就不用校验"。网关只能确认"你是谁"，确认不了"你能不能动这条数据"；而且内网调用可能绕过网关直达服务。服务内仍要校验内部凭证并做资源归属检查（[07 章](./07-认证授权与Web安全.md)）。

---

## 十一、AI 代码审查清单

### 11.1 资源、方法与错误

- [ ] 🔴 按 ID 查询、修改、删除资源时，查询条件包含当前用户 / 租户，不是裸 `findById` / `selectById`；不因"网关已鉴权"而省略服务内的归属检查
- [ ] 没有带副作用的 `GET` 接口（重试、退订、确认、删除等动作都不能用 `GET`）
- [ ] 未知异常的响应不包含异常消息、堆栈、SQL、内网地址、上游厂商原始报错；真正的服务端异常返回 5xx，没有包装成 200
- [ ] 全局异常处理覆盖业务异常、校验异常、未知异常三类，格式统一为 Problem Details，带稳定字符串错误码和 `traceId`；Spring Security 过滤器链的 401 / 403、方法级 `AccessDeniedException`、FastAPI 的 `RequestValidationError` 与 404 / 405 也是同一格式
- [ ] 状态码语义正确：创建 `201` / 异步 `202` / 删除 `204`；未认证 `401` 与无权限 `403` 区分；上游 LLM 超时返回 `504` 或可重试错误码；Java 与 Python 服务对校验失败用同一个状态码

### 11.2 输入与输出

- [ ] 🔴 请求体不直接绑定到持久化实体或整体传给 ORM 的创建 / 更新（Java `@RequestBody` 实体后 `save()` / `updateById()`；Python `Model(**body)`、循环 `setattr`）；`role`、`tenantId`、`balance`、价格从服务端上下文获取，客户端无法改写
- [ ] 🔴 响应不直接返回 ORM 实体（DRF 没有 `fields = "__all__"`，FastAPI 声明了 `response_model` 或返回类型）；`passwordHash`、`tenantId`、内部成本、`deletedAt` 等字段不出现在响应中
- [ ] 入参校验真实生效：Spring 项目引入了 `spring-boot-starter-validation`，请求体加 `@Valid`，嵌套对象与集合元素也有约束；敏感接口用 Pydantic `extra="forbid"` 或 Jackson `fail-on-unknown-properties` 拒绝未声明字段
- [ ] 字符串、数组、文件、prompt 长度都有上限，网关或反代限制了请求体大小
- [ ] 64 位整数 ID（含 MyBatis-Plus 默认雪花 ID）序列化为字符串；时间为带时区的 ISO 8601；金额不是浮点数；PATCH 区分"字段缺省"和"显式 null"

### 11.3 分页、版本与契约

- [ ] 🔴 排序字段、动态列名经过白名单映射，没有拼接进 SQL（MyBatis 没有 `ORDER BY ${sort}`）
- [ ] `limit` 有上限；大表列表用 keyset 分页且排序键含唯一列；没有每页都执行全表 `COUNT(*)`；MyBatis-Plus 的分页插件已注册
- [ ] 本次变更没有删除 / 重命名字段、改变字段类型或语义、复用 `.proto` 字段编号；如有，已走新版本或废弃流程
- [ ] OpenAPI 随代码更新，CI 中有破坏性变更检测；调用方的客户端与类型由契约生成；生产环境关闭或保护了 Swagger UI / `/docs`

### 11.4 幂等、长任务、限流与服务间调用

- [ ] 🔴 扣费、支付、创建订单等接口支持幂等键，或有业务唯一约束兜底；没有只靠分布式锁或"防重复提交 token"实现幂等
- [ ] 幂等键按用户 / 租户隔离、校验请求指纹、处理中返回 409、有过期清理；"完成标记"与业务写入在同一事务
- [ ] 🔴 Webhook 接收方对原始请求体验签、常量时间比较、校验时间戳并按事件 ID 去重；发送方校验回调 URL 防 SSRF
- [ ] 超过数秒的操作改为 `202` + 任务资源；任务状态用条件更新转换，终态不可再变，支持取消
- [ ] 429 响应带 `Retry-After`；额度耗尽与频率超限用不同错误码区分
- [ ] gRPC 调用设置了 deadline，跨服务传递剩余超时；没有依赖 L4 负载均衡分摊 gRPC 长连接

---

## 本章小结

- **对外 REST + OpenAPI，内部重计算服务可用 gRPC（Java 用 Spring gRPC 或 Dubbo，Python 用 grpcio）**；同仓全 TS 才考虑 tRPC；不要为了技术先进同时引入多种风格
- 方法语义决定重试安全性：**`GET` 不能有副作用，`POST` 需要幂等键**
- HTTP 状态码表达错误大类，**RFC 9457 Problem Details + 稳定字符串错误码**表达细节；Spring 用 `@RestControllerAdvice` + `ProblemDetail`，FastAPI 用 `exception_handler`；未知异常只返回 `traceId`，细节进日志，安全异常不能被兜底分支吞掉
- 校验用 Bean Validation / Pydantic，二者**默认都忽略未知字段**；防过度暴露与批量赋值靠**专用请求 / 响应 DTO**
- 列表接口默认 **keyset 分页**，排序键带唯一列兜底，排序字段走白名单；留意各分页组件默认的 `COUNT` 查询
- 版本内只做兼容变更；**改字段语义是最隐蔽的破坏性变更**；Spring Framework 7 内置 API 版本化与 `Deprecation` / `Sunset` 头
- 幂等键 = **唯一约束占位 + 请求指纹 + 保存首次响应 + 过期清理**，资金类操作再加业务唯一约束双保险；分布式锁不能替代幂等
- 契约文件进仓库、CI 做破坏性变更检测：Java 用 SpringDoc（Knife4j 已停更）与 openapi-generator，Python 用 FastAPI 内置文档与 Pydantic 模型生成器
- 长任务以**任务资源 + 状态查询**为底座，SSE 推进度、Webhook 回调是叠加的通知手段
- 网关做 TLS、粗粒度认证、频率限流与路由（Spring Cloud Gateway、Higress、APISIX 等），**资源级授权、幂等与额度扣减留在服务内**

## 练习

1. 为一个 AI 对话服务设计完整的 REST 接口清单（对话 CRUD、发送消息、重新生成、停止生成、导出），写出 OpenAPI 文件；用 openapi-generator 生成 Spring 的接口骨架（`interfaceOnly`），用 datamodel-code-generator 生成 Pydantic 模型，再用 `openapi-typescript` 生成前端类型，体会"一份契约、三端生成"
2. 在 Spring Boot 或 FastAPI 中实现全局异常处理，覆盖业务异常、校验异常、未知异常、上游 LLM 超时与权限拒绝五种情况；写测试断言 500 响应中不包含异常原文、403 没有被吞成 500
3. 按第七节实现"扣减 token 额度"接口的幂等键：用两个并发请求（同 key）、同 key 不同请求体、处理中进程被杀三种情况验证行为；再去掉幂等层，确认业务唯一约束仍能挡住重复记账
4. 实现"文档解析"长任务 API：`202` 提交、状态查询、SSE 进度、取消，并为完成事件实现 Webhook 回调（按 Standard Webhooks 签名，使用官方校验库）及接收方验签
5. 用 Spring Cloud Gateway 或 Higress 在本地搭一个网关，为对话接口配置按 API Key 的频率限流，返回带 `Retry-After` 的 429 Problem Details；再说明为什么"按 token 的额度扣减"不放在网关
