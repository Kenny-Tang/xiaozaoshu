# Spring Cloud 容器化部署与统一监控方案（2 到 4 台）

适用场景：自建机房，2 台 32C48G/500G（可扩到 4 台），1 名运维，6 到 20 个 Spring Boot / Spring Cloud 项目，无 MQ，数据库独立，构建机不能访问内网，不集成 Git，镜像手动交付。

## 1. 方案总览

| 层面 | 选型 | 说明 |
| --- | --- | --- |
| 运行 | Docker + Compose | 每个项目一个 Stack，不上 K8s/Swarm |
| 可视化管理 | Portainer CE（Server + Agent） | 多机统一管理，在线改 Stack、看日志、进终端 |
| 入口 | Nginx x2 + keepalived VIP | 转发到 Spring Cloud Gateway 并托管前端静态文件 |
| 注册/配置中心 | Nacos（外部 MySQL 存储） | 假设使用 Nacos，Eureka/Consul 原理类似 |
| 指标监控 | Prometheus + Alertmanager + Grafana + node\_exporter + cAdvisor + blackbox\_exporter | 主机、容器、JVM、探活全覆盖 |
| 日志 | Loki + Grafana Alloy（Promtail 已弃用） | 应用输出 JSON 到 stdout，Alloy 自动发现并采集 |
| 链路标识 | OTel Java Agent（导出器设为 none） | 只生成并传播 traceId 写入 MDC，不部署 Tempo |
| 镜像仓库 | registry:2 + 简易 UI | Node A 单点，只影响拉新镜像 |

**不使用**：K8s/K3s（运维成本高于收益）、Swarm（2 个 manager 无容错）、Harbor（偏重）、ELK（吃内存）、Promtail（已 EOL）。

## 2. 架构与节点分工

```
                 VIP (keepalived)
              ┌──────┴──────┐
          Nginx@A         Nginx@B
              └──────┬──────┘
        Spring Cloud Gateway x2（A、B 各一个）
              │ 服务间调用走 Nacos，不经过 Nginx
┌─────────────┴───────────┐   ┌───────────────────────┐
│ Node A                  │   │ Node B                │
│ 业务容器                │   │ 业务容器              │
│ Portainer Server+Agent  │   │ Portainer Agent       │
│ Prometheus/Alertmanager │   │ node_exporter         │
│ Grafana / Loki          │   │ cAdvisor / Alloy      │
│ registry + UI / Nacos   │   │ Nacos                 │
│ node_exporter/cAdvisor  │   │                       │
│ Alloy                   │   │                       │
└─────────────┬───────────┘   └───────────┬───────────┘
              └────────── 外部 MySQL/Redis ┘
```

原则：管理和监控组件集中在 Node A，业务两台都跑；无状态服务双副本分布两台；有状态数据固定一台并定期备份到另一台。

## 3. 资源与磁盘规划

| 用途 | 内存 | 说明 |
| --- | --- | --- |
| 系统与 Docker（每台） | 4G | 预留 |
| 采集 Agent（每台） | 约 1G | node\_exporter、cAdvisor、Alloy、Portainer Agent |
| 管理和监控（Node A） | 约 6G | Prometheus 2G、Grafana 0.5G、Loki 1.5G、其余约 2G |
| Gateway x2 | 4G | 每个 2G |
| 普通服务 | 约 45G | 约 15 个，每个 1.5G，双副本 |
| 重型服务 | 约 8G | 每个 3G |
| Nacos x2 | 3G | 每个 1.5G |

合计约 71G，两台可用内存约 96G，余量约 25%。**每个容器必须设置 `mem_limit`，JVM 堆建议占限制的 70%。**

磁盘 500G 建议分区（或目录配额）：

- `/var/lib/docker`：200G
- `/data`：150G（业务数据、发布包、备份）
- `/data/monitor`：80G（Prometheus、Loki，仅 Node A）
- 余量 70G

目录约定（两台一致）：

```bash
mkdir -p /data/{apps,release,ops,backup,dumps}
mkdir -p /data/monitor/{prometheus,alertmanager,grafana,loki,alloy,registry,portainer}
chown -R 472:472 /data/monitor/grafana     # Grafana 容器用户
chown -R 65534:65534 /data/monitor/prometheus /data/monitor/alertmanager
chown -R 10001:10001 /data/monitor/loki    # Loki 容器用户
```

## 4. 部署前准备

### 4.1 离线基础设施包（在构建机准备）

构建机能上网时，`docker pull` 以下镜像（**固定具体版本，不用 latest**），用 `docker save` 打成一个包，通过你们现有的传输通道带进内网：

```
portainer/portainer-ce、portainer/agent、registry:2、joxit/docker-registry-ui
prom/prometheus、prom/alertmanager、prom/blackbox-exporter、prom/node-exporter
gcr.io/cadvisor/cadvisor、grafana/grafana、grafana/loki、grafana/alloy
nginx、eclipse-temurin:17-jre（或你们使用的 JDK 版本）、nacos/nacos-server
```

另需带入：Docker 离线安装包（rpm/deb）、docker-compose 插件、keepalived 安装包、OpenTelemetry Java Agent jar、Grafana 看板 JSON（Node Exporter Full、cAdvisor、JVM Micrometer 4701）。

每个包附 `SHA256SUMS`，内网侧先校验再导入。

### 4.2 两台机器的系统设置

```bash
# 时间同步（日志和链路排查依赖时间一致）
timedatectl set-timezone Asia/Shanghai
systemctl enable --now chronyd

# 内核与文件句柄
cat >> /etc/sysctl.d/99-docker.conf <<'EOF'
vm.max_map_count=262144
net.core.somaxconn=4096
EOF
sysctl --system

# 防火墙：只开放内网必要端口（见第 11 节）
```

### 4.3 Docker 安装与全局配置

离线安装 Docker 后，编辑 `/etc/docker/daemon.json`：

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "100m", "max-file": "3" },
  "insecure-registries": ["registry.local:5000"],
  "data-root": "/var/lib/docker"
}
```

两台都在 `/etc/hosts` 加入 `<NodeA内网IP> registry.local`，然后 `systemctl restart docker`。日志驱动配置对已有容器需重建才生效。

创建共享网络（两台各创建一次）：

```bash
docker network create monitor-net
```

## 5. 部署顺序总览

1. Node A：registry、Portainer Server
2. 两台：Portainer Agent、node\_exporter、cAdvisor、Alloy
3. Node A：Prometheus、Alertmanager、Grafana、Loki、blackbox
4. 两台：Nacos、Gateway、Nginx + keepalived
5. 业务项目逐个迁移

以下所有 Compose 文件都放在 `/data/apps/<名称>/compose.yml`，镜像地址统一写 `registry.local:5000/...`，版本用变量。

## 6. 基础组件部署（Node A）

### 6.1 镜像仓库

`/data/apps/registry/compose.yml`

```yaml
services:
  registry:
    image: registry:2
    restart: unless-stopped
    ports: ["5000:5000"]
    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    volumes:
      - /data/monitor/registry:/var/lib/registry
  registry-ui:
    image: joxit/docker-registry-ui:latest   # 部署时替换为固定版本
    restart: unless-stopped
    ports: ["5001:80"]
    environment:
      SINGLE_REGISTRY: "true"
      REGISTRY_TITLE: local-registry
      DELETE_IMAGES: "true"
      NGINX_PROXY_PASS_URL: http://registry:5000
    depends_on: [registry]
```

先导入的基础镜像需要 `docker tag` 为 `registry.local:5000/...` 后 push，以后两台都从此处拉取。仓库只影响拉新镜像，宕机不影响已运行容器。

### 6.2 Portainer

```yaml
services:
  portainer:
    image: portainer/portainer-ce:<固定版本>
    restart: unless-stopped
    ports: ["9443:9443"]
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /data/monitor/portainer:/data
```

首次访问 `https://<NodeA>:9443` 创建管理员（尽快完成，否则需重启才可重新初始化）。每台机器部署 Agent：

```bash
docker run -d --name portainer_agent --restart=always -p 9001:9001 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /var/lib/docker/volumes:/var/lib/docker/volumes \
  registry.local:5000/portainer/agent:<固定版本>
```

在 Portainer 中 Environments → Add environment → Agent，填 `<节点IP>:9001`。9001 端口只对 Node A 开放。Portainer 数据目录纳入每日备份。

## 7. 监控与日志栈

### 7.1 采集 Agent（两台各部署一份）

```yaml
services:
  node-exporter:
    image: registry.local:5000/prom/node-exporter:<固定版本>
    restart: unless-stopped
    network_mode: host
    pid: host
    command: ["--path.rootfs=/host"]
    volumes: ["/:/host:ro,rslave"]
  cadvisor:
    image: registry.local:5000/cadvisor/cadvisor:<固定版本>
    restart: unless-stopped
    ports: ["8081:8080"]
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    mem_limit: 512m
  alloy:
    image: registry.local:5000/grafana/alloy:<固定版本>
    restart: unless-stopped
    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy
    ports: ["12345:12345"]
    volumes:
      - /data/monitor/alloy/config.alloy:/etc/alloy/config.alloy:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - alloy-data:/var/lib/alloy/data
    mem_limit: 512m
volumes:
  alloy-data:
```

node\_exporter 使用 host 网络，监听 9100；cAdvisor 映射到 8081。

### 7.2 Alloy 配置 `/data/monitor/alloy/config.alloy`

每台节点把 `host` 改成自己的名字（nodeA、nodeB……）。

```alloy
discovery.docker "local" {
  host = "unix:///var/run/docker.sock"
}

discovery.relabel "containers" {
  targets = discovery.docker.local.targets
  rule {
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_project"]
    target_label  = "project"
  }
  rule {
    target_label = "host"
    replacement  = "nodeA"
  }
}

loki.source.docker "default" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.relabel.containers.output
  forward_to = [loki.process.json.receiver]
}

loki.process "json" {
  stage.json {
    expressions = { level = "level", ts = "\"@timestamp\"" }
  }
  stage.timestamp {
    source = "ts"
    format = "RFC3339Nano"
  }
  stage.labels {
    values = { level = "" }      // 只有低基数字段才做标签
  }
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://<NodeA内网IP>:3100/loki/api/v1/push"
  }
}
```

约束：`trace_id`、用户 ID 等高基数字段不要做标签，保留在正文里用 `|=` 或 `| json` 过滤。非 JSON 行不会丢失，只是没有 level 标签。

### 7.3 Node A 监控栈 Compose

`/data/apps/monitor/compose.yml`

```yaml
services:
  prometheus:
    image: registry.local:5000/prom/prometheus:<固定版本>
    restart: unless-stopped
    ports: ["9090:9090"]
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=15d
      - --storage.tsdb.retention.size=40GB
      - --web.enable-lifecycle
    volumes:
      - /data/monitor/prometheus/conf:/etc/prometheus
      - /data/monitor/prometheus/data:/prometheus
    mem_limit: 2g
  alertmanager:
    image: registry.local:5000/prom/alertmanager:<固定版本>
    restart: unless-stopped
    ports: ["9093:9093"]
    volumes:
      - /data/monitor/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml
    mem_limit: 256m
  blackbox:
    image: registry.local:5000/prom/blackbox-exporter:<固定版本>
    restart: unless-stopped
    mem_limit: 128m
  loki:
    image: registry.local:5000/grafana/loki:<固定版本>
    restart: unless-stopped
    ports: ["3100:3100"]
    command: ["-config.file=/etc/loki/loki.yml"]
    volumes:
      - /data/monitor/loki/loki.yml:/etc/loki/loki.yml
      - /data/monitor/loki/data:/loki
    mem_limit: 2g
  grafana:
    image: registry.local:5000/grafana/grafana:<固定版本>
    restart: unless-stopped
    ports: ["3000:3000"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - /data/monitor/grafana:/var/lib/grafana
    mem_limit: 768m
```

同一 Compose 内服务可用服务名互访（`prometheus`、`loki` 等）。`loki/data`、`prometheus/data` 目录要提前创建并授予对应容器用户权限。

### 7.4 Prometheus 配置 `/data/monitor/prometheus/conf/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs: [{ targets: ["alertmanager:9093"] }]

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["<NodeA>:9100", "<NodeB>:9100"]
  - job_name: cadvisor
    static_configs:
      - targets: ["<NodeA>:8081", "<NodeB>:8081"]
  - job_name: alloy
    static_configs:
      - targets: ["<NodeA>:12345", "<NodeB>:12345"]
  - job_name: spring-apps
    metrics_path: /actuator/prometheus
    file_sd_configs:
      - files: ["/etc/prometheus/targets/*.yml"]
  - job_name: http-probe
    metrics_path: /probe
    params: { module: [http_2xx] }
    file_sd_configs:
      - files: ["/etc/prometheus/probes/*.yml"]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox:9115
```

新增项目只需在 `targets/` 加一个文件，Prometheus 自动加载：

```yaml
# /data/monitor/prometheus/conf/targets/order-service.yml
- targets: ["10.0.0.11:8101", "10.0.0.12:8101"]
  labels: { app: order-service }
```

探活文件放 `probes/`，格式为 `- targets: ["http://10.0.0.11:8101/actuator/health"]`。

### 7.5 告警规则 `/data/monitor/prometheus/conf/rules/base.yml`

```yaml
groups:
- name: infra
  rules:
  - alert: NodeDown
    expr: up{job="node"} == 0
    for: 1m
    labels: { severity: critical }
  - alert: DiskUsageHigh
    expr: (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes) > 0.8
    for: 5m
    labels: { severity: warning }
  - alert: MemoryUsageHigh
    expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) > 0.85
    for: 5m
    labels: { severity: warning }
  - alert: ContainerRestarting
    expr: increase(container_start_time_seconds{name!=""}[10m]) > 2
    labels: { severity: warning }
- name: spring
  rules:
  - alert: AppInstanceDown
    expr: up{job="spring-apps"} == 0
    for: 1m
    labels: { severity: critical }
  - alert: JvmHeapHigh
    expr: jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"} > 0.85
    for: 5m
    labels: { severity: warning }
  - alert: Http5xxRatioHigh
    expr: sum by(app)(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum by(app)(rate(http_server_requests_seconds_count[5m])) > 0.05
    for: 3m
    labels: { severity: critical }
  - alert: HikariPending
    expr: hikaricp_connections_pending > 0
    for: 2m
    labels: { severity: warning }
  - alert: TomcatThreadsBusy
    expr: tomcat_threads_busy_threads / tomcat_threads_config_max_threads > 0.9
    for: 3m
    labels: { severity: warning }
- name: probe
  rules:
  - alert: ProbeFailed
    expr: probe_success == 0
    for: 2m
    labels: { severity: critical }
```

通知渠道：Alertmanager 通过 webhook 推送。钉钉和飞书的格式需要一个转换适配器（例如开源的 prometheus-webhook-dingtalk），部署在同一网络，`alertmanager.yml` 的 receiver 指向它。企业微信可直接配置 `wechat_configs`。配置完成后用 `amtool` 或手动触发测试告警。

### 7.6 Loki 配置 `/data/monitor/loki/loki.yml`

```yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore: { store: inmemory }
schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index: { prefix: index_, period: 24h }
limits_config:
  retention_period: 336h
  max_query_lookback: 336h
  ingestion_rate_mb: 16
  ingestion_burst_size_mb: 32
compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: filesystem
```

保留 14 天。字段以你所用 Loki 版本的官方文档为准，启动后用 `docker logs` 确认无配置报错。

### 7.7 Grafana 初始化

1. 数据源：Prometheus（`http://prometheus:9090`）、Loki（`http://loki:3100`）。
2. 导入看板：Node Exporter Full、cAdvisor、JVM (Micrometer) 4701（离线需提前下载 JSON）。
3. 自建“全局总览”：各项目实例数、5xx、P99、节点 CPU/内存/磁盘。
4. Loki 数据源配置 Derived field（OTel Agent 字段名 `trace_id`）：Regex `"trace_id":"([0-9a-f]{32})"`，Query `{project=~".+"} |= "${__value.raw}"`，Internal link 选 Loki 自身。

## 8. 入口与注册中心

### 8.1 Nginx + keepalived

两台各部署一个 Nginx，配置目录一致，用脚本 `rsync` 到对端后执行 `nginx -t && nginx -s reload`。

```nginx
upstream gateway {
  server <NodeA>:8080 max_fails=2 fail_timeout=10s;
  server <NodeB>:8080 max_fails=2 fail_timeout=10s;
}
server {
  listen 80;
  server_name app.example.local;
  location /actuator/ { return 403; }          # 屏蔽管理端点
  location / {
    proxy_pass http://gateway;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

keepalived（Node A 为 MASTER，Node B 为 BACKUP，优先级更低）：

```
vrrp_script chk_nginx { script "/usr/bin/pgrep nginx"  interval 2  weight -30 }
vrrp_instance VI_1 {
  state MASTER            # Node B 写 BACKUP
  interface eth0          # 按实际网卡
  virtual_router_id 51
  priority 120            # Node B 写 100
  advert_int 1
  authentication { auth_type PASS  auth_pass <密码> }
  virtual_ipaddress { <VIP>/24 }
  track_script { chk_nginx }
}
```

验证：停掉 Node A 的 Nginx，VIP 应在数秒内漂移到 Node B，并用客户端持续请求确认无长时间中断。

### 8.2 Nacos

- 注册中心（AP）2 节点可用；配置中心（Raft）需奇数节点才有容错。
- 推荐在 A、B 和一台现有数据库机器上各放一个节点，后端使用外部 MySQL。
- 如果暂不动数据库机器，先 2 节点，并接受“任一台宕机时配置发布受影响，已运行服务正常”。
- Nacos 控制台只对内网开放，并修改默认账号密码。

## 9. 业务项目规范

### 9.1 Dockerfile（OTel Agent 只做 traceId，不导出）

```dockerfile
FROM eclipse-temurin:17-jre
ENV TZ=Asia/Shanghai
WORKDIR /app
COPY opentelemetry-javaagent.jar /opt/otel/agent.jar
COPY app.jar /app/app.jar
ENTRYPOINT ["java","-javaagent:/opt/otel/agent.jar","-jar","/app/app.jar"]
```

JDK 8 必须 8u191 及以上才支持容器内存感知。Agent 版本兼容性以官方文档为准，先试点再推广。

### 9.2 项目 Compose 模板

```yaml
services:
  order-service:
    image: registry.local:5000/order-service:${TAG}
    restart: unless-stopped
    ports: ["8101:8101"]               # 容器端口与宿主机端口保持一致
    mem_limit: 1536m
    stop_grace_period: 40s
    environment:
      SERVER_PORT: 8101
      SPRING_CLOUD_NACOS_DISCOVERY_IP: ${HOST_IP}      # 每个节点填自己的内网 IP
      SPRING_CLOUD_NACOS_DISCOVERY_PORT: 8101
      OTEL_SERVICE_NAME: order-service
      OTEL_TRACES_EXPORTER: none
      OTEL_METRICS_EXPORTER: none
      OTEL_LOGS_EXPORTER: none
      JAVA_TOOL_OPTIONS: >-
        -XX:MaxRAMPercentage=70
        -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps
    volumes:
      - /data/dumps/order-service:/dumps
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:8101/actuator/health || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 60s
```

要点：

- **注册 IP 问题**：容器默认注册容器内 IP，跨主机不可达，必须显式注册宿主机 IP 和与映射一致的端口。
- 维护一张**端口分配表**（如 Gateway 8080，业务服务 8101 起，每个项目一个端口），避免冲突。
- 镜像基础镜像需包含 `curl`，否则健康检查改用其他方式。
- 堆外、元空间、线程栈也占内存，所以 `mem_limit` 要大于堆上限。

### 9.3 Spring 配置

```yaml
server.shutdown: graceful
spring.lifecycle.timeout-per-shutdown-phase: 30s
management:
  endpoints.web.exposure.include: health,prometheus,info
  metrics.tags.application: ${spring.application.name}
```

依赖：`spring-boot-starter-actuator`、`micrometer-registry-prometheus`。Gateway 对外路由必须屏蔽 `/actuator/**`。

### 9.4 logback（stdout JSON，放入公共 starter）

```xml
<configuration>
  <springProperty scope="context" name="APP_NAME" source="spring.application.name" defaultValue="unknown-service"/>
  <appender name="STDOUT_JSON" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="net.logstash.logback.encoder.LogstashEncoder">
      <includeMdc>true</includeMdc>
      <customFields>{"service":"${APP_NAME}"}</customFields>
    </encoder>
  </appender>
  <appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>8192</queueSize>
    <neverBlock>true</neverBlock>
    <appender-ref ref="STDOUT_JSON"/>
  </appender>
  <root level="INFO"><appender-ref ref="ASYNC"/></root>
</configuration>
```

- 不再写文件、不需要挂载日志目录，轮转由 Docker 的 json-file 负责。
- Agent 写入的 MDC 字段名为 `trace_id`、`span_id`，Alloy 和 Grafana 的查询与此保持一致。
- 在日志层对手机号、身份证、token 做脱敏。
- 自建线程池和 `@Async` 要实测 traceId 是否传递，必要时用装饰器包装 MDC。

## 10. 发布、回滚与镜像清理

### 10.1 交付包（构建机产出）

```
order-service-20261020-01.tar.gz
  ├─ image.tar.gz     # docker save | gzip
  ├─ compose.yml
  ├─ env.example
  ├─ SHA256SUMS
  └─ RELEASE.md       # 变更说明、回滚版本
```

镜像 tag 规范：`项目名:yyyymmdd-序号`，禁止 latest。

### 10.2 Node A 导入脚本 `/data/ops/import.sh`

```bash
#!/bin/bash
set -e
PKG=$1
WORK=/data/release/work/$(basename $PKG .tar.gz)
mkdir -p $WORK && tar xzf $PKG -C $WORK --strip-components=1
cd $WORK && sha256sum -c SHA256SUMS
IMG=$(docker load -i image.tar.gz | awk '/Loaded image:/{print $3}')
NEW=registry.local:5000/${IMG}
docker tag $IMG $NEW && docker push $NEW
NAME=$(echo $IMG | cut -d: -f1)
mkdir -p /data/apps/$NAME && cp compose.yml /data/apps/$NAME/compose.yml
echo "OK: $NEW"
```

### 10.3 上线与回滚

1. 执行 `import.sh <交付包>`，镜像进入仓库。
2. 在 Portainer 中每个节点对应一个 Stack，同一份 compose，不同变量（`HOST_IP`）。
3. **先更新 Node B，在 Nacos 控制台确认新实例健康后，再更新 Node A**。
4. 修改 `TAG` 点击 Update。**回滚**：把 `TAG` 改回旧版本再 Update。
5. 每个项目保留最近 5 个 tag，清理后在 registry 容器内执行垃圾回收：`registry garbage-collect /etc/docker/registry/config.yml`（以你的镜像内配置路径为准）。

## 11. 安全与端口

| 端口 | 用途 | 开放范围 |
| --- | --- | --- |
| 80/443 | Nginx 入口 | 业务用户 |
| 9443 | Portainer | 运维网段或 VPN |
| 9001 | Portainer Agent | 仅 Node A |
| 3000 | Grafana | 运维网段 |
| 9090 / 9093 | Prometheus / Alertmanager | 运维网段 |
| 3100 | Loki 推送 | 仅各节点 |
| 9100 / 8081 / 12345 | node\_exporter / cAdvisor / Alloy | 仅 Node A |
| 5000 / 5001 | registry / UI | 仅内网节点与运维 |
| 2375 | Docker 远程 API | **禁止开放** |

- 所有管理系统启用强密码，Portainer 按角色分配权限。
- Gateway 屏蔽 `/actuator/**`，网关对外请求中的 `X-Trace-Id` 不无条件信任。
- 挂载 `docker.sock` 的容器等同于拥有宿主机权限，只给 Portainer 和 Alloy，且尽量只读。

## 12. 备份与监控自身

每日定时（crontab）备份到另一台机器：

- Portainer 数据目录、`/data/apps` 下所有 compose 与 env
- Prometheus 规则和 targets 配置、Grafana 目录、Alertmanager 配置
- Nacos 的外部 MySQL（由 DBA 备份）
- 业务上传文件和有状态数据

每月做一次恢复演练。Node A 宕机会让监控一起失联，所以需要一个外部探活（例如在其他机器部署 Uptime Kuma 盯住 Grafana 和 Prometheus）。

## 13. 迁移计划

| 周期 | 工作 | 验收 |
| --- | --- | --- |
| 第 1 周 | 装 Docker，部署 registry、Portainer、node\_exporter、Prometheus、Grafana；现有服务不动 | 两台节点指标入 Grafana |
| 第 2 周 | 部署 Loki、Alloy、Alertmanager，建立备份 | 日志可查，测试告警送达 |
| 第 3 周 | 部署 Nginx + keepalived，试点 2 到 3 个服务（调用链最长）加 OTel Agent | 跨 3 个服务的请求可按 trace\_id 查全链路 |
| 第 4 周起 | 先边缘后核心，逐个容器化：先在 Node B 灰度，验证后切流量，再迁 Node A，旧部署保留一周 | 每个项目通过下方清单 |

单项目上线验收清单：

1. 健康检查通过，Nacos 中实例 IP 为宿主机 IP 且可被对端访问。
2. `/actuator/prometheus` 已加入 targets，Grafana 能看到 JVM 指标。
3. 日志在 Grafana 中可查，level、service 字段正确，traceId 不为空。
4. `docker stop` 时优雅停机，无请求丢失。
5. 告警触发和恢复测试一次。
6. 回滚演练：把 TAG 改回旧版本，服务恢复正常。

## 14. 扩容到 4 台

对每台新节点：

1. 安装 Docker、配置 `daemon.json` 和 hosts，创建网络。
2. 部署 Portainer Agent，在 Portainer 添加环境。
3. 部署 node\_exporter、cAdvisor、Alloy（改 `host` 标签），并在 Prometheus 的 `prometheus.yml` 与 `targets/` 增加目标。
4. 为各项目新增该节点的 Stack，并设 `HOST_IP`。
5. 在 Nginx upstream 中加入新节点上的 Gateway。

监控与管理组件继续保留在 Node A。超过 5 台或需要自动弹性伸缩时，再考虑迁移到 K3s，Compose 和镜像规范可复用。

## 15. 已知限制与后续选项

- Node A 是监控、仓库、Portainer 的单点：宕机不影响已运行业务，但影响发布、监控和排障；建议保留 Node A 的定期备份与可恢复脚本。
- 当前只有 traceId 串联日志，没有耗时瀑布图。需要时再部署 Tempo，把 Agent 的导出器改为 `otlp` 并在 Alloy 增加 OTLP 接收，业务代码不动。
- Nacos 2 节点的配置中心无容错，条件允许时增加第三个节点。
- 文中的版本占位符（`<固定版本>`）部署时统一替换为已验证版本，并记录在一张版本清单里，升级时逐个组件灰度。
