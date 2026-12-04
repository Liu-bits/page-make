# Page-make

网页与 Node 服务托管工具：用户上传 ZIP、粘贴 HTML/CSS，或使用项目模式管理虚拟文件，
后台自动解压、找入口、诊断并生成可公开访问的链接。部署形态自动识别（含 `package.json`
即为 npm / pnpm / js / bun 后端）；VIP 及以上可部署后端项目，普通用户只能部署纯前端。PHP 与 C++ 不支持。

- **iOS**：SwiftUI 纯原生实现（最低 iOS 27.0，无第三方 SDK）——Sign in with Apple 走 AuthenticationServices，Google 登录用 ASWebAuthenticationSession + PKCE 手写，二维码用 CoreImage
- **后端**：Node 22 容器（Docker），自身零 npm 依赖（仅标准库）；Pages Functions 风格 handler 经 `docker/server.mjs` 适配为磁盘 KV 的 HTTP 服务。用户项目支持 npm / pnpm / js / bun 四种后端形态，在受限子进程中安装、构建与运行（js / bun 可直接跑 TS 入口）
- **部署**：ModelScope（Docker 类型空间，端口 7860，持久卷 `DATA_DIR`）
- **构建**：CI · `xcode-27` runner（macOS 27.0.1）· Xcode 27.0.0 · iOS 27.0 模拟器；本地无 Xcode，Swift 仅做 `-parse` 与静态检查
- **许可**：专有软件，保留所有权利

> 架构说明：业务 handler 位于 `backend/`，由 `docker/server.mjs` 适配为普通
> Node HTTP 服务，数据落盘到 `DATA_DIR`。静态站点直接由 `/p/<id>` 下发；
> npm / pnpm / js / bun 项目由 `backend/lib/backend-runtime.js` 安装、构建并反向代理；
> 发布与刷新是异步状态机，客户端轮询 `/status`，避免长请求被网关或 iOS 超时截断。

## 目录结构

```
.
├── AGENTS.md                   # AI Agent 操作手册（唯一真相、分支策略、已知坑）
├── OPENCODE.md                 # opencode 专用补充规则（仅 opencode 遵守）
├── README.md                   # 本文件（人看的入口）
├── ios/                        # iOS App（XcodeGen 工程，CI 生成）
│   ├── project.yml             #   工程描述：cd ios && xcodegen generate
│   ├── PageMake/               #   源码（页面 + 服务 + 模型 + 本地化中英 + 双语文档）
│   ├── PageMakeTests/          #   单元测试
│   └── scripts/resolve-simulator.mjs  # CI 模拟器解析（优先 iOS 27.0.1）
├── backend/                    # API 处理器（路由 + lib 库，容器与测试共用）
│   ├── api/                    #   auth / upload / projects（含 export）/ admin / feedback / vip-request
│   ├── p/[projectId]/          #   公开访问（静态文件或后端反代，含密码解锁）
│   └── lib/                    #   kv / zip / diagnostics / tiers / backend-runtime / process / ...
├── docker/server.mjs           # 容器适配层（Node HTTP + 磁盘 KV）
├── Dockerfile                  # 部署镜像（ModelScope Docker 空间）
├── dev/                        # 本地测试脚本（见「快速开始」）
├── scripts/
│   ├── deploy-modelscope.sh    #   CI 部署：推送子集到 ModelScope 创空间 Git → 平台自动构建
│   ├── refresh-jwks.mjs        #   拉取官方 JWKS 写种子（CI 每日执行）
│   ├── check-localization.mjs  #   中英本地化 key 完整性校验
│   ├── check-dead-strings.mjs  #   死文案键提示性扫描
│   └── check-swift-decls.mjs   #   Swift 重复属性包装器声明扫描
├── .agent/                     # AI 工作数据（gitignore，禁止删除）
│   ├── file/                   #   文件索引：SUMMARY.md 一行一文件
│   └── memory/                 #   每日工作日志 YYYY-MM-DD.md
└── .github/workflows/
    ├── debug.yaml              #   debug 分支：后端测试 + iOS 编译单测 + 未签名 IPA
    ├── page-make.yaml          #   main 分支：只做部署 + 发布用 IPA
    ├── jwks-refresh.yaml       #   每日刷新 JWKS 公钥种子
    └── keepalive.yaml          #   保活探测（配置 PAGEMAKE_URL 变量后生效）
```

## 环境要求

| 项 | 版本 |
| --- | --- |
| iOS 编译 | `xcode-27` runner（= macOS 27.0.1 镜像）+ Xcode 27.0.0 GM（CI 精确锁定并校验） |
| 运行目标 | 优先 iOS 27.0.1 模拟器，回退 iOS 27.0（Apple 版本线无 27.0.1） |
| 后端 | Node 22；用户项目可使用 npm / pnpm 或 bun 安装依赖 |
| 本地开发 | Windows 11（iOS 无法本地编译，由 CI 的 macOS runner 完成） |

## 快速开始

### 本地测试（Windows）

```bash
# 后端逻辑测试（zip 解压 / 诊断 / 状态机 / 完整上传管线）
node dev/run-tests.mjs

# 容器冒烟测试（启动真实 HTTP 服务，跑完整上传 → 公开访问全流程）
node dev/test-server.mjs

# VIP/后台、游客、静态资源与管理后台测试
node dev/test-guest-ttl.mjs
node dev/test-assets.mjs
node dev/test-admin.mjs

# 静态检查（CI 门禁）
node dev/check-handler-imports.mjs   # 被调用但未 import 的标识符
node scripts/check-localization.mjs  # 中英本地化 key 一致、无重复
node scripts/check-swift-decls.mjs   # Swift 同作用域重复属性包装器
node scripts/check-dead-strings.mjs  # 死文案键（提示性，不门禁）
```

### 本地运行容器

```bash
# 方式一：不用 Docker，直接 Node 跑
DATA_DIR=./data node docker/server.mjs        # 监听 7860

# 方式二：Docker
docker build -t pagemake .
docker run -p 7860:7860 -e APPLE_CLIENT_ID=com.pagemake.app pagemake

# 本地调试可跳过登录鉴权（生产禁止！）
DEV_NO_AUTH=1 DATA_DIR=./data node docker/server.mjs
```

## 部署到 ModelScope（唯一部署目标）

### 第一次部署（手动）

1. 在 ModelScope 创建 Docker 类型空间
2. 把部署仓库同步到空间仓库（根目录 `Dockerfile` 即构建入口）
3. 空间**环境变量**配置 `APPLE_CLIENT_ID`（iOS Bundle ID，校验 Apple 登录）
4. 上线后 iOS 端 `Config.baseURL` 改为空间域名

约定：数据持久化在空间持久卷（重启不丢）；已登录用户的链接长期有效，直到用户删除项目；游客项目连续 7 天无人访问才过期。

### 之后每次提交（自动）

`debug` 分支全绿后合并到 `main`，`main` 上的部署工作流即自动推送构建子集：

| 位置 | 名称 | 值 |
| --- | --- | --- |
| Variables | `MODELSCOPE_SPACE` | `用户名/空间名`（如 `liu20/pagemake`） |
| Secrets | `MODELSCOPE_TOKEN` | 平台 API Token（控制台 → 个人中心 → 访问令牌） |

CI 会把容器构建所需的文件子集（`Dockerfile` + `backend/` + `docker/`）推送到空间 Git，平台自动构建上线。未配置时自动跳过。

### 保活

平台免费 CPU 空间为常驻运行态（官方要求空间保持 running，无 48 小时休眠规则）。保险起见已内置 `keepalive.yaml`：配置仓库变量 `PAGEMAKE_URL` 后每 10 分钟自动探测 `/healthz`，同时充当健康监控。Dockerfile 也带 `HEALTHCHECK`。也可用 UptimeRobot 免费档（5 分钟粒度）。

### 部署注意事项

- **数据自行备份**：定期导出 `DATA_DIR`（持久卷）
- **单点**：容器重启期间短暂不可用（Node 冷启动 1~2 秒，数据不丢）
- **网络**：国内快、海外慢（无 CDN）；用户主要在海外可改部署到 Oracle Always Free 等海外机房（同一镜像，零改动）
- `DEV_NO_AUTH=1` **仅限本地调试**，生产环境禁止设置（等于关闭登录）
- 部署形态由客户端**自动识别**：含 `package.json` 即为后端项目（有 `bun.lockb`/`bun.lock` → bun，有 `pnpm-lock.yaml` → pnpm，否则 npm），
  否则为纯前端；后端形态仅 VIP 及以上可用，创建页不再提供形态选择

## CI

| 分支 | 工作流 | 内容 |
| --- | --- | --- |
| `debug`（push / PR / tag） | `.github/workflows/debug.yaml` | backend-test（后端全部测试 + 静态检查 + Docker 构建）、ios-build（xcode-27 编译 + 单测）、ipa（未签名 IPA 产物） |
| `main`（push） | `.github/workflows/page-make.yaml` | 部署 + 产出发布用未签名 IPA：推送构建子集到 ModelScope 创空间；IPA job 与 workflow 内的 deploy job 并行，产物为 `PageMake-unsigned-ipa` |

所有代码先在 `debug` 分支跑绿，再合并到 `main`。`main` 不跑测试，因此**不允许直接向 main 推代码**。

## 文档与协作约定

- 根目录的 `AGENTS.md` 是 **AI Agent 的操作手册**（人看的入口是本 README），规定了分支策略、
  唯一真相文件、业务常量、已知坑等，所有协作者与 AI 都必须遵守。
- **硬性规则：每次改动代码或功能，必须同步更新所有相关文档**——本 README、`AGENTS.md`
  对应章节、`.agent/file/` 索引（改文件后跑 `node dev/build-file-index.mjs`），以及
  `.agent/memory/` 当日工作日志。文档与代码不一致视为缺陷，不是可选项。
- `OPENCODE.md` 是 **opencode 专用补充规则**，仅对 opencode 生效且优先级高于 `AGENTS.md`；
  其他 harness 仍以 `AGENTS.md` 为最高优先级。

## API 一览

| 路由 | 说明 |
| --- | --- |
| `POST /api/auth` | Sign in with Apple 换 7 天会话凭证 |
| `POST /api/auth/guest` | 游客登录（设备 ID 免密，免费 Apple ID 兜底） |
| `POST /api/auth/google` | Google 登录（校验 id_token） |
| `GET /api/vip-request` | 读取升级申请状态（任意登录账号，含 `nextTier` / `canApply` / `request`） |
| `POST /api/vip-request` | 提交 / 重新提交下一等级申请（ultra 返回 `NO_NEXT_TIER`，每账号+IP 每分 5 次） |
| `POST /api/upload/init` | 初始化分片上传（校验部署形态与账号等级配额） |
| `POST /api/upload/chunk` | 上传分片（600KB/片） |
| `POST /api/upload/finish` | 完成上传，后台处理（processing → ready/failed） |
| `GET /api/projects` | 我的项目列表 |
| `POST /api/projects/paste` | 粘贴代码直接创建（HTML 必填，CSS 可选；粘贴模式不接受 JS） |
| `GET/POST /api/projects/:id` | 详情 / 重命名或删除（网关兼容：删除走 `POST action=delete`）；同接口 `setAccessPassword` / `clearAccessPassword` 设置或清除访问密码 |
| `GET /api/projects/:id/logs` | 读取后端项目运行日志（仅后端形态；静态项目 400） |
| `GET/POST /api/projects/:id/snapshot` | 项目快照备份 / 恢复 / 删除（仅 VIP 及以上） |
| `GET/POST /api/projects/:id/form` | 静态站表单提交列表 / 删单条 / 清空 |
| `POST /api/projects/:id {action:'clone'}` | 项目克隆（全量复制为新项目，运行态不继承） |
| `GET /api/projects/:id/env` | 读取后端项目环境变量（仅后端形态 + VIP 及以上） |
| `POST /api/projects/:id/env` | 整体覆盖写入环境变量（body `{env:{KEY:VALUE}}`，空对象即清空；写后自动重建） |
| `GET /api/projects/:id/export` | 导出项目源码 ZIP（VIP 及以上） |
| `GET /api/projects/:id/status` | 状态轮询（每 2 秒） |
| `POST /api/projects/:id/refresh` | 刷新链接（静态项目重发；npm/pnpm/bun 异步重启进程） |
| `GET/POST /api/projects/:id/files` | 读取 / 新增、编辑、重命名、删除文件 |
| `POST /api/upload/:uploadId` | 取消上传（`action=cancel`，清理临时分片） |
| `POST /api/feedback` | 反馈 / 举报 |
| `GET /p/:projectId` | 公开访问（无需登录；已下架有专门页面） |

## 核心规则

- 未登录：只能浏览公开链接，不能创建、管理、看诊断详情或选择部署形态
- 创建网页必须登录（Apple / Google）或使用游客试用；游客由管理员升级 VIP 后保留原身份与作品
- VIP 是现有 Apple / Google / 游客账号的附加权益，不提供独立 VIP 账号或邮箱密码登录
- 等级从低到高为普通、VIP、SVIP、Ultra；管理员可在 `/admin` 原地调整，不更换 userId / 会话 / 项目
- 项目配额：普通静态项目 300KB；VIP 1MB；SVIP 10MB；Ultra 不设业务上限
- 部署形态自动识别：纯前端 / npm / pnpm / js / bun 五种，按锁文件与入口区分
  （`bun.lockb`/`bun.lock` → bun，`pnpm-lock.yaml` → pnpm，含 `package.json` → js/npm，否则纯前端）；
  后端形态从 VIP 起可用，普通用户只能部署纯前端
- 升级链路：App 内设置页显示**当前等级**，只能申请**下一等级**（普通 → VIP → SVIP → Ultra；
  已是 Ultra 时不再显示申请入口）→ 提交申请（可附 300 字说明）→ 管理后台 `/admin` 审核
  （批准后升到所申请的等级，保留原 userId / token / 项目；驳回可附原因并允许重新提交）
- 单线路部署（ModelScope），创建时无需选择线路
- 语言：跟随 iOS 系统语言（中文/英文，其他默认英文），不提供手动切换
- 诊断详情是登录特权，未登录只显示「您的代码有错误」

## 上线前检查清单

- [x] 隐私政策 / 用户协议：App 内直接展示（`ios/PageMake/Resources/Documents/`，中英双语随系统语言切换）
- [ ] App Store Connect 填写「App 隐私」标签（数据收集类型声明）
- [ ] ModelScope 空间环境变量配置 `APPLE_CLIENT_ID`
- [ ] iOS 端 `Config.baseURL` 改为空间域名
- [ ] 配置仓库变量 `PAGEMAKE_URL` 启用保活探测
- [ ] 配置 `MODELSCOPE_SPACE` / `MODELSCOPE_TOKEN` 启用 CI 自动部署

## 已知限制（第一版）

1. 单容器部署：单点故障（重启秒级恢复）、无 CDN（海外慢）、容量受机器限制（约 2 核 / 8GB + 持久盘，以空间控制台为准）
2. 存储配额：普通静态项目 ≤ 300KB，VIP ≤ 1MB，SVIP ≤ 10MB，Ultra 不设业务上限；
   后端项目按源码包计算，不含安装生成的 `node_modules`。实际仍受服务器磁盘与内存约束
3. 容器模式无 1MB body / 200ms CPU 限制（沿用分片协议是出于兼容）
4. Windows 无法本地编译 iOS → 依赖 CI macOS runner
5. 封号：用户举报 + 人工审核（第一版不做自动扫描）
6. 第一版不做：邮箱注册或邮箱密码登录、签名、App Store 上传、订阅、PHP、C++
7. npm / pnpm / js / bun 项目运行用户代码：依赖安装最长 4 分钟、构建最长 3 分钟、启动等待 1 分钟
   （SVIP 安装 10 分钟、启动 5 分钟；Ultra 安装不挂计时器、启动 10 分钟）；同时常驻 3 个后端进程，
   单进程堆上限 256MB，崩溃最多自动重启 3 次。js / bun 入口可直接为 TS

## 许可

专有软件，保留所有权利。未经授权不得复制、分发或修改。
