# Everything File Browser

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://raytions.github.io/efu-browser/"><img src="https://img.shields.io/badge/demo-GitHub%20Pages-2088FF?logo=github&logoColor=white" alt="Online demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow.svg" alt="MIT License"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/node-%3E%3D20-339933?logo=nodedotjs&logoColor=white" alt="Node.js >= 20"></a>
  <a href="Dockerfile"><img src="https://img.shields.io/badge/docker-ready-2496ED?logo=docker&logoColor=white" alt="Docker"></a>
  <img src="https://img.shields.io/badge/frontend-zero%20build-lightgrey" alt="Zero-build frontend">
</p>

<p align="center">
  <strong>面向 Everything <code>.efu</code> 文件列表的纯静态网页浏览器</strong><br>
  可自托管为 Linux / NAS 文件名搜索工具，支持 Scans 双模式（演示 / 真实）。
</p>

<p align="center">
  <img src="docs/screenshots/overview.png" alt="EFU Browser 亮色 / 暗色界面预览" width="92%">
</p>

<p align="center">
  <a href="https://raytions.github.io/efu-browser/">在线演示</a> ·
  <a href="#核心特性">特性</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#安全与快照边界">安全</a> ·
  <a href="#开源协议">MIT</a>
</p>

---

EFU 是平台无关接口：Linux 走 `gdu` 扫描链路；Windows 可继续用 Everything 或 EFUtool 导出 `.efu`，直接导入网页或放入受保护的索引目录。GitHub Pages 纯静态部署与手动导入本地 `.efu` 的用法完整保留。

```text
Linux 本地目录 / 已挂载的 SMB 或 NFS 共享
  → gdu（开源目录扫描器，已验证 v5.39.0）
  → scripts/efu-scan.mjs（校验、路径前缀映射、EFU 转换、原子发布）
  → 同源 HTTP 发布 /indexes/*.efu、config.json（及可选受控 /api/scans）
  → efu-browser 浏览器端解析、搜索、排序、分页与目录浏览
```

## 目录

- [核心特性](#核心特性)
- [快速开始](#快速开始)
  - [方式一：定时 CLI 扫描 + 静态 Web](#方式一定时-cli-扫描--静态-web)
  - [方式二：自托管真实模式](#方式二自托管真实模式)
- [环境变量](#环境变量)
- [受控扫描 API](#受控扫描-api)
- [定时扫描调度](#定时扫描调度)
- [`efu-scan.mjs` CLI](#efu-scanmjs-cli)
- [模式对比](#模式对比)
- [GitHub Pages 与 Windows](#github-pages-与-windows)
- [安全与快照边界](#安全与快照边界)
- [开发与测试](#开发与测试)
- [开源协议](#开源协议)

---

## 核心特性

### 零构建静态前端

原生 HTML / CSS / JS，兼容根路径与 GitHub Pages `/efu-browser/` 子路径部署。支持跟随系统 / 亮色 / 暗色主题（参考 [freellmapi](https://github.com/tashfeenahmed/freellmapi) 中性深色体系）、模糊 / 通配符 / 正则搜索、`file:` / `path:` / `!` 语法、列显示控制与双击复制路径。

### 可选服务器索引

通过 `config.json` 声明一个或多个同源 `.efu` 快照，无需重新打包前端。支持切换、重新加载、HTTP `Last-Modified` 快照时间展示、失败保留旧结果与快速切换防竞态。默认空配置不请求任何 `.efu` 或 `/api/scans`。

### Scans 双模式（`SCANS_MODE=demo|real`）

| 模式 | 适用场景 | 行为 |
| --- | --- | --- |
| **演示（`demo`）** | 默认 / GitHub Pages | 纯前端内存模拟。显著标注「演示模式：这是模拟扫描，不会访问你的设备、服务器或 NAS。」使用虚构快照 `demo/demo-before.efu`（5 条）与 `demo/demo-after.efu`（6 条，新增 `demo-slide-003.svs`）。**绝不请求** `/api/scans` 或 `/api/scan-roots`。 |
| **真实（`real`）** | 自托管 Docker / Node | 连接独立受控扫描 API（`scripts/scans-service.mjs`）。可在管理员预先授权的 `allowedRoots` 下浏览并选择扫描目录、配置排除规则 / 导出前缀 / EFU 文件名。保存 / 删除任务需 `SCANS_ALLOW_MANAGE=true`，触发扫描需 `SCANS_ALLOW_TRIGGER=true`。后端不可用时显示可读错误，**绝不回退到演示模式**。 |

### Linux / NAS → EFU 适配层（`scripts/efu-scan.mjs`）

- 复用 `gdu`（已验证 `v5.39.0`）保留表观文件大小（`Size`）与修改时间（`Date Modified`，Windows FILETIME）。
- 严格校验退出码、stderr、`gdu` 日志与 JSON `read_error` 标记，拒绝把权限错误或截断输出发布为快照。
- 支持目录剪枝排除（`--exclude`）、基于 `/proc/self/mountinfo` 的真实挂载点双重校验（`--require-mount`）、边界安全的导出路径前缀改写（`--export-prefix`），以及同目录临时文件 + `fsync` + `rename` 原子发布。

---

## 快速开始

### 方式一：定时 CLI 扫描 + 静态 Web

默认 `SCANS_MODE=demo`。适合定时扫描后只提供静态网页搜索。

#### 1. 安装 `gdu`（v5.39.0+）与 Node.js（>= 20）

```bash
curl -fsSL https://github.com/dundee/gdu/releases/download/v5.39.0/gdu_linux_amd64_static.tgz \
  | tar -xz -C /tmp
sudo install -m 0755 /tmp/gdu_linux_amd64_static /usr/local/bin/gdu
gdu --version
```

> [!NOTE]
> `gdu v5.39.0` 起在 JSON 导出中原生输出 `"read_error": true` 标记不可读目录。适配层同时校验 `gdu` 日志文件、退出码与 JSON 结构，确保部分扫描不会被静默覆盖为正式快照。

#### 2. 扫描目录并原子发布 EFU 快照

以 `/mnt/nas/projects` 为例：

```bash
mkdir -p ./indexes

node scripts/efu-scan.mjs \
  --root /mnt/nas/projects \
  --output ./indexes/projects.efu \
  --exclude .snapshot \
  --exclude @eaDir \
  --require-mount /mnt/nas \
  --export-prefix '\\nas\projects'
```

#### 3. 准备运行时网页配置

无需重新构建前端。以 [`deploy/config.example.json`](deploy/config.example.json) 为基础：

```json
{
  "defaultIndex": "projects",
  "indexes": [
    {
      "id": "projects",
      "name": "NAS 项目目录",
      "url": "indexes/projects.efu"
    }
  ]
}
```

#### 4. 启动同源 Web 容器

```bash
EFU_INDEX_DIR=./indexes \
EFU_CONFIG_FILE=./deploy/config.example.json \
  docker compose -f docker-compose.env.yml up -d --build
```

默认仅监听 `127.0.0.1:8080`。访问 <http://127.0.0.1:8080>（或经反向代理认证后访问）即可搜索「NAS 项目目录」。

---

### 方式二：自托管真实模式

> [!IMPORTANT]
> 扫描任务可由系统定时调度运行；真实模式下，也可在管理员预先授权的 `allowedRoots` 范围内，通过受保护的网页选择服务器目录、创建 / 触发扫描任务并查看结果。GitHub Pages 演示模式**不访问**真实文件系统。

#### 1. 启用 `SCANS_MODE=real` 与 `allowedRoots`

```bash
mkdir -p ./config ./indexes
cp deploy/scans.example.json ./config/scans.json
cp .env.example .env
```

在 `.env` 中设置（完整说明见 [`.env.example`](.env.example)）：

```bash
SCANS_MODE=real
SCANS_API_BASE=/api/scans
SCANS_ALLOWED_ROOTS=/mnt/nas          # 管理员授权的扫描根目录白名单
SCANS_ALLOW_TRIGGER=true              # 默认 false（后端强制 403）
SCANS_ALLOW_MANAGE=true               # 默认 false（开启后允许网页增删改任务）
SCANS_CONFIG_DIR=./config
SCANS_CONFIG_MOUNT_MODE=rw            # 只读查看保持 ro；开启管理时设为 rw
SCANS_TASKS_FILE=/config/scans.json
SCANS_INDEX_DIR=/app/indexes
EFU_GDU_BIN=/usr/local/bin/gdu
NAS_SOURCE_DIR=/mnt/nas
```

```bash
docker compose -f docker-compose.env.yml --profile real-scans up -d --build
```

#### 2. 受控任务配置（`/config/scans.json`）

示例见 [`deploy/scans.example.json`](deploy/scans.example.json)：

```json
{
  "allowedRoots": ["/mnt/nas"],
  "tasks": [
    {
      "id": "projects",
      "name": "NAS 项目目录",
      "root": "/mnt/nas/projects",
      "allowedRoot": "/mnt/nas",
      "mountPoint": "/mnt/nas",
      "excludes": [".snapshot", "@eaDir"],
      "exportPrefix": "\\\\nas\\projects",
      "outputName": "projects.efu",
      "enabled": true
    }
  ]
}
```

| 字段 | 说明 |
| --- | --- |
| `allowedRoots` / `SCANS_ALLOWED_ROOTS` | 管理员预先授权的扫描根白名单。优先级：环境变量 > `scans.json` 顶层 `allowedRoots` > 初始任务的 `allowedRoot`。环境变量为只读权威边界，网页 API 无法篡改。 |
| `id` | 稳定且 URL 安全的标识（字母、数字、`.`、`_`、`-`）。创建时省略则从 `outputName` 去掉 `.efu` 派生。 |
| `name` | 网页展示名称。 |
| `root` | 无 `..` 穿越的绝对路径，且位于某个已授权 `allowedRoot` 之下或等于它。创建 / 修改及每次运行前结合 `realpath` 防软链逃逸。 |
| `mountPoint` | 可选绝对路径，透传给 `efu-scan.mjs --require-mount`（扫描前与发布前均校验 `/proc/self/mountinfo`）。 |
| `excludes` | 字符串数组，透传给可重复的 `--exclude`，在 `gdu` 遍历阶段剪枝跳过。 |
| `exportPrefix` | 可选。仅改写 EFU 路径前缀（例如 `\\nas\projects`），不改变实际扫描位置。 |
| `outputName` | 仅允许安全 `.efu` 文件名（禁止路径分隔符与 `..`），输出严格限制在 `SCANS_INDEX_DIR` 内。提供 `id` 而省略本字段时默认为 `${id}.efu`。 |
| `enabled` | 布尔值。禁用任务在后端强制拒绝触发（`403`）。 |

#### 3. 网页选择目录、创建任务并打开结果

1. 访问 <http://127.0.0.1:8080/#/scans>（生产环境请经反向代理认证后访问）。
2. 页面顶部显著标识「真实模式」以及当前 `SCANS_ALLOW_TRIGGER` / `SCANS_ALLOW_MANAGE` 状态。
3. 当 `SCANS_ALLOW_MANAGE=true` 时，点击右上角「添加扫描目标」：
   - 在已授权的 `allowedRoots` 中选择根目录（`GET /api/scan-roots`）；
   - 逐级点击子目录定位扫描目标，或点击「返回上一级」（`GET /api/scan-roots/:rootId/entries?path=...`，仅列出下一层子目录，不返回普通文件或文件内容）；
   - 填写任务名称、EFU 文件名、排除规则与可选导出前缀，点击「保存为扫描任务」（`POST /api/scans`，校验通过后原子写回 `scans.json`）。
4. 在任务卡片中查看名称、`root`、排除规则、状态、上次成功时间、条目数和脱敏错误摘要；点击「立即扫描」→ `POST /api/scans/:id/run` → 后端以参数数组执行 `node scripts/efu-scan.mjs`（运行中重复触发返回 `409`）。
5. 扫描完成后**不会自动覆盖** Browser 当前已打开的索引。点击「打开结果」跳回 Browser，通过同源 `/indexes/{outputName}`（默认 `/indexes/{id}.efu`）加载新快照。
6. 点击「删除任务」→ 确认后 `DELETE /api/scans/:id`，仅删除任务定义，**保留历史 `.efu` 快照**。
7. 若扫描后端不可用，页面显示可读错误提示，**不会回退到演示模式，也不会展示模拟数据**。

#### 4. `/api/*` 权限边界与反向代理保护

**容器与网络隔离**

- `efu-browser`（Web / Nginx）仅只读挂载 `./indexes:/app/indexes:ro` 与 `/config/config.json:ro`，**不挂载原始 NAS 目录**，默认仅绑定 `127.0.0.1:8080`。
- `efu-scanner`（扫描 API）以非 root `node` 运行，仅对 `/mnt/nas:ro` 只读、`/app/indexes:rw` 可写（仅在 `SCANS_ALLOW_MANAGE=true` 时把配置目录挂载为 `/config:rw`），**不向宿主机暴露端口**，仅限内部网络由 Nginx 反代。
- 目录浏览接口仅列出 `allowedRoots` 下的下一层子目录，拒绝任意绝对路径、`..` 穿越与越界符号链接，绝不返回文件内容。
- 扫描失败的错误响应始终脱敏，不暴露原始 `gdu` stderr、系统环境变量或 `allowedRoots` 之外的路径。

**反向代理认证示例（Nginx）**

生产环境务必在入口反向代理对整站（含 `/config.json`、`/indexes/`、`/api/scans` 与 `/api/scan-roots`）启用认证（Basic Auth / Authelia / Authentik / Tailscale）：

```nginx
server {
    listen 443 ssl;
    server_name nas-search.internal.example;

    auth_basic "EFU Browser";
    auth_basic_user_file /etc/nginx/.htpasswd_efu;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### 5. 定时扫描与手动触发如何共存

- `scripts/efu-scan.mjs` 使用「目标同目录随机临时文件 + `fsync` + 原子 `rename`」发布快照。
- 无人值守更新继续交给 `systemd timer` 或 `cron`；网页「立即扫描」作为按需补充。二者写入同一个 `/indexes/*.efu` 时不会产生半写入损坏快照。建议错开时间窗口，避免同一目录重复消耗 NAS I/O。

---

## 环境变量

Docker 启动脚本会把 `SCANS_MODE` 合并进运行时 `/config.json`，并仅在 `real` 模式开启 Nginx `/api/scans` 与 `/api/scan-roots` 反代（`demo` 模式两者均返回 `404`）。

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `SCANS_MODE` | `demo` | `demo`（纯前端模拟，不请求 `/api/*`）或 `real`（连接受控扫描 API）。 |
| `SCANS_API_BASE` | `/api/scans` | 仅 `real` 模式使用。前端请求和服务端监听的同源 API 前缀；目录浏览接口自动派生为 `/api/scan-roots`。 |
| `SCANS_ALLOWED_ROOTS` | （读取 `scans.json`） | 管理员授权的扫描根白名单（逗号分隔或 JSON 数组）。只读权威安全边界，不可被网页 API 修改。 |
| `SCANS_ALLOW_TRIGGER` | `false` | 是否允许 `POST /api/scans/:id/run` 触发扫描；`false` 时后端强制 `403`。 |
| `SCANS_ALLOW_MANAGE` | `false` | 是否允许网页 `POST` / `PATCH` / `DELETE` 管理任务；`false` 时后端强制 `403`。 |
| `SCANS_TASKS_FILE` | `/config/scans.json` | 扫描服务读取与持久化（开启管理时）的受控任务配置路径。 |
| `SCANS_INDEX_DIR` | `/app/indexes` | 受控 EFU 输出目录。所有 `outputName` 必须为安全文件名且严格限制在此目录内。 |
| `EFU_GDU_BIN` | `gdu`（容器内 `/usr/local/bin/gdu`） | `gdu` 可执行文件路径，沿用 `scripts/efu-scan.mjs` 解析逻辑。 |

---

## 受控扫描 API

实现位于 `scripts/scans-service.mjs`。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/api/scan-roots` | 返回授权扫描根 `{ mode: "real", roots: [{ id, name, path }] }`。 |
| `GET` | `/api/scan-roots/:rootId/entries?path=...` | 仅列出该允许根指定相对路径下的下一层子目录。拒绝绝对路径、`..` 穿越与越界符号链接，不返回普通文件及文件内容。 |
| `GET` | `/api/scans` | 返回 `{ mode: "real", allowTrigger, allowManage, tasks }`（含名称、`root`、排除规则、状态、上次成功时间、条目数、脱敏错误摘要与同源 `indexUrl`）。 |
| `POST` | `/api/scans` | 创建任务。`SCANS_ALLOW_MANAGE=false` 返回 `403`。校验 `root` 处于 `allowedRoots` 内且无穿越 / 软链逃逸。原子写回 `scans.json`。 |
| `PATCH` | `/api/scans/:id` | 修改任务。运行中返回 `409`。 |
| `DELETE` | `/api/scans/:id` | 删除任务定义。运行中返回 `409`，不删除历史 `.efu` 快照。 |
| `POST` | `/api/scans/:id/run` | 触发已启用任务。未授权或任务禁用返回 `403`；运行中重复触发返回 `409`；正常接受返回 `202`。 |
| `GET` | `/api/scans/:id/status` | 查询单个任务运行状态。 |
| `GET` | `/api/scans/:id/index-url` | 返回该任务对应的同源 EFU URL 及快照存在标记。 |

**重启恢复**：运行状态持久化于 `${SCANS_INDEX_DIR}/.scans-state.json`（Nginx 仅放行 `*.efu`，拒绝访问该文件）。服务重启后若发现遗留的 `running` 状态，会自动恢复为 `failed` 并允许重新触发。

---

## 定时扫描调度

无人值守主力更新建议用系统定时任务。自托管真实模式下也可通过受保护的 Scans API 手动触发。GitHub Pages 演示模式不访问真实文件系统。

### systemd timer（推荐）

仓库内置最小权限模板 [`deploy/efu-scan.service`](deploy/efu-scan.service) 与 [`deploy/efu-scan.timer`](deploy/efu-scan.timer)（`ReadOnlyPaths=/mnt/nas/projects`、`ReadWritePaths=/srv/efu-browser/indexes`）：

```bash
sudo cp deploy/efu-scan.service deploy/efu-scan.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now efu-scan.timer
sudo systemctl start efu-scan.service
journalctl -u efu-scan.service -n 20 --no-pager
```

### cron

```cron
0 3 * * * /usr/bin/node /opt/efu-browser/scripts/efu-scan.mjs --root /mnt/nas/projects --output /srv/efu-browser/indexes/projects.efu --exclude .snapshot --exclude @eaDir --require-mount /mnt/nas --export-prefix '\\nas\projects' >> /var/log/efu-scan.log 2>&1
```

---

## `efu-scan.mjs` CLI

| 参数 | 说明 |
| --- | --- |
| `--root <dir>` | **必需。** 扫描根目录。 |
| `--output <file>` | **必需。** 目标 `.efu` 路径。临时文件创建在目标同目录，校验通过后 `fsync` + `rename` 原子替换。 |
| `--exclude <pattern>` | 可重复。不含 `/` 时按目录名匹配任意层级（如 `.snapshot`、`@eaDir`）；含 `/` 时按相对 `--root` 的目录路径匹配（如 `sub/cache`）。匹配到的目录会在 `gdu` 阶段整棵剪枝跳过。 |
| `--require-mount <path>` | 可选。通过 `/proc/self/mountinfo` 校验指定路径处于真实已挂载状态且 `--root` 位于其下（扫描前与发布前各一次）。不保证覆盖所有中途网络瞬断；扫描过程中的 I/O 错误由 `gdu` 的 `read_error` 与日志检查拦截。 |
| `--export-prefix <prefix>` | 可选。仅改写导出 EFU 中的 `Filename` 前缀（如 `\\nas\projects`），按目录边界拼接相对路径，不改变扫描位置。 |
| `--gdu-bin <path>` | 可选。指定 `gdu` 可执行文件路径（默认读取 `EFU_GDU_BIN` 或 `PATH`）。 |

**输出与边界**

- **输出列**：`Filename,Size,Date Modified`（UTF-8、RFC 4180 CSV 转义；表观字节数，空文件为 `0`，软链不跟随且不编造大小；修改时间为 Windows FILETIME，不以 `ctime` 冒充创建时间）。
- **空目录**：`gdu` 后端仅输出文件条目，空目录不会作为独立行出现（合法空根目录会生成仅含表头的 EFU）。
- **内存**：`gdu` 会先在内存中构建完整目录树再导出 JSON，适配层也会解析 JSON 树后写出 EFU。整条链路峰值内存与条目数呈线性关系 `O(N)`，而非恒定内存。

---

## 模式对比

| 维度 | GitHub Pages / `SCANS_MODE=demo` | 自托管 `SCANS_MODE=real` | 定时 CLI（`efu-scan.mjs`） |
| --- | --- | --- | --- |
| 运行位置 | 纯浏览器内存模拟 | 独立受控 `scans-service.mjs` 容器 / 进程 | `cron` / `systemd timer` |
| 访问文件系统 / NAS | **不访问**任何设备或 NAS（虚构目录树） | 仅只读访问 `allowedRoots` 内的受控目录 | 只读访问 `--root` 元数据 |
| 请求 `/api/*` | **绝不请求** | 同源访问 `/api/scans` 与 `/api/scan-roots`（默认仅本机 / 内网或反代认证后） | 无 HTTP API |
| 数据来源 | 虚构静态文件 `demo/demo-*.efu` | 真实扫描并原子发布的 `/indexes/*.efu` | 真实扫描并原子发布的 `/indexes/*.efu` |

---

## GitHub Pages 与 Windows

- **GitHub Pages**：默认 `config.json` 为 `{"indexes": []}`，打开 Browser 不会发起任何 `.efu` 或 `/api/*` 请求，支持本地手动导入 `.efu`。访问 [`/efu-browser/#/scans`](https://raytions.github.io/efu-browser/#/scans) 可体验交互式模拟演示（含虚构目录选择与模拟扫描，刷新页面也可用）。
- **Windows / macOS 生成 EFU**：在 Windows 上可用 Everything（`文件 → 导出 → EFU`）或官方 `EFUtool` 导出 `.efu`，直接本地导入或同步到自托管受保护的 `/indexes/` 目录。

---

## 安全与快照边界

> [!WARNING]
> 能够下载某份 `.efu` 的人就能看到其中全部文件名与路径。多人部署必须按权限边界拆分索引，并在 HTTP / 反向代理层同时保护 `config.json`、`/indexes/*.efu`、`/api/scans` 与 `/api/scan-roots`。**绝不能依赖前端筛选做访问控制。**

1. **快照而非实时文件系统**：Browser 搜索的是**最近一次成功发布的 EFU 快照**。扫描失败时原子发布保护会保留上一份可用快照，且不会清空 Browser 当前已加载的结果。
2. **元数据泄露边界**：整站（含索引与 API）必须置于认证之后（Basic Auth / Authelia / Authentik / Tailscale）。
3. **切勿泄露私人快照**：不要把私人 NAS 的 `.efu` 或真实 `scans.json` 提交到 Git（`.gitignore` 默认忽略 `*.efu` 与 `indexes/`），也不要发布到公开 GitHub Pages。

---

## 开发与测试

要求 Node.js >= 20（零外部 npm 依赖）。完整端到端测试需安装 `gdu`（已验证 `v5.39.0`）和 Chromium：

```bash
npm run lint
npm test
```

---

## 开源协议

[MIT License](LICENSE) © 2025 asweare
