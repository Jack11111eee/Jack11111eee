# `Jack11111eee/Jack11111eee` 上线与维护指南

整套文件已按 **深蓝 `#3b76c4` × 绯绛红 `#d94854`（浅色 `#1d4ed8` × `#b91c1c`）** 与 **全直出极简英文排版** 配好。

---

## 1. 自动化 Action（仅保留贪吃蛇）

仓库里仅保留了 1 个轻量定时任务 [.github/workflows/snake.yml](./.github/workflows/snake.yml)，**无需配置 `METRICS_TOKEN`**：

- 每天自动抓取你的贡献图并生成深/浅色贪吃蛇 SVG，发布到 `output` 分支
- 如需手动立即刷新，在仓库 **Actions → Generate Contribution Snake → Run workflow** 点击触发即可

---

## 2. 后续随时更新的位置

在 [README.md](./README.md) 里都已经留好位置：

1. **`tokscale.ai`（已接入）**：
   - 已绑定你的在线战报卡片：`https://tokscale.ai/u/Jack11111eee`（`graph=1&tokens=full&cost=full`，支持深浅色切换）。
2. **`git-wrapped.com`（已嵌入）**：
   - 你的 2026 年度卡片保存在 `./assets/git-wrapped-2026.jpg` 并全宽展示；跨年只需替换该图片文件即可。
3. **上线个人主页链接**：
   - 等你的个人主页部署好后，把 `About Me` 里的 `Personal Site *(coming soon)*` 改成 `[your-domain.dev](https://your-domain.dev)` 即可。
4. **19 家模型/厂商滚动滑条**：
   - 位于 `./assets/models-marquee-dark.svg` 与 `./assets/models-marquee-light.svg`（图标来自 MIT 协议开源图标库 `@lobehub/icons` 及内联矢量）。

---

## 3. 顺手在 GitHub 网页上完善

1. **完善左侧栏（Edit profile）**：填上 Display Name、简短 Bio、个人主页入口。
2. **把 Pinned 铺满 6 个**：推荐把 `CodeTrail`、`idi` 或 `my-cs-wiki` 也钉上去凑满 6 个。
3. **开启原生 Activity Overview**：在绿墙右上角 `Contribution settings` 里勾选 **Activity overview**。
