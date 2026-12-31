# Restic REST Server (Community) — TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-restic-rest`，发布者：`LFY`）**基于开源项目 Restic REST Server（BSD-2-Clause）打包，非官方出品**（Unofficial third-party package based on the open-source Restic REST Server project, BSD-2-Clause License）。
>
> - 上游项目仓库：<https://github.com/restic/rest-server>（BSD-2-Clause License）
> - 上游官方文档：<https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#rest-server>
> - 官方容器镜像：`restic/rest-server:0.15.0`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方多架构镜像 `restic/rest-server:0.15.0`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中的 `version` 与镜像标签完全一致（`0.15.0`）。

## 简介

**Restic REST Server** 是开源加密去重备份工具 [restic](https://github.com/restic/restic) 的高性能 HTTP REST 后端服务端（**纯备份仓库 API 服务端，无 Web 管理界面**）。相比 SFTP 后端，REST 协议具备更高的吞吐性能与极低资源占用，适合在 TerraMaster NAS 上为多台电脑与服务器集中提供安全备份存储：

- 实现 restic REST 后端 API，配合客户端原生端到端加密与去重压缩
- 内置 `.htpasswd` HTTP Basic 认证（bcrypt/SHA），支持热重载（约 30 秒自动检测或 `SIGHUP` 重载）
- 支持 `--append-only`（只追加防勒索模式，阻止客户端删除/覆盖历史快照）与 `--private-repos`（按用户名隔离私有子仓库）
- 支持 Prometheus `/metrics` 指标与原生 `/healthz` 健康探针（`v0.15.0` 新增）
- 100% 离线启动，零外部数据库依赖，原生支持非 root 运行

## 非 root 与离线启动架构设计

本包遵循 TerraMaster TOS 7 非 root 安全规范与离线就绪要求，采用 **`restic/rest-server:0.15.0` + `user: "1000:1000"`**：

1. **上游明确支持任意非 root 用户运行**（核查自 `v0.15.0` `Dockerfile`、`docker/entrypoint.sh`、`README.md` 与 Docker Registry 镜像层元数据）：
   - 上游官方 `README.md`（*Run without root or a writable root filesystem* 章节）明确说明镜像支持任意 `--user` 及只读根文件系统，仅 `/data` 持久化挂载目录需对该用户可写。
   - 核查镜像 OCI 层权限：`/entrypoint.sh`、`/usr/bin/create_user`、`/usr/bin/delete_user` 均为 `0755`，`/usr/bin/rest-server` 为静态编译 Go 二进制（`CGO_ENABLED=0`）。
   - `/entrypoint.sh` 仅在启用认证且 `/data/.htpasswd` 不存在时执行 `( umask 027 && touch "$PASSWORD_FILE" )`，随后 `exec rest-server --path "$DATA_DIRECTORY" --htpasswd-file "$PASSWORD_FILE" $OPTIONS`，全程不写入 `/etc`、`/var`、`/run` 或 `/tmp`。
   - 基础镜像 `alpine:3.24` 已预装 `apache2-utils`（`htpasswd`）与 `tzdata`，Go 运行时原生读取 `TZ=${TZ:-Asia/Shanghai}`，监听容器非特权端口 `8000`（宿主机映射 `18800:8000`）。
   - TOS 7 安装阶段会将相对挂载目录 `./data` 属主设置为非 root 用户 `1000:1000`，确保 `.htpasswd` 与所有备份仓库读写正常。
2. **100% 离线启动保障**：
   - `rest-server` 为纯本地 HTTP 存储服务端，启动与运行均不访问任何外部网络资源，在完全断网或内网审核环境下均可正常启动并通过 `/healthz` 健康检查。

## 安装要求与首次配置

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装步骤

1. 在 TOS 应用中心搜索 **Restic REST Server（社区打包版）** 点击安装（或通过开发者工具加载对应架构包 `lfy-restic-rest-x86_64.tar.gz` / `lfy-restic-rest-aarch64.tar.gz`）。
2. 系统将自动拉取官方镜像 `restic/rest-server:0.15.0`、创建 `./data` 数据目录并将属主设为 `1000:1000`，随后启动容器并自动在 `/data/.htpasswd` 创建空凭据文件（权限 `0640`）。
3. **升级说明**：TOS 7 平台的 Docker 应用升级时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-restic-rest/data` 中的所有备份仓库与 `.htpasswd` 将完整保留。

> **发布提示（开发者）**：打包产物 `dist/lfy-restic-rest-x86_64.tar.gz` 与 `dist/lfy-restic-rest-aarch64.tar.gz` 仅用于发布至仓库 Releases 资产，请勿将 `.tar.gz` 提交到源码仓库根目录。

## 认证配置与安全警告（必读）

> **说明：本应用为无 Web UI 的备份仓库服务端**。通过浏览器打开 `http://<NAS_IP>:18800` 时，因默认开启 HTTP Basic 认证会弹出认证框（或返回 `401 Unauthorized`），这是服务正常运行的预期行为；健康探针端点为 `http://<NAS_IP>:18800/healthz`（免认证返回 `204 No Content`）。

### 1. 默认安全模式（已启用 `.htpasswd` 认证，初始无账号）

本包**未硬编码任何默认密码或密钥**，沿用上游镜像默认的 fail-closed 认证模式：首次启动会自动生成空的 `/data/.htpasswd`，在添加用户前所有备份请求均会被拒绝（`401 Unauthorized`）。

在 NAS SSH 终端或 TOS 容器终端中执行以下命令创建首个备份账号（自动采用安全 bcrypt 哈希）：

```bash
# 交互式输入密码创建用户（推荐，避免密码留在 shell 历史中）
docker exec -it lfy-restic-rest create_user backupuser

# 或直接指定用户名与密码
docker exec -it lfy-restic-rest create_user backupuser 'YourStrongPassword'

# 删除已有用户
docker exec -it lfy-restic-rest delete_user backupuser
```

添加或修改用户后，`rest-server` 会在约 30 秒内自动重载 `/data/.htpasswd`（也可发送 `SIGHUP` 立即重载），无需重启容器。

### 2. 安全警告：关于无认证模式（`DISABLE_AUTHENTICATION` / `--no-auth`）

> **高危安全警告**：若您通过环境变量 `DISABLE_AUTHENTICATION=1`（或在 `OPTIONS` 中传入 `--no-auth`）关闭了认证，**任何能访问宿主机 `18800` 端口的设备均可无需密码直接初始化、读取、覆盖甚至删除 `/data` 下的备份仓库**（尽管 restic 数据本身已加密，但未认证攻击者仍可删除仓库文件或耗尽 NAS 磁盘空间）。
>
> - **强烈建议始终保持 `.htpasswd` 认证开启**，切勿在公网或不可信局域网使用无认证模式。
> - **如您曾启用无认证模式，请按以下步骤重新启用 `.htpasswd` 认证**：
>   1. 在 TOS 容器环境变量设置中**删除或清空 `DISABLE_AUTHENTICATION`**（并确保 `OPTIONS` 中不含 `--no-auth`）；
>   2. 重启 `lfy-restic-rest` 容器（若 `/data/.htpasswd` 不存在会自动创建）；
>   3. 执行 `docker exec -it lfy-restic-rest create_user <用户名>` 创建账号（或将使用 `htpasswd -B` 生成的 `.htpasswd` 文件放入 `/Volume<N>/DockerAppData/lfy-restic-rest/data/.htpasswd`，确保属主为 `1000:1000`）。

### 3. 推荐加固参数（`OPTIONS` 环境变量）与客户端使用

如需按用户隔离私有仓库并开启防勒索只追加模式，可在 TOS 容器环境变量中按需添加 `OPTIONS`：

- `OPTIONS=--private-repos --append-only`：每个用户仅能访问 `/<用户名>/` 下的仓库，且客户端无法删除历史快照（清理旧快照可临时关闭 `--append-only` 或在 NAS 本地通过本地路径执行 `restic forget --prune`）。
- 若通过 Nginx / Caddy / Traefik / TOS 反向代理提供 **HTTPS 公网访问**（强烈推荐，避免 Basic Auth 凭据明文传输），可在确认流量仅来自受控反代时追加 `--proxy-headers`。

在客户端使用 `restic` 连接本服务示例：

```bash
# 初始化新仓库（若启用 --private-repos，仓库路径必须以用户名开头，例如 /backupuser/laptop）
restic -r rest:http://backupuser:YourStrongPassword@<NAS_IP>:18800/backupuser/laptop init

# 执行加密增量备份
restic -r rest:http://backupuser:YourStrongPassword@<NAS_IP>:18800/backupuser/laptop backup /path/to/data

# 查看快照列表
restic -r rest:http://backupuser:YourStrongPassword@<NAS_IP>:18800/backupuser/laptop snapshots
```

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18800` | `8000` | TCP (HTTP) | Restic REST 备份仓库 API 服务与 `/healthz` 健康检查入口（无 Web UI；公网访问请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18800` | 提供 Restic REST HTTP 备份仓库服务（桥接网络端口映射 `18800:8000`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-restic-rest/data` | 挂载至容器内 `/data`（`./data:/data`），持久化存储 `.htpasswd` 认证文件与所有 restic 备份仓库数据 |
| 用户：`lfy-restic-rest`（TOS 平台用户）/ `1000:1000`（容器内非 root UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `1000:1000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

服务端除挂载目录 `/data` 外不向容器根文件系统其他路径写入持久化文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-restic-rest/`） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `data/.htpasswd` | HTTP Basic 认证凭据文件（由 `/entrypoint.sh` 以 `umask 027` 创建，建议保持 `0640`/`0600`） | Apache htpasswd 文本（bcrypt） | 首次启动自动创建空文件，`create_user` 写入条目 | 极小（数 KB 以内） | 持久化：重启与重装均保留 |
| `data/<repo>/...` | Restic 备份仓库目录（含 `config`、`data/`、`index/`、`keys/`、`locks/`、`snapshots/`） | Restic 加密仓库对象 | 客户端执行 `restic init` / `backup` 时创建 | 随备份数据量增长，由客户端 `restic forget --prune` 维护回收 | 持久化：重启与重装均保留 |
| 容器标准输出日志（Docker 日志驱动托管） | 服务启动状态、认证加载与可选访问日志（stdout/stderr） | 文本日志 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过 `docker logs lfy-restic-rest` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（最小配置、零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：容器时区（支持覆盖；镜像内置 `tzdata`）
  - 镜像内置默认值：`DATA_DIRECTORY=/data`、`PASSWORD_FILE=/data/.htpasswd`
  - 可选扩展变量：`OPTIONS`（例如 `--private-repos --append-only`、`--max-size <bytes>`、`--prometheus`）、`DISABLE_AUTHENTICATION`（不推荐在不可信网络开启）
- **健康检查**：每 `30s` 通过镜像内置 Alpine BusyBox `wget` 执行 `wget -q --spider http://127.0.0.1:8000/healthz`（`timeout: 5s`、`retries: 3`、`start_period: 10s`）。`restic/rest-server:0.15.0` 内置免认证 `/healthz` 端点固定返回 `HTTP 204 No Content`，BusyBox `wget` 将 `204` 视为成功退出 `0`（无论是否启用 `.htpasswd` 认证或是否已创建用户均正常通过；若在 `OPTIONS` 中直接启用 `--tls` 而非前置反向代理，需注意纯 HTTP 探针不再适用）。
- **应用元数据**：`x-app-meta.web` 声明入口端口 `18800` 与协议 `http`，与 `config.ini` 的 `path` 一致。

## 本地构建

在 `lfy-restic-rest/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-restic-rest
./build.sh
```

脚本从 `src/` 读取 4 个源文件，自动去除 UTF-8 BOM 并规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出双架构归档并执行完整性与双包一致性自检：

- `dist/lfy-restic-rest-x86_64.tar.gz`
- `dist/lfy-restic-rest-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-restic-rest-tos7/issues>
- 上游官方文档：<https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html#rest-server>
- 上游项目仓库：<https://github.com/restic/rest-server>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或发送邮件至维护者邮箱；与 Restic REST Server 功能本身相关的问题请反馈至上游项目仓库。

## 更新日志

### 0.15.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `restic/rest-server:0.15.0`
- 配置非 root 运行用户（`1000:1000`）、100% 离线启动、默认 `.htpasswd` 认证（零硬编码凭据）、端口映射 `18800:8000`、持久化目录 `./data:/data`、`/healthz` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-restic-rest.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Restic REST Server**（<https://github.com/restic/rest-server>，`Copyright © 2015, Bertil Chapuis`；`Copyright © 2016, Zlatko Čalušić, Alexander Neumann`；`Copyright © 2017, The Rest Server Authors`）采用 **BSD-2-Clause License** 开源，完整未删节的上游 BSD 2-Clause 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `restic/rest-server:0.15.0` 镜像，未修改或重新编译任何上游源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-restic-rest-tos7/blob/main/PRIVACY.md

Third-party API disclosure: No third-party APIs are called. Only restic clients you configure connect to this server.
