# V3.1 · 字体与 iPhone 17 Pro 适配

本规范汇总 Growth、Customer、Decisions、Workbench 在本轮设计迭代中确认的字体、字号、字重、字间距与文字框适配规则。以最新确认覆盖早期方案；所有字号单位均为 Figma px，移动稿基准宽度为 402 px，长图高度按页面内容确定。

## 1. 字体与字重

| 内容 | V3.1 规范 |
| --- | --- |
| 英文、数字、金额、日期、百分比、英文图表文字 | Satoshi |
| 中文及中文标点 | PingFang SC |
| 中英混排 | 按文字范围分别指定字体；英文、数字仍使用 Satoshi |
| Satoshi 字重 | Regular 400、Medium 500、Bold 700、Black 900 |
| PingFang SC 字重 | Regular 400、Medium 500、Semibold 600 |
| Satoshi Black 字间距 | **0 px**；不使用 −1 px 或其他负字距压缩 |
| 字号 | 使用整数；避免缩放后留下 13.70、10.05 等小数 |

Black 用于页面主标题、选中的底部 Tab，以及需要突出显示的金额或关键列表信息。常规 KPI 和分区标题使用 Bold，辅助文字使用 Regular / Medium，避免全页统一使用 Black。当前使用的 Satoshi 字体文件没有 SemiBold，英文半粗体层级使用实际可用的 Bold，不使用模拟字重。

早期 Inter / Noto Sans SC / Geist 是适配过程中的方案；V3.1 的常规产品 UI 目标字体为 Satoshi / PingFang SC。没有采用 Apple SF Pro；借鉴的是字号与信息层级，而非使用 Apple 字体。后续新增的装饰性字体应单独确认，不自动归入常规 UI 字体规则。

## 2. 字号层级

| 使用位置 | 字号 | 字体 / 字重 |
| --- | ---: | --- |
| 四个页面主标题 | 37 | Satoshi Black |
| 分区标题 | 17 | Satoshi Bold |
| 主要 KPI、集中度、核心金额 | 40 | Satoshi Bold |
| 趋势主数值、收入大卡主数值 | 34 | Satoshi Bold |
| 次级 KPI、阶段数量 | 28 | Satoshi Bold |
| 收入来源汇总金额 | 28 | Satoshi Black |
| 利润数值 | 22 | Satoshi Bold |
| 中文主视觉标题、审批项目名称 | 22 | PingFang SC Semibold；内含英文用 Satoshi Bold |
| 列表名称、渠道、国家、操作按钮 | 15 | 按角色使用 Regular / Medium / Bold；强调渠道可用 Black |
| 重点列表金额 | 15 | Satoshi Black |
| 客户 BD 金额 | 17 | Satoshi Black |
| 指标名称、次级标签 | 13 | 通常 Satoshi Medium |
| 工具入口、紧凑标签 | 12 | 工具入口 Satoshi Bold；状态标签 Medium |
| 日期、摘要、坐标轴、辅助说明 | 11 | 按角色 Regular / Medium |
| 工作台中文说明 | 11 | PingFang SC Regular |
| 底部 Tab | 11 | Satoshi：选中 Black，未选中 Medium |
| 通知角标 | 8 | Satoshi Medium |

上述是角色层级，不是将所有文字统一放大到 17 px。正文和数字的具体权重以用途为准，Black 不替代全部 Bold / Medium。

## 3. 四页优化摘要

### Growth

- 主标题最终为 37 / Black，覆盖早期 34 / Bold；状态栏时间以 17 px 为规范。
- 时间筛选为 15 px；日期、筛选摘要、ROI 标签、更新时间、回本线和图表坐标以 11 px 为主。
- ROI 主数值 40 / Bold，趋势数值 34 / Bold，百分号 17 px；经营利润数值 22 / Bold。
- Today、收入来源、渠道利润、国家与地区、广告明细、Growth tools 等分区标题统一为 17 / Bold。
- 收入主卡数值 34 px，成本、安装、注册、付费等次级指标 28 px；指标名称一般 13 px，Cost per payer 为 12 px。
- 收入来源汇总金额 28 / Black；收入和国家列表重点金额 15 / Black。名称与金额通过不同字重区分重点。
- 工具入口标签 12 / Bold。保留图表提示 “Drag to explore daily ROI” 9 px、注册率 9 px、付费率 10 px 等窄区域例外。
- 顶部中文经营分析早期为保留两行和区域高度采用 10 px，后续稿已出现 11 px；按当前文字框实测适配，不能将早期 10 px 当作全局固定值。

### Customer

- Customer 标题 37 / Black，中文“从线索，到转化”22 / Semibold。
- 阶段数量 28 / Bold；分区标题 17 / Bold。
- BD 人名 15 / Bold，金额 17 / Black。
- 集中度和合同核心金额 40 / Bold，收款及未收款等次级金额 28 / Bold，图内百分比 13 / Bold。
- 28 px 数字遇到原行高不足时调整到 32 px，防止数字裁切；中文与混排文字按内容适配边界。

### Decisions

- Decisions 标题 37 / Black；本次将原 −1 px 字间距改为 0 px，并同步调整旁边品牌标识间距。
- 四个状态数量 28 / Bold，状态文字 12 / Medium；“For your decision”17 / Bold。
- 审批项目名 22 px：中文 PingFang SC Semibold，TVC 使用 Satoshi Bold；客户名 13 / Medium。
- 申请金额 40 / Bold，Reject / Approve 15 / Medium。
- “Submitted by Me”改为两行完整显示，修复原有胶囊范围内的裁切。

### Workbench

- Workbench 标题 37 / Black，分区标题 17 / Bold。
- 上方六个主要入口英文 15 / Bold；四列工具与内部项目入口英文统一 12 / Bold。
- 中文说明统一 11 / Regular。
- “Internal projects”入口名称以两行呈现，中文说明顺延，文字框留足高度。

## 4. 文字框与导航适配

- 可伸展的独立文字框随内容调整宽高；有固定列宽或按钮约束时保留宽度，按内容调整高度。
- 右侧金额尽量保留原右边缘，居中文字保留中心；混排分段文本随字号变化重新衔接。
- 字距恢复为 0 后重新核对文字宽度及相邻图标间距，不能靠负字距解决溢出。
- 保留原来的对齐语义；行高只在实际出现裁切或换行时针对性调整，避免机械重置所有文字行高。
- 底部导航以指定参照为准：402 × 84 px；玻璃图标外框 41 × 47 px，保留各页选中状态；标签 11 px、角标 8 px。
- 优化稿保留独立命名 Frame；决策与工作台的优化稿放在各自原稿旁边，原稿保留。文案、业务数据、金额、配色和图标内容不因字体整理而改写。

## 5. Figma 参照与本次发布范围

| 页面 / 参照 | Figma |
| --- | --- |
| Growth 优化稿 | [608:7322](https://www.figma.com/design/5eV9HU93QC0oYubyKtNSMB?node-id=608-7322) |
| Customer 优化稿 | [630:47](https://www.figma.com/design/5eV9HU93QC0oYubyKtNSMB?node-id=630-47) |
| Decisions 优化稿 | [638:47](https://www.figma.com/design/5eV9HU93QC0oYubyKtNSMB?node-id=638-47) |
| Workbench 优化稿 | [638:290](https://www.figma.com/design/5eV9HU93QC0oYubyKtNSMB?node-id=638-290) |
| 底部导航尺寸参照 | [608:8370](https://www.figma.com/design/5eV9HU93QC0oYubyKtNSMB?node-id=608-8370) |

本次已同步更新 **main、SkillV3 分支与本机 fansai-visual-spec Skill**。Skill 入口会引导读取 [Before → After 字号映射与执行规则](../skills/fansai-visual-spec/references/typography-v3.1.md)，包含字体替换、角色字号、Black 0 px 字距、Apple 层级参照、文字框与行高适配、窄区域例外及验收流程。旧版实测素材保留，作为 Before 证据。

在线 React 示例代码和既有 Figma 稿不会因为更新 Skill 自动迁移。此前已检查四页共 28 个 Satoshi Black 图层，并将 Decisions 标题的 −1 px 字距修正为 0；其他字体的整页迁移需按 Skill 逐段执行并验证。本版参考 Apple HIG 的阅读层级，未将 Apple「设置」某个版本的所有控件字号宣称为实测值。
