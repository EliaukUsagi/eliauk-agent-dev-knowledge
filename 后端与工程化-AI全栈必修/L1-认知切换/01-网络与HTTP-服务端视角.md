# 01 网络与 HTTP：服务端视角

> 本章目标：从**服务端和排障**的角度重新认识网络：TCP 连接的成本与耗尽、TLS 证书链、DNS TTL，**连接复用与 HTTP 客户端连接池**，代理 / 负载均衡 / CDN / 网关的分工与**真实 IP**，服务端 **CORS** 的正确配置，**SSE / WebSocket** 的服务端实现要点，以及从浏览器到模型服务的**超时链路**。各项配置以 Spring Boot 与 FastAPI 为主说明。
>
> 版本基线（2026 年 11 月核实）：Spring Boot 4.1（内嵌 Tomcat 11）；FastAPI 0.16x（0.135 起内置 SSE）、Uvicorn 0.54、Gunicorn 27；Nginx 稳定版 1.30 / 主线版 1.31（1.29.7 起默认开启上游 keepalive）。文中默认值均注明组件，部署前以所用版本的官方文档为准。
>
> 边界：Nginx / Caddy 的完整部署配置见 [16 章](../L4-工程与部署/16-部署架构与云.md)；AI 应用层事件模型与 AG-UI 见 [企业级 04 章](../../企业级AI应用开发实战/04-AI交互层-流式协议与生成式UI.md)；Spring 与 FastAPI 的整体生态见 [02 章](./02-Java企业级生态与研发流程.md)、[03 章](./03-Python企业级生态与工程化.md)。

---

## 一、TCP：只讲排障用得上的部分

### 1.1 建连成本：为什么要复用连接

一次 HTTPS 请求在发出第一个字节前，要先完成 TCP 三次握手（1 个 RTT）和 TLS 握手（TLS 1.3 为 1 个 RTT）。跨地域调用模型 API 时 RTT 可能有几十到上百毫秒，**每个请求新建连接就要多付出数百毫秒**，还会消耗双方的 CPU（TLS 密钥交换）和端口。

> 📖 **术语**：**RTT（Round-Trip Time）**指数据包往返一次的时间。同机房通常在 1 ms 以内，跨省数十毫秒，跨洋上百毫秒。

### 1.2 四次挥手与 TIME_WAIT

```mermaid
sequenceDiagram
    participant A as 主动关闭方（常是客户端）
    participant B as 被动关闭方
    A->>B: FIN
    Note over A: FIN_WAIT
    B-->>A: ACK
    Note over B: CLOSE_WAIT：等应用调用 close
    B->>A: FIN
    Note over B: LAST_ACK
    A-->>B: ACK
    Note over A: TIME_WAIT：保持 2MSL，Linux 固定 60 秒
```

排障时只需要记住两个状态：

| 状态 | 出现在哪一方 | 大量堆积意味着什么 |
|---|---|---|
| **TIME_WAIT** | **主动关闭**连接的一方 | 短连接太多。服务调用下游时每次新建连接，本机就会堆积 TIME_WAIT，最终耗尽本地端口 |
| **CLOSE_WAIT** | 被动关闭的一方 | 对端已关闭，**本方应用没有 close**——几乎一定是代码 bug（响应体没读完 / 没释放、连接泄漏） |

> 📖 **术语**：**临时端口（ephemeral port）**是客户端发起连接时由系统分配的本地端口。Linux 默认范围 32768~60999，约 2.8 万个。对**同一个目标 IP:端口**，每个处于 TIME_WAIT 的连接都占着一个本地端口 60 秒，短连接 QPS 超过约 470（28000 / 60）就可能触发端口耗尽，报错 `EADDRNOTAVAIL` / `Cannot assign requested address`。

### 1.3 连接耗尽的几种形态

| 现象 / 报错 | 根因 | 处理 |
|---|---|---|
| `Cannot assign requested address` | 本地临时端口耗尽（短连接 + TIME_WAIT） | **复用连接**（连接池 + keep-alive）；不要依赖调内核参数 |
| `Too many open files` / `EMFILE` | 文件描述符耗尽（每个连接占一个 fd） | 查连接泄漏；调大 `ulimit -n`（[13 章](../L4-工程与部署/13-Linux与排障命令.md)） |
| 获取连接超时：HikariCP `Connection is not available, request timed out`、SQLAlchemy `QueuePool limit ... reached`、httpx `PoolTimeout` | 连接池耗尽：并发超过池大小，或连接被长期占用不归还 | 查慢查询 / 慢下游；查连接是否在异常路径被释放；核对池大小与并发模型（[00 章 3.6](./00-前端到后端的思维切换.md#36-生态并发模型对照)） |
| CLOSE_WAIT 持续增长 | 应用没关闭连接 | 查响应体未消费、流未关闭 |
| 新连接偶发超时或被拒 | 服务端连接排队已满：Tomcat `server.tomcat.accept-count`（默认 100）、Uvicorn / Gunicorn `backlog`（默认 2048） | 扩容实例，或查明工作线程 / worker 为何被占满 |

> ⚠️ **注意**：网上常见的"调大 `tcp_tw_reuse`、开 `tcp_tw_recycle`"属于治标；后者在 Linux 4.12 已被移除，且在 NAT 环境下会导致连接失败。根治手段是让应用**复用连接**（第三节）。排查命令见 8.1 节。

---

## 二、TLS 与 DNS

### 2.1 TLS 握手与证书链

服务端视角下 TLS 有三件事要做对：

| 要点 | 说明 | 出错表现 |
|---|---|---|
| **完整证书链** | 服务端必须发送"叶子证书 + 中间证书"，根证书由客户端信任库提供 | 浏览器正常（会自动补全中间证书），但 curl、Java、Python 客户端报证书校验失败 |
| **SNI** | 一个 IP 托管多个域名时，客户端在握手时告知目标域名，服务端据此选证书 | 拿到了默认站点的证书，域名不匹配 |
| **到期续签** | 公开证书的有效期正在逐步缩短：CA/B 论坛基线要求的最长有效期自 2026 年 3 月起为 200 天，2029 年将降到 47 天；Let's Encrypt 计划 2027 年 2 月默认改为 64 天、2028 年 2 月改为 45 天。**续签必须自动化**（ACME 客户端、云厂商托管证书） | 某天凌晨全站 HTTPS 失败 |

内部服务使用企业私有 CA 时，客户端要单独配置信任：

| 生态 | 信任私有 CA 的方式 | 典型报错 |
|---|---|---|
| Java | 把 CA 导入 JDK 的 cacerts（`keytool -importcert -cacerts`）或指定 `javax.net.ssl.trustStore`；Spring Boot 推荐用 **SSL Bundle**（`spring.ssl.bundle.*`）声明信任证书，再由 HTTP 客户端、数据源等按名称引用，只影响指定客户端 | `PKIX path building failed` |
| Python | 把 CA 加入镜像的系统证书库；httpx 传入 `ssl.create_default_context(cafile=...)`（0.28 起直接传路径字符串已弃用）；requests 用 `REQUESTS_CA_BUNDLE`；已改用系统证书库的模型 SDK 依赖镜像中安装了 `ca-certificates`（[03 章 6.1](./03-Python企业级生态与工程化.md#61-模型-sdk-与编排框架)） | `CERTIFICATE_VERIFY_FAILED` |

TS 补充：Node（BFF）通过环境变量 `NODE_EXTRA_CA_CERTS` 追加信任的 CA。

> ⚠️ **注意**：AI 遇到证书错误时最爱给的方案是 Python 的 `verify=False`、Java 信任所有证书的 `TrustManager` / `HostnameVerifier`、Node 的 `NODE_TLS_REJECT_UNAUTHORIZED=0`。这等于关闭了 HTTPS 的身份校验，任何中间人都能窃听和篡改，非本地调试代码中必须改为正确配置信任链。

### 2.2 DNS 解析与 TTL

- **TTL** 决定解析结果被各级缓存多久。迁移服务器或切换 CDN 前，**提前一到两个 TTL 周期把 TTL 调小**，切换完成后再调回
- 缓存不只在 DNS 服务器：操作系统、浏览器、语言运行时都可能缓存。JVM 有自己的解析缓存（`networkaddress.cache.ttl`，未设置时成功结果默认缓存 30 秒）；Python 标准库不在进程内缓存，交给操作系统
- 长生命周期的连接池里，已建立的连接不会因 DNS 变更而断开，需要配置连接最大存活时间（HikariCP `max-lifetime`、SQLAlchemy `pool_recycle`）
- 容器与 K8s 环境的 DNS（服务发现、`ndots` 导致的多次查询）见 [15 章](../L4-工程与部署/15-Kubernetes核心与实践.md)

---

## 三、HTTP 版本与连接复用

### 3.1 三个版本的服务端差异

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| 传输层 | TCP | TCP | **QUIC（基于 UDP）** |
| 连接复用 | keep-alive：一个连接**串行**处理多个请求 | **多路复用**：一个连接并发多个流 | 多路复用，且无 TCP 层队头阻塞 |
| 浏览器并发 | 同一源约 6 个连接 | 一个连接即可 | 一个连接即可 |
| 是否需要 TLS | 否 | 浏览器要求 TLS；服务间可用明文 h2c | 强制 |
| 典型位置 | 反代 → 应用的内网转发 | 浏览器 → CDN / LB；gRPC 全链路 | 浏览器 → CDN / LB 边缘 |

服务端要意识到三点：

- **协议在每一跳可以不同**。浏览器到 CDN 用 HTTP/3，CDN 到 LB 用 HTTP/2，Nginx 到应用往往是 HTTP/1.1。应用日志里看到的协议版本，不代表用户实际使用的版本
- **HTTP/1.1 下浏览器的 6 连接上限会影响 SSE**：用户开多个标签页、每页一条 SSE 长连接，第 7 个请求会一直排队。对外入口启用 HTTP/2 即可缓解
- **HTTP/2、HTTP/3 通常在边缘终止**：CDN、云 LB 或 Nginx 对外提供，应用侧保持 HTTP/1.1 即可。Spring Boot 可用 `server.http2.enabled` 直接提供 HTTP/2；Uvicorn 只支持 HTTP/1.1 与 WebSocket，需要应用直出 HTTP/2 时选 Hypercorn、Granian 等（[03 章 2.5](./03-Python企业级生态与工程化.md#25-asgi--wsgi-与应用服务器)）

### 3.2 keep-alive 超时的配对规则

连接两端各有一个"空闲多久就关闭"的超时。**如果服务端先关、客户端不知道，客户端恰好在这一瞬间复用该连接发请求，就会收到连接重置**，表现为低频、随机的 502。

规则：**接收方（服务端）的 keep-alive 空闲超时 > 发送方（客户端 / LB / 反代）的连接空闲超时。**

| 链路 | 发送方空闲超时 | 接收方默认值 | 处理 |
|---|---|---|---|
| 云 LB → Spring Boot（Tomcat） | AWS ALB 默认 60 秒 | Tomcat `keepAliveTimeout` 未配置时沿用 `connectionTimeout`，内嵌 Tomcat 为 60 秒，**与 ALB 相等**，存在竞态 | `server.tomcat.keep-alive-timeout` 设为大于 LB 的值，如 75 秒 |
| 云 LB → Uvicorn | 同上 | `--timeout-keep-alive` 默认 5 秒 | 调到大于 LB 的值 |
| 云 LB → Gunicorn | 同上 | `--keep-alive` 默认 2 秒；`sync` worker 不支持长连接，每个响应后关闭 | 非 `sync` worker 调大该值 |
| Nginx upstream → 应用 | upstream `keepalive_timeout` 默认 60 秒 | 同上各行 | 应用侧大于 60 秒，或调小 Nginx 侧 |

TS 补充：Node（BFF）的 `server.keepAliveTimeout` 默认值在不同版本间有变化，显式设置为大于 LB 的值，并让 `headersTimeout` 略大于它。

Nginx 对上游的连接复用在 **1.29.7 起默认开启**（每个 worker 缓存 32 个空闲连接，`proxy_http_version` 默认 1.1，不再向上游发送 `Connection` 头）；更早的版本默认对上游使用短连接，必须显式配置 `keepalive`、`proxy_http_version 1.1` 并清空 `Connection` 头，写法见 6.5 节。线上 Nginx 往往不是最新版，先用 `nginx -v` 确认版本。

本章涉及的 Spring Boot 服务端与客户端配置集中如下（4.2、6.4、7.1 节分别引用）：

```yaml
server:
  forward-headers-strategy: native        # 运行在 K8s 等受支持的云平台时默认即为 native，其他环境默认 none
  tomcat:
    keep-alive-timeout: 75s               # 大于 LB / 反代的空闲超时；不配置时为 60 秒
    remoteip:
      internal-proxies: "10\\.8\\.\\d{1,3}\\.\\d{1,3}"   # 只信任自己的代理网段；默认正则信任全部私有网段
spring:
  mvc:
    async:
      request-timeout: 10m                # SseEmitter 等异步请求的默认超时；不配置时用 Tomcat 默认 30 秒
  http:
    clients:                              # Boot 4：RestClient / RestTemplate / HTTP Service Client 的全局设置
      connect-timeout: 3s
      read-timeout: 30s
    serviceclient:
      llm:                                # @HttpExchange 接口按分组覆盖全局设置
        base-url: ${LLM_BASE_URL}
        read-timeout: 120s                # 读超时是两次读之间的间隔，流式响应按最长静默时间设置
```

Python 服务器对应的启动参数：

| 服务器 | keep-alive | 可信代理 | 其他 |
|---|---|---|---|
| Uvicorn | `--timeout-keep-alive 75` | `--forwarded-allow-ips 10.8.0.0/16`：`--proxy-headers` 默认开启，默认只信任 `127.0.0.1` 与 `::1`，支持 CIDR；会据此改写客户端 IP | `--backlog`（默认 2048）、`--limit-concurrency` |
| Gunicorn | `--keep-alive 75` | `--forwarded-allow-ips`：默认同上，**只决定是否信任 `X-Forwarded-Proto` 等协议头，不改写客户端 IP** | `--timeout`（默认 30 秒，见 7.1 节） |

### 3.3 HTTP 客户端连接池：AI 最常写错的地方

服务端调用下游（模型 API、内部服务、第三方）时，HTTP 客户端**必须是长生命周期的单例**，内部维护连接池。AI 生成代码时最常见的错误是**在请求处理函数里新建客户端**，并且通常同时**没有设置超时**：

| 生态 | 反例写法（出现在请求处理函数或业务方法内） | 问题 |
|---|---|---|
| Java | `HttpClient.newHttpClient()`、`new RestTemplate()`、`RestClient.create()` | 每次新建独立的连接池（JDK 客户端还有后台线程），连接无法复用，还可能泄漏线程；拿不到 Boot 的全局超时配置 |
| Java | 使用 Apache HttpClient 5 但不调连接池 | 默认每个目标主机只有 5 个连接，高并发调用同一个模型 API 时请求排队等连接 |
| Python | `async with httpx.AsyncClient() as client:` 写在路由里 | 每个请求新建并关闭，TCP + TLS 握手每次重来 |
| Python | `requests.post(url, json=...)` 不传 `timeout` | 不复用连接（没有 `Session`），且永不超时 |
| Python | 在路由或 Celery 任务里 `OpenAI()` / `AsyncOpenAI()`、`asyncio.run(...)` | SDK 客户端同样内含连接池，不应按请求创建；每次新建事件循环也无法复用连接 |

两大生态的客户端选型与正确用法：

| 关注点 | Java 生态 | Python 生态 |
|---|---|---|
| 主流客户端 | **RestClient**（同步，注入 Boot 自动配置的 `RestClient.Builder`）；**HTTP Service Client**（`@HttpExchange` 声明式接口，Boot 4 自动配置，官方建议替代功能冻结的 OpenFeign）；WebClient（响应式） | **httpx**（同步 + 异步）；aiohttp（纯异步）；requests（同步，存量最多）；模型厂商 SDK |
| 底层实现与连接池 | Boot 按 Apache HttpClient → Jetty → Reactor Netty → JDK `HttpClient` 的优先级自动选择，也可用 `spring.http.clients.imperative.factory` 指定；Apache 的池大小通过 `ClientHttpRequestFactoryBuilder` 的连接管理器定制器调整 | httpx `Limits` 默认最多 100 个连接、20 个空闲连接；requests 用 `Session` 才复用连接 |
| 生命周期 | 声明为 Bean，容器启动时创建、停机时销毁 | 在 FastAPI `lifespan` 中创建、关闭时 `aclose()`，通过依赖注入使用；Celery 在 worker 初始化钩子中创建（[03 章 4.2](./03-Python企业级生态与工程化.md#42-依赖注入)） |
| 超时 | `spring.http.clients.*` 全局设置，`spring.http.serviceclient.<分组>.*` 按下游覆盖（3.2 节配置） | `httpx.Timeout(60.0, connect=3.0)` 显式设置；模型 SDK 的 `timeout` 与 `max_retries` |

> 🎯 **落地要点**：同样的规则适用于**数据库连接池、Redis 客户端、模型 SDK 客户端、对象存储客户端**——全部在启动时创建、全局复用、停机时关闭。审查时搜索请求处理函数内的 `newHttpClient(`、`new RestTemplate(`、`httpx.AsyncClient(`、`OpenAI(`、`create_engine(`，基本能一次找全。

---

## 四、代理、负载均衡、CDN 与网关

### 4.1 概念区分

| 组件 | 代表谁 | 核心职责 | 典型产品 |
|---|---|---|---|
| **正向代理** | 客户端 | 代表内部客户端访问外网：出网管控、审计、SSRF 防护 | Squid、企业出网代理（Dify 的 ssrf_proxy 即基于 Squid） |
| **反向代理** | 服务端 | 接收外部请求转给后端：路由、TLS 终止、静态资源、缓冲 | Nginx、Caddy、Envoy |
| **负载均衡** | 服务端 | 在多个实例间分发流量，健康检查，摘除故障实例 | 云 LB（四层 / 七层）、Nginx upstream、K8s Service |
| **CDN** | 服务端 | 边缘缓存与加速，抗 DDoS，常兼 WAF | Cloudflare、阿里云 CDN / ESA、CloudFront |
| **API 网关** | 服务端 | 统一的鉴权、限流、路由、协议转换、API 管理 | Java 体系常用 **Spring Cloud Gateway**；独立网关有 Apache APISIX、Higress（阿里开源，基于 Envoy）、Kong（开源版停留在 3.9.x 补丁线，新特性集中在企业版）；K8s 入口用 Gateway API（[15 章](../L4-工程与部署/15-Kubernetes核心与实践.md)）；AI 网关见 [企业级 09 章](../../企业级AI应用开发实战/09-LLMOps-可观测评测与AI网关.md) |

```mermaid
graph LR
    U["浏览器"] --> CDN["CDN / WAF<br/>边缘缓存、抗攻击"]
    CDN --> LB["负载均衡<br/>分发、健康检查"]
    LB --> GW["反向代理 / API 网关<br/>路由、鉴权、限流"]
    GW --> A1["应用实例 1"]
    GW --> A2["应用实例 2"]
    A1 & A2 --> FP["正向代理<br/>出网管控"]
    FP --> EXT["外部模型 API<br/>第三方服务"]
```

这些角色在实际部署中经常合并：小项目里一个 Nginx 同时是反代、LB 和 TLS 终止点；云上常见"CDN + 云 LB + 应用"；国内 Java 微服务常见"云 LB → Spring Cloud Gateway → 各服务"。部署形态的选型见 [16 章](../L4-工程与部署/16-部署架构与云.md)。

### 4.2 真实 IP 与 X-Forwarded-For

经过代理后，应用看到的 TCP 对端地址是**最后一跳代理的 IP**，用户真实 IP 只能从代理添加的请求头里取：`X-Forwarded-For: <客户端>, <代理1>, <代理2>`，原始协议在 `X-Forwarded-Proto`（用于生成重定向地址、判断 Secure Cookie），原始域名在 `X-Forwarded-Host`。

问题在于：**`X-Forwarded-For` 是客户端可以随意伪造的请求头**。攻击者发送 `X-Forwarded-For: 1.2.3.4`，Nginx 用 `$proxy_add_x_forwarded_for` 追加后变成 `1.2.3.4, <真实IP>`。AI 最常写的 `request.getHeader("X-Forwarded-For").split(",")[0]`（Java）或 `request.headers["x-forwarded-for"].split(",")[0]`（Python）取的正是最左边这个伪造值，攻击者每次换一个 IP 就能绕过按 IP 限流、伪造审计日志。

**正确做法**：只信任你自己的代理添加的部分，**从右往左**跳过已知代理，第一个不可信的地址才是客户端 IP。各框架都内置了这个逻辑，只需正确声明"信任哪些代理"：

| 位置 / 框架 | 配置 | 注意 |
|---|---|---|
| Nginx（边缘入口） | `proxy_set_header X-Forwarded-For $remote_addr;` 直接覆盖客户端传入的值 | 内层 Nginx 用 `set_real_ip_from <上游代理网段>` + `real_ip_header X-Forwarded-For` + `real_ip_recursive on` |
| Spring Boot（Tomcat） | `server.forward-headers-strategy=native` 启用 Tomcat 的 `RemoteIpValve`，`request.getRemoteAddr()` 即为客户端 IP | 默认的 `internal-proxies` 正则信任**全部私有网段**（10.x、172.16~31.x、192.168.x 等）：集群内任何能直连应用的调用方都能伪造 IP，生产应收紧到实际代理网段 |
| Spring Boot（其他方式） | `framework` 策略使用 Spring 的 `ForwardedHeaderFilter` | 该过滤器不校验来源，只能在应用不可能被绕过代理直接访问时使用 |
| Uvicorn / FastAPI | `--forwarded-allow-ips=<代理网段>`，然后用 `request.client.host` | 默认只信任本机 |
| Django / Flask + Gunicorn | Gunicorn 不改写客户端 IP；Flask 用 Werkzeug 的 `ProxyFix(x_for=<可信代理层数>)`，Django 用 django-ipware 等按可信代理解析 | `request.META["REMOTE_ADDR"]` 是代理地址 |

TS 补充：Express 用 `app.set('trust proxy', <跳数或网段>)` 后读取 `req.ip`，原理相同。

> ⚠️ **注意**：`forwarded-allow-ips='*'`、`internal-proxies` 设为空（信任全部）、Express `trust proxy: true` 都表示信任所有来源的转发头，**只有在应用不可能被绕过代理直接访问时才安全**。如果应用端口直接暴露在公网，任何人都能伪造 IP。标准 `Forwarded` 头（RFC 7239）语义更清晰，但支持度不如 `X-Forwarded-*` 普遍，两者不要混用。

### 4.3 CDN 与缓存头

CDN 与浏览器是否缓存一个响应，由服务端返回的 `Cache-Control` 等头决定。服务端要对**带用户数据的接口**格外小心：

| 响应类型 | 建议的头 | 说明 |
|---|---|---|
| 带用户数据的 API | `Cache-Control: private, no-store` | 防止 CDN 或共享缓存把 A 用户的数据返回给 B；Spring Security 默认会为响应加上禁止缓存的头 |
| 公共只读 API | 短 `max-age` + 正确的 `Vary` | 按 `Accept-Language` 等维度区分时必须写进 `Vary` |
| 带内容哈希的静态资源 | `public, max-age=31536000, immutable` | 前端构建产物，文件名变化即失效 |
| SSE / 流式响应 | `no-cache`，并在 CDN 规则中对该路径关闭缓存 | FastAPI 内置 SSE 会自动设置 |

CDN 默认是否缓存动态路径取决于厂商和规则，**对 `/api/` 显式配置"不缓存"**，不要依赖默认行为。缓存体系的完整讨论见 [06 章](../L2-核心能力/06-缓存与Redis.md) 与 [16 章](../L4-工程与部署/16-部署架构与云.md)。

---

## 五、CORS：服务端视角

### 5.1 服务端负责什么

CORS 是**浏览器**执行的策略，服务端只负责"声明允许谁"。浏览器发起跨源请求时：

- **简单请求**（GET / HEAD / POST，且 Content-Type 为表单或 `text/plain`）：直接发送，根据响应头决定是否把结果交给 JS
- **预检请求**：`Content-Type: application/json`、自定义头（`Authorization`、`Idempotency-Key`）、PUT / DELETE 等，浏览器先发 `OPTIONS`，服务端用以下响应头回答：

| 响应头 | 含义 |
|---|---|
| `Access-Control-Allow-Origin` | 允许的源，**一个具体值**或 `*` |
| `Access-Control-Allow-Credentials: true` | 允许携带 Cookie / HTTP 认证 |
| `Access-Control-Allow-Methods` / `-Headers` | 预检时声明允许的方法与请求头 |
| `Access-Control-Expose-Headers` | 允许 JS 读取的响应头（如 `X-Request-Id`） |
| `Access-Control-Max-Age` | 预检结果缓存秒数（浏览器会封顶，Chromium 为 2 小时） |
| `Vary: Origin` | 按 Origin 动态返回时必须加，否则 CDN / 浏览器缓存会串；Spring 与 Starlette 的 CORS 实现会自动添加 |

### 5.2 常见错误配置

| 错误 | 后果 |
|---|---|
| `Allow-Origin: *` + `Allow-Credentials: true` | 浏览器直接拒绝。开发者随后常"修复"为反射 Origin，引出下一条 |
| **原样反射请求的 Origin** + 允许凭据 | 任何网站都能以用户身份读取接口数据，等于没有同源保护 |
| 用 `endsWith("example.com")` / 包含匹配 / 未转义的正则 | `evilexample.com`、`example.com.evil.io` 均可通过 |
| 允许 `null` 源 | 沙箱 iframe、本地文件都会发送 `Origin: null`，攻击者容易构造 |
| 预检 `OPTIONS` 被鉴权拦截返回 401 | 前端只看到"CORS 错误"，真实原因被掩盖 |
| 错误响应（401 / 500 / 网关 502）不带 CORS 头 | 同上：浏览器报 CORS 错误，开发者误以为是 CORS 配置问题 |
| Nginx / 网关和应用都加了 CORS 头 | 响应里出现两个 `Access-Control-Allow-Origin`，浏览器拒绝 |

**反例 → 正例**（Spring Security；CORS 必须在鉴权之前处理，否则预检请求会被拦成 401）：

```java
// ❌ 反例：通配模式 + 凭据，效果等同反射任意 Origin
config.setAllowedOriginPatterns(List.of("*"));
config.setAllowCredentials(true);

// ✅ 正例：精确白名单来自配置，按环境区分；交给 Spring Security 在过滤器链前端处理
@Bean
CorsConfigurationSource corsConfigurationSource(AppProperties props) {
    var config = new CorsConfiguration();
    config.setAllowedOrigins(props.cors().allowedOrigins());   // https://app.example.com 等精确值
    config.setAllowCredentials(true);
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("Content-Type", "Authorization", "Idempotency-Key"));
    config.setExposedHeaders(List.of("X-Request-Id"));
    config.setMaxAge(Duration.ofHours(1));
    var source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
// SecurityFilterChain 中启用：http.cors(Customizer.withDefaults())
```

各框架的危险组合与正确配置：

| 框架 | 危险组合 | 实际效果 | 正确做法 |
|---|---|---|---|
| Spring MVC / Security | `allowedOrigins("*")` + `allowCredentials(true)` | 处理请求时直接抛异常 | 用 `CorsConfigurationSource` 配精确列表；用 `@CrossOrigin` / `CorsRegistry` 配置但 Spring Security 中没有启用 `http.cors(...)` 时，预检会被鉴权拦截 |
| Spring MVC / Security | `allowedOriginPatterns("*")` + `allowCredentials(true)` | 能运行，但等同反射任意 Origin | 模式只用于受控的子域，如 `https://*.example.com` |
| Spring Cloud Gateway | 网关的 `globalcors` 与下游服务同时配置 | 响应头重复 | 只在网关一处配置，或用 `DedupeResponseHeader` 过滤器去重 |
| FastAPI / Starlette | `allow_origins=["*"]` + `allow_credentials=True` | 中间件回显请求的 Origin，对所有站点开放 | `allow_origins` 写精确列表；`allow_origin_regex` 会整串匹配，但 `.` 必须转义 |
| Django（django-cors-headers） | `CORS_ALLOW_ALL_ORIGINS = True` + `CORS_ALLOW_CREDENTIALS = True` | 回显请求的 Origin | 用 `CORS_ALLOWED_ORIGINS` 精确列表 |

> 🎯 **落地要点**：**CORS 不是访问控制**。它只限制"浏览器里的 JS 能否读到响应"，挡不住 curl、脚本和服务端调用，也不能替代 CSRF 防护（SameSite Cookie、CSRF Token，见 [07 章](../L2-核心能力/07-认证授权与Web安全.md)）。接口的安全仍然靠鉴权与授权。前后端同域部署（反代把 `/api` 转到后端）可以彻底绕开 CORS，是最简单的方案。

---

## 六、SSE 与 WebSocket 的服务端实现

### 6.1 服务端视角的选型

| | SSE | WebSocket |
|---|---|---|
| 协议 | 普通 HTTP 响应，`Content-Type: text/event-stream` | HTTP Upgrade 后切换为独立协议 |
| 方向 | 服务端 → 客户端 | 双向 |
| 经过代理 / 网关 | 与普通 HTTP 一样，只需关闭缓冲 | 需要代理显式支持 Upgrade |
| 鉴权 | 与普通接口相同（Cookie / Authorization 头） | 浏览器 API 不能自定义请求头，需另行设计 |
| 断线续传 | 协议内置 `id` + `Last-Event-ID` | 自行实现 |
| AI 场景 | **对话流式输出的默认选择** | 实时语音、协同编辑、高频双向交互 |

AI 应用的事件类型设计（文本增量、工具调用、运行状态等）见 [企业级 04 章 2.3 节](../../企业级AI应用开发实战/04-AI交互层-流式协议与生成式UI.md#23-应用层事件模型)，本节只讲传输层的服务端实现。

### 6.2 SSE 协议要点

SSE 响应体由若干"事件"组成，事件之间用空行分隔，每行一个字段：

| 字段 | 作用 |
|---|---|
| `data:` | 事件内容，通常是一行 JSON；多行 `data:` 会被拼接 |
| `event:` | 事件类型，省略则为 `message`；前端按类型分发 |
| `id:` | 事件 ID，断线重连时浏览器会在 `Last-Event-ID` 请求头里带回 |
| `retry:` | 告诉浏览器断线后多久重连（毫秒） |
| 以 `:` 开头的行 | 注释，客户端忽略，常用作心跳 |

- 浏览器原生 `EventSource` **只支持 GET、不能自定义请求头**，但会自动重连并携带 `Last-Event-ID`
- 用 `fetch` 读取流（以支持 POST 和自定义头）时，**重连与 `Last-Event-ID` 都要前端自己实现**
- 推荐拆成两个接口：`POST /api/runs` 创建任务并返回 `runId`，`GET /api/runs/{runId}/events` 订阅事件流。**生成过程与连接解耦**，断线、刷新页面都能续上

### 6.3 断线重连与续传

```mermaid
sequenceDiagram
    participant FE as 浏览器
    participant API as 应用实例
    participant ST as 事件存储（Redis Stream / DB）
    participant W as 生成任务

    FE->>API: POST /api/runs
    API->>W: 启动后台生成
    API-->>FE: 202 + runId
    FE->>API: GET /api/runs/r1/events
    W->>ST: 逐条写入事件 seq=1..40
    API-->>FE: id=1..40 的事件
    Note over FE,API: 网络切换，连接断开
    W->>ST: 继续写入 seq=41..60
    FE->>API: 重连，Last-Event-ID: 40
    API->>ST: 读取 seq 大于 40 的事件
    API-->>FE: 补发 41..60，之后继续实时推送
```

要点：事件带**单调递增的序号**并持久化；订阅接口先补发 `Last-Event-ID` 之后的历史，再接实时流；重连可能落到另一个实例，所以事件不能只存在原实例内存里。任务的持久化执行见 [08 章](../L2-核心能力/08-异步任务与消息队列.md) 和 [企业级 06 章](../../企业级AI应用开发实战/06-Agent工程化-从Loop到生产.md#六人机协同与持久化执行)。

两种模式对"断开"的处理不同，评审时先分清是哪一种：

| 模式 | 客户端断开时 | 用户点"停止"时 |
|---|---|---|
| **直连流式**：一个请求内调用模型并边收边转发 | 立即取消下游模型调用，否则模型继续生成、继续计费 | 同左 |
| **任务 + 订阅**：上图的模式 | 只释放本次订阅，生成任务继续，以便重连续传 | 调用显式的取消接口（如 `POST /api/runs/{runId}/cancel`），由任务侧中止模型调用 |

### 6.4 SSE 服务端实现：Spring 与 FastAPI

| 关注点 | Spring MVC | Spring WebFlux / Spring AI | FastAPI | Django / Flask |
|---|---|---|---|---|
| 写法 | `SseEmitter`；也可直接返回 `Flux<ServerSentEvent<T>>` | 返回 `Flux<ServerSentEvent<T>>`；Spring AI 的 `ChatClient` 流式调用本身返回 `Flux`，MVC 项目也能直接返回 | 0.135 起内置 `fastapi.sse.EventSourceResponse` + `yield`；旧项目常见 `StreamingResponse` 手写或 sse-starlette | Django 在 ASGI 下用 `StreamingHttpResponse` + 异步生成器；Flask 用生成器响应 |
| 默认超时 | `SseEmitter` 不传超时则用 `spring.mvc.async.request-timeout`，再不配置则为 Tomcat 默认 30 秒，**流会在 30 秒时被切断** | 无总时长限制 | 无总时长限制 | WSGI `sync` worker 下单个请求超过 Gunicorn `timeout`（默认 30 秒）会被杀掉 |
| 心跳 | 自行定时发送注释事件 | 用 `Flux.interval` 合并心跳 | **自动**：15 秒没有消息时发送一条 ping 注释 | 自行实现 |
| 代理缓冲 | 自行加 `X-Accel-Buffering: no` | 同左 | **自动**设置 `X-Accel-Buffering: no` 与 `Cache-Control: no-cache` | 自行设置 |
| 客户端断开 | 写入失败时触发 `onError` / `onCompletion` 回调，在回调里释放订阅 | 订阅被取消，上游 `Flux`（包括模型流）随之取消 | 生成器被关闭，在 `finally` 中释放 | WSGI 下通常要到下一次写入才发现 |
| 资源占用 | 异步请求，不长期占用 Tomcat 工作线程 | 事件循环 | 事件循环 | **WSGI `sync` worker 下每条流独占一个 worker**；Dify 等项目因此使用 gevent worker |

FastAPI 的实现最简洁，下面的示例完成了建流前鉴权与归属校验、`Last-Event-ID` 续传和断开清理，心跳与防缓冲头由框架自动处理：

```python
from fastapi.sse import EventSourceResponse, ServerSentEvent

async def get_owned_run(run_id: str, user: CurrentUser, runs: RunRepoDep) -> Run:
    run = await runs.get_owned(run_id, owner_id=user.id)
    if run is None:
        raise HTTPException(404)        # 依赖在建流之前执行，此时还能返回正常的错误响应
    return run

@router.get("/api/runs/{run_id}/events", response_class=EventSourceResponse)
async def run_events(run: Annotated[Run, Depends(get_owned_run)],
                     last_event_id: Annotated[int | None, Header()] = None,   # 对应请求头 Last-Event-ID
                     ) -> AsyncIterable[ServerSentEvent]:
    sub = await event_store.subscribe(run.id, after=last_event_id or 0)       # 先补发历史，再接实时事件
    try:
        async for ev in sub:
            yield ServerSentEvent(data=ev.data, event=ev.type, id=str(ev.seq))
    finally:
        await sub.close()               # 客户端断开时生成器被关闭，只释放订阅；停止生成走取消接口（6.3 节）
```

Spring MVC 的等价实现要点：

- 用 `SseEmitter` 时**显式传入超时**（或配置 `spring.mvc.async.request-timeout`），否则沿用 Tomcat 默认 30 秒，表现为"长回答总在 30 秒处断掉"
- 鉴权与归属校验在返回 `SseEmitter` 之前完成，不属于当前用户就直接返回 404
- 用调度线程池定时 `send(SseEmitter.event().comment("ping"))`，在 `onCompletion` / `onError` / `onTimeout` 中取消心跳与事件订阅，避免泄漏
- 直连流式场景优先返回 Spring AI 的 `Flux`：客户端断开时订阅被取消，模型调用随之中止，不需要手写清理逻辑

> ⚠️ **注意**：FastAPI 0.135 之前没有 `fastapi.sse`，常见写法是 `StreamingResponse` 手写 `data:` 行（[企业级 04 章 2.4 节](../../企业级AI应用开发实战/04-AI交互层-流式协议与生成式UI.md#24-最小实现python-服务端输出-sse)）或第三方库 sse-starlette，两者的 `EventSourceResponse` 用法不同，复制示例前先看导入路径。

### 6.5 反代缓冲与压缩

本地流式正常、部署后变成"一次性吐出"，几乎都是中间层在缓冲：

| 环节 | 处理 |
|---|---|
| Nginx | `proxy_buffering off;`，或由应用返回 `X-Accel-Buffering: no`（只对该响应生效，更精确） |
| 压缩 | 网关 / 应用的压缩中间件会攒够数据再压缩发出，对 `text/event-stream` 关闭压缩（Spring Boot 的 `server.compression`、FastAPI 的 `GZipMiddleware` 都要检查） |
| CDN | 流式接口不缓存、不压缩；确认 CDN 支持流式回源 |
| 空闲超时 | 心跳间隔 < 链路上最小的读超时（Nginx `proxy_read_timeout` 默认 60 秒） |

一份覆盖上游连接复用、SSE 与 WebSocket 的 Nginx 配置：

```nginx
upstream app {
    server 10.8.0.11:8080;
    server 10.8.0.12:8080;
    keepalive 32;                          # 1.29.7 起为默认值，更早版本必须显式写
}
server {
    location /api/ {
        proxy_pass http://app;
        proxy_http_version 1.1;            # 1.29.7 起为默认值；旧版本不写则对上游用短连接
        proxy_set_header Connection "";    # 旧版本需清掉 Connection 头才能复用上游连接
        proxy_set_header X-Forwarded-For $remote_addr;   # 边缘入口：覆盖客户端传入的值（4.2 节）
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    location /api/runs/ {                  # SSE
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        gzip off;
        proxy_read_timeout 300s;           # 两次读之间的最大间隔，不是总时长
    }
    location /ws/ {                        # WebSocket
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;          # 无数据时多久断开，需大于心跳间隔
    }
}
```

K8s 中的流式路由用 Gateway API 配置超时，各实现对流式响应的计时语义不同，要在生产链路上实测（[15 章](../L4-工程与部署/15-Kubernetes核心与实践.md)）；已退役的 Ingress-NGINX 注解写法不要再用。

### 6.6 WebSocket 的服务端要点

| 问题 | 要点 |
|---|---|
| **鉴权** | 浏览器 WebSocket API 不能带 `Authorization` 头。可用 Cookie（**必须校验 `Origin`**，防跨站 WebSocket 劫持），或先通过 HTTP 接口换取秒级过期的一次性票据放在 URL 中；不要把长期 Token 放进 URL（会进入访问日志） |
| **心跳** | 用 ping / pong 帧检测死连接并保活；服务端发现超时未响应的连接要主动关闭释放资源 |
| **粘性会话** | 连接建立后天然固定在一个实例上，WebSocket 本身不需要粘性；需要粘性的是 Socket.IO 等库的长轮询回退（同一会话的多个 HTTP 请求必须落到同一实例） |
| **跨实例推送** | 用户 A 连在实例 1，触发事件的请求落在实例 2：通过 Redis Pub/Sub、消息队列等广播，由持有连接的实例推送 |
| **负载不均** | 长连接不会自动重新分布，新扩容的实例长时间没有连接；按连接数而非 CPU 扩缩容 |
| **发布与重连风暴** | 实例下线时所有连接同时断开、同时重连。服务端优雅关闭时先通知客户端，客户端重连加**指数退避 + 随机抖动** |
| **资源上限** | 每个连接占用一个文件描述符和若干内存，监控连接数，调整 `ulimit -n` |

两大生态的实现方式：

| 关注点 | Java（Spring） | Python |
|---|---|---|
| 实现 | Spring WebSocket（`WebSocketHandler`）；需要订阅 / 广播语义时用 STOMP over WebSocket（`@MessageMapping`） | FastAPI / Starlette 的 `WebSocket`；Django Channels；需要 Socket.IO 协议时用 python-socketio |
| Origin 校验 | **默认只接受同源**；AI 常改成 `setAllowedOrigins("*")` / `setAllowedOriginPatterns("*")`，等于放开跨站劫持 | Starlette **不校验** Origin，要在握手时自行检查；Channels 用 `AllowedHostsOriginValidator` 包裹路由 |
| 跨实例推送 | STOMP 的 broker relay 接 RabbitMQ 等外部消息代理；或自行订阅 Redis Pub/Sub | Channels 的 Redis channel layer（channels-redis）；python-socketio 的 Redis 管理器；或自行订阅 Redis Pub/Sub |
| 运行环境 | Tomcat / Jetty（MVC）、Netty（WebFlux） | ASGI 服务器（Uvicorn 等）；WSGI 同步 worker 不适合长连接 |

---

## 七、超时链路

### 7.1 每一层都有超时

```mermaid
graph LR
    B["浏览器<br/>fetch 默认无超时"] --> C["CDN<br/>源站读超时"]
    C --> L["负载均衡<br/>空闲超时"]
    L --> N["Nginx / 网关<br/>读超时"]
    N --> A["应用<br/>请求总预算"]
    A --> D["下游 / 模型<br/>客户端超时"]
```

**请求超时的配置规则：外层 > 内层，逐层留余量。** 让最内层先超时，应用才能在掌握上下文的地方返回结构化错误、记录日志、取消下游调用；反过来，如果 Nginx 先超时，用户看到一个通用 504，应用却还在继续等模型、继续计费。

| 层 | 关键配置 | 默认值（以所用版本文档为准） |
|---|---|---|
| 浏览器 | `AbortSignal.timeout()` | `fetch` 无默认超时 |
| CDN | 源站读超时 | Cloudflare 默认 125 秒，超时返回 524，仅企业版可调 |
| 云 LB | 空闲超时 | AWS ALB 默认 60 秒 |
| Nginx | `proxy_connect_timeout` / `proxy_read_timeout` / `proxy_send_timeout` | 均为 60 秒；读超时指两次读之间的间隔 |
| Spring Cloud Gateway | 全局 `httpclient.response-timeout` 与路由级 `response-timeout` 元数据 | 不配置则不限制；属性前缀随版本调整，以所用版本文档为准 |
| Spring MVC 异步 / SSE | `spring.mvc.async.request-timeout` | 不配置则用 Tomcat 默认 30 秒 |
| Gunicorn | `--timeout` | 30 秒：`sync` worker 处理单个请求超过它会被 master 杀掉重启 |
| Uvicorn | `--timeout-keep-alive` | 5 秒；不限制单个请求时长 |
| 应用 → 下游（Java） | Boot 4 `spring.http.clients.connect-timeout` / `read-timeout` | 不配置时取决于底层客户端；JDK `HttpClient` 没有默认请求超时 |
| 应用 → 下游（Python） | httpx `Timeout`、requests 的 `timeout` 参数 | httpx 默认 5 秒；`requests` 没有默认超时 |
| 模型 SDK | `timeout` / `max_retries` | OpenAI 官方 SDK 默认 10 分钟、自动重试 2 次 |
| 数据库 | 语句超时 | PostgreSQL `statement_timeout` 默认不限制；MySQL `max_execution_time` 默认 0（不限制，且只作用于 SELECT）（[05 章](../L2-核心能力/05-数据库与数据建模.md)） |
| 连接池 | 获取连接超时 | HikariCP `connection-timeout` 30 秒；SQLAlchemy `pool_timeout` 30 秒 |

> ⚠️ **注意**：两类超时方向相反。**请求超时**是外层大于内层；**keep-alive 空闲超时**是接收方大于发送方（3.2 节）。两条规则针对不同问题，不要混淆。

### 7.2 用"剩余预算"代替固定超时

一个请求依次调用多个下游时，每个下游都用固定 30 秒超时，总耗时可能远超外层限制。更好的做法是请求进入时确定**截止时间**（deadline），每次调用下游时取 `min(本调用上限, 剩余时间)`。例如 Nginx 读超时 60 秒，应用总预算定为 50 秒：检索先用掉 3 秒，模型调用的超时就是 `min(45, 47)` 秒。

| 场景 | 做法 |
|---|---|
| Python | 在入口用 `async with asyncio.timeout(50):`（3.11+）或 AnyIO 的 `fail_after` 包住整个处理过程，超时会取消其中所有 `await`；单次调用再把剩余时间传给 httpx 的 `timeout` |
| Java | 入口计算 deadline 放进请求上下文，调用下游前用剩余时间设置该次调用的超时（如 `CompletableFuture.orTimeout`、Resilience4j TimeLimiter）；结构化并发（[02 章 1.4](./02-Java企业级生态与研发流程.md#14-虚拟线程对并发模型的改变)）正式发布后可统一取消子任务 |
| 跨服务 | gRPC 原生在服务间传递 deadline；HTTP 调用通过团队约定的请求头传递剩余时间或截止时间，下游据此设置自己的预算（[03 章 10.2](./03-Python企业级生态与工程化.md#102-通信契约与类型共享)） |

### 7.3 LLM 长请求的超时陷阱

| 陷阱 | 现象 | 处理 |
|---|---|---|
| 非流式调用 + 长输出 | 生成要 90 秒，Nginx 60 秒切断返回 504，模型仍在后台生成并计费 | 改为流式；或调大该路由的读超时并让应用总预算小于它 |
| 流式但首 token 很慢 | 推理模型"思考"阶段长时间无输出，被链路某一层的读超时切断 | 先发送响应头与心跳；读超时按"最长静默时间"而非总时长设置 |
| 网关读超时 < SDK 超时 | 网关已返回 504，SDK 还在等 | 应用总预算 < 网关读超时 < CDN 读超时 |
| `SseEmitter` 未设超时 | 长回答总在 30 秒处断掉 | 显式设置超时或配置 `spring.mvc.async.request-timeout`（6.4 节） |
| **504 之后客户端重试** | 第一次生成其实成功了，重试又生成一次，**重复计费、重复写入** | 写操作带幂等键（[04 章](../L2-核心能力/04-API设计.md)） |
| SDK 自动重试叠加业务重试 | SDK 重试 2 次 × 业务重试 3 次 × 网关重试，流量放大十几倍 | 只在一层重试，其余层关闭 |
| 用户点"停止"后服务端继续 | 连接断了，模型调用仍在跑 | 直连流式：监听断开并取消下游；任务模式：提供取消接口（6.3 节） |
| 分钟级任务（深度研究、批量入库） | 任何 HTTP 超时都撑不住 | 改为异步任务：提交返回任务 ID，前端订阅进度或轮询（[04 章](../L2-核心能力/04-API设计.md)、[08 章](../L2-核心能力/08-异步任务与消息队列.md)） |

---

## 八、常用调试

### 8.1 命令行

```bash
ss -s                                           # 各状态连接总数
ss -tan state time-wait | wc -l                 # TIME_WAIT 数量
ss -tanp state close-wait                       # CLOSE_WAIT 及所属进程
curl -v https://api.example.com/health          # 解析到的 IP、TLS 握手、请求头与响应头
curl -sS -o /dev/null -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' \
  https://api.example.com/health                # 各阶段耗时：慢在 DNS、建连、TLS 还是服务端
curl -N -H 'Accept: text/event-stream' -H 'Last-Event-ID: 40' -H "Authorization: Bearer $TOKEN" \
  https://api.example.com/api/runs/r1/events    # -N 关闭 curl 输出缓冲，逐块查看 SSE
curl --resolve api.example.com:443:10.8.0.12 https://api.example.com/health   # 绕过 DNS 直连某节点
curl -i -X OPTIONS https://api.example.com/api/chat -H 'Origin: https://app.example.com' \
  -H 'Access-Control-Request-Method: POST' -H 'Access-Control-Request-Headers: content-type,authorization'  # 模拟预检
openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null   # 证书链与有效期
dig api.example.com +noall +answer              # 解析结果与剩余 TTL
```

`--http2`、`--http3` 可以强制协议版本（后者需要 curl 编译时支持 HTTP/3）。端口、连接、抓包与 JVM / Python 进程排障见 [13 章](../L4-工程与部署/13-Linux与排障命令.md)。

### 8.2 浏览器 DevTools 与服务端日志对照

**第一步：确认错误是谁返回的。** 同样是 502 / 504，来自 CDN、LB、Nginx、网关还是应用，排查方向完全不同：

| 状态码 | 通常含义 | 怎么判断来源 |
|---|---|---|
| 499 | Nginx 记录：客户端在响应前主动断开（用户关页面、前端超时） | 只出现在 Nginx 日志中 |
| 502 | 代理收到上游的无效响应或连接被重置：上游崩溃、keep-alive 超时不匹配、Gunicorn 杀掉了超时的 worker | 响应体是代理的 HTML 错误页，而非应用的 JSON |
| 503 | 无可用实例、限流、维护 | 看 `Server` 头与响应体格式 |
| 504 | 代理或网关等待上游超时 | 比对耗时是否恰好等于某一层的超时值 |
| 524 | Cloudflare 等待源站响应超时 | CDN 品牌错误页 |

> 🎯 **落地要点**：如果某个错误**总是在整数秒（30、60、120、125、300）时出现**，几乎可以断定是某一层的超时配置（Tomcat 异步 30 秒、Gunicorn 30 秒、Nginx 60 秒、Cloudflare 125 秒……），而不是业务逻辑问题。

**第二步：用请求 ID 串起两端。** 应用在入口生成请求 ID（或使用 W3C `traceparent`），写入所有日志，并通过响应头 `X-Request-Id` 返回（跨域时加入 `Access-Control-Expose-Headers`）。前端报错时带上这个 ID，后端直接按 ID 检索日志与链路（[18 章](../L4-工程与部署/18-可观测性与线上排障.md)）。

**第三步：对照 Timing 面板与服务端耗时。**

| DevTools Timing | 对应环节 | 如果偏大 |
|---|---|---|
| Queueing / Stalled | 浏览器内排队 | HTTP/1.1 下同源连接数已满（如多条 SSE 长连接） |
| DNS Lookup | DNS 解析 | DNS 服务慢或 TTL 过短 |
| Initial connection / SSL | TCP + TLS 握手 | 没有复用连接；地理距离远 |
| Waiting for server response（TTFB） | 服务端处理 + 中间各层 | 与应用日志中的请求耗时对比：两者接近说明慢在应用；差距大说明慢在代理、网关或排队 |
| Content Download | 响应体传输 | 响应过大；流式接口这里就是整个生成时长 |

---

## 九、AI 代码审查清单

### 9.1 连接与客户端

- [ ] 请求处理函数内没有新建 HTTP 客户端、数据库连接池、Redis 客户端、模型 SDK 客户端（`newHttpClient()`、`new RestTemplate()`、`httpx.AsyncClient()`、`OpenAI()`）；全部在启动时创建并复用
- [ ] 每个 HTTP 客户端都配置了连接超时与读超时：Java 用 `spring.http.clients.*` 或客户端构造参数，Python 显式传 `timeout`（`requests`、JDK `HttpClient` 默认不超时）
- [ ] 连接池大小有显式配置，并与下游的连接 / 并发限制匹配（Apache HttpClient 5 默认每个目标主机只有 5 个连接）
- [ ] 应用停机时关闭客户端与连接池（Bean 销毁、`lifespan` 中 `aclose()`）
- [ ] 响应体在所有分支都被消费或关闭（避免连接不归还、CLOSE_WAIT 堆积）

### 9.2 TLS 与代理

- [ ] 非本地调试代码中没有关闭证书校验：Python `verify=False`、Java 信任所有证书的 `TrustManager` / `HostnameVerifier`、Node `NODE_TLS_REJECT_UNAUTHORIZED=0`；私有 CA 通过信任库或 SSL Bundle 配置
- [ ] 客户端 IP 通过框架的可信代理配置获取（Spring `forward-headers-strategy` + `internal-proxies`、Uvicorn `--forwarded-allow-ips`），没有直接取 `X-Forwarded-For` 的第一个值
- [ ] 可信代理范围是具体网段，而不是"信任全部"或默认的全部私有网段；应用端口不直接暴露公网
- [ ] 应用 keep-alive 空闲超时大于前置 LB / 反代的空闲超时（Tomcat 默认 60 秒等于 ALB 默认值，需要调大）
- [ ] 带用户数据的接口返回 `Cache-Control: private, no-store`，CDN 对 `/api/` 不缓存

### 9.3 CORS

- [ ] 🔴 允许凭据时，`Allow-Origin` 来自精确白名单：没有反射任意 Origin，没有 `allowedOriginPatterns("*")`、`allow_origins=["*"]`、`CORS_ALLOW_ALL_ORIGINS` 与凭据的组合
- [ ] 🔴 Origin 校验没有使用 `endsWith`、包含匹配、未转义或未锚定的正则；不允许 `null`
- [ ] CORS 只在一层配置（网关或应用），响应中没有重复的 CORS 头
- [ ] 预检 `OPTIONS` 不经过鉴权（Spring Security 中启用 `http.cors(...)`）；错误响应同样带 CORS 头

### 9.4 SSE / WebSocket

- [ ] 🔴 流式接口在建流之前完成鉴权与资源归属校验
- [ ] 🔴 使用 Cookie 鉴权的 WebSocket 握手校验 `Origin`（Spring 没有放开为 `*`，Starlette 自行检查）；长期 Token 不放在 URL 中
- [ ] 直连流式在客户端断开后取消下游模型调用；任务模式提供显式取消接口
- [ ] `SseEmitter` 显式设置了超时，没有沿用 30 秒默认值
- [ ] 流式响应关闭了反代缓冲和压缩（`X-Accel-Buffering: no` 或 `proxy_buffering off`）
- [ ] 有心跳，间隔小于链路上最小的读 / 空闲超时
- [ ] 事件带递增 ID 并持久化，支持 `Last-Event-ID` 续传；生成任务不依赖连接存活
- [ ] 跨实例推送通过 Pub/Sub 或消息代理实现，而非假设所有连接在同一实例；Django / Flask 的流式接口没有跑在 WSGI `sync` worker 上

### 9.5 超时链路

- [ ] 🔴 504 后可能被重试的写操作（尤其是计费、生成并落库）带幂等键
- [ ] 应用对下游的总超时 < Nginx / 网关读超时 < LB / CDN 超时；Spring Cloud Gateway 配置了 `response-timeout`
- [ ] 重试只在一层发生，模型 SDK 自带的重试已计入或关闭
- [ ] 多个下游串行调用时使用剩余预算，而不是各自固定超时
- [ ] 分钟级任务使用异步任务 + 进度订阅，而不是一个长 HTTP 请求

---

## 本章小结

- 建连很贵：TCP + TLS 至少 2 个 RTT。**短连接会堆积 TIME_WAIT、耗尽端口**；CLOSE_WAIT 堆积几乎一定是代码没关连接
- HTTP 客户端、连接池、SDK 客户端必须**全局单例复用**：Java 注入 Boot 配置好的 `RestClient.Builder` 或用 HTTP Service Client，Python 在 `lifespan` 中创建 httpx 客户端；这是 AI 生成代码最高频的错误之一
- keep-alive 空闲超时要求**接收方大于发送方**（Tomcat 默认 60 秒与 ALB 相等、Uvicorn 5 秒、Gunicorn 2 秒都要调），否则出现低频随机 502；请求超时要求**外层大于内层**
- Nginx 1.29.7 起默认复用上游连接，旧版本仍需显式配置；代理、LB、CDN、网关职责不同但常合并部署
- **真实 IP 只能通过可信代理配置获取**：Spring 的 `internal-proxies` 默认信任全部私有网段，Uvicorn 默认只信任本机，Gunicorn 不改写客户端 IP
- CORS 是浏览器策略不是访问控制；**反射 Origin + 凭据**是最危险的配置，Spring 的 `allowedOriginPatterns("*")`、Starlette 与 django-cors-headers 的"全部源 + 凭据"都会回显 Origin
- SSE 是 AI 流式输出的默认选择：**建流前鉴权、心跳、事件 ID 与续传、关闭反代缓冲、区分直连与任务模式的取消语义**；FastAPI 内置 SSE 自动处理心跳与防缓冲头，Spring 的 `SseEmitter` 要显式设超时；WebSocket 额外要解决 Origin 校验、跨实例推送与重连风暴
- LLM 长请求要从链路整体设计超时，504 之后的重试会导致**重复计费**；分钟级任务改为异步任务；排障先判断"错误是谁返回的"，再用请求 ID 串起浏览器与服务端日志

## 练习

1. 写一个调用下游接口的小服务（Spring Boot 或 FastAPI 任选），分别实现"每次请求新建客户端"和"全局复用客户端"两个版本，用压测工具以 200 QPS 压 1 分钟，用 `ss -s` 和 `ss -tan state time-wait | wc -l` 对比两者的连接状态和 P99 延迟；Spring 版本再把底层换成 Apache HttpClient 5，观察默认每路由 5 个连接对吞吐的影响
2. 用 Nginx 反代一个 SSE 接口，依次验证：默认配置下流式是否被缓冲；加 `X-Accel-Buffering: no` 后的效果；把 `proxy_read_timeout` 设为 10 秒、心跳设为 15 秒时会发生什么；再把心跳改为 5 秒。用 Spring 的 `SseEmitter` 不设超时重复一次，确认 30 秒断流现象
3. 实现第六节的"创建任务 + 订阅事件流"模式：生成过程写入 Redis Stream，订阅接口支持 `Last-Event-ID` 续传，并提供取消接口。用浏览器 `EventSource` 连接后断网 10 秒再恢复，确认没有丢事件、没有重复事件；点击停止后确认模型调用确实中止
4. 为你的 AI 对话接口画出完整的超时链路图，列出每一层的实际配置值，检查是否满足"外层大于内层"与"keep-alive 接收方大于发送方"，并用 `curl -w` 测量各阶段耗时
5. 审查一个项目的 CORS 与真实 IP 配置：分别在网关和应用中搜索 CORS 相关配置，确认只有一层生效、白名单精确；用 `curl -H 'X-Forwarded-For: 1.2.3.4'` 直接请求应用与经由代理请求，确认日志与限流使用的是哪个 IP
