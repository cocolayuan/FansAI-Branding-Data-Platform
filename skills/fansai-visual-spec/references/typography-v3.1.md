# V3.1 · iPhone 17 Pro 字体适配：Before → After

## 使用方式与优先级

用于 FansAI 移动产品 UI 的新增、改版与字体评审。按“文字角色 → 字号 → 字重 → 字体 → 边界适配”执行；不要按原字号全局替换，也不要仅替换字体名称。

下表 Before 来自本轮早期稿，After 是后续确认的最终规范。中间曾使用 Inter / Noto Sans SC / Geist 或 34 px 的页面标题，不作为最终目标。用户明确要求保留的后续变体优先；还原某一历史版本时不要自动升级它。现有档案中的实测旧值仍是历史证据，新页面和 V3.1 改版采用本参考。

## 17 Pro 尺度与 Apple 参考

- Figma 采用 402 px 宽的 1×逻辑设计稿；不要把物理屏幕像素或导出的 3×图像尺寸直接当作字号。长图高度由内容决定。
- 参考 Apple「设置」的清晰阅读层级；可核验依据采用 [Apple HIG Typography](https://developer.apple.com/design/human-interface-guidelines/typography)，不是对某个 iOS 版本“设置”截图的逐项测量。
- Apple 默认 iOS 文字层级包含大标题 34 pt、Title 1 28 pt、Title 2 22 pt、正文/Headline 17 pt、Subhead 15 pt、Footnote 13 pt、Caption 12/11 pt。借鉴角色与比例，FansAI 的 37 px 品牌标题、40 px KPI 和 Black 字重是本项目决定。
- 新增设置/表单/说明页面：主要正文与设置项优先 17 px，次级信息 15 px，注释 13 px。现有高密度经营看板按下表保留更紧凑的层级，不强行全部改为 17。
- 默认字号不等于固定可访问性尺寸。实现时支持文字放大与重排；Figma 静态稿不能证明应用已经支持 Dynamic Type。长文、关键操作和金额不能为塞入卡片而缩成 8–10 px。

## 字体、字重与字距

| Before | After / V3.1 |
| --- | --- |
| 英文、数字分散使用 Geist / Inter；部分数字误用中文字体 | Satoshi；包括金额、日期、百分比、图表标签与状态栏数字 |
| 中文使用 Noto Sans SC，或落在 Geist 中 | PingFang SC；中英混排逐段分配字体 |
| 页面标题曾改成 Inter Bold 34 | Satoshi Black 37 |
| 英文 SemiBold 600 | 当前 Satoshi 文件无此字重时使用真实 Bold 700，不伪造 SemiBold |
| Satoshi Black 的 −1 px 字距 | **0 px**；所有 Black 应用都遵守，不能靠负字距塞入文字 |
| 小字号 Light | 通常 Regular；需要强调时 Medium，避免小字过细 |

Satoshi：Regular 400 / Medium 500 / Bold 700 / Black 900。PingFang SC：Regular 400 / Medium 500 / Semibold 600。不改为 SF Pro。Black 仅用于主标题、强调金额/列表重点与选中 Tab；不要将整页正文、KPI 都设成 Black。所有字号为整数 px。

## Growth：Before → 最终 After

| 文字角色 / 例子 | Before px | After px / 字重 |
| --- | ---: | --- |
| Growth 主标题 | 37；中间版 34 | 37 / Satoshi Black |
| 状态栏 9:41 | 13.70 | 17 / Satoshi Bold；对应原半粗体层级 |
| 日期 10 / 29 | 10.05 | 11 / Regular |
| 全部渠道、全部用户、税前、USD、分隔符 | 9.14 | 11 / Regular |
| 今天、近 7 天、本月、自定义 | 12 | 15 / PingFang SC Medium；混排数字 Satoshi Medium |
| 投资回报 | 10.96 | 12 / PingFang SC Semibold |
| 经营利润标签 | 10.05；中间版 13 | 12 / PingFang SC Semibold |
| ROI、截至时间 | 9.14 / 8.22 | 11 / Regular |
| ROI 主数值 122.06 | 44 | 40 / Satoshi Bold |
| ROI 主数值百分号 | 18.27 | 17 / Satoshi Medium |
| 0%、200%、100% 回本线 | 8.77 | 11；数字 Satoshi，中文 PingFang SC |
| 每投入 $1，产出 / $1.22 | 10 | 11 / Medium；数字仍用 Satoshi |
| 涨幅箭头、26.6、pp；前 7 天 95.5% | 10.05 / 8.22 | 11 |
| 利润 +$532.98 | 19.19 | 22 / Satoshi Bold |
| 顶部两行经营分析 | 10.05 | 早期适配 10；后续版 11，按当前行数与区域高度验证 |
| 分析内强调金额 $2.95k | 10.05 / Bold | 随分析段用 10 或 11 / Medium |
| 趋势标题 10/29 · ROI | 12 | 13 / Regular |
| 趋势主数值 138.93、百分号 | 42 / 18 | 34 / Bold、17 |
| 日期范围、Curve、Dots | 10 | 11 / Regular |
| 回本线、横轴日期 | 9 | 11 / Medium |
| Today 与各分区标题 | 16 / Bold | 17 / Satoshi Bold |
| Revenue 指标名称 | 11 | 13 / Medium |
| 收入主卡 $2,948.65 | 35 | 34 / Bold |
| Cost、Installs、Signups、Payers | 10 | 13 / Medium |
| Cost per payer | 10 | 12 / Medium |
| 成本数值 | 25 | 28 / Bold |
| 安装、注册、付费、单客成本数值 | 26 | 28 / Bold |
| 常规卡片说明、Finance、All channels、Full comparison、All 37、表头、排名 | 8–10 | 11；按角色 Regular / Medium |
| Gross revenue | 11 | 13 / Regular |
| 收入来源总金额 | 28 / Regular | 28 / Black |
| 图中 45%、32%、23% | 11 / Medium | 13 / Bold |
| 收入渠道名称 | 11 | 15 / Regular |
| 收入来源三行金额 | 11 / Regular | 15 / Black |
| 收入占比 | 9 | 11 / Bold |
| Channel margin 渠道名称 | 11 / Medium | 15 / Black |
| Channel margin 盈亏金额 | 12 / Regular | 15 / Medium |
| 渠道 ROI 说明 | 8 | 早期 11；后续紧凑版 10 / Bold，逐行核对 |
| 国家名称 | 11 / Medium | 15 / Regular |
| 国家收入金额 | 12 / Regular | 15 / Black |
| 各国 Installs · Payers / Revenue · Margin | 8 | 11；英文数字 Satoshi |
| Ad detail 渠道名称、盈亏金额 | 11 | 15；名称 Bold，金额 Black |
| Installs · Ads 明细、Margin | 8 | 11 |
| Growth tools 四个入口标签 | 10 / Regular | 12 / Satoshi Bold |

局部保留项：图表操作提示 9→9、Signup rate 9→9、Payer rate 9→10、国旗字符 13→13、通知角标 8→8。这些是已确认窄区域的局部例外，低于 Apple 通常建议的 11 pt 下限，不是新页面正文的默认标准。遇到难读内容优先增加空间、换行或减少列数，而非扩大例外范围。国旗保留可渲染它的 emoji 字体。

## Customer / Decisions / Workbench

| 页面 / 角色 | Before → After |
| --- | --- |
| Customer 页面标题 | 统一 37 / Black |
| 从线索，到转化 | 22 / PingFang SC Semibold |
| 客户阶段数量 | 22 / Medium → 28 / Bold |
| 客户 BD 姓名、金额 | 最终 15 / Bold、17 / Black |
| 客户集中度、合同主金额 | 最终 40 / Bold |
| 收款、未收款等次级金额 | 最终 28 / Bold |
| 客户图内百分比 | 最终 13 / Bold |
| Decisions 标题 | 39 / Bold → 37 / Black；字距 −1→0 |
| 四个审批状态数量 | 32 / Regular → 28 / Bold |
| For your decision | 21 / Medium → 17 / Bold |
| 审批项目名称 | 23 / Regular → 22；中文 Semibold，英文 Bold |
| 审批客户名称 | 12 / Medium → 13 / PingFang SC Medium |
| 申请金额 | 44 / Medium → 40 / Bold |
| Reject、Approve | 13 / Regular → 15 / Medium |
| Workbench 标题 | 43 / Bold → 37 / Black |
| Workbench 分区标题 | 17 / SemiBold → 17 / Satoshi Bold |
| Workbench 上方六个入口 | 英文保持 15 / Bold；中文 10 / Light → 11 / Regular |
| Workbench 四列工具入口 | 原 12–15 不一 → 12 / Bold；中文 10→11 / Regular |
| Internal projects 入口 | 9 / Bold → 12 / Bold，允许两行，中文说明顺延 |

## 底部导航

导航尺寸沿用已确认参照：402×84 px，图标外框 41×47 px。四个 Tab 标签均保持 11 px：选中 Regular→Satoshi Black，未选中 Regular→Satoshi Medium；角标 6 保持 8 px，Regular→Medium。保留各页正确选中态和原玻璃素材，不因字体调整重画图标。

## 执行与验收

1. 读取当前页面实际字体、字号、字重、字距与文本边界，按角色匹配本表。Before 是历史样例，不是匹配节点的唯一条件。使用用户指定稿；要求新优化稿时复制并命名，保留原稿。
2. 先加载真实可用的 Satoshi 和 PingFang SC。缺字库时报告具体缺失，不静默换为 Inter/Noto 或把文字转成轮廓。
3. 逐段处理混排：中文及中文标点用 PingFang SC，英文和数字用 Satoshi。保留文案、数据、金额、图形与色彩。
4. 独立文字允许自动宽高；固定列/按钮使用固定宽度并按内容增高。保持右侧金额原右边缘、居中文字原中心，重排分段摘要的横向衔接。
5. 按实际字形检查行高。28 px 数字在原行高不足时可用 32–34 px；不要全局强制重置原有行高。Submitted by Me 和 Internal projects 允许换行，连同说明框一并适配。
6. 在 402 px 宽度下检查完整页面：关键金额和操作无遮挡、不裁切、不挤压邻列。对新增设置/表单页同时检查较大文字尺寸，必要时增加行高、减少列数或改为上下布局。
7. 回读文字属性，确认字体分段、Black 字距 0、整数字号及目标行高；确认文字仍可编辑。记录本次实际覆盖范围，不能以规范更新代替“整站代码或全部 Figma 页面已迁移”的验证。
