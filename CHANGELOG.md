# Changelog

## 1.6.1 — 2026-12-26

- Count the full expense in personal spending and applicable budgets when the share contains only whitespace. Explicit zero still counts as zero. Invalid share types such as booleans and arrays now stop the report.
- Stop CSV import and name the duplicate header before reading any rows. Previously the last column with that name could silently replace an earlier amount or other value.
- 分摊比例只含空白字符时，个人支出和适用的预算按全额计算。明确填 0 仍按零计算。填写布尔值、数组等无效类型时会停止生成报表。
- CSV 表头重名时，导入会在读取数据行前停止并提示重复的列名。此前同名的最后一列可能覆盖前面的金额或其他值。

## 1.6.0 — 2026-10-27

- Show today’s allowance change from yesterday’s opening allowance under the current settings, as an amount and percentage.
- Replace the category table with an interactive pie chart. Exclude unclassified categories from reference shares and rescale the rest; their spending still counts. Preserve saved manual shares when only other settings change.
- Support user-confirmed pending purchases in personal spending and budgets while excluding them from bank cash movement. Label them in details and require evidence before replacing them with posted records.
- 显示今日可花额度相比昨天起始额度的金额与百分比变化，两者都按当前设置计算。
- 类别表改为可打开明细的饼图。未分类项目不参与参考比例，其余类别重新分满100%，实际花费仍计入；只修改其他设置时保留原手动比例。
- 已由用户确认的待入账消费计入个人花费和预算，银行现金流暂不计入。明细标出待入账状态，正式入账后须凭明确证据替换，避免重复。

## 1.5.0 — 2026-10-25

- Add optional daily allowance, calendar-month budgeting, historical or manual category shares, and settings editing. Existing refund and personal-share rules apply; incomplete coverage blocks a current allowance.
- Standalone settings remain in page memory. Cross-device persistence requires separately authorized private hosting, authenticated same-origin APIs and private storage. The optional adapter is provided separately in the repository.
- 新增可选每日可花额度、自然月预算、历史或手动类别比例，以及设置编辑。沿用退款和个人分摊口径，资料覆盖不足时不显示可用的今日额度。
- 独立报表设置只在当前页面内存生效；跨设备保存需单独授权私密托管、登录保护、同源API和私密存储。可选适配器单独放在仓库示例中。

## 1.4.1 — 2026-10-23

- On phones up to 700px wide, display two proportional half-scale ring/metric cards per row with 12px gaps; keep timelines and details full-width. Compensate drag positions and move transitions for card zoom. Desktop layout and accounting are unchanged.
- 手机宽度700px及以下时，圆环卡和金额卡按一半比例双列显示，间距12px；趋势图和明细保持整行。补偿缩放后的拖拽坐标和位移动画，桌面布局及核算口径不变。

## 1.4.0 — 2026-10-23

- Keep cards visible while rings, center totals and identity-matched list amounts transition continuously. Stagger list entries; refine dialogs, disclosures, menus and tooltips with reduced-motion support.
- Add optional merchantDisplayNames for display and search only. Preserve original merchants, descriptions, grouping and accounting.
- 卡片保持可见，圆环、中心总额和按身份对应的列表金额连续过渡；列表依次渐显，完善弹窗、折叠项、菜单及提示，支持减少动态效果。
- 增加可选 merchantDisplayNames，仅用于简称展示与搜索；保留原商户、描述、分组及核算。

## 1.3.0 — 2026-10-22

- Add searchable, filterable and sortable transaction details with filtered totals.
- Add area/bar trends, a coverage-aware date picker and consistent, interruptible transitions.
- Allow cards to be reordered across sections within each view, with keyboard support and local layout persistence.
- Keep everyday merchant cards; place secondary tables and notes inside collapsed More information. Render collapsed details only when opened.
- Ask users to clarify ambiguous transactions before completing affected charts; reuse confirmed answers.
- Keep the accounting engine unchanged and preserve the bundled EasyUI MIT notice.

- 明细支持搜索、分类与账户筛选、排序及筛选合计。
- 增加面积／柱状趋势图、按资料覆盖范围选择日期的弹出控件，以及一致、可中断的切换动效。
- 同一视图的卡片可跨区域重排，支持键盘操作并在本地保存布局。
- 保留日常商户卡片，将附加表格与说明收入默认折叠的“更多信息”；明细展开时才生成。
- 不明确的交易先向用户确认，再完成受影响的图表；复用已有回答。
- 核算引擎不变，保留内置 EasyUI MIT 声明。

## 1.2.1 — 2026-10-21

- Publish registry packages from the release ZIP allowlist to exclude Python test caches. Report behavior is unchanged from 1.2.0.
- 注册表改用发布 ZIP 的文件白名单，排除 Python 测试缓存。报表功能与 1.2.0 相同。

## 1.2.0 — 2026-10-21

- Show six legend rows per ring card, with internal scrolling and edge fades.
- Add direct view buttons, rounded row feedback, accessible chart tooltips and labeled, horizontally scrollable bars.
- Handle preview requests concurrently and close idle connections after ten seconds.
- Keep accounting calculations unchanged.

- 圆环卡片显示最多六行，超出部分内部滚动，边缘渐隐。
- 增加直接切换视图的按钮、圆角悬停反馈、支持键盘的图表提示，以及带金额标注和横向滚动的柱状图。
- 预览服务并发处理请求，十秒后关闭空闲连接。
- 核算口径不变。

## 1.1.0

- Restore the circular report layout, dark theme, title-adjacent view selector, merchant breakdown rings and original view hierarchy.
- Preserve this maintained template in the skill instructions.
- Add optional confirmed income/loan classifications and merchant grouping fields.

- 还原圆环报表、深色主题、标题旁的视图选择、商户细分圆环及各视图原有层级。
- 在 Skill 中明确保留这套维护中的模板。
- 增加可选的已确认收入／借款分类及商户归组字段。

## 1.0.0 — 2026-10-20

- Initial Agent Skill and local interactive finance report.
- English and Simplified Chinese interfaces; overview, spending, income and transfer views across daily, weekly, monthly and yearly periods.
- Normalized JSON/CSV input, transaction drill-down, confirmed personal shares, full refunds and transfer settlements.
- Memory-first loopback delivery and explicitly requested local HTML export.
- Fictional demo data, equivalent bilingual documentation and an explicit public-version checker.
- Python standard-library runtime, no report telemetry, remote assets or automatic update requests.
