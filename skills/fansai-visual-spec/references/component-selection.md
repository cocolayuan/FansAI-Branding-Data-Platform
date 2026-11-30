# 组件选型与接入

从用户要做的判断进入。每项给出规范站里的 React 导出名、HTML 组件路由与 Demo 选择器。行为摘自规范站；关于异常数据与新业务的处理是迁移建议。独立使用本表即可选型。需要复用实现时，解压 Skill 自带的 [React 组件与素材源码包](../assets/FansAI-React-组件源码.zip)。从 FansAI-Design-Atlas/index.js 查看导出，从 README.md 查看构建与 CSS 依赖。默认数据用于离线演示；在接入前核对组件参数与数据格式。分发原素材时保留包内的 THIRD-PARTY-NOTICES.txt。

## 数据图表

| 用户判断与迁移规则 | React 示例及定位 |
|---|---|
| **ROI 仪表** · 投入能否回本？收入 ÷ 成本。原样品固定 0–200%，100% 在弧顶。成本为零或未提供时说明原因；超量程保留完整读数并标出溢出。新指标另定单位与阈值。 | Growth · `ReturnDial`<br>`#components/roi-dial`<br>`.gx-instrument` |
| **阶段点阵** · 各阶段各有多少？切换仅聚焦一个阶段，余项仍可见。阶段快照不等于同批人转化率。 | Customer · `StageDigits`<br>`#components/stage-digits`<br>`.cs-stage-chart` |
| **渠道收入构成** · 同期总额由哪些部分组成？部分必须可相加，切换聚焦时保留总量语境。全零时列金额并收起占比；明细另有范围时标出日期。 | Growth · `ChannelRevenue`<br>`#components/channel-share`<br>`.gx-stack · .gx-channel-list` |
| **渠道损益条** · 哪些项目贡献了利润或亏损？各行共享零线和比例尺，负值向左并带负号。利润为零不能推导 ROI 缺失，ROI 按自己的分母计算。 | Growth · `ChannelMargin`<br>`#components/channel-margin`<br>`.gx-profit-row · .gx-diverge` |
| **回款分段条** · 已收占哪笔总额？切换签约或开票基数，一起更新总额、待收与比例。手势预览仅改表情。迁移到结算先核实款项能否相抵、有无超收。 | Customer · `CollectionRatio`<br>`#components/collection-ratio`<br>`.cs-cash · .cs-percent-track` |
| **客户集中度** · 总额集中在哪些对象？定义前 N 与其余的互斥范围，按未舍入金额画宽度，显示标签再舍入。未收齐明细时标出覆盖范围。 | Customer · `CustomerConcentration`<br>`#components/customer-concentration`<br>`.cs-concentration-bar · .cs-group-detail` |
| **BD 业绩排名** · 同组对象的金额谁高？同币种、周期与范围内用最大正值定满宽，零值仍显示金额；全零全为空轨，未报单列为缺失。含负值时改用共同零线。 | Customer · `BDRanking`<br>`#components/bd-performance`<br>`.cs-team · .cs-person-track` |

## 筛选控件

| 用户判断与迁移规则 | React 示例及定位 |
|---|---|
| **周期单选** · 几个常用周期中选哪个？单选，仅一项生效。独立控件与抽屉中的草稿需对应各自的生效时机。 | Growth · `PeriodOptions`<br>`#components/period-options`<br>`.gx-filter-periods` |
| **审批组合筛选** · 在某队列中筛哪些类型？类型可多选、队列单选，可预告匹配数；关闭丢弃草稿，应用后刷新。 | Decisions · `ApprovalFilter`<br>`#components/approval-filter`<br>`.dc-filter-form` |

## 弹窗与表单

| 用户判断与迁移规则 | React 示例及定位 |
|---|---|
| **看板筛选面板** · 按时间与渠道限定分析？常用周期优先，自定义范围检查起止顺序。提交后摘要与明细使用同一范围。 | Growth · `GrowthFilterDemo`<br>`#components/growth-filter`<br>`.gx-filter-form` |
| **周期与币种面板** · 要查看哪个周期和币种？展示起止日期和换算依据，采用业务提供的汇率或分币种展示。 | Customer · `CustomerFilterDemo`<br>`#components/customer-filter`<br>`.cx-sheet-filter .cx-filter-form` |
| **驳回原因表单** · 为什么退回这条记录？确认目标、填写或组合原因、就地校验，再提交。失败保留所填原因；成功回执以后更新队列。 | Decisions · `RejectionDemo`<br>`#components/decision-rejection`<br>`.dc-reject-sheet` |

## 导航与列表

| 用户判断与迁移规则 | React 示例及定位 |
|---|---|
| **工作台入口网格** · 该从哪个模块开始？原业务首区三列，增长及内部项目四列；保留业务分组、双语名和整格热区，新入口连接真实目的地。 | Workbench · `WorkbenchGroup`<br>`#components/workbench-grid`<br>`.wb-group .wb-entry` |
| **审批队列胶囊** · 我要进入哪个工作范围？等高、固定位置的胶囊显示数量和当前项。区分待我处理、抄送等权限。 | Decisions · `ApprovalQueues`<br>`#components/approval-queues`<br>`.dc-scope-rail` |
| **审批票券与列表** · 逐项决定还是连续扫读？卡片与列表共享队列及记录身份。浏览、翻页、打开详情与提交决定采用独立交互。 | Decisions · `ApprovalDeck`<br>`#components/approval-deck`<br>`.dc-deck` |
| **项目阶段名录** · 这个阶段有哪些记录？列出已显示数与范围总数，详情用稳定记录标识返回。空列表给出当前范围及清除筛选入口。 | Customer · `ProjectList`<br>`#components/project-directory`<br>`.cr-dark .cr-stages / .cr-project` |

## 从展示组件接到业务数据

- **可传数据的图表**。在 DataComponents.jsx 查各导出的参数及默认数组。ChannelRevenue 与 ChannelMargin 用 `items`，CollectionRatio 用 `bases`，BDRanking 用 `people`，CustomerConcentration 用 `groups`。保留货币、单位、精度及字段的可空性。换业务时检查源码里固定的币种格式、文案、详情快照与角色，不要只替换最上层的数字。
- **筛选、表单及列表**。GrowthFilter 接 `state / range / onApply / onClose`。CustomerFilterSheet 接 `value / rate / onApply / onClose`。RejectionForm 接 `item / onConfirm / onCancel`。QueueSelector 接 `queues / selected / onChange`。ApprovalDeck 接 `initialQueues`，ProjectList 接 `projects / stages`。本地结果需接业务回执、权限和刷新逻辑后才能用作真实审批。查询匹配数仅在有同口径数据时显示。
- **固定示例**。ReturnDial、StageDigits、PeriodOptions、ApprovalFilter、WorkbenchGroup 的展示导出均无入参。迁移时提取当前值、枚举、回调或目标路由。GrowthFilterDemo、CustomerFilterDemo 和 RejectionDemo 用于展示完整交互；真实界面优先组合上一项的表单组件。
- **样式与图片**。从源包的 style.css 和对应组件 CSS 查找样式。票券复用了驳回表单，需一并加载 overlayComponents.css。artwork.js 负责素材路径。入口的胶囊图与双语字标分开缩放，共用点击区域。没有该业务的原图时先用文字入口，避免把旧业务身份套给新模块。
