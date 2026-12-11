# game-1024 — 仓库级约定

本文件只描述 **game-1024 这个仓库**。跨仓库的统一规则在 `/projects/AGENTS.md`，
不要在这里重复。

## 仓库定位

原生 HTML/CSS/JavaScript 小游戏集合（1024 数字合并、贪吃蛇、打飞机），
零依赖、零构建，可直接用 `file://` 打开。

## 环境

- Node.js ≥ 18（`package.json` 的 `engines` 已声明）。
- 远程：`origin` = `github.com/lee469960-sudo/game-1024`，默认分支 `main`。
- 研发分支：`main`（单人维护，改动走短分支 + PR，见下）。

## 命令

```bash
npm test         # node --test tests/*.test.js —— 32 个用例
npm run check    # 每个 js 文件做 node --check 语法校验
```

提交前必须同时通过 `npm test` 与 `npm run check`。
两个命令都是纯 Node，不需要安装依赖，也不产生 build 产物。

## 代码约定

- 每个小游戏拆成 `<game>/game.js`（纯规则，可被 Node 直接 import）与
  `<game>/app.js`（DOM/Canvas 绘制与输入）。规则不得直接碰 DOM，否则无法在
  `node --test` 里测。
- 新增小游戏必须同时补 `tests/<game>.test.js`，并在 `package.json` 的
  `check` 脚本里登记新文件。
- 交互一律绑定 **Pointer Events**，不要用 touch 事件：桌面预览与鼠标环境
  下 touch 事件不触发，界面会像卡死。

## 交付

- 静态产物，无镜像。部署由统一部署仓库登记为 `kind: static`，
  健康判据是主机上的 `index.html` 存在（见 `agent-platform-v2/deploy/repos.yml`）。
- 本仓库不负责 Dify / OpenHands / LangBot 的部署。

## OpenSpec

变更记录在 `openspec/changes/<slug>/`，每次改动一个目录，
必须包含 `proposal.md`、`tasks.md`、`verification.md`。
