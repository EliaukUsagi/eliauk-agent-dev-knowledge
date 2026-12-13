# 02 Java 企业级生态与研发流程

> 本章目标：建立 **Java 企业级生态的全景地图**——JDK 与 JVM 的基本直觉、Spring 全家桶与 Spring Cloud 的现状、国内企业常见的 Spring Cloud Alibaba 与中间件组合、数据访问与工程化（Maven / Gradle 多模块）、研发规范与流程；能**看懂一个陌生的 Spring Boot 项目**，评审 AI 生成的 Spring 代码，并为 AI 应用做出合理的 Java / Python 分工。
>
> 版本基线（2026 年 11 月核实）：
> - **JDK**：Java 25 LTS（2025 年 9 月）为新项目基线；最新特性版本为 JDK 27（2026 年 9 月）；下一个 LTS 计划为 Java 29（2027 年 9 月）
> - **Spring**：Spring Boot 4.1.x（2026 年 6 月发布，基于 Spring Framework 7.0）；4.0.x 开源支持至 2026 年 12 月底；Boot 4.2 与 Framework 7.1 处于 RC 阶段；**Spring Boot 3.5 的开源支持已于 2026 年 6 月底结束**
> - **Spring Cloud 2025.1.x**（适配 Boot 4.0 / 4.1）；**Spring Cloud Alibaba 2025.1.0.0**（官方对应 Boot 4.0.x）
> - **构建**：Maven 3.10（Maven 4 仍为 RC）、Gradle 9.x
> - 国内中间件的版本、活跃度与许可证见第四节；所有版本以官方发布页为准
>
> 边界：并发模型原理见 [00 章第三节](./00-前端到后端的思维切换.md#三进程线程协程与并发模型)；Python 生态见 [03 章](./03-Python企业级生态与工程化.md)；本章只给生态地图与评审要点，数据库、缓存、消息、部署等细节在后续各章展开。

---

## 一、Java 在企业中的位置

### 1.1 为什么企业后端多是 Java

| 优势 | 说明 |
|---|---|
| 生态完整 | 事务、安全、批处理、消息、调度、企业集成都有成熟方案，Spring 一套体系覆盖大部分需求 |
| 静态强类型 + 大型工程能力 | 编译期检查、IDE 重构可靠，适合几十人协作、维护十年的系统 |
| 中间件"母语" | Nacos、RocketMQ、Dubbo、Seata、ShardingSphere 等国内主流中间件都用 Java 实现，Java 客户端是一等公民 |
| 人才与规范 | 国内后端招聘以 Java 为主，有《Java 开发手册》这类行业通行规范 |
| 长期支持 | LTS 版本有多年补丁，向后兼容性好，存量系统可以长期运行 |

代价同样明确：**启动慢、内存占用大、样板代码多、Spring 体系学习曲线陡**。对前端工程师来说，难点不在语法，而在 Spring 的"约定 + 注解 + 代理"机制——很多行为不写在代码里，而由框架在启动时装配（第三节）。

### 1.2 JDK 版本现状

Java 每半年发布一个特性版本，**每两年一个 LTS**（长期支持版本）。企业生产环境几乎只用 LTS。

| 版本 | 发布 | 企业现状 |
|---|---|---|
| Java 8 / 11 | 2014 / 2018 | 存量系统仍大量存在；Spring Boot 3 起已不支持 |
| Java 17 | 2021 | Spring Boot 3 / 4 的**最低要求** |
| Java 21 | 2023 | 虚拟线程正式发布；当前存量主力之一 |
| **Java 25** | 2025-09 | **新项目推荐基线**：包含虚拟线程钉住修复、AOT 缓存简化、紧凑对象头等改进 |
| Java 26 / 27 | 2026-03 / 2026-09 | 非 LTS，每个版本只有约半年社区更新，生产一般不用 |
| Java 29 | 计划 2027-09 | 下一个 LTS |

**发行版怎么选**：Java 的源码是开源的 OpenJDK，各厂商在此基础上构建并提供补丁，功能基本一致，差别在**许可证与支持周期**。

| 发行版 | 提供方 | 说明 |
|---|---|---|
| Oracle JDK | Oracle | Java 25 在 NFTC（免费条款）下可免费使用，计划 2028 年 9 月之后的更新改为 OTN 许可；**Oracle JDK 21 自 2026 年 10 月起的更新已改为 OTN 许可，生产使用需商业订阅** |
| Eclipse Temurin | Adoptium（Eclipse 基金会） | 社区默认选择，Docker 官方镜像 `eclipse-temurin` |
| BellSoft Liberica | BellSoft | Spring 官方 Buildpacks 默认 JRE，提供带 CDS 的镜像 |
| Amazon Corretto、Microsoft Build of OpenJDK、Azul Zulu | 云厂商 / 商业公司 | 在对应云上部署时常用 |
| Alibaba Dragonwell、Tencent Kona | 阿里、腾讯 | 国内发行版，覆盖主要 LTS 版本（均已提供 25），附带各自的性能与诊断增强 |

> 🎯 **落地要点**：生产环境默认选 **Temurin、Liberica 或所在云厂商的发行版**，基础镜像与 JDK 版本写进团队基线。看到"服务器上装的是 Oracle JDK"，要确认许可证是否覆盖生产使用——这是企业里真实发生过的合规风险。

### 1.3 JVM 基础直觉

> 📖 **术语**：**JVM**（Java 虚拟机）运行编译后的字节码；**GC**（垃圾回收）自动回收不再使用的对象，回收时可能短暂暂停业务线程（STW，Stop-The-World）；**JIT**（即时编译）在运行中把热点代码编译成机器码。

| 概念 | 一句话 | 对部署与排障意味着什么 |
|---|---|---|
| 堆（Heap） | 对象分配的内存区域，由 GC 管理 | 容器中默认最大堆只占内存限额的 **25%**，通常用 `-XX:MaxRAMPercentage=70~75` 调整（[14 章 3.1](../L4-工程与部署/14-Docker与Compose.md#31-javaspring-boot-分层-jar)） |
| 非堆 | 元空间（类信息）、线程栈、直接内存、JIT 代码缓存 | 容器限额必须给非堆留余量；`-Xmx` 等于限额会被 OOM kill |
| GC | 自动回收；不同收集器在吞吐与停顿之间取舍 | P99 抖动、CPU 突增时先看 GC 日志 |
| JIT 预热 | 先解释执行，热点代码再逐级编译优化 | 新实例前几分钟偏慢；压测要先预热；扩容不能指望"秒级生效" |
| 启动 | Spring Boot 启动要扫描类、创建 Bean、生成代理，通常数秒到数十秒 | K8s 需配置 `startupProbe`；可用 AOT 缓存或 Native Image 缩短（6.5 节） |

| 收集器 | 特点 | 适用 |
|---|---|---|
| **G1** | 默认收集器，吞吐与停顿平衡 | 绝大多数业务服务；JDK 27 起在**所有环境**下默认 G1，此前在 CPU 少于 2 核或内存很小的容器里 JVM 会自动选 Serial GC |
| **ZGC** | 停顿通常在毫秒以下，与堆大小基本无关；JDK 23 起默认分代模式 | 大堆、延迟敏感服务 |
| **Shenandoah** | 低停顿；分代模式在 JDK 25 转正 | 部分发行版提供，选型同 ZGC |
| Parallel / Serial | 吞吐优先、停顿较长 / 单线程 | 离线批处理 / 极小内存的工具进程 |

> ⚠️ **注意**：在 Java 25 上，给 Pod 设置 `cpu: 1` 的 limit 会让 JVM 判定为"小环境"而选择 Serial GC，表现为停顿明显偏长。要么显式指定 `-XX:+UseG1GC`，要么给足 CPU。容器内存与 CPU 的完整说明见 [15 章 5.3](../L4-工程与部署/15-Kubernetes核心与实践.md#53-三栈运行时在容器限额下的行为)。

### 1.4 虚拟线程对并发模型的改变

传统 Spring MVC 是"一个请求一个平台线程"，并发上限受线程池大小约束。Java 21 正式发布**虚拟线程**：由 JVM 调度的轻量线程，遇到阻塞 IO 时自动让出承载线程，代码仍按同步写，却能撑住上万并发等待。

| 变化 | 影响 |
|---|---|
| Spring Boot 开启 `spring.threads.virtual.enabled=true`（默认关闭） | Tomcat 请求处理、`@Async`、定时任务等改用虚拟线程 |
| JDK 24（JEP 491）起 `synchronized` 不再钉住承载线程 | 旧资料里"虚拟线程下禁用 `synchronized`"的建议已过时；Java 25 是第一个包含该修复的 LTS |
| 线程不再稀缺 | **线程池不再隐式限流**，数据库连接池、模型 API 配额要显式限流（[09 章 5.3](../L2-核心能力/09-并发与可靠性.md#53-舱壁隔离)） |
| `ThreadLocal` 的成本与语义 | 上万个虚拟线程各持一份 `ThreadLocal` 会放大内存；Java 25 正式发布的 **Scoped Values** 是更合适的上下文传递方式 |

> 🔭 **先锋视角**：**结构化并发**（Structured Concurrency）在 JDK 27 仍是预览特性，已列入 JDK 28（计划 2027 年 3 月）的正式特性；它让"并发调用多个下游、任一失败则全部取消"的写法更安全。原理细节见 [00 章 3.4](./00-前端到后端的思维切换.md#34-java线程池--虚拟线程)。

---

## 二、Spring 生态全景

### 2.1 全景图

```mermaid
graph TB
    subgraph base["基础层"]
        JDK["JDK 25 / JVM"]
        SF["Spring Framework 7<br/>IoC · AOP · 事务 · MVC / WebFlux"]
    end
    BOOT["Spring Boot 4<br/>自动配置 · Starter · Actuator · 内嵌 Tomcat / Jetty"]
    subgraph cap["按需组合的能力"]
        DATA["Spring Data<br/>JPA · JDBC · Redis"]
        SEC["Spring Security<br/>含 Authorization Server"]
        MSG["Spring for Kafka / AMQP"]
        BATCH["Spring Batch"]
        AI["Spring AI"]
    end
    subgraph ms["微服务治理"]
        SC["Spring Cloud<br/>Gateway · LoadBalancer · Config · Circuit Breaker"]
        SCA["Spring Cloud Alibaba<br/>Nacos · Sentinel · Seata · RocketMQ"]
    end
    JDK --> SF --> BOOT
    BOOT --> DATA & SEC & MSG & BATCH & AI
    BOOT --> SC
    SC -. "国内常替换部分组件" .-> SCA
```

| 项目 | 解决什么 | 现状（2026 年 11 月） |
|---|---|---|
| **Spring Framework** | IoC 容器、AOP、事务抽象、Web（MVC / WebFlux）、HTTP 客户端 | 7.0.x；7.1 处于 RC |
| **Spring Boot** | 自动配置、Starter、内嵌服务器、Actuator、外部化配置 | 4.1.x；4.0.x 开源支持至 2026 年底；3.5 开源支持已结束 |
| **Spring Data** | Repository 抽象：JPA、JDBC、Redis、MongoDB、Elasticsearch 等 | 随 Boot 4 发布的 2025.1 / 2026.0 版本线 |
| **Spring Security** | 认证、授权、OAuth2 客户端与资源服务器 | 7.x；**Spring Authorization Server 已并入 Spring Security 7** |
| **Spring Cloud** | 微服务治理：网关、负载均衡、配置、熔断抽象 | 2025.1.x；部分组件已进入维护或移除（2.5 节） |
| **Spring Batch** | 大批量数据处理：分块、重启、跳过、重试 | 6.x |
| **Spring Modulith** | 模块化单体的边界校验与模块间事件 | 2.x（[10 章](../L3-架构与分布式/10-架构模式.md)） |
| **Spring AI** | 模型调用、工具调用、RAG、MCP 集成 | 2.0.x（第九节） |

### 2.2 Spring Boot：自动配置、Starter 与 Actuator

- **自动配置**：`@SpringBootApplication` 开启组件扫描与自动配置。每个自动配置类带条件注解（`@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty`），"classpath 上有这个库、你没自定义、配置没关掉"才生效。**你自己定义的 Bean 优先于自动配置**——这是覆盖默认行为的标准方式
- **Starter**：一组依赖的聚合，如 `spring-boot-starter-webmvc` 带来 Spring MVC、Tomcat、Jackson。引入 Starter 就等于"打开了一组自动配置"
- **Actuator**：运维端点（`/actuator/health`、`/actuator/prometheus` 等）。默认通过 HTTP 只暴露 `health`；`env`、`heapdump`、`configprops` 等端点会泄露配置和内存中的密钥，**绝不能对公网开放**
- **排查"为什么这个 Bean 生效 / 没生效"**：启动加 `--debug` 打印条件评估报告，或在本地环境访问 `/actuator/conditions`、`/actuator/beans`

### 2.3 Spring Boot 4 与 Spring Framework 7 的关键变化

AI 的训练数据以 Boot 2 / 3 为主，生成代码时经常混入旧写法。下表是 Boot 4 / Framework 7 的主要变化：

| 变化 | 内容 | AI 常见旧写法 |
|---|---|---|
| 基线 | Java 17+（推荐 25）；Jakarta EE 11、Servlet 6.1（Tomcat 11、Jetty 12.1）；**Undertow 支持被移除** | `javax.*` 包名（Boot 3 起已是 `jakarta.*`）；Undertow 依赖 |
| 模块化 | Boot 拆成更小的模块；`spring-boot-starter-web` → `spring-boot-starter-webmvc`，`spring-boot-starter-aop` → `spring-boot-starter-aspectj`；Flyway / Liquibase 需引入对应 Starter；过渡期可用 `spring-boot-starter-classic` | 旧 Starter 名、只加 `flyway-core` 期望自动迁移 |
| Jackson 3 | 默认 Jackson 3，包名改为 `tools.jackson`（注解仍在 `com.fasterxml.jackson.annotation`）；Jackson 2 以弃用形式保留 | `com.fasterxml.jackson.databind.ObjectMapper` 的自定义配置不再生效 |
| 空安全 | 改用 JSpecify 注解（`org.jspecify.annotations.Nullable`） | `org.springframework.lang.Nullable` |
| API 版本化 | MVC / WebFlux 内置 API 版本解析与弃用提示（`spring.mvc.apiversion.*`） | 手写版本路由 |
| HTTP Service Client | 用 `@HttpExchange` 声明接口，框架生成实现，Boot 提供自动配置；**官方建议从 OpenFeign 迁移到这里** | 新项目仍引入 OpenFeign |
| 内置韧性 | `@Retryable`、`@ConcurrencyLimit`（需 `@EnableResilientMethods`）进入 Framework 核心；Boot 不再管理 Spring Retry 的版本 | 引入已归档的 Spring Retry |
| 测试 | JUnit 6 为基线，JUnit 4 支持弃用；`@MockBean` / `@SpyBean` 移除，改用 `@MockitoBean` / `@MockitoSpyBean` | `@MockBean`、`@RunWith(SpringRunner.class)` |
| 可观测 | 新增 `spring-boot-starter-opentelemetry` | Spring Cloud Sleuth |
| 打包 | 移除"完全可执行 jar"的内嵌启动脚本；4.1 移除 `layertools` 模式，改用 `-Djarmode=tools` | `java -Djarmode=layertools` |

> ⚠️ **注意**：Spring Boot 3.5 的开源支持已于 2026 年 6 月底结束，之后的安全补丁只在商业支持中提供。存量 3.x 项目要排升级计划，升级路径通常是"先升到 3.5 清理弃用警告，再升 4.0"。

### 2.4 Spring MVC 还是 WebFlux

| 维度 | Spring MVC | Spring WebFlux |
|---|---|---|
| 模型 | Servlet，一请求一线程；配合虚拟线程获得高并发 | Netty 事件循环 + Reactor（`Mono` / `Flux`） |
| 写法 | 同步、直观，调试与堆栈清晰 | 响应式链式调用，堆栈难读 |
| 数据访问 | JDBC、JPA、MyBatis 全部可用 | 需要非阻塞驱动（R2DBC 等）；**在事件循环线程上调用 JDBC / MyBatis 会阻塞整个服务** |
| 适合 | 绝大多数业务服务（默认选择） | 网关（Spring Cloud Gateway Server WebFlux）、大量长连接与流式转发 |

Spring AI 的流式接口返回 `Flux`，在 MVC 项目中也能直接作为 SSE 响应返回，不必为此整体切到 WebFlux。

### 2.5 Spring Cloud 现状

| 组件 | 作用 | 现状与提示 |
|---|---|---|
| **Gateway** | API 网关：路由、过滤、限流 | 活跃；有 Server WebFlux 与 Server Web MVC 两种实现，新版 Starter 改名为 `spring-cloud-starter-gateway-server-webflux` / `-webmvc` |
| **OpenFeign** | 声明式 HTTP 客户端 | 自 2022.0 起**功能冻结**，只修 bug；官方建议迁移到 Spring 的 HTTP Service Client。国内存量项目仍大量使用 |
| **LoadBalancer** | 客户端负载均衡 | 取代 Netflix Ribbon |
| **Circuit Breaker** | 熔断抽象层 | 常用 Resilience4j 实现，取代 Hystrix |
| **Config** | 集中配置服务 | 仍维护；国内多用 Nacos 或 Apollo 替代 |
| **Netflix** | Eureka 注册中心 | 只剩 Eureka；**Hystrix、Ribbon、Zuul 已在 2020.0 版本线移除**，Hystrix 自 2018 年起停止开发 |
| Sleuth | 链路追踪 | 已被 Micrometer Tracing 取代，2022.0 起不再提供 |
| Bootstrap 上下文 | 启动前加载远程配置（`bootstrap.yml`） | 2020.0 起默认关闭，推荐改用 `spring.config.import` |
| Stream / Bus / Kubernetes / Consul / Vault | 消息绑定、配置广播、K8s 与第三方集成 | 按需选用 |

> 🎯 **落地要点**：AI 生成的微服务代码里出现 `@EnableHystrix`、`@RibbonClient`、Zuul 或 `bootstrap.yml`，说明参考的是五年前的资料。Spring Cloud 用日历版本号（如 2025.1），必须与 Boot 主版本匹配，以官方兼容表为准。

---

## 三、Spring 核心机制：读懂与评审必备

### 3.1 IoC 与依赖注入

**IoC**（控制反转）：对象不自己 `new` 依赖，而由容器创建并注入。前端里的 Angular / NestJS 依赖注入就是同一思想，NestJS 的设计本身就借鉴了 Spring。

| 方式 | 写法 | 评价 |
|---|---|---|
| **构造器注入** | `private final` 字段 + 构造器（常配 Lombok `@RequiredArgsConstructor`） | 推荐：依赖显式、不可变、便于单测 |
| 字段注入 | 字段上标 `@Autowired` | 不推荐：依赖隐藏、无法 `final`、单测必须启动容器或反射 |
| Setter 注入 | setter 上标 `@Autowired` | 仅用于可选依赖 |

- 同一接口有多个实现时，用 `@Qualifier` 指定或 `@Primary` 标默认
- Spring Boot 2.6 起**默认禁止循环依赖**，启动报错时应拆分职责，而不是打开 `spring.main.allow-circular-references`

### 3.2 Bean 作用域与生命周期

| 作用域 | 含义 | 注意 |
|---|---|---|
| `singleton`（默认） | 整个容器一个实例，所有请求线程共享 | **字段里不能存请求相关数据** |
| `prototype` | 每次获取创建新实例 | 注入到单例中只会注入一次，需用 `ObjectProvider` 按需获取 |
| `request` / `session` | 每个 HTTP 请求 / 会话一个实例 | 通过代理注入；无状态 API 中很少需要 |

```mermaid
stateDiagram-v2
    [*] --> 扫描: 启动时扫描 @Component / @Service / @Bean
    扫描 --> 实例化: 按依赖关系创建对象
    实例化 --> 注入依赖: 构造器注入
    注入依赖 --> 初始化: @PostConstruct
    初始化 --> 包装代理: 有 @Transactional / @Async / @Cacheable 时生成代理
    包装代理 --> 使用中: 默认单例，所有请求共享
    使用中 --> 销毁: 停机时 @PreDestroy
    销毁 --> [*]
```

### 3.3 AOP 与代理：注解为什么会"静默失效"

`@Transactional`、`@Async`、`@Cacheable`、`@Retryable` 都是 **AOP**（面向切面编程）实现的：容器不把原始对象交给调用方，而是交出一个**代理对象**，代理在调用前后开启事务、切换线程或查缓存。Spring Boot 默认用 CGLIB 生成子类代理。由此推出注解失效的几种情况：

| 失效原因 | 说明 |
|---|---|
| **同类自调用** | `this.method()` 不经过代理，注解不起作用（最常见） |
| `private` / `final` / `static` 方法 | 子类代理无法覆盖这些方法 |
| 对象不是容器管理的 | 自己 `new` 出来的对象没有代理 |
| 异常被方法内部 `catch` 吞掉 | 代理看不到异常，事务照常提交 |
| 受检异常 | `@Transactional` 默认只对 `RuntimeException` 和 `Error` 回滚；《Java 开发手册》要求显式写 `rollbackFor` |

下面是 AI 生成 Spring 代码时同时踩中多个坑的典型写法：

```java
// ❌ 反例
@Service
public class ChatService {
    @Autowired private QuotaMapper quotaMapper;          // 字段注入
    @Autowired private LlmClient llmClient;
    private Long currentUserId;                           // 单例 Bean 的字段，被所有请求线程共享

    public Answer ask(Long userId, String question) {
        this.currentUserId = userId;                      // 并发下会被其他请求覆盖，扣到别人头上
        return doAsk(question);                           // this 调用不经过代理，下面的事务不生效
    }

    @Transactional
    public Answer doAsk(String question) {
        quotaMapper.deduct(currentUserId, 1);
        try {
            return llmClient.chat(question);              // 远程调用 10~60 秒；若事务生效会一直占着数据库连接
        } catch (Exception e) {
            log.error("chat failed", e);
            return Answer.empty();                        // 吞掉异常：额度白扣，调用方以为成功
        }
    }
}

// ✅ 正例：构造器注入、无状态、事务只包住数据库操作、事务方法放在另一个 Bean 中
@Service
@RequiredArgsConstructor
public class ChatService {
    private final QuotaService quotaService;
    private final LlmClient llmClient;                    // 客户端内部已配置超时

    public Answer ask(Long userId, String question) {
        quotaService.reserve(userId, 1);                  // 短事务：条件更新预占额度
        try {
            return llmClient.chat(question);              // 事务之外调用模型
        } catch (LlmException e) {
            quotaService.release(userId, 1);              // 失败返还额度（需幂等）
            throw e;                                      // 交给全局异常处理，不返回假结果
        }
    }
}

@Service
@RequiredArgsConstructor
class QuotaService {
    private final QuotaMapper quotaMapper;

    @Transactional(rollbackFor = Exception.class)
    public void reserve(Long userId, int amount) {
        // UPDATE quota SET balance = balance - #{amount} WHERE user_id = #{userId} AND balance >= #{amount}
        if (quotaMapper.deductIfEnough(userId, amount) == 0) {
            throw new QuotaExhaustedException(userId);
        }
    }
}
```

> ⚠️ **注意**：`@Async` 同样依赖代理，并且会**换线程执行**：基于 `ThreadLocal` 的用户上下文、日志 MDC（日志上下文，存 traceId 等）不会自动带过去；Spring Boot 自动配置的默认执行器队列无界，任务堆积会吃光内存。生产中应声明命名线程池、设置队列上限与拒绝策略，并用 `TaskDecorator` 传递上下文（国内项目常用阿里开源的 TransmittableThreadLocal）。事务边界的更多陷阱见 [05 章 8.2](../L2-核心能力/05-数据库与数据建模.md#82-javaspring-transactional-的陷阱)，扣减的并发正确性见 [09 章](../L2-核心能力/09-并发与可靠性.md)。

### 3.4 配置体系

Spring Boot 把配置分层合并，**后者覆盖前者**（简化版，从低到高）：

1. jar 内 `application.yml`
2. jar 内 `application-{profile}.yml`
3. jar 外的同名配置文件
4. 通过 `spring.config.import` 导入的配置（如 Nacos），优先级高于导入它的文件
5. 环境变量（`SPRING_DATASOURCE_URL` 自动映射到 `spring.datasource.url`，称为宽松绑定）
6. 命令行参数

```yaml
# application.yml：所有环境共享的默认值，敏感值全部来自外部
spring:
  application:
    name: chat-service
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:local}       # 由部署环境注入，代码里不写死 prod
  config:
    import: optional:nacos:chat-service.yaml     # 国内微服务常见：从 Nacos 拉配置，取代 bootstrap.yml
  cloud:
    nacos:
      server-addr: ${NACOS_ADDR:127.0.0.1:8848}
  threads:
    virtual:
      enabled: true
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}                     # 密钥来自环境变量或密钥管理服务，不进仓库
    hikari:
      maximum-pool-size: 20
      connection-timeout: 3000                   # 毫秒；拿不到连接快速失败
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus          # 只暴露必要端点
app:
  llm:
    base-url: ${LLM_BASE_URL}
    timeout: 30s
---
spring:
  config:
    activate:
      on-profile: local                          # 同一文件内按 profile 覆盖
  datasource:
    url: jdbc:mysql://localhost:3306/chat
```

- **`@ConfigurationProperties` 优于散落的 `@Value`**：把 `app.llm.*` 绑定到一个带校验注解的类或 record 上，并加 `@Validated`，缺配置时**启动即失败**，而不是运行到一半才发现空值
- **配置中心的动态刷新**（Nacos 的 `@RefreshScope` 等）只适合开关、阈值类配置；数据源、线程池大小等改了也不会自动重建，仍需重启
- 多环境在企业里的落地方式（环境分层、密钥、审批）见 [17 章第四节](../L4-工程与部署/17-CICD与发布策略.md#四多环境与配置管理)

---

## 四、国内企业主流技术栈

### 4.1 典型微服务架构

```mermaid
graph LR
    FE["前端 / App"] --> GW["网关<br/>Spring Cloud Gateway"]
    GW --> U["用户服务"]
    GW --> O["订单服务"]
    O -- "OpenFeign / Dubbo" --> P["支付服务"]
    U & O & P -. "注册发现 · 拉取配置" .-> NACOS[("Nacos")]
    GW & O -. "限流熔断规则" .-> SEN["Sentinel 控制台"]
    O & P -. "全局事务" .-> SEATA["Seata TC"]
    O -- "领域事件" --> MQ[("RocketMQ")]
    O & P --> DB[("MySQL<br/>ShardingSphere 分片")]
    O --> REDIS[("Redis<br/>Redisson")]
    JOB["XXL-Job 调度中心"] -. "触发任务" .-> O
```

这套组合（常被称为"Spring Cloud Alibaba 全家桶"）在国内中大型 Java 团队中非常普遍。它不是唯一答案：上云后不少团队改用 **K8s Service 做服务发现、ConfigMap / 云配置服务管配置、托管消息队列**，Nacos 等组件的必要性随之下降。

### 4.2 关注点 → 方案对照

| 关注点 | 国际主流方案 | 国内常见方案 | 现状与选型提示 |
|---|---|---|---|
| 注册与配置中心 | K8s Service + ConfigMap、Consul、Eureka、Spring Cloud Config | **Nacos**、Apollo（配置） | Nacos 3.x 活跃（3.3，2026-10），2.x 仍在维护；Apollo 已发布 3.0。生产必须开启鉴权、修改默认密钥、不暴露公网 |
| 服务调用 | HTTP Service Client、gRPC（Boot 4.1 起支持 Spring gRPC） | OpenFeign、**Dubbo** | OpenFeign 功能冻结；Dubbo 3.3.x 活跃（Apache 顶级项目），Triple 协议兼容 gRPC |
| 网关 | Spring Cloud Gateway、Envoy、K8s Gateway API | Spring Cloud Gateway + Nacos 动态路由 | 网关一般用 WebFlux 版，过滤器里不能有阻塞调用 |
| 限流熔断 | Resilience4j、Framework 7 内置 `@ConcurrencyLimit` / `@Retryable` | **Sentinel** | Sentinel 主线 1.8.x 低频维护（1.8.10，2026-05），2.0 停在 2023 年初的 alpha；新项目两者皆可，团队已有 Sentinel 控制台就沿用 |
| 分布式事务 | 本地事务 + Outbox、Saga（[11 章第四节](../L3-架构与分布式/11-分布式系统基础.md#四分布式事务)） | **Seata**（AT / TCC / Saga / XA） | Seata 2.x 仍处于 **Apache 孵化**阶段（截至 2026-11）；AT 模式依赖 `undo_log` 表和全局锁，高并发热点数据慎用 |
| 消息队列 | Kafka、RabbitMQ | **RocketMQ** 5.x | RocketMQ 原生支持事务消息、延时消息、顺序消息，是 Apache 顶级项目（[08 章](../L2-核心能力/08-异步任务与消息队列.md)） |
| ORM | JPA / Hibernate | **MyBatis + MyBatis-Plus** | 见第五节 |
| 定时与分布式任务 | Quartz、ShedLock、Spring Batch、K8s CronJob | **XXL-Job**、PowerJob | XXL-Job 3.x 活跃，**许可证为 GPL-3.0**（含执行器依赖的 `xxl-job-core`），对外分发软件需法务评估；PowerJob 5.x 为 Apache-2.0，2026 年仍有发版 |
| Redis 客户端与分布式锁 | Lettuce（Spring Data Redis 默认） | **Redisson** | Redisson 4.x，Apache-2.0（另有商业 PRO 版）；锁的用法与陷阱见 [06 章第六节](../L2-核心能力/06-缓存与Redis.md#六分布式锁) |
| 分库分表 | 分布式数据库、Vitess | **ShardingSphere**（JDBC / Proxy） | 5.5.3（2026-02），发版间隔已拉长到一年左右；先评估分区表与分布式数据库（[11 章 7.4](../L3-架构与分布式/11-分布式系统基础.md#74-何时用分布式数据库)） |
| 数据变更订阅（CDC） | Debezium、Flink CDC | **Canal** | Canal 最近一次正式发布为 2025 年 1 月的 1.1.8，活跃度低；新建链路优先 Debezium |
| 认证授权 | Spring Security、Spring Authorization Server、Keycloak | **Sa-Token** | Sa-Token 1.46，Apache-2.0，已提供 Boot 4 Starter；API 简单，但安全能力的完整度与审计要自行评估（[07 章](../L2-核心能力/07-认证授权与Web安全.md)） |
| APM 与链路 | OpenTelemetry | **SkyWalking** | SkyWalking 11.x（Apache 顶级项目），Java 探针无侵入，国内存量广 |
| 线上诊断 | JFR + JMC、async-profiler | **Arthas** | Arthas 4.x 活跃，Apache-2.0 |
| 接口文档 | SpringDoc OpenAPI | Knife4j | Knife4j 最近一次正式发布停留在 2024 年初，Maven Central 上没有 Boot 4 Starter；Boot 4 新项目用 SpringDoc 3.x |

### 4.3 Spring Cloud Alibaba 的版本对齐

Spring Cloud Alibaba（SCA）把 Nacos、Sentinel、Seata、RocketMQ 封装成 Spring Cloud 的实现，**版本号跟随 Spring Cloud**：

| SCA 版本线 | Spring Cloud | Spring Boot | JDK |
|---|---|---|---|
| 2025.1.x | 2025.1.x | 4.0.x | 17+ |
| 2025.0.x | 2025.0.x | 3.5.x | 17+ |
| 2023.x | 2023 | 3.2.x | 17+ |
| 2021.x 及更早 | 2021 及更早 | 2.x | 8+ |

- **SCA 通常比 Spring 晚一个小版本**：截至 2026 年 11 月，SCA 官方对应的是 Boot 4.0.x，而 Boot 最新是 4.1.x。使用 SCA 的团队，Boot 版本应**以 SCA 的版本说明为准**，不要因为 AI 推荐了最新 Boot 就单独升级
- SCA 的 BOM 同时管理了它依赖的客户端版本（2025.1.0.0 中 Nacos 客户端 3.1.1、Sentinel 1.8.9、Seata 2.5.0、RocketMQ 5.3.1），服务端版本需与之兼容
- 配置加载：新版本用 `spring.config.import=nacos:...`；`bootstrap.yml` 需要额外引入 `spring-cloud-starter-bootstrap` 才会生效，AI 生成的项目常因此"读不到 Nacos 配置"

### 4.4 常用工具库

| 库 | 作用 | 许可证 | 提示 |
|---|---|---|---|
| **Lombok** | 编译期生成 getter / setter、构造器、日志字段 | MIT | 升级 JDK 时常需同步升级 Lombok；**JPA 实体不要用 `@Data`**（见第十二节） |
| **MapStruct** | 编译期生成 DTO ↔ 实体的映射代码 | Apache-2.0 | 比反射拷贝（`BeanUtils.copyProperties`）快且类型安全，字段改名能在编译期发现 |
| **Hutool** | 国产综合工具库（日期、加密、HTTP、Excel 等） | 木兰宽松许可证 v2 | 5.8.x 持续发版；按模块引入，避免整包 `hutool-all` |
| Jackson / fastjson2 | JSON 序列化 | Apache-2.0 | Spring Boot 默认 Jackson；**fastjson 1.x 历史上多次曝出 autoType 反序列化漏洞**，官方建议升级到 fastjson2 |
| TransmittableThreadLocal | 在线程池间传递上下文 | Apache-2.0 | 解决 `@Async` / 线程池中 traceId、租户 ID 丢失 |

---

## 五、数据访问层

### 5.1 四种方案的取舍

| 方案 | 思路 | 优势 | 风险 | 适合 |
|---|---|---|---|---|
| **JPA / Hibernate**（Spring Data JPA） | 对象映射，框架生成 SQL，脏检查自动更新 | 简单 CRUD 几乎不写 SQL；海外主流 | N+1、懒加载异常、Open Session in View、生成的 SQL 不直观 | 领域模型清晰、以 PostgreSQL 为主的团队 |
| **Spring Data JDBC** | 聚合根映射，无懒加载、无会话缓存 | 行为可预测，概念少 | 复杂关联与动态查询要自己写 | 轻量 DDD、想要"JPA 的便利但不要魔法" |
| **MyBatis / MyBatis-Plus** | 手写 SQL（XML 或注解），结果映射到对象；MyBatis-Plus 补齐通用 CRUD、分页、条件构造器、插件 | SQL 完全可控，便于 DBA 审核与调优 | `${}` 拼接导致注入；动态 SQL 条件全空时变成全表更新 / 删除 | **国内主流**，MySQL + 复杂查询 + 有 SQL 审核流程 |
| **jOOQ** | 由数据库表生成类型安全的 SQL DSL | 编译期检查 SQL，复杂查询表达力强 | 开源版只支持开源数据库（Oracle、SQL Server 需付费版）；Boot 4.1 起要求 jOOQ 3.20 + Java 21 | 重 SQL、重类型安全的团队 |

### 5.2 为什么国内多用 MyBatis

- **SQL 审核文化**：很多公司由 DBA 审核上线 SQL，手写 SQL 便于审核、加索引提示、做慢查询治理；ORM 生成的 SQL 难以提前审查
- **MySQL 为主、查询复杂**：报表、多表关联、分库分表场景下手写 SQL 更可控，与 ShardingSphere 等中间件配合成熟
- **规范与传承**：《Java 开发手册》的 ORM 章节以 MyBatis 为语境（如禁止 `select *`、`${}` 注入风险）；大量脚手架、教程、面试题都基于 MyBatis
- **MyBatis-Plus 补上了短板**：单表 CRUD、分页、逻辑删除、乐观锁、多租户都有插件，样板代码接近 JPA

两者没有绝对优劣：**无论用哪种，都要能读懂实际执行的 SQL**。N+1、批量写入、全表更新防护等陷阱见 [05 章第十节](../L2-核心能力/05-数据库与数据建模.md#十orm-陷阱)。

### 5.3 连接池与数据库迁移

- **连接池**：Spring Boot 默认 **HikariCP**，默认最多 10 个连接、获取连接超时 30 秒。池大小不是越大越好，起点公式与调优见 [05 章 9.1](../L2-核心能力/05-数据库与数据建模.md#91-为什么要连接池以及池多大)；开启虚拟线程后尤其要关注连接等待
- **数据库迁移**：表结构变更必须版本化、随代码入库

| 工具 | 现状 | 提示 |
|---|---|---|
| **Flyway** | Redgate 公司维护，开源版为 Apache-2.0；另有 Redgate 商业版 | 版本化 SQL 文件（`V3__add_message.sql`），最直接；Boot 4 需引入 `spring-boot-starter-flyway` |
| **Liquibase** | **5.0 起改为 FSL-1.1-ALv2**（非 OSI 开源许可，两年后转 Apache-2.0） | 支持多数据库与声明式回滚；商用前确认许可条款 |

国内不少团队仍靠"DBA 手工执行变更单"，这会让多环境的表结构逐渐漂移。至少要做到迁移脚本入库、CI 中在空库上从零执行一遍。零停机迁移见 [05 章第十一节](../L2-核心能力/05-数据库与数据建模.md#十一schema-迁移)。

---

## 六、工程化与构建

### 6.1 Maven 还是 Gradle

| 维度 | Maven | Gradle |
|---|---|---|
| 配置 | `pom.xml`，声明式 XML，约定固定 | `build.gradle.kts`，Kotlin DSL，可编程 |
| 版本冲突规则 | **路径最近者优先**，同深度先声明者优先 | 默认**取最高版本** |
| 构建速度 | 一般 | 增量构建与构建缓存更快，大型多模块优势明显 |
| 国内使用 | **绝对主流**，私服、脚手架、文档都以 Maven 为准 | Android 与部分大厂内部 |
| 现状 | 3.10 为当前稳定版，Maven 4 仍为 RC | 9.x |

无论哪种，都要提交 **Wrapper**（`mvnw` / `gradlew`）锁定构建工具版本，CI 与本地用同一版本。

### 6.2 多模块工程结构

企业 Java 项目很少是单模块。下面是国内常见的"按技术层拆模块"结构（中小项目也可以只用一个模块、在包内分层）：

```text
order-center/
├── pom.xml                    # 父 POM：packaging=pom，声明 modules 与统一的版本管理
├── order-api/                 # 对外契约：DTO、Feign / HTTP 接口、Dubbo 接口、错误码；供调用方依赖，不含实现
├── order-common/              # 通用异常、常量、工具类（警惕演变成什么都往里放的"垃圾桶"）
├── order-dao/                 # 数据访问：DO 实体、Mapper 接口、resources/mapper/*.xml
├── order-service/             # 业务逻辑：Service、事务边界、领域对象、MQ 生产者
└── order-web/                 # 启动模块：打成可执行 jar
    └── src/main/
        ├── java/com/example/order/
        │   ├── OrderApplication.java        # @SpringBootApplication
        │   ├── controller/                  # 只做参数校验、调用 Service、组装 VO
        │   ├── config/                      # 配置类、@ConfigurationProperties
        │   ├── handler/                     # 全局异常处理、拦截器
        │   └── job/ listener/               # 定时任务、MQ 消费者（容易被忽略的入口）
        └── resources/
            ├── application.yml              # + application-{profile}.yml
            └── db/migration/                # Flyway 脚本
```

依赖方向必须单向：`web → service → dao`，`api` 与 `common` 不依赖任何业务模块。模块边界的强制方式（Maven 依赖本身 + ArchUnit 规则）见 [10 章 7.2](../L3-架构与分布式/10-架构模式.md#72-三栈的架构约束工具)；按技术层分模块与按业务分包的取舍见 [10 章 2.4](../L3-架构与分布式/10-架构模式.md#24-按技术分层-vs-按业务模块分包)。

对象命名在国内项目里有一套约定俗成的后缀（来自《Java 开发手册》）：

| 后缀 | 含义 | 所在层 |
|---|---|---|
| DO（Data Object） | 与表一一对应的持久化对象，也有团队叫 PO / Entity | dao |
| DTO（Data Transfer Object） | 服务间或层间传输对象 | api / service |
| BO（Business Object） | 业务逻辑层封装的对象 | service |
| VO（View Object） | 返回给前端的展示对象 | web |
| Query | 查询参数封装，超过两个参数时使用 | web / service |

### 6.3 依赖管理：parent、BOM 与私服

```xml
<!-- order-center/pom.xml：父 POM 只管版本与模块，不放业务依赖 -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.0.9</version>               <!-- 使用 SCA 时以其版本说明为准：2025.1.x 对应 Boot 4.0.x -->
</parent>
<groupId>com.example.order</groupId>
<artifactId>order-center</artifactId>
<version>1.4.0-SNAPSHOT</version>
<packaging>pom</packaging>

<modules>
    <module>order-api</module>
    <module>order-common</module>
    <module>order-dao</module>
    <module>order-service</module>
    <module>order-web</module>
</modules>

<properties>
    <java.version>25</java.version>
    <spring-cloud.version>2025.1.4</spring-cloud.version>
    <spring-cloud-alibaba.version>2025.1.0.0</spring-cloud-alibaba.version>
    <mybatis-plus.version>3.5.18</mybatis-plus.version>
</properties>

<dependencyManagement>
    <dependencies>
        <!-- import 进来的 BOM 是一张"版本表"，并不会真正引入依赖 -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>${spring-cloud-alibaba.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot4-starter</artifactId>   <!-- Boot 3 项目用 -boot3-starter -->
            <version>${mybatis-plus.version}</version>
        </dependency>
        <!-- 内部模块统一用工程版本，子模块引用时不写 version -->
        <dependency>
            <groupId>com.example.order</groupId>
            <artifactId>order-api</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

- **受 BOM 管理的依赖不要再写版本号**：AI 常在子模块里给 `jackson-databind`、`mysql-connector-j` 写死一个旧版本，覆盖掉 Boot 测试过的组合
- **公司级 parent**：大一点的团队会再包一层自己的 parent（继承 `spring-boot-starter-parent` 或 import `spring-boot-dependencies`），统一编译插件、Checkstyle、JaCoCo、私服地址和内部组件版本
- **私服**：企业用 Nexus 或 JFrog Artifactory 托管内部构件、代理 Maven Central，CI 只从私服拉取。注意 Sonatype 已用 **Nexus Repository Community Edition** 取代旧的 OSS 版，免费版有组件数（4 万）与日请求数（10 万）上限，规模大的团队要评估 Pro 版或云厂商的制品仓库
- **SNAPSHOT 与 RELEASE**：`-SNAPSHOT` 表示开发中的可变版本，私服会接受同版本重复发布；上线制品必须是不可变的 RELEASE 版本

### 6.4 依赖冲突排查

Java 项目最常见的"本地好好的、线上启动报 `NoSuchMethodError` / `ClassNotFoundException`"，几乎都是依赖冲突：两个库依赖了同一个库的不同版本，Maven 按"路径最近"选中了旧版本。

```bash
# 1. 某个库从哪条依赖路径引入、最终选中哪个版本
./mvnw dependency:tree -Dincludes=com.fasterxml.jackson.core
# 2. 合并 parent 与 BOM 之后真正生效的 POM：版本到底由谁决定
./mvnw help:effective-pom -Doutput=/tmp/effective-pom.xml
# 3. 找出"用了但没声明"和"声明了但没用"的依赖
./mvnw dependency:analyze
# 4. Gradle 中查看某个依赖为何选中这个版本
./gradlew dependencyInsight --dependency jackson-databind --configuration runtimeClasspath
# 5. 只构建某个模块及它依赖的模块
./mvnw -pl order-web -am package -DskipTests
```

修复手段按优先级：用 BOM / `dependencyManagement` 统一版本 → 在引入方加 `<exclusions>` → 最后才是调整声明顺序。可以用 `maven-enforcer-plugin` 的依赖收敛规则让冲突在 CI 中直接失败。

### 6.5 打包形态

| 形态 | 说明 | 适合 | 注意 |
|---|---|---|---|
| **可执行 fat jar** | `spring-boot-maven-plugin` 把依赖一起打进 jar，`java -jar` 启动 | 默认选择 | Boot 4 移除了"完全可执行 jar"的内嵌启动脚本 |
| **分层 jar + 镜像** | 用 `-Djarmode=tools` 按变化频率解压为多层，改业务代码只重推最上层 | 容器部署 | Dockerfile 写法见 [14 章 3.1](../L4-工程与部署/14-Docker与Compose.md#31-javaspring-boot-分层-jar)；也可用 Buildpacks、Jib 免写 Dockerfile |
| **CDS / AOT 缓存** | JDK 内置：一次"训练运行"生成缓存，之后启动跳过大量类加载与链接 | 需要快速扩容、频繁重启 | Java 25 起一条 `-XX:AOTCacheOutput` 参数即可生成；收益以实测为准 |
| **GraalVM Native Image** | 构建期编译为原生可执行文件，启动快、内存小 | Serverless、命令行工具、冷启动敏感场景 | 构建慢；反射与动态代理需要元数据，部分库不兼容；峰值吞吐可能不及 JIT；Framework 7 要求 GraalVM 25 及以上 |
| war 部署到外部 Tomcat | 传统部署方式 | 存量系统 | 新项目不推荐 |

> 🔭 **先锋视角**：JDK 28 已纳入"AOT 代码编译"（JEP 544），把 JIT 编译结果也放进 AOT 缓存，进一步缩短预热时间。Project Leyden 这条路线让"标准 JVM + 缓存"逐步接近 Native Image 的启动速度，同时保留 JIT 的峰值性能。

---

## 七、企业研发规范与流程

### 7.1 从需求到上线

```mermaid
graph TD
    R["需求评审<br/>产品 · 研发 · 测试"] --> D["技术方案评审<br/>接口文档 · 表结构 · ADR"]
    D --> DBA["DBA 审核 DDL / 关键 SQL"]
    DBA --> DEV["feature 分支开发<br/>单测 · 本地自测"]
    DEV --> MR["提交合并请求"]
    MR --> CI["CI：编译 · 单测与覆盖率 · 静态检查<br/>Sonar 质量门禁 · 依赖漏洞扫描"]
    CI --> CR["Code Review"]
    CR -->|"不通过"| DEV
    CR -->|"通过"| ART["构建制品<br/>jar → 镜像 → 私服 / 镜像仓库"]
    ART --> TEST["测试环境：提测 · 联调 · 回归"]
    TEST --> PRE["预发 / UAT 验证"]
    PRE --> REL["上线评审 · 变更窗口"]
    REL --> GRAY["灰度发布 · 观察指标"]
    GRAY -->|"异常"| RB["回滚"]
    GRAY -->|"正常"| FULL["全量 · 复盘与归档"]
```

和前端项目相比，后端流程多出几道关卡：**表结构与 SQL 要单独评审**（数据结构改错的代价远高于页面），**发布要走变更窗口和灰度**，**上线后要盯指标而不是盯页面**。用 AI 写代码之后，这些关卡反而更重要——AI 让"写出来"变快了，但方案评审、SQL 审核和灰度观察不能省。代码评审的优先级是：正确性（事务、并发、幂等）> 安全（越权、注入、密钥）> 兼容（接口契约、表结构、各环境配置是否同步）> 可维护（分层与依赖方向）> 风格（交给工具），检查点见第十二节。

### 7.2 编码规范与静态检查

**《Java 开发手册》**（阿里巴巴发布，最新为 2022 年的**黄山版**）是国内最通行的 Java 规范，覆盖命名、并发、异常、日志、MySQL 建表与索引、安全、工程结构。很多公司直接以它为基础制定内部规范，面试与代码评审中也常引用。它的配套 p3c 规则与 IDE 插件 2022 年后基本没有更新，规则检查更多交给下面这些工具：

| 工具 | 检查什么 | 企业用法 |
|---|---|---|
| **Spotless** + google-java-format / Palantir Java Format | 自动格式化 | CI 中跑检查，格式问题不进入人工评审 |
| **Checkstyle** | 命名、格式、注释等风格规则 | 加载团队规则文件，与手册对齐 |
| **PMD** 7 | 代码坏味道、复杂度、常见错误模式 | 可替代 p3c-pmd 做规约检查 |
| **SpotBugs**（+ FindSecBugs 插件） | 基于字节码的缺陷与安全模式 | 空指针、资源未关闭、不安全的反序列化 |
| **Error Prone** + NullAway | 编译期错误模式与空安全 | 配合 Spring 7 的 JSpecify 注解效果更好 |
| **SonarQube** | 汇总缺陷、漏洞、坏味道、重复度、覆盖率，设置**质量门禁** | 自托管版为 SonarQube Server（免费的是 Community Build），也有 SonarQube Cloud |

> 🎯 **落地要点**：静态检查的价值在于**让机器挡住低级问题，人只评审设计与业务正确性**。对 AI 生成的代码尤其如此：把 Spotless、SpotBugs、Sonar 门禁放进 CI，评审时就能专注于事务边界、并发、越权这些工具查不出来的问题。

### 7.3 测试与覆盖率

| 层次 | Java 生态常用方案 |
|---|---|
| 单元测试 | JUnit 6（Boot 4 基线）+ Mockito 5 + AssertJ |
| 切片测试 | `@WebMvcTest`（只起 Web 层）、`@DataJpaTest`、MyBatis 的 `@MybatisTest` |
| 集成测试 | `@SpringBootTest` + Testcontainers 2.x（真实 MySQL / PostgreSQL / Redis） |
| 覆盖率与架构 | JaCoCo 生成报告并在 Sonar 中设门禁；ArchUnit 校验模块依赖方向 |

国内团队常见的问题是"覆盖率指标达标，但测试只测了 getter / setter 或全是 mock"。测试分层与 AI 时代的测试策略见 [19 章](../L4-工程与部署/19-测试策略.md)。

### 7.4 分支、环境与发布

- **分支模型**：国内企业 Git Flow 及其变体（`master` / `develop` / `feature` / `release` / `hotfix`）仍很常见，互联网团队逐步转向主干开发 + 短命分支 + Feature Flag，取舍见 [17 章第三节](../L4-工程与部署/17-CICD与发布策略.md#三分支与发布模型)
- **环境**：典型为 dev（开发）→ test / SIT（集成测试）→ UAT / pre（预发，尽量与生产同构）→ prod。每个环境一个 profile 加一个配置中心命名空间，**同一个制品在各环境之间晋级**，而不是每个环境重新打包
- **流水线平台**：Jenkins、GitLab CI 仍是主力，国内也常见云效等云厂商 DevOps 平台；镜像推送到 Harbor 或云厂商镜像仓库
- **发布**：上线申请与变更窗口、灰度（按实例或按流量比例）、观察核心指标、可一键回滚；表结构变更与代码发布的先后顺序见 [17 章第五节](../L4-工程与部署/17-CICD与发布策略.md#五数据库迁移如何随发布执行)

### 7.5 接口文档

| 方案 | 现状 | 提示 |
|---|---|---|
| **SpringDoc OpenAPI** | 活跃；3.x 对应 Boot 4（Boot 4.1 对应 3.2） | 从代码与注解生成 OpenAPI 3 文档并自带 Swagger UI |
| Knife4j | 增强版文档 UI，国内流行；最近正式发布停在 2024 年初 | 存量 Boot 2 / 3 项目常见，Boot 4 兼容性需自行验证 |
| SpringFox | 早已停止维护，不支持 Boot 3 | 看到它说明项目或 AI 参考的资料很旧 |
| 接口管理平台 | 国内团队常把 OpenAPI 导入 Apifox 等平台做调试、Mock 与前后端协作 | 以 OpenAPI 文件为唯一来源，避免平台里手工维护一份 |

生产环境要关闭或鉴权保护文档页面（`springdoc.swagger-ui.enabled=false` 或只在内网暴露）。契约优先的做法见 [04 章第八节](../L2-核心能力/04-API设计.md#八契约优先)。

---

## 八、可观测与运维生态

| 需求 | Java 生态方案 | 说明 |
|---|---|---|
| 健康检查 | Actuator `health`，含 `liveness` / `readiness` 分组 | 对接 K8s 探针（[15 章第六节](../L4-工程与部署/15-Kubernetes核心与实践.md#六探针与优雅停机)） |
| 指标 | Micrometer + `micrometer-registry-prometheus`，暴露 `/actuator/prometheus` | HTTP、JVM、GC、HikariCP 连接池指标自动采集 |
| 链路追踪 | OTel Java Agent（零代码）或 Boot 4 的 `spring-boot-starter-opentelemetry`，**二选一** | [18 章 4.3](../L4-工程与部署/18-可观测性与线上排障.md#43-自动埋点三栈零代码接入) |
| 国内 APM | SkyWalking：Java 探针无侵入，自带拓扑、链路与告警 | 存量项目常见；新项目也可通过 OTLP 接入 SkyWalking |
| 日志 | Logback（Boot 默认）/ Log4j2；Boot 3.4 起内置结构化 JSON 日志 | traceId 进 MDC，见 [18 章 2.3](../L4-工程与部署/18-可观测性与线上排障.md#23-traceid-贯穿三栈写法) |
| 线上诊断 | **Arthas**（`dashboard`、`thread`、`watch`、`trace` 不重启观察方法入参与耗时）、JFR + JMC、async-profiler、`jcmd` | Arthas 能动态修改类与方法行为，生产使用需审批与权限控制；JDK 命令见 [13 章 7.1](../L4-工程与部署/13-Linux与排障命令.md#71-java) |
| 容器内 JVM 参数 | `MaxRAMPercentage`、`ExitOnOutOfMemoryError`、GC 选择 | [14 章](../L4-工程与部署/14-Docker与Compose.md)、[15 章](../L4-工程与部署/15-Kubernetes核心与实践.md) |

---

## 九、Java 的 AI 应用生态

### 9.1 三个主要框架

| 框架 | 定位 | 现状（2026 年 11 月） | 适合 |
|---|---|---|---|
| **Spring AI** | Spring 官方。`ChatClient`、Advisor（对话记忆、RAG 等横切逻辑）、工具调用、结构化输出、向量库抽象、MCP Java SDK 集成、Micrometer 可观测 | 2.0.x 为 GA，支持 Boot 4.0 / 4.1；2.1 处于 RC；1.x 对应 Boot 3.x | 已在 Spring 体系内、AI 以模型调用与 RAG 为主的团队 |
| **Spring AI Alibaba** | 基于 Spring AI 的 Agent 框架：ReactAgent、Graph 运行时（持久化、流式、人机协同）、多 Agent 编排、借助 Nacos 的 A2A、通义 / 百炼集成、可视化 Admin 平台 | 1.1.x 为 GA，2.0 处于里程碑阶段 | 国内团队、阿里云体系、需要状态图式 Agent 编排 |
| **LangChain4j** | 独立于 Spring 的 Java LLM 库：`AI Services` 声明式接口、RAG 管线、丰富的模型与向量库集成，支持 Spring Boot、Quarkus 等 | 1.x 迭代频繁（2026 年 11 月为 1.23），Agent 模块（agentic）仍为 beta | 非 Spring 项目，或需要更多现成集成 |

AI 框架之间的更多对比见 [企业级 06 章第九节](../../企业级AI应用开发实战/06-Agent工程化-从Loop到生产.md#九框架选型多语言) 与 [企业级 01 章第四节](../../企业级AI应用开发实战/01-全景地图与技术选型.md#四多语言生态对照)。

### 9.2 Java 直接做，还是交给 Python

| 场景 | 建议 | 理由 |
|---|---|---|
| 业务流程中嵌入 AI：工单分类、审批摘要、字段抽取、智能客服问答 | **Java 直接做**（Spring AI / Spring AI Alibaba） | 与事务、权限、审计紧耦合，少一跳服务调用 |
| 标准 RAG：向量检索 + 生成 | Java 可做 | Spring AI 的向量库抽象已足够；文档解析质量是瓶颈时再拆 |
| 复杂 Agent、多 Agent、频繁实验 | **Python 服务** | 新能力与开源实现通常先出现在 Python 生态，迭代快 |
| 文档解析（PDF、OCR、表格）、数据处理、评测 | **Python** | 库生态集中在 Python |

> 🎯 **落地要点**：Java 团队做 AI 的常见路线是"**先用 Spring AI 在业务系统内接入模型，能力边界清楚后，再把复杂 Agent / RAG 拆成 Python 服务**"。无论哪种，模型调用都要封装在接口（端口）之后，业务代码不直接依赖任何模型 SDK 的类型，见 [企业级 01 章](../../企业级AI应用开发实战/01-全景地图与技术选型.md) 与 [03 章](./03-Python企业级生态与工程化.md)。

---

## 十、读懂陌生 Java 项目的速查

### 10.1 最小语法

| 语法 | 示例 | 对照 TS / 说明 |
|---|---|---|
| 注解 | `@Service`、`@Transactional` | 类似装饰器，但本身不执行逻辑，是给框架读的元数据 |
| 泛型 | `Map<String, List<Message>>` | 同 TS 泛型；运行时擦除 |
| `var` | `var list = new ArrayList<String>();` | 局部变量类型推断，类似 `const x = ...` |
| `Optional` | `repo.findById(id).orElseThrow(...)` | 显式表达"可能没有值"，替代返回 `null` |
| Stream + Lambda | `list.stream().filter(c -> !c.archived()).map(Conversation::title).toList()` | 类似数组的 `filter` / `map`；`::` 是方法引用 |
| `record` | `record Usage(long input, long output) {}` | 不可变数据类，自动生成构造器、访问器、`equals` / `hashCode`；适合 DTO |
| `sealed` + 模式匹配 | `sealed interface Result permits Ok, Err` 配合 `switch` 穷举 | 类似 TS 的可辨识联合类型 |
| 受检异常 | `throws IOException` | 调用方必须处理或继续声明，TS 没有对应概念 |
| Lombok | `@Data`、`@RequiredArgsConstructor`、`@Slf4j` | 编译期生成代码，源码里看不到 getter 和构造器 |
| 包名 | `jakarta.*` | Boot 3 起由 `javax.*` 迁移而来；看到 `javax.servlet`、`javax.persistence` 说明代码是 Boot 2 时代的 |

### 10.2 阅读顺序

拿到一个陌生的 Spring Boot 项目（包括 AI 刚生成的），按这个顺序读：

1. **`pom.xml` / `build.gradle.kts`**：Boot、Spring Cloud、SCA 的版本组合；引入了哪些 Starter，就知道用了哪些技术（Web、MyBatis、Redis、Nacos、RocketMQ……）
2. **配置文件**：`application*.yml` 与配置中心里的配置，看数据源、中间件地址、开关、超时
3. **启动类与配置类**：`@SpringBootApplication` 所在包决定扫描范围；`@Enable*` 注解、`@Configuration` 类、自定义 Bean
4. **横切逻辑**：全局异常处理（`@RestControllerAdvice`）、过滤器与拦截器、Spring Security 配置、自定义 AOP 切面——它们会改变每个请求的行为
5. **一条主链路**：挑一个核心接口，从 Controller → Service → Mapper（XML 中的 SQL）完整走一遍，关注事务边界与远程调用
6. **隐藏入口**：`@Scheduled`、`@XxlJob` 定时任务，`@RocketMQMessageListener`、`@KafkaListener` 消费者，`ApplicationRunner` 启动任务——它们不经过 Controller，最容易被忽略
7. **测试**：测试覆盖了什么、是否使用真实依赖

本地运行时，Actuator 的 `/actuator/mappings`（所有接口）、`/actuator/beans`、`/actuator/conditions` 能快速补全全貌；IDE 中按住注解跳转到定义，也是理解"框架做了什么"的捷径。

---

## 十一、与其他语言的协作与选型

### 11.1 选型

| 情况 | 建议 |
|---|---|
| 团队已有 Java 主力栈 | **业务留在 Java**；AI 能力先用 Spring AI 接入，复杂 Agent / RAG / 数据处理拆为 Python 服务 |
| 新建服务，核心是 RAG、Agent、数据处理、模型相关 | Python（[03 章](./03-Python企业级生态与工程化.md)） |
| 交易、计费、权限、审批、企业系统集成 | Java + Spring Boot |
| 前端主导的交互层：BFF、SSE 对接、页面直出 | TypeScript（Next.js 服务端、NestJS、Hono）作补充 |
| 网关、代理、基础设施工具 | Go |

为了 AI 能力把整个业务系统换成 Python 很少划算，"**团队已有主力栈**"永远是第一判断条件。

### 11.2 常见组合

```mermaid
graph LR
    FE["前端"] --> GW["网关 / BFF"]
    GW -- "REST" --> BIZ["Java 业务服务<br/>用户 · 计费 · 权限"]
    GW -- "SSE 透传" --> AI["Python AI 服务<br/>Agent · RAG"]
    AI -- "工具调用 REST / gRPC / MCP" --> BIZ
    BIZ -- "投递入库任务" --> MQ[("消息队列")]
    MQ --> WK["Python Worker<br/>解析 · 切片 · 向量化"]
    BIZ & AI & WK --> DB[("数据库 + 向量检索")]
```

| 组合 | 形态 | 注意 |
|---|---|---|
| **Java 全栈 + Spring AI** | 一个技术栈完成业务与 AI | 前沿 AI 能力跟进慢于 Python |
| **Java 业务主站 + Python AI 服务** | Java 管用户、订单、权限、计费；Python 提供 Agent / RAG | 服务间契约、身份透传、超时预算与流式透传 |
| **Java 主服务 + Python Worker** | 主服务投递任务，Python 消费并做解析、切片、向量化 | 消息契约与幂等消费（[08 章](../L2-核心能力/08-异步任务与消息队列.md)） |

### 11.3 服务间通信

| 方式 | 适合 | 注意 |
|---|---|---|
| **REST + OpenAPI** | 默认选择，跨语言支持最好 | 契约优先，由 OpenAPI 生成各语言客户端 |
| **gRPC / Dubbo Triple** | 内部高频调用、强类型、流式 | 浏览器不能直接调用；需全链路 HTTP/2 |
| **消息队列** | 异步任务、事件通知 | 投递语义、幂等、死信 |
| **SSE 透传** | Python AI 服务的流式输出经主站转给前端 | 每一跳都关闭缓冲、传递取消信号（[01 章第六节](./01-网络与HTTP-服务端视角.md#六sse-与-websocket-的服务端实现)） |
| **MCP** | 把 Java 业务能力暴露为 Agent 工具 | 见 [企业级 05 章](../../企业级AI应用开发实战/05-MCP与Agent互操作协议.md) |
| 共享数据库 | 不推荐 | 表结构变成隐式契约，任何一方改表都可能破坏另一方 |

跨语言调用还要统一三件事：**服务间鉴权与用户身份透传**（[07 章](../L2-核心能力/07-认证授权与Web安全.md)）、**链路追踪上下文**（W3C `traceparent` 头，[18 章](../L4-工程与部署/18-可观测性与线上排障.md)）、**统一的错误模型**（RFC 9457，[04 章第三节](../L2-核心能力/04-API设计.md#三统一错误模型)）与超时预算。

---

## 十二、AI 代码审查清单

### 12.1 Spring 机制

- [ ] 🔴 单例 Bean 的字段中没有存放当前用户、请求参数等请求相关数据
- [ ] 🔴 基于 `ThreadLocal` 的用户 / 租户上下文在请求结束时于 `finally` 中清理，线程池复用不会串号
- [ ] 🔴 涉及扣费、库存、额度的写操作，事务确实生效：没有同类自调用，方法不是 `private` / `final`，异常没有被内部吞掉，受检异常已配置 `rollbackFor`
- [ ] 依赖通过构造器注入，没有在业务方法里手动 `new` Service、Mapper 或 HTTP 客户端
- [ ] 远程调用（模型、第三方 API）不在数据库事务内执行
- [ ] `@Async` 使用命名线程池，队列有上限、拒绝策略明确，traceId / MDC 已传递
- [ ] WebFlux / Gateway 代码的事件循环线程上没有 JDBC、MyBatis、阻塞 HTTP 客户端调用
- [ ] 异常交给全局异常处理（`@RestControllerAdvice`），没有 `catch (Exception e)` 后只打日志或返回空结果

### 12.2 数据访问

- [ ] 🔴 MyBatis 用 `#{}` 绑定参数，没有用 `${}` 拼接用户输入；排序字段、动态列名经过白名单
- [ ] 🔴 MyBatis-Plus 批量更新 / 删除的条件不会为空，已开启防全表更新删除插件（`BlockAttackInnerInterceptor`）
- [ ] 循环中没有逐条查询（N+1），列表查询有分页或上限，没有无条件 `selectList(null)` / `findAll()`
- [ ] JPA 实体没有使用 Lombok `@Data`（`equals` / `hashCode` / `toString` 会触发懒加载、双向关联时无限递归）；DO 不直接作为接口返回值
- [ ] 表结构变更有迁移脚本（Flyway / Liquibase），并经过 DBA 或评审

### 12.3 配置、依赖与版本

- [ ] 🔴 配置文件、Nacos 配置、代码中没有明文密钥；仓库中没有提交真实的 `application-prod.yml` 凭据
- [ ] 🔴 Actuator 只暴露 `health`、`info`、`prometheus` 等必要端点，`env`、`heapdump`、`configprops` 不对公网开放
- [ ] 🔴 Nacos、XXL-Job、Sentinel 控制台等中间件已开启鉴权并修改默认账号、密钥与 token
- [ ] 没有 fastjson 1.x 或开启 autoType 的反序列化配置
- [ ] 配置通过 `@ConfigurationProperties` + `@Validated` 绑定，缺失时启动即失败；没有写死环境地址与超时
- [ ] 受 BOM 管理的依赖没有手写版本号；Boot、Spring Cloud、SCA 版本组合符合官方对应关系
- [ ] 没有过时 API：`javax.*`、`WebSecurityConfigurerAdapter`、`@MockBean`、Hystrix / Ribbon / Zuul、`bootstrap.yml`（未引入 bootstrap Starter 时）、Boot 4 中的旧 Starter 名
- [ ] 多模块依赖方向单向，`api` 模块不依赖实现，`common` 没有变成业务代码的堆放地

### 12.4 可观测与运行

- [ ] 日志带 traceId，敏感字段脱敏；没有 `System.out.println` 和 `e.printStackTrace()`
- [ ] 容器中设置了 `MaxRAMPercentage`，CPU limit 过小时显式指定 GC
- [ ] 开启虚拟线程时，对数据库连接池与下游模型 API 做了显式并发限制

---

## 本章小结

- Java 是国内企业后端的主力：**Java 25 LTS** 是新项目基线；发行版优先 Temurin、Liberica 或云厂商版本，用 Oracle JDK 要核对许可证
- JVM 的直觉要点：**容器中默认堆只有 25%、JIT 需要预热、启动慢**；GC 默认 G1，小规格容器在 Java 25 上可能被自动降为 Serial
- Spring 体系 = Framework（IoC、AOP、事务）+ Boot（自动配置、Starter、Actuator）+ 按需组合的 Data、Security、Cloud、AI；**Boot 3.5 开源支持已结束**，Boot 4 带来 Starter 改名、Jackson 3、JSpecify、HTTP Service Client 与内置韧性
- Spring 的核心是**单例 + 代理**：字段不存请求数据，自调用、`private` 方法、吞异常、受检异常都会让 `@Transactional` 静默失效
- 国内常见组合是 **Spring Cloud Alibaba（Nacos、Sentinel、Seata、RocketMQ）+ MyBatis-Plus + XXL-Job + Redisson**；选型时核对活跃度与许可证（XXL-Job 为 GPL-3.0、Liquibase 5 为 FSL、Seata 仍在孵化、Canal 低活跃、OpenFeign 功能冻结）
- 工程化：Maven 多模块 + 父 POM + BOM 管版本，私服托管制品，`dependency:tree` 排查冲突；打包从 fat jar 到分层镜像、AOT 缓存、Native Image
- 研发流程比前端多出 **SQL 评审、质量门禁、变更窗口与灰度**；《Java 开发手册》（黄山版）+ Sonar 等工具承担规范落地
- AI 方面：Java 团队先用 Spring AI / Spring AI Alibaba 在业务内接入，复杂 Agent 与数据处理交给 Python 服务，通过 REST / MCP / 消息队列协作

## 练习

1. 让 AI 生成一个"AI 对话服务"的 Spring Boot 多模块项目（含对话、额度扣减、模型调用三个功能），按第六节的模块结构与第十二节清单评审：模块依赖方向、事务边界、额度扣减的并发正确性、配置与密钥、过时 API，列出问题并按严重度排序
2. 为同一个 AI 对话服务选一套 Java 技术栈并写一份 ADR（[10 章 8.3](../L3-架构与分布式/10-架构模式.md#83-adr-模板与示例)）：Boot 版本、是否引入 Spring Cloud Alibaba、ORM（MyBatis-Plus 还是 JPA）、迁移工具、定时任务方案、模型调用框架（Spring AI 还是拆 Python 服务），写清每项的备选方案、取舍理由与许可证检查结果
3. 在 Spring Boot 项目中复现 `@Transactional` 自调用失效：同类方法内部调用事务方法并在其中抛异常，确认数据没有回滚；再分别用"移到另一个 Bean"和"把事务边界上移"两种方式修复，并说明两者的业务语义差别
4. 在一个多模块项目中人为制造依赖冲突（例如在子模块中给 `jackson-databind` 写死一个旧版本），用 `dependency:tree` 与 `help:effective-pom` 定位原因，再用 BOM 与 `maven-enforcer-plugin` 防止复发
5. 找一个开源的 Spring Boot 项目（如国内常见的后台管理脚手架），按 10.2 节的顺序阅读，画出它的模块依赖图与一条核心请求链路，并标出所有"不经过 Controller 的入口"
