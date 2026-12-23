# Docker MinIO 

MinIO 已于 2025 年 10 月 23 日停止向 Docker Hub 和 Quay 发布容器镜像，现有镜像存在已知漏洞（CVE-2025-62506），且官方拒绝修补社区版。

## 官方推荐的替代方案

官方明确建议 停止使用旧 Docker 镜像，改为以下方式部署 MinIO：

- 二进制直接安装（最安全、最新）
  - 下载官方 tar.gz 或 rpm/deb 包

  - 支持所有平台，安全更新及时

- Kubernetes / Helm 部署

  - 使用官方提供的 Helm charts
  - 不依赖 Docker Hub / Quay 镜像
  - 支持持久化存储、TLS、多节点集群
  
- 容器化替代方案（社区或官方新体系）
  - 官方在 AIStor 系统中提供容器化镜像（可能需额外授权或订阅）
  - 旧的 Docker 镜像已经不再安全

## 如果继续用 MinIO
### 方案一：自己构建镜像（最推荐）
自己手动构建镜像可以确保使用最新的 MinIO 版本，并且可以及时修补安全漏洞。构建完成后，您可以将镜像推送到私有容器注册表中，以供生产环境使用。
```dockerfile
FROM golang:1.24 AS builder

WORKDIR /src

RUN git clone https://github.com/minio/minio.git .

RUN go build -o /minio

FROM gcr.io/distroless/static-debian12

COPY --from=builder /minio /usr/bin/minio

ENTRYPOINT ["/usr/bin/minio"]
```
构建镜像

```bash
docker build -t registry.example.com/minio:2026.06 .
```

### 方案二：迁移到 SeaweedFS 或 Garage
迁移的风险

可能比自建镜像更大。

例如：

- SDK 行为差异
- Multipart Upload 差异
- Bucket Policy 差异
- 生命周期规则差异
- 备份工具兼容性

这些问题往往会在上线后才暴露。

### 方案三：使用 Chainguard MinIO

Chainguard 在 MinIO 停止发布容器镜像后提供了持续维护的 MinIO 镜像。官方文档明确建议不要继续使用 Docker Hub 上遗留的 MinIO 镜像，并推荐其维护版本。

特点：

- 持续更新
- SBOM
- 非 root
- CVE 修复速度快

```bash
# 第一次
docker pull cgr.dev/chainguard/minio:latest
docker tag cgr.dev/chainguard/minio:latest registry.example.com/minio:20260607
docker push registry.example.com/minio:20260607   # 推送后这个 tag 在仓库里固定了

# 第二次更新，用新日期打新 tag，不覆盖旧的
docker pull cgr.dev/chainguard/minio:latest
docker tag cgr.dev/chainguard/minio:latest registry.example.com/minio:20260608
docker push registry.example.com/minio:20260608   # 新 tag，旧 tag 不受影响
```


## 采用方式三： Docker 启动 MinIO

### 启动 MinIO
通过 Docker 启动 MinIO 时，建议使用官方推荐的环境变量配置，并确保正确设置浏览器重定向 URL 以支持通过 Nginx 反向代理访问 MinIO 控制台。

```bash 
docker run -d \
  --name minio \
  -p 19000:9000 \
  -p 19001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin123 \
  -e MINIO_BROWSER_REDIRECT_URL=http://127.0.0.1:18086/minio/ \
  -v /Users/kenny/docker/jin/minio-data:/data \
  --restart unless-stopped \
  lnsoft/minio:20260607 server /data --console-address ":9001"
```
> `MINIO_BROWSER_REDIRECT_URL` 环境变量必须设置为 Nginx 反向代理的 URL。
> -v 参数中的路径需要替换为实际的本地数据目录。


### 配置 Nginx 反向代理 & 启动 Nginx
配置 Nginx 反向代理时，关键是要去掉转发时的 `/minio/` 前缀，以确保 MinIO 能正确处理请求。同时，确保设置了必要的代理头和连接参数以支持 WebSocket 和长连接。
```bash
location /minio/ {
    rewrite ^/minio/(.*) /$1 break;   # 关键：去掉转发时的 /minio/ 前缀
    proxy_pass http://172.20.10.3:19001;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_connect_timeout 300;
    chunked_transfer_encoding off;
    proxy_buffering off;
    proxy_cache off;
}
```

启动 Nginx：
```bash
docker run --rm --name minio-nginx  -v /Users/kenny/docker/jin/minio-nginx/conf.d/default.conf:/etc/nginx/conf.d/default.conf  -p 18086:80 nginx:1.24
```
![img_1.png](img_1.png)

### 配置 MinIO 用户和权限

#### 第一步：进入容器

```bash
docker exec -it 98917f8c3355 sh
```

#### 第二步：容器内配置连接

```bash
# Chainguard 的 MinIO 镜像内置了 mc，可以直接使用
mc alias set local http://127.0.0.1:9000 minioadmin minioadmin123
```

#### 第三步：验证连接

```bash
mc admin info local
```

#### 第四步：创建用户

```bash
# 创建一个名为 kenny 的用户，密码为 App123456
mc admin user add local kenny App123456
```

#### 第五步：创建 Policy
这里创建一个名为 `kenny-policy` 的 Policy，允许用户 `kenny` 对 `kenny-bucket` 和 `kenny-bucket` 进行基本的 S3 操作（GetObject、PutObject、DeleteObject、ListBucket）。注意，Resource 中的 ARN 需要正确指定桶和对象路径。

1. 创建 Policy JSON 文件
```bash
sh-5.1# cat > /tmp/kenny-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::kenny-bucket",
        "arn:aws:s3:::kenny-bucket/*",
        "arn:aws:s3:::bid-bucket",
        "arn:aws:s3:::bid-bucket/*"
      ]
    }
  ]
}
EOF
```

2. 创建 Policy 并附加到用户
```bash
# 创建 Policy
mc admin policy create local kenny-policy /tmp/kenny-policy.json

# 将 Policy 附加到用户 kenny
mc admin policy attach local kenny-policy --user kenny
```

#### 第六步：创建 Service Account（给客户端用的 Key）
```bash
mc admin user svcacct add local kenny
# 保存输出的 Access Key 和 Secret Key，后续客户端连接 MinIO 时使用，该 Service Account 具有与用户 kenny 相同的权限。
```