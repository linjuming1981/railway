⚠️ 严正声明 (License & Copyright)
本项目采用 CC BY-NC 4.0 协议进行分发。
无论你是直接 Fork、修改源码还是重新分发，都必须保留原作者的署名，且严禁用于任何商业牟利行为。一经发现侵权，作者保留追究责任的权利。（支持YouTube等视频平台分享，但必须提供原项目地址）

# Railway 平台部署 视频教程  [点击查看](https://youtu.be/ODVbTw0wfak?si=8fWoJUCGqWFw-lxS)

# 🚀 科学上网节点极速部署指南 (Sing-box + Cloudflare Tunnel)

本项目提供了一个基于 Docker 容器的轻量级、高隐匿性科学上网节点部署方案。通过集成 `sing-box` 和 `cloudflared`，你可以轻松地在各类云平台（如 Koyeb、Render 等）或个人 VPS 上一键构建安全隧道。

## ✨ 核心特性

* **轻量高效**：基于 Alpine Linux 和 Docker 构建，占用资源极低。
* **高隐匿性**：利用 Cloudflare Tunnel 穿透内网，隐藏真实服务器 IP，有效防封锁。
* **协议先进**：采用目前最强大的核心 `sing-box`，默认配置 VLESS 协议。
* **自动化构建**：已配置 GitHub Actions，修改代码后自动打包 Docker 镜像到 Github Packages (`ghcr.io`)。
* **灵活配置**：通过环境变量注入 UUID 和 Token，无需修改代码即可动态部署。

## 📦 项目结构

* `Dockerfile`: 自动拉取并构建所需组件的 Docker 镜像配置。
* `config.json`: `sing-box` 的核心路由与协议配置文件。
* `start.sh`: 容器启动脚本，负责替换环境变量并同时运行双进程。

---

## 🛠️ 部署教程

本项目支持在任何兼容 Docker 的环境中部署。以下以常见云 PaaS 平台为例。

### 准备工作

1.  **Cloudflare Tunnel**:
    * 登录 [Cloudflare Zero Trust](https://dash.teams.cloudflare.com/) 面板。
    * 导航至 **Networks** -> **Tunnels**，创建一个新的 Tunnel。
    * 保存生成的 **Tunnel Token** (即 `ARGO_TOKEN`)。
    * 为该 Tunnel 配置一个 Public Hostname（例如 `proxy.yourdomain.com`），并将服务指向 `http://localhost:8080`。

2.  **生成 UUID**:
    * 使用在线工具或命令行（如 `uuidgen`）生成一个符合标准格式的 UUID（例如：`123e4567-e89b-12d3-a456-426614174000`）。

### 开始部署

在部署平台（如 Koyeb）创建新应用时，请确保设置以下**环境变量 (Environment Variables)**：

| 变量名 | 说明 | 示例 |
| :--- | :--- | :--- |
| `UUID` | 你的节点连接密码 | `你的随机UUID` |
| `ARGO_TOKEN` | Cloudflare Tunnel 的 Token | `eyJh...` |

uuid生成器 [点击生成](https://99688988.xyz/uuid-generator/)

*(注：部署端口默认为 `8080`，无需修改)*

### 客户端连接

部署成功后，在你的代理客户端（如 v2rayN, Clash 等）中添加如下节点信息：

* **地址 (Address)**: 你在 Cloudflare 设置的 Public Hostname (例如 `proxy.yourdomain.com`)
* **端口 (Port)**: `443`
* **用户 ID (UUID)**: 你设置的 `$UUID`
* **传输协议 (Network)**: `ws` (WebSocket)
* **伪装域名 (SNI)**: 你的 Public Hostname
* **底层安全 (TLS)**: 开启 (`tls`)

快捷分享链接 (URI 格式) 示例

如果你熟悉直接拼接链接，它大概长这个样子（把中括号里的内容替换成你的真实信息）：
vless://你的UUID@你的Tunnel域名（或者优选域名）:443?encryption=none&security=tls&sni=你的Tunnel域名&insecure=0&allowInsecure=0&type=ws&host=你的Tunnel域名&path=%2Fvless#Railway-Singbox

如果速度太慢在 地址 (Address) 可换成优选域名 [点击获取优选域名](https://kjgx668.blogspot.com/2023/08/cloudflare-ip-cloudflare-cf.html)

---

## 进阶玩法：解锁流媒体与降低风控

如果你遇到节点 IP 风控过高或无法访问 ChatGPT/Netflix 的情况，可以通过修改 `config.json` 加入 Cloudflare WARP 出站。

具体方法：使用 WGCF 提取 WARP 的 `PrivateKey` 和 `Address` (IPv4)，将其填入 `config.json` 的 `outbounds` -> `warp` 标签下，系统即可自动将流媒体流量分流至纯净的 WARP 节点。详细教程可参考 [相关配置指南](#)。

---

## ⚠️ 已知边界情况与配置注意事项

在部署过程中，以下问题可能导致节点不可用或行为异常。请在部署前仔细阅读。

### 1. 环境变量缺失或格式错误

| 问题 | 现象 | 原因 |
| :--- | :--- | :--- |
| `UUID` 未设置 | sing-box 启动后无法连接 | `config.json` 中保留了占位符 `PASTE_YOUR_UUID_HERE`，sing-box 将其视为非法 UUID |
| `UUID` 格式不合法 | sing-box 启动即报错退出 | UUID 必须为标准格式 `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`（含连字符），纯数字或缺少连字符均会失败 |
| `ARGO_TOKEN` 未设置 | cloudflared 启动失败，容器直接退出 | cloudflared 是前台进程，缺少 Token 会导致整个容器停止运行 |
| `ARGO_TOKEN` 过期或被撤销 | cloudflared 报 `ERR` 后反复重连 | 在 Cloudflare Zero Trust 面板确认 Tunnel 状态是否为 Active |

**排查步骤**：
```bash
# 进入容器检查环境变量是否正确注入
docker exec -it <container_id> sh
echo $UUID
echo $ARGO_TOKEN

# 检查 config.json 中占位符是否已被替换
cat /app/config.json | grep uuid
```

### 2. Cloudflare Tunnel 配置不匹配

| 问题 | 现象 | 排查方向 |
| :--- | :--- | :--- |
| Public Hostname 服务地址不是 `http://localhost:8080` | 客户端连接超时 | 必须在 Cloudflare 面板将 Tunnel 的服务指向 `http://localhost:8080`，端口与 `config.json` 中的 `listen_port` 一致 |
| 未配置 Public Hostname | Tunnel 显示 Active 但无法访问 | Tunnel 创建后必须在 Public Hostnames 标签页添加至少一条域名记录 |
| DNS 尚未生效 | 域名无法解析 | 新建 Tunnel 后 DNS 记录可能需要几分钟传播，可使用 `nslookup proxy.yourdomain.com` 确认 |
| 域名未在 Cloudflare 托管 | SSL 证书错误或 `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` | Public Hostname 所用域名必须已添加到 Cloudflare 并处于 Proxied 状态 |

### 3. 容器进程管理与双进程协同

`start.sh` 采用 `sing-box &`（后台）+ `cloudflared`（前台）的方式管理双进程。这带来以下边界情况：

* **sing-box 崩溃后容器不会退出**：由于 sing-box 在后台运行，如果它意外退出，cloudflared 仍在运行，容器继续存活但节点已不可用。平台的健康检查不会发现这一问题。
* **cloudflared 崩溃导致容器停止**：cloudflared 是前台进程，一旦退出，容器也随之停止（这是期望行为，平台可自动重启容器）。
* **容器重启时 UUID 不会被二次替换**：`sed` 替换占位符 `PASTE_YOUR_UUID_HERE` 后，如果容器原地重启（PaaS 场景较少见），已替换的 config.json 不会回退。如果此时 `UUID` 环境变量已修改，旧 UUID 仍然生效。

**排查步骤**：
```bash
# 检查容器内两个进程是否都在运行
docker exec -it <container_id> ps aux
# 应看到 sing-box 和 cloudflared 两个进程

# 查看 sing-box 日志
docker logs <container_id> 2>&1 | grep -i "sing-box\|error\|fatal"
```

### 4. 架构兼容性（仅支持 amd64）

Dockerfile 中固定下载 `linux-amd64` 版本的 sing-box 和 cloudflared 二进制文件。

* 在 **ARM 平台**（Apple Silicon / Raspberry Pi / AWS Graviton）上构建或运行会失败，表现为 `exec format error`。
* 如需 ARM 支持，需修改 Dockerfile 中的下载 URL，将 `amd64` 改为 `arm64`，或使用多架构构建（`docker buildx`）。

### 5. sing-box 版本与 cloudflared 版本

| 项目 | 当前值 | 注意事项 |
| :--- | :--- | :--- |
| `SING_BOX_VERSION` | `1.10.1` | 固定版本号。如果 sing-box 发布了安全修复，需手动更新此 ARG |
| `CLOUDFLARED_VERSION` | `latest` | 每次构建时拉取最新版。好处是自动获取安全补丁，但可能因 Breaking Change 导致构建失败 |

**建议**：定期检查 [sing-box releases](https://github.com/SagerNet/sing-box/releases) 和 [cloudflared releases](https://github.com/cloudflare/cloudflared/releases) 页面，手动更新版本号。

### 6. 缺少 .dockerignore

项目未配置 `.dockerignore` 文件，`COPY . .` 会将 `.git/`、`.github/`、`README.md` 等无关文件复制进镜像。

* **影响**：镜像体积增大；`.git` 目录可能包含提交历史中的敏感信息。
* **修复**：在项目根目录创建 `.dockerignore`：
```
.git
.github
README.md
LICENSE
.trivyignore
```

### 7. 平台特定端口分配

部分 PaaS 平台（如 Railway）通过 `$PORT` 环境变量动态分配端口，应用必须监听该端口才能通过平台的健康检查。

* 本项目的 sing-box 固定监听 `8080`，与 Cloudflare Tunnel 配置一致，**不需要**也**不应该**修改为 `$PORT`。
* 但如果平台的健康检查探测的是 `$PORT`，而非 `8080`，容器可能被判定为不健康并被反复重启。
* **解决方案**：在部署平台中将端口设置为 `8080`，或关闭/自定义健康检查路径。

### 8. WebSocket 路径一致性

客户端、sing-box、Cloudflare Tunnel 三者的 WebSocket 路径必须一致：

* `config.json` 中配置为 `/vless`
* 客户端连接时 `path` 参数必须为 `/vless`（URL 编码为 `%2Fvless`）
* Cloudflare Tunnel 侧无需配置路径（它是全路径透传）

如果客户端 `path` 配置错误（如 `/` 或遗漏），连接将被 sing-box 拒绝。

### 9. IPv6 监听兼容性

`config.json` 中 `"listen": "::"` 表示同时监听 IPv4 和 IPv6。在部分不支持 IPv6 的容器环境中（例如某些 PaaS 平台禁用了 IPv6 协议栈），sing-box 可能绑定失败。

**修复**：将 `listen` 改为 `"0.0.0.0"` 以仅监听 IPv4：
```json
"listen": "0.0.0.0"
```

### 10. TLS 与安全层级

sing-box 自身**不配置 TLS**，全部依赖 Cloudflare Tunnel 提供端到端加密。

* 客户端连接时必须使用 `443` 端口并开启 TLS（`security=tls`）。
* 如果误用 `80` 端口或关闭 TLS，流量将以明文传输。
* Cloudflare 面板中该域名的 SSL/TLS 模式建议设置为 **Full**（而非 Flexible），以避免重定向循环。

---

## 🔧 常见故障排查速查表

| 现象 | 可能原因 | 解决方案 |
| :--- | :--- | :--- |
| 容器启动后立即退出 | `ARGO_TOKEN` 缺失或无效 | 检查环境变量，确认 Token 未过期 |
| 容器运行但客户端连接超时 | Tunnel 未配置 Public Hostname 或端口不是 `8080` | 检查 Cloudflare 面板 Tunnel 配置 |
| `exec format error` | 在 ARM 平台运行 amd64 镜像 | 修改 Dockerfile 下载对应架构的二进制文件 |
| sing-box 报 `invalid UUID` | `UUID` 环境变量格式不正确 | 使用 `uuidgen` 重新生成标准 UUID |
| 客户端报 `websocket: bad handshake` | 客户端 WebSocket path 与 `config.json` 不一致 | 确认客户端 path 设置为 `/vless` |
| `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` | 域名未在 Cloudflare 托管或 SSL 设置为 Off | 确认域名已添加到 Cloudflare 且 SSL 模式为 Full |
| 容器存活但节点不通 | sing-box 后台进程已崩溃 | `docker exec` 进入容器检查 `ps aux`，重启容器 |
| 平台反复重启容器 | 健康检查端口不匹配 | 将平台端口设置为 `8080` 或自定义健康检查 |
| DNS 无法解析 Tunnel 域名 | DNS 记录尚未传播 | 等待 2-5 分钟后重试，或使用 `nslookup` 确认 |
| 连接正常但速度极慢 | Cloudflare CDN 节点距离远 | 使用优选 IP/域名替换客户端中的地址 |

---
> **Disclaimer**: 本项目仅供学习和交流网络协议之用，请在遵守当地法律法规的前提下使用。
>
> ⚠️ 严正声明 (License & Copyright)
本项目采用 CC BY-NC 4.0 协议进行分发。
无论你是直接 Fork、修改源码还是重新分发，都必须保留原作者的署名，且严禁用于任何商业牟利行为。一经发现侵权，作者保留追究责任的权利。
