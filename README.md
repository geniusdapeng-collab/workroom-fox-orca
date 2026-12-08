# 狐狸先生 ORCA

开源汇报与交互实验工作室。用 3D 职场查看工作分派和待审批事项，用舞台、语音与字幕阅读工作区的真实事件。首日上岗引导覆盖目标、派活、审批与验收。

[English](README_EN.md) · [ORCA 设计](docs/ORCA-FOX.md) · [Apache-2.0](LICENSE) · [源码基线](https://github.com/geniusdapeng-collab/workroom-fox/tree/78f935e3abf74a1ccc0e4791e5a55556d9cab75d)

## 启动工作区

1. 安装仓库指定的 Node.js 与 pnpm，执行 `pnpm install --frozen-lockfile`。复制 `.env.example` 到 `.env` 并配置独立 PostgreSQL + pgvector。使用 Docker 时执行 `docker compose up -d postgres`。
2. 执行 `pnpm db:migrate`。在当前终端提供 `WORKLOOM_ORCA_OWNER_PASSWORD`（12–128 字符），运行 `pnpm orca:owner <工作区识别码> <管理员邮箱> <工作区名称>`，随后清除密码变量。
3. 执行 `pnpm preview:all`。PC、移动工作台与客户前台分别使用 3540、3541、3542。PC 和移动端可使用工作区识别码与正式账号登录。为了开放客户前台，请先配置可信签名与工作区。桌面源码入口为 `pnpm app`。

新启动只应用数据库结构。工作台先显示空工作区，装配岗位和配置模型后才会出现工作分派与经营回执。3D 不可用时仍可通过二维视图查看已装配工作区。

## 在 Orca 中验证

打开仓库后运行 `pnpm orca:verify`，检查桌面迁移、首日引导、行业投影和测试身份边界。业务夹具仅用于显式授权的独立测试数据库。每个同时运行服务的工作树使用自身数据库与端口。
