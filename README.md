# FansAI-Branding-Data-Platform

**[在线预览设计规范V3](https://cocolayuan.github.io/FansAI-Branding-Data-Platform/design-v3/)** · [Skill V3.1（SkillV3 分支）](https://github.com/cocolayuan/FansAI-Branding-Data-Platform/tree/SkillV3)

这份移动端视觉规范整理了 Growth、Customer、Decisions、Workbench 的布局、配色、图标与交互。在线预览包含 16 个可操作的 React 示例，可切换筛选条件、查看图表明细和体验审批流程。页面使用演示数据。

## V3.1 · 字体与 17 Pro 适配

V3.1 汇总本轮 iPhone 17 Pro 字体适配，确立英文与数字使用 Satoshi、中文使用 PingFang SC 的规范：页面标题采用 37 px / Black，分区标题采用 17 px / Bold，正文、指标与辅助说明按信息层级分配字号；**Satoshi Black 字间距统一为 0 px，不使用 −1 px**。保留小卡片和图表说明的必要字号例外，并通过文字框伸展、右侧金额对齐、长标签换行改善可读性。底部 Tab 沿用 402 × 84 px，标签为 11 px，选中 Black、未选中 Medium。本机与仓库 Skill 已同步加入 [Before → After 字号映射及执行规则](skills/fansai-visual-spec/references/typography-v3.1.md)，参考 Apple 的正文与标题层级适配 17 Pro。完整规则、四页适配摘要与落地范围见 [V3.1 字体优化规范](docs/typography-v3.1.md)。

## 使用 Skill V3.1

从 SkillV3 分支复制已更新至 V3.1 的整个 `skills/fansai-visual-spec` 目录到本机 `~/.codex/skills/`。目录内含组件选型表、业务设计单、React 源码与素材。

> 用 $fansai-visual-spec 设计达人结算页。财务要按月查看已结与待结金额，并能发起复核。

[![使用指南的首页主视觉与四个业务页入口](design-v3/screenshots/home-full.png)](design-v3/screenshots/home-full.png)

[![基础样式与 Sky 主色盘，含电蓝排行、冷青仪表、冰灰审批示例](design-v3/screenshots/foundations-sky.png)](design-v3/screenshots/foundations-sky.png)

[版本归档](VERSION-ARCHIVE.md)
