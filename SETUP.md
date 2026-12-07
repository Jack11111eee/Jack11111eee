# `Jack11111eee/Jack11111eee` 上线与接入指南

整套文件已按 **深蓝 `#3b76c4` × 绯绛红 `#d94854`（浅色 `#1d4ed8` × `#b91c1c`）** 与 **全直出极简英文排版** 配好。按下面 4 步走，3 分钟即可在 GitHub 主页生效。

---

## 1. 创建并推送同名特殊仓库

进入当前项目目录后，在终端执行（需确保 `gh auth login` 已登录为 `Jack11111eee`）：

```bash
cd /Users/huaxinzhang/.gemini/antigravity/scratch/Jack11111eee

git add .
git commit -m "feat: initialize Jack11111eee profile README"

# 创建同名公开仓库并直接推送 main 分支
gh repo create Jack11111eee/Jack11111eee --public --source=. --remote=origin --push
```

> 仓库推送上去后，GitHub 会自动把它展示在你的 Overview 顶部（此时先显示本地准备好的双主题占位图，零破图）。

---

## 2. 配置 `METRICS_TOKEN` 并触发首次生成

为了让 `lowlighter/metrics` 统计到你私有仓库里的那 5,139 次贡献（否则默认 `GITHUB_TOKEN` 只看得到当前仓库本身），建议配一个只读 Token：

1. 打开 GitHub **Settings → Developer settings → Personal access tokens → Tokens (classic)** → **Generate new token (classic)**：
   - 勾选权限：`repo`（或仅需要公开数据时勾选 `public_repo` + `read:user`）
2. 打开你新建的仓库 `Jack11111eee/Jack11111eee` → **Settings → Secrets and variables → Actions → New repository secret**：
   - Name 填：`METRICS_TOKEN`
   - Secret 填：刚才生成的 Token
3. 进入仓库的 **Actions** 标签页，依次点击并手动运行 **Run workflow**：
   - `Update Streak Stats`（生成 `profile/streak-dark.svg` 和 `streak-light.svg`）
   - `Update Contribution Analytics`（生成 `profile/metrics-dark.svg` 和 `metrics-light.svg`）
   - `Generate Contribution Snake`（生成 `output` 分支上的深/浅色贪吃蛇 SVG）

> `lowlighter/metrics` 的 `classic` 模板自带 GitHub 原生亮/暗 CSS 适配；之后这三个 workflow 都会在每天北京时间 `11:00–11:30` 自动跑一次，完全免维护。

---

## 3. 后续随时接入的 3 个预留位

在 [README.md](./README.md) 里都已经给你留好了精确位置：

1. **接入 `tokscale.ai`（AI Token 战报）**：
   - 终端跑一次 `bunx tokscale login` 同步你的 Claude Code / Codex / OpenCode 用量；
   - 到 `README.md` 的 `### AI Token Telemetry` 下，删掉占位 `<picture>`，取消下面注释的 `<a href="https://tokscale.ai/...">` 即可。
2. **接入 `git-wrapped.com`（年度总结卡片）**：
   - 去 [git-wrapped.com](https://git-wrapped.com/) 生成你的年度卡片并复制它的 Markdown 图片地址；
   - 贴到 `### Yearly & Streak` 下预留的注释位置即可。
3. **上线个人主页 / 博客链接**：
   - 等你的个人主页部署好后，把 `About Me` 表格里 `Personal Site / Blog *(coming soon)*` 改成 `[your-domain.dev](https://your-domain.dev)` 即可。

---

## 4. 顺手在 GitHub 网页上点 3 下（效果翻倍）

1. **完善左侧栏（Edit profile）**：填上 Display Name、一句简短 Bio、Status 表情，并填上你未来的网站入口。
2. **把 Pinned 铺满 6 个**：目前有 4 个，建议把 `CodeTrail` 和 `idi`（或 `my-cs-wiki`）也钉上去凑满 6 个。
3. **开启原生 Activity Overview**：在绿墙右上角 `Contribution settings` 里勾选 **Activity overview**，让原生的四象限图和仓库活跃分布一起亮出来。
