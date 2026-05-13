# CLAUDE.md

本文件用于指导 Claude Code（claude.ai/code）在该仓库中进行代码操作。

## 构建与测试命令

```bash
# 构建所有 crate（release 模式，锁定依赖）
cargo build --workspace --release --locked

# 运行所有测试
cargo test --workspace --release --locked

# 运行单个测试用例
cargo test --workspace --release --locked <test_name>

# 运行指定 crate 的测试
cargo test -p orion-lib --release --locked

# 代码检查
cargo clippy --all-targets --all-features

# 代码格式化
cargo fmt --all

# 完整 CI（串行执行，本地开发用）
make ci

# 完整 CI（并行：fmt/lint/build 同时执行，build 成功后跑测试）
make ci-parallel

# 初始化 git 子模块（首次构建前必须执行）
make init

# 构建 Docker 镜像
make docker-build

# 运行代理
cargo run --bin orion -- --config <config-yaml-path>
```

## 架构概览

Orion Proxy 是一个用 Rust 编写、兼容 Envoy xDS API 的 L7 代理。它遵循**无共享**原则：默认情况下为每个 CPU/线程创建一个 Tokio 运行时实例并绑定绑核，最小化跨 CPU 通信。

### Crate 依赖关系（自底向上）

| Crate | 职责 |
|---|---|
| `envoy-data-plane-api` | 从 Envoy xDS protobuf 生成的 Rust 绑定（通过 `prost`/`tonic`），以 git 子模块形式引入 |
| `orion-error` | 共享的 `Error`/`Result` 类型 |
| `orion-http-header` | HTTP 头部解析与操作 |
| `orion-interner` | 字符串驻留，提升性能 |
| `orion-format` | 数据格式化工具 |
| `orion-metrics` | Prometheus 指标采集与分片状态 |
| `orion-tracing` | OpenTelemetry 分布式追踪、链路上下文传播、请求 ID 生成 |
| `orion-configuration` | YAML 配置解析、Envoy protobuf 到内部类型的转换、typed struct 注册 |
| `orion-data-plane-api` | 内部数据平面 API 类型，桥接 Envoy 类型与 Orion 类型 |
| `orion-xds` | xDS delta/gRPC 客户端 —— 从控制平面订阅 LDS、RDS、CDS、EDS |
| `orion-lib` | **核心库** —— 监听器管理、HTTP 连接处理、集群/负载均衡、传输层、请求体处理、访问日志、密钥管理 |
| `orion-proxy` | **主二进制** —— 整合所有模块：运行时启动、管理接口、信号处理、xDS 配置编排 |

### 核心库（`orion-lib`）模块结构

```
src/
├── access_log/        # 异步文件/批处理访问日志，支持延迟初始化
├── body/              # 请求/响应体类型（多态 body、超时、指标包装）
├── clusters/          # 上游集群管理
│   ├── balancers/     # 负载均衡：轮询、最少请求、随机、Maglev、环、加权
│   ├── health/        # 主动健康检查（HTTP、TCP），含失败计数
│   ├── cluster.rs     # 集群状态机 + ClusterType 枚举
│   └── clusters_manager.rs  # 管理所有集群，监听配置变更
├── listeners/         # 下游连接处理
│   ├── http_connection_manager/  # HTTP/1.1、HTTP/2 路由、过滤器、升级、ext_proc
│   ├── filterchain.rs # 监听器过滤器链（TLS 检测、代理协议、TLV）
│   ├── listener.rs    # 单个监听器生命周期管理
│   └── listeners_manager.rs  # 管理所有监听器，应用配置差异
├── transport/         # 网络 I/O
│   ├── connector.rs   # TCP/TLS 连接池与复用
│   ├── resolver.rs    # DNS 解析（hickory-resolver）
│   ├── tls_inspector.rs  # TLS 指纹识别（不终止 TLS）
│   ├── proxy_protocol.rs # HAProxy 代理协议 v1/v2
│   ├── tlv_listener_filter.rs # Kmesh 兼容的 TLV 过滤器
│   └── request_context.rs # 每个请求的传输层状态
├── observability/     # Prometheus 指标端点、OpenTelemetry 导出器
└── secrets/           # 基于 rustls 的 TLS 证书管理
```

### xDS 配置流转

```
控制平面（Istio/k8s Gateway）
    │
    ▼  Delta gRPC（LDS、RDS、CDS、EDS）
orion-xds（client.rs、server.rs、request.rs、model.rs）
    │
    ▼  Channel 更新
orion-proxy（xds_configurator.rs → ProxyConfiguration）
    │
    ▼  ConfigurationSenders（mpsc 通道）
orion-lib（listeners_manager、clusters_manager）
    │
    ▼
应用监听器/集群/路由配置
```

## 运行时架构图

以下为 Orion Proxy 各组件在运行时的交互关系：

```mermaid
flowchart TB
    subgraph SIG ["信号处理"]
        wait_signal["wait_signal()"]
        ct["CancellationToken"]
    end

    subgraph SVCRT ["Services Runtime（单例）"]
        direction TB
        XDS["XdsConfigurationHandler\n· run_loop()\n· process_updates()"]
        ADMIN["Admin 服务\n· start_admin_server()\n· config_dump / metrics"]
        ACCESS_LOG["Access Loggers\n· start_access_loggers()\n· update_configuration()"]
        OTEL["OpenTelemetry\n· 指标导出\n· 链路追踪"]
        HEALTH["Health Check\n· HealthCheckManager\n· restart_cluster()"]

        XDS --- ADMIN
        XDS --- ACCESS_LOG
        XDS --- OTEL
        XDS --- HEALTH
    end

    subgraph CP ["控制平面 (xDS)"]
        ISTIO["Istio / k8s Gateway\nDelta gRPC (LDS/RDS/CDS/EDS)"]
    end

    subgraph PROXY_RT ["Proxy Runtime 0..N（每 CPU 一个）"]
        direction TB
        LNMGR["ListenersManager\n· start()\n· start_listener()"]
        subgraph LISTENER_N ["Listener N"]
            FC["FilterChain\n· TLS Inspector\n· Proxy Protocol\n· TLV Filter"]
            HCM["HTTP Connection Manager\n· 路由匹配\n· 头操作\n· 重试/超时"]
            EXT_PROC["ext_proc\n· 外部处理"]
        end
        subgraph CLUSTER ["集群管理"]
            CB["Cluster Balancers\n· 轮询 / 最少请求\n· Maglev / 环\n· 随机 / 加权"]
            EP["端点管理\n· 负载分配\n· 健康状态"]
            CONN_POOL["连接池\n· HTTP/1.1 Keep-Alive\n· HTTP/2 复用"]
        end
    end

    subgraph UPSTREAM ["上游后端"]
        BACKEND1["后端服务 1"]
        BACKEND2["后端服务 2"]
        BACKEND3["后端服务 3"]
    end

    CP <-->|Delta gRPC| XDS
    XDS -->|"mpsc 通道\nListenerConfigurationChange\nRouteConfigurationChange"| LNMGR
    HEALTH -->|健康检查| UPSTREAM
    LISTENER_N -->|代理请求| CLUSTER
    CONN_POOL -->|转发| UPSTREAM

    SIG -->|取消信号| SVCRT
    SIG -->|取消信号| PROXY_RT
```

## 代码启动流程

以下为 Orion Proxy 从 `main()` 到各运行时启动的完整调用链，标注了关键函数和文件位置：

```
启动阶段
  main()                                                [orion-proxy/src/main.rs]
   └─ run()                                             [orion-proxy/src/lib.rs:33]
        ├─ Options::parse_options()                     解析 CLI 参数
        ├─ Config::new(&options)                        加载 YAML 配置
        ├─ RUNTIME_CONFIG.set(runtime)                  保存运行时配置（全局静态）
        ├─ TracingManager::update(logging)              初始化日志（stdout/文件，热重载）
        ├─ POD_NAME/POD_NAMESPACE 注入 Node             环境变量→bootstrap.node
        └─ run_orion(bootstrap, access_logging)         核心启动入口
                                                [orion-proxy/src/proxy.rs:51]
             ├─ wait_signal()                           注册 SIGINT/SIGTERM
             │     [orion-proxy/src/signal.rs:42]
             │    └─ CancellationToken                  统一关闭信号
             │
             └─ launch_runtimes()                       创建所有运行时
                  [orion-proxy/src/proxy.rs:109]
                    │
                    ├─ calculate_num_threads_per_runtime()  计算每运行时的线程数
                    ├─ build_tokio_runtime()                创建 Tokio 运行时
                    │     [orion-proxy/src/runtime.rs:45]
                    │    └─ core_affinity::set_cores_for_current()   绑核
                    │
                    ├─ Services Runtime (1 个, 单一线程)                  
                    │  └─ run_services(config)             
                    │        [orion-proxy/src/proxy.rs:272]
                    │         ├─ configure_initial_resources_and_spawn_xds_client()
                    │         │     [proxy.rs:330]
                    │         │    ├─ configure_initial_resources()    部署静态 listener/cluster
                    │         │    └─ XdsConfigurationHandler::run_loop()   xDS 主循环
                    │         │          [orion-proxy/src/xds_configurator.rs:114]
                    │         │           └─ process_updates()         处理 LDS/RDS/CDS/EDS
                    │         │                 └─ send_change_to_runtimes()  mpsc 通知各 Proxy RT
                    │         │
                    │         ├─ spawn_admin_service()         Admin HTTP 接口
                    │         ├─ spawn_access_loggers()        访问日志
                    │         ├─ otel_launch_exporter()        指标导出
                    │         └─ otel_update_tracers()         链路追踪
                    │
                    └─ Proxy Runtime (N 个, 每 CPU/线程一个)
                       └─ start_proxy()
                             [orion-proxy/src/proxy.rs:426]
                              └─ ListenersManager::start()    循环监听配置变更
                                    [orion-lib/src/listeners/listeners_manager.rs:75]
                                     └─ Listener::start()     监听端口、接受连接
                                           └─ FilterChain 处理
                                              ├─ TLS Inspector
                                              ├─ Proxy Protocol
                                              ├─ TLV Listener Filter
                                              └─ HTTP Connection Manager
                                                   ├─ 路由匹配
                                                   ├─ 头操作 / 重试 / 超时
                                                   ├─ ext_proc 外部处理
                                                   └─ 负载均衡 → 上游后端
```

## YAML 配置对象关系图

以下为 YAML 配置中各对象的完整层级关系，标注了关键字段和可选性。

```
Config
├── runtime                    # 运行时参数（可选，有默认值）
├── logging                    # 日志配置（可选，有默认值）
├── access_logging             # 访问日志（可选，默认 null）
└── (bootstrap | envoy_bootstrap) → Bootstrap  # 主配置（二选一）

Bootstrap
├── static_resources → StaticResources
│   ├── listeners → Vec<Listener>
│   ├── clusters  → Vec<Cluster>
│   └── secrets   → Vec<Secret>            # TLS 证书（可选）
├── dynamic_resources → DynamicResources    # xDS 集群（可选）
├── admin → Admin                          # 管理端口（可选）
├── node → Node                            # 节点标识（可选）
├── stats_sinks → Vec<StatsSink>           # 指标导出（可选）
└── bootstrap_extensions → Vec<BootstrapExtension>  # 启动扩展（可选）

Listener                            # 监听器（入口）
├── name → String                   # 必填
├── address → ListenerAddress
│   ├── Socket("ip:port")           或
│   └── Internal { buffer_size_kb }
├── filter_chains → HashMap<FilterChainMatch, FilterChain>
│   ├── key: FilterChainMatch       # 匹配条件
│   │   ├── destination_port        # 目标端口
│   │   ├── destination_prefix_ranges  # 目标 IP 范围
│   │   ├── server_names            # TLS SNI
│   │   ├── source_prefix_ranges    # 源 IP
│   │   ├── source_ports            # 源端口
│   │   ├── transport_protocol      # "raw_buffer" | "ssl"
│   │   └── application_protocols   # ["http/1.1", "h2"]
│   └── value: FilterChain
│       ├── name
│       ├── tls_config              # TLS 配置（可选）
│       ├── rbac                    # 网路级 RBAC（可选）
│       └── terminal_filter → MainFilter
│           ├── type: HTTP → HttpConnectionManager  # HTTP 代理
│           └── type: TCP  → TcpProxy               # TCP 代理
├── with_tls_inspector → bool
├── proxy_protocol_config           # 代理协议 v1/v2（可选）
├── bind_device_options
├── with_tlv_listener_filter → bool
└── tlv_listener_filter_config      # TLV 监听器（可选）

HttpConnectionManager               # HTTP 路由核心
├── codec_type → Auto / HTTP1 / HTTP2
├── request_timeout                 # 可选
├── http_filters → Vec<HttpFilter>  # 可选
│   ├── RBAC                       # 访问控制
│   ├── RateLimit                  # 限流
│   ├── ExternalProcessor          # 外部处理（ext_proc）
│   └── Router（必须最后一个）      # 路由转发
├── enabled_upgrades                # ["websocket", "connect"]
├── route_specifier → RouteSpecifier
│   ├── rds {                      # 动态路由（RDS）
│   │   ├── route_config_name
│   │   └── config_source → { config_source_specifier: ADS }
│   └── routeConfig {              # 内联路由（常用）
│       ├── name → String
│       ├── virtual_hosts → Vec<VirtualHost>
│       │   └── VirtualHost
│       │       ├── name → String
│       │       ├── domains → Vec<MatchHost>  # 域名匹配
│       │       │   ├── "*"                   通配
│       │       │   ├── "example.com"         精确
│       │       │   ├── "*.example.com"       后缀
│       │       │   └── "prefix.*"            前缀
│       │       ├── request_header_modifier    # 可选
│       │       ├── response_header_modifier   # 可选
│       │       ├── retry_policy              # 可选
│       │       └── routes → Vec<Route>
│       │           └── Route
│       │               ├── name → String     # 可选
│       │               ├── match → RouteMatch # 匹配条件
│       │               │   ├── path_matcher:  # 选一
│       │               │   │   ├── prefix: "/api"
│       │               │   │   ├── exact: "/api/v1"
│       │               │   │   └── regex: "^/api/.*"
│       │               │   ├── method_matcher  # 可选
│       │               │   ├── headers → Vec<HeaderMatcher>
│       │               │   └── query_parameters # 可选
│       │               ├── route → RouteAction # 转发到集群
│       │               │   ├── cluster_specifier  # 集群名/加权集群
│       │               │   ├── timeout: "15s"
│       │               │   ├── rewrite           # 路径重写（可选）
│       │               │   ├── authority_rewrite  # Host 重写（可选）
│       │               │   ├── retry_policy      # 重试（可选）
│       │               │   └── hash_policy       # 一致性哈希（可选）
│       │               ├── direct_response → DirectResponseAction
│       │               │   ├── status: 200
│       │               │   └── body: { inline_string: "..." }
│       │               └── redirect → RedirectAction
│       │                   ├── response_code
│       │                   ├── host_redirect
│       │                   └── scheme_rewrite_specifier
│       └── ...
├── access_log → Vec<AccessLog>     # 可选
├── xff_settings                   # X-Forwarded-For
├── generate_request_id → bool
├── tracing → TracingConfig        # 分布式追踪（可选）
└── ...

Cluster                             # 上游集群
├── name → String                   # 必填
├── type → STATIC / STRICT_DNS / EDS / ORIGINAL_DST
├── connect_timeout → "5s"          # 连接超时
├── lb_policy → ROUND_ROBIN        # 负载均衡算法
│   ├── ROUND_ROBIN / LEAST_REQUEST / RANDOM
│   ├── RING_HASH / MAGLEV
│   └── override_host              # 自定义策略
├── load_assignment                # 端点列表
│   └── endpoints → Vec<LbEndpoint>
│       └── LbEndpoint
│           ├── address → "127.0.0.1:8080"
│           ├── health_status → Healthy / Unhealthy
│           └── load_balancing_weight → u32
├── transport_socket → ...         # 上游 TLS / 代理协议（可选）
├── health_check → HealthCheck     # 健康检查（可选）
│   ├── protocol → HTTP / TCP / GRPC
│   ├── timeout / interval / unhealthy_threshold / healthy_threshold
│   └── HTTP 专属: path, expected_statuses
├── http_protocol_options          # HTTP 协议选项
│   ├── codec → HTTP1 / HTTP2
│   ├── idle_timeout
│   └── http2_options → { max_concurrent_streams, ... }
└── ...

Config 加载方式（二选一，不可同时使用）:
  bootstrap: {...}          # Orion 原生格式（无现有示例）
  envoy_bootstrap: {...}    # Envoy 兼容格式（推荐，项目内所有示例使用）
```

### 请求处理流

```
客户端 → Listener(10000)
         │ address + filter_chains 匹配
         ▼
         FilterChain
         │ TLS Inspector / Proxy Protocol / TLV
         ▼
         HttpConnectionManager
         │ httpFilters (RBAC → 限流 → ext_proc → Router)
         ▼
         VirtualHost
         │ domains 匹配 ("*" 通配, "example.com" 精确, "*.com" 后缀)
         ▼
         Route
         │ 路径匹配 (prefix / exact / regex)
         │ 方法匹配 (GET / POST / CONNECT)
         │ Header 匹配
         ├──→ direct_response → 直接返回
         ├──→ redirect → 重定向 302
         └──→ route → Cluster
                      │ 负载均衡 (轮询 / 最小请求 / 哈希)
                      ▼
                      上游后端 (127.0.0.1:8080)
```

## 关键设计决策

- **Clippy 严格模式**：`unwrap_used`/`expect_used` 在工作空间级别被拒绝（测试中允许）。优先使用 `?` 或模式匹配。
- **禁止使用 `tokio::time::timeout`**：应使用 `pingora_timeout::fast_timeout::fast_timeout` 替代（通过 clippy `disallowed-methods` 强制）。
- **Panic/todo**：`panic!` 和 `todo!` 被警告；`unimplemented!` 被拒绝。
- **内存分配器**：默认使用 `aws-lc-rs`（rustls）；可选择 jemalloc 或 dhat 用于堆分析。
- **传输安全**：使用 `rustls`（非 OpenSSL）实现 TLS —— 内存安全的 TLS/mTLS。
- **性能构建配置**：`release`（strip debuginfo、LTO）、`release-debuginfo`（全量调试符号）、`release-dhat`（堆分析）。
- **函数参数限制**：最多 5 个参数（由 clippy `too-many-arguments-threshold` 设置）。

### 测试

- 测试文件分布在内联（`#[cfg(test)] mod tests`）和各 crate 的 `tests/` 目录中
- `orion-configuration/tests/` 包含配置集成测试
- `orion-proxy/tests/configs.rs` 包含端到端代理测试
- `orion-xds/tests/` 和 `orion-data-plane-api/tests/` 包含 xDS/Envoy 验证测试
- 关键测试工具使用 `tracing-test` 在测试中捕获日志
