# 九份原型 → 当前 App：逐项对照与取舍

核对日期：2026-10-28。本轮基线是 `待合并` 的九份 HTML DOM/JavaScript 流程与当前 Swift 源码；根目录 `die-workbench.html` 仅作旧聚合版补充，不覆盖九份源页。此前 fresh 三板批次按首轮与复测分别记录：32项数据通过；20项UI首轮17项通过、3个case失败（6条断言），平面底栏改为实际布局占位后3个case全部复测通过；另3项视觉流程通过但与已有测试重叠，不累计为23项。9张实际页面截图已由主审目视核对；不是最新全量一次通过，也不表示全部48项无差异。既有构建、测试与截图证据见 [README](README.md)，体验路线见 [REVIEW](REVIEW.md)。**已存在业务字段，不等于已还原原型交互；标题叫“时间线”，也不等于已经实现可视时间线。**

2026-10-28 后续 PDF/ZIP 批次：附件保存/预览、ZIP导出和合并恢复已实现；42项数据测试及6个不同相关UI分批通过，含实际Files导出/选包恢复、PDF保存后在空白会话导入。真实覆盖边界与证据见 [README 当前批次](README.md#pdf-原件与-zip-备份2026-10-28)，不是全量UI或48项原型全部通过。下表已更新相关能力，不把 PDF 保存当作 OCR，也不把 ZIP 当作加密。

对照初稿之后，用户已批准 fresh 三板实施；下表按 2026-10-28 第二批源码更新已落地能力，本批实际页面已可review。暖白＋绿蓝的清爽样图仍是概念参考，不是当前运行截图；旧奶油杏、纸纹、干花风格样图也不代表产品已接入。以下“当前”只描述源码中实际存在的行为，不使用 DESIGN 的目标或样图补齐缺项。

## 读表方式

- **已对齐**：本条核心行为存在，仍可能有样式差异，不表示整页验收完成。
- **部分**：已有一部分字段/流程，仍缺原型行为、层级或交互表达。
- **未实现**：没有对应真实能力；原型本身为演示时也明确指出。
- **后续授权扩展**：原型之外已获授权的能力；在“当前”明确区分已做与规划。
- **需确认有意调整**：与原型不同，需要评审是否保留；已决定的中性医学口径不重新开放为临床评分。

建议列直接回答“是否保留”：保留真实业务、修复缺口、保留有意调整，或仅在样图阶段比较。引用使用下方来源编号＋函数/组件名，可在对应文件定位；编号不是完成度分数。已与实现侧 Sol 的独立只读核查交叉对照，重点复核微病历、完整治疗记录、就诊卡字段、内嵌图表/OCR与引导跳过；这仍是源码核对，不代替运行时验收。

## A. 首页与导航（01–05）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 01 | 各原型导航不统一，多数首页/打卡/治疗/我的，就诊文件另有就诊 | 四入口：首页/打卡/就诊/我的；已改实际占位的平面底栏，治疗从首页管理进入 | 需确认有意调整 | **保留已采用整合**；样图保持同一导航，不再各画一套 | H/T/V 的 tabbar；A `AppTab` |
| 02 | 周状态→温馨提示→今日记录→当前治疗→疼痛趋势 | 新增手绘迎宾，周状态、今日记录、治疗、趋势都有；没有原型独立动态提示卡 | 部分 | 保留主要顺序和角色；是否加非医学提示卡单独评审，不照搬风险提示引擎 | H `renderTipEngine/updateHomeUI`；HOME `body` |
| 03 | 周日期可点开对应日，查看日历 | 周日期打开当天条目，日历入口进入跨月页面 | 已对齐 | 保留；空白日继续明确无记录 | H `renderWeekDays/openCalendarAndSelect`；HOME `weekCard/DayRecordsView` |
| 04 | 今日卡按已保存切换，速记同步疼痛 | 区分无记录、仅片段、完整打卡；只有完整打卡显示 complete 动作 | 后续授权扩展 | 保留更准确的状态，不把仅速记算完成；样图不能无条件展示成功 | H `updateHomeUI/saveQuickPain`；HOME `checkInCard/QuickPainEditor` |
| 05 | 当前方案名、用药天数、注射进度与疼痛图，图点可查看浮层 | 读真实方案、实际服药/注射；首页疼痛图取最新明确值，详细页 7/30 天；PainChart 未实现图点浮层 | 部分 | 保留数据源，补图点反馈；原型固定药名/示例数字不作为正式默认值 | H `renderPlans/drawChart`；HOME `treatmentCard/trendCard/PainChart` |

## B. 日历与趋势（06–10）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 06 | 完整年月、跨月跨年、点日看详情 | 月历、回今天、日期详情，业务条目可进入原记录 | 已对齐 | 保留；不要把旧按日号演示数据带入正式查询 | C `changeMonth/renderCalendar/selectDate`；CAL `HealthCalendarView` |
| 07 | 顶部固定近7天打卡/异常天数/异常次数，换月不改范围 | 固定近7天记录天数/不适天数/记录项次数，含局部记录，按日期去重 | 需确认有意调整 | **保留已确定的中性命名**；“记录天数”不改成完整打卡天数 | C `calculateStats`；CAL 摘要；DATA `recordDays/discomfortDays/recordItemTotal` |
| 08 | 疼痛、疲劳、异常出血、其他不适、未服均可进入异常计数 | 当天曾疼痛>0计1；疲劳和同名症状去重；未服/遵医嘱停药不计不适，未知不当零症状 | 需确认有意调整 | 保留已确定口径，不复刻“高危/异常评分”；计项和最新疼痛可不同需解释 | C `getAbnormalScore`；DATA `recordItemCount` |
| 09 | 7/30天异常折线，点图中数据点看浮层 | 7/30天记录项**柱状图**，下方每日条目进入详情；未实现原型折线点选浮层 | 部分 | 保留中性指标；样图比较柱图或折线，补明确点选反馈，不能说已还原折线 | C `renderTrend/showTrendPopup`；CAL `RecordItemTrendView` |
| 10 | 日历主要查看打卡 | 增加治疗、注射、就诊、检查类型筛选和对应详情；检查条目可进入报告详情查看其 PDF | 后续授权扩展 | 保留跨业务统一查阅；PDF 原件与 OCR 区分 | C `renderDayDetail`；CAL `HealthCalendarView` |

## C. 当天打卡与反馈（11–21）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 11 | 打卡直接表单；五组顺序、前三组展开、后两组折叠 | 直接当天嵌入编辑器；五组顺序及初始展开一致，文字已填/未填 | 已对齐 | 保留；丰富“待确认”状态而不只两态可作为样图细化 | D `acc-* / toggleAcc/updateBadges`；J `JournalView`；F `expanded/group` |
| 12 | 月经、出血性质、经量、血块使用标签，来了条件展开 | 月经、出血性质、经量、血块已改标签；兼容“其他出血记录”仍为Picker，可能与出血性质重复 | 部分 | 保留新标签和旧数据；两套出血入口整合仍待取舍，不能丢历史 | D `setPeriod/setBleedType`；F 经期分组 |
| 13 | 疼痛和疲劳 0–10 滑杆，旁有程度文字 | 疼痛/疲劳已改0–10滑杆，显示明确未记录、记录0分/清除；滑块默认显示位置不自动写入0 | 已对齐 | 本批控件已落地；继续保留nil与0区别，实际打卡截图已审，仍保留逐像素差异 | D `onPainInput/onFatigueInput`；F 今日状态 |
| 14 | 疼痛频率标签、症状细节展开；疲劳在细节内，止痛药勾选 | 频率和止痛药已改可清除标签；症状细节仍可展开，疲劳仍放在细节外 | 部分 | 保留未记录三态；是否把疲劳折入细节仍待评审，未宣称布局逐像素一致 | D `deep-pain/chk-painkiller`；F 今日状态 |
| 15 | 症状细节与其他不适独立多选，可新增标签 | 两组独立数组＋自定义，标签现按原型预设顺序去重、自定义随后；旧症状保留 | 已对齐 | 保留独立字段和稳定顺序；旧症状在核对及已存摘要全部可查 | D `symptom-detail-chips/other-discomfort-chips`；F `chips/customField` |
| 16 | 核心用药写死地诺孕素，选择已服/未服 | 按日期带出适用口服方案；有主方案时要求填写主方案，无口服可保存 | 需确认有意调整 | 保留真实方案驱动，不恢复固定药名或强迫无方案用户填写 | D `saveToday`；E `syncMedications/persist` |
| 17 | 未服选原因/备注，确认后回显与修改；备注可作为保存依据 | 预设原因、自定义、确认/修改及备注复制保留；确认后已变为只读回显＋修改按钮 | 已对齐 | 保留新阅读态；原型自动备注兜底与当前手动复制仍是明确路径差异 | D `confirmReason/editReason/saveToday`；F 核心用药；E 校验 |
| 18 | 辅助用药预设/自定义标签；其他记录带备注和“＋”附件占位 | 标签与自由文本均有；备注可保存；打卡附件未实现 | 部分 | 保留药标签和旧文本；附件先明确范围，原型占位不能称上传已完成 | D `aux-med-chips/acc-other`；F 辅助与其他记录 |
| 19 | 痛≥8或大出血触发风险二次确认；其他直接保存 | 所有记录统一自绘保存前摘要核对，标日期与“尚未保存”；失败/校验错误在核对页可见，无医学阈值 | 需确认有意调整 | 保留已批准的通用核对及去阈值调整；已不使用原系统confirmationDialog展示核对 | D `saveToday/confirmHighRiskSave`；E `reviewSummary/save` |
| 20 | `executeSave` 改按钮、toast，延时回首页；“今日记录微病历”由 `openHistoryCalendar` 另行打开，并非保存自动弹出 | 单一sheet内先核对，持久化成功后切为DailyMicroRecordView；读store已存完整记录及片段，支持继续修改/回首页；日历及当天详情可另开 | 后续授权扩展 | 获准的保存后组合体验已接入，非原型自动弹微病历复刻；保存链路及相关复测已通过；实际微病历截图已审，非全48项通过 | D `executeSave/openHistoryCalendar`；E `persist/reviewSheet`；J `DailyMicroRecordView`；CAL/HOME 日详情 |
| 21 | 速记改当天疼痛并提示补用药；单日演示为主 | 独立片段保留、当天最新明确疼痛回填；其他字段不覆盖；未保存草稿保护及跨日日期提示 | 后续授权扩展 | 保留历史与草稿规则，重做控件时重点回归；不只追求原型单对象模型 | D `saveQuickPain`；HOME `QuickPainEditor`；E `syncPain`；DATA `painEntry` |

## D. 治疗方案（22–28）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 22 | 当前治疗主方案突出、辅助卡较轻，各类型有不同内容 | 主辅分组及标记保留，主方案白卡/较大标题，辅助方案浅底/较轻标题，直接用药及注射入口保留 | 部分 | 层级样式已落地；治疗实屏已审，不宣称逐像素还原 | T `renderTreatList`；TREAT `planCard` |
| 23 | 治疗记录对全部阶段按开始日期绘制连接线节点，当前带进行中 | 治疗经过已含当前与已结束阶段，按起始日倒序绘节点/线段并标进行中；未来独立分组 | 已对齐 | 当前阶段缺口已补，本批定向测试覆盖；时间线实屏已审，仍可由用户继续评审日期可读性 | T `renderHistory`；TREAT `displayed/body` |
| 24 | 分类快捷方案名：地诺孕素等口服、注射、宫内系统、手术及其他；选择名称自动带类型 | 已新增按类别的常用方案名标签，选择填名称与类型，自定义名称保留；有注射事件时跨类快捷项禁用；病症模板独立保留 | 已对齐 | 保留录入而非推荐文案，不自动选择药物；本批定向测试覆盖快捷名回填 | T `stDrug/onDrugChange`；TREAT `PlanEditor/applyTemplate` |
| 25 | 阶段起止、目标备注、设主方案；同名重叠阻止 | 字段齐；主方案互斥；日期归一化后重叠阻止，编辑排除自身，取消不保存 | 已对齐 | 保留；更换视觉不改历史快照与冲突规则 | T `saveStage/isTimeOverlap`；TREAT `save` |
| 26 | 注射选28/90天和计划针数 | 已增加28/90天快捷项并保留可调周期及计划针数，默认值可修改 | 已对齐 | 保留快捷和自填，不把默认周期当医嘱；范围仍宽于原型，属记录能力 | T `stCycleDays/stPlan`；TREAT 注射计划 |
| 27 | 直接记录注射、进度/历史，校验未来/起始/数量，偏离周期3天核对 | 独立注射编辑入口、已发生事件与进度；同日重复及范围校验、3天日期核对 | 已对齐 | 保留日期核对，不用医学危险语气；主辅卡改版保留直接入口 | T 注射表单/保存函数；TREAT `InjectionRecordEditor` |
| 28 | 删除阶段确认，注射记录连带删除 | 明确确认方案和注射一起删除；历史每日服药快照保留 | 已对齐 | 保留关联说明，不为简化弹窗移除关键内容 | T `askDelete`；TREAT 删除 confirmationDialog |

## E. 就诊与问题（29–32）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 29 | 就诊记录/问题清单/检查档案三个顶层标签 | 三标签直接显示内容，已用自绘文字/下划线选中态替代系统segmented Picker | 已对齐 | 保留功能导航；实际就诊截图已审，分批回归结果见页首 | V `switchTab`；CARE `section/body` |
| 30 | 就诊记录卡及新增/详情/编辑，日期、类型、医院、医生、要点 | 既往卡已显示日期/类型/医院/医生/要点摘要，可入详情；过去优先、未来独立，新增入口改为右上紧凑按钮 | 已对齐 | 原型关键列表信息已补；实际就诊截图已审；未来高亮安排可点，重复展示已移除 | V `renderVisitList`（511–527）/`saveVisit`；CARE `visitContent`；E `VisitEditor`；REM 详情 |
| 31 | 问题按待问/已问分组，正文编辑、勾选、确认删除 | 行为存在，待问按优先级再时间、已问时间倒序 | 已对齐 | 保留；不退回仅列表无编辑 | Q `renderQList/toggleQ/openEditModal`；QUEST `items/body` |
| 32 | 分类、日期、医院、优先级；浮动新增入口 | 字段齐；分类/优先级已改 ChoiceChip，日期等仍为原生控件；新增为顶部按钮，非原型浮动加号 | 部分 | 新增入口可以保留顶部，需在样图明确选择；不把控件风格当缺业务 | Q `openAddModal/saveQuestion`；QUEST `QuestionEditor` |

## F. 检查档案（33–40）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 33 | 搜索、类型标签、全部/近3月/近6月/今年、结果数 | 时间筛选改标签，类别改项目筛选Menu；结果数和事件搜索保留；近3/6月为滚动日期而非原型月份差 | 部分 | 时间筛选样式已落地，保留查询差异说明；类别仍菜单，未声称完全复刻原型标签 | X `renderRecords/setCategory/setTimeFilter`；REPORT `filtered/categories` |
| 34 | 报告卡、详情、编辑删除，医院科室与结论 | 字段、详情及删除有；列表显示项目/结果/图片数量，源码已支持首张报告图48×48缩略图；本轮demo无图，尚未取得含图列表实屏验证 | 部分 | 缩略图已有源码实现，补含图列表实屏验证后再评价布局；保留点击原图能力 | X `renderRecords/showCheckDetail`；REPORT `ReportsView/ReportDetailView` |
| 35 | 指标/检查事件分组选择，自定义标签可管理 | 多项目 JSON 模板＋指标快照；事件可无指标独立保存；自定义事件可复用/删除 | 后续授权扩展 | 保留增强，不退回原型单标签字段结构；无需复制原型数据模型 | X `renderFormChips/confirmAddTag/saveCheck`；REPORT `ReportEditor`；EXAM 模型 |
| 36 | 自定义指标标签保存使用 | 可保存、编辑、删除自定义项目模板；名称/指标唯一性校验，单位与快照保留 | 后续授权扩展 | 保留；模板变更不回写旧报告 | X `confirmAddTag/deleteCustomTagById`；PICK 自定义模板 |
| 37 | 档案页按类别直接绘趋势，点图看日期值/明细；不足两条提示 | 独立多报告趋势页；同项目/指标/单位/病灶分组，点选回报告，支持单点、折线/散点；趋势时间有近1年，非列表“今年” | 需确认有意调整 | 保留严谨分组；评审要不要在列表嵌简图、是否统一时间选项，不能说原型内嵌图已还原 | X `renderChart`；REPORT `ReportTrendsView`；TREND 分组查询 |
| 38 | 硬编码参考线、异常色及治疗有效等文案 | 不硬编码参考线/医学结论；数值才入图，原始文字结果保留 | 需确认有意调整 | 保留不诊断口径；报告参考区间结构化展示不在此条冒充已完成 | X `METRIC_CONFIG/renderChart`；EXAM `ExamMetric`；TREND |
| 39 | 相册图多选、压缩、缩略图、查看/移除 | PhotosPicker 最多8张，校验单图大小/像素，原图本地保存/预览/移除；非同样压缩算法 | 已对齐 | 保留真实原图与容量说明；另已接入文件选择器 PDF（8份/20 MiB/200页）、原件预览/移除，非 OCR；相机直接拍摄仍未做 | X `pickImg/renderImgs/previewImg`；REPORT 图片流程 |
| 40 | “AI智能识别”函数延迟后填入固定激素数据，**是假识别** | 没有真实 OCR，也不显示模拟成功；PDF 附件导入/预览已接入，文本/指标提取仍无 | 未实现 | 不照搬假识别；本轮样图可省略入口，或明确后续，不能画成已识别成功 | X `simulateOCR`；REPORT `ReportEditor` |

## G. 首次引导、我的与数据（41–48）

| 编号 | 原型行为 | 当前真实实现 | 状态 | 差异处理建议／是否保留 | 引用 |
| --- | --- | --- | --- | --- | --- |
| 41 | 使用说明欢迎＋昵称头像＋状态＋疾病＋年月；欢迎先说明本地存储与非诊断，昵称下一步必填 | 六步加入伙伴与模板；欢迎强调陪伴/本机，无原型完整使用说明块；昵称可空，状态/疾病/年月分开 | 后续授权扩展 | 保留伙伴/模板与低负担填写；补简短使用说明，不要求恢复必填昵称 | O `nextStep/checkStep1Valid`；PERSON `welcomeFlow` |
| 42 | 顶部“跳过”调用 `skipOnboarding` 结束全部；疾病页“不清楚，跳过”仅清空本步并前进 | “跳过这一步”仅增加 step，**不会清空当前已选草稿**；最后跳过模板仍保存当前模板草稿 | 需确认有意调整 | 已决定逐步跳过应保留；评审“跳过”应保留已填还是清空，最后按钮可改“暂不调整并完成”避免误导 | O `skipOnboarding/nextStep`；PERSON 底部跳过按钮/save |
| 43 | 原型我的首屏为小资料卡→两条提醒→关于；统计在个人档案二级页 | 首屏大头像/主题选择＋右侧rest＋隐私大卡＋数量卡＋统计＋日历/提醒/备份/关于，显著更长 | 部分 | **优先评审信息架构**：保留已授权头像/休息图；统计、隐私说明可下沉，恢复常用设置可见性 | M 首屏DOM/个人档案；PROFILE `body/profileHeader` |
| 44 | 档案分项弹层改昵称、头像、状态、疾病、年月 | 单个 Form 集中编辑，资料同源；状态选项从“观察随访中/疑似”改为“检查中/尚未确诊”；年月兼容旧日期，未来年月拒绝，改状态不清空旧年月 | 部分 | 保留同源/兼容；评审集中编辑或分项及状态词是否需恢复/映射，勿删除历史年月 | M `saveStatus/saveDiagnoseMonth`；PERSON `healthFields/save` |
| 45 | 连续记录/本月无痛/连续用药为示例固定数 | 真实计算：连续完整打卡排除速记，无痛需当天全明确值为0，连续用药针对当前口服主方案 | 需确认有意调整 | 保留真实口径与说明，页面位置可调整；未记不算正常 | M 档案ach指标；DATA `consecutiveDays/thisMonthPainFreeDays/primaryOralMedicationStreak` |
| 46 | 两个提醒弹层仅保存配置，明确系统通知后续 | 合并提醒设置页，正式模式授权调度，示例/测试不发通知；增加就诊提醒及休息图 | 后续授权扩展 | 保留实际能力和模式边界；样图不把demo禁用当功能缺失 | M `saveCheckinRemind/saveMedRemind`；REM `RemindersView` |
| 47 | 免责声明弹层、固定版本，未提供完整备份流程 | 真实版本号与免责声明；ZIP v1含业务JSON v5、CSV、原件/清单，兼容旧JSON v1–v4；主题/关闭中提醒时间显式可选恢复，本机已开启提醒保留，仍明文/无云同步 | 后续授权扩展 | 保留整包校验与本机记录优先；CSV不用于恢复，单独data.json不含原件；不能将ZIP或SHA-256说成加密/来源认证 | M `openDisclaimerModal`；PROFILE；RESTORE |
| 48 | 原型emoji与粉色，无三动物五动作/原彩头像或完整review种子 | 三动物各五动作、原彩head、爪图标和review示例保留；fresh暖白薄绿/蓝底已入代码，狗accent改小面积暖珊瑚；样图仍非实屏 | 后续授权扩展 | 保留精细角色资源；本批实际截图已归档，未以概念图替代实际截图或全量验收 | M/O头像；APP/PROFILE；THEME；[资源说明](DIEHealth/Assets.xcassets/README.md) |

## 本批实际页面截图

运行截图：[首页](artwork/implementation-review-2026-10-28/00-home.png)、[打卡](artwork/implementation-review-2026-10-28/01-checkin.png)、[就诊](artwork/implementation-review-2026-10-28/02-visits.png)、[问题](artwork/implementation-review-2026-10-28/03-questions.png)、[检查](artwork/implementation-review-2026-10-28/04-reports.png)、[治疗](artwork/implementation-review-2026-10-28/05-treatment.png)、[时间线](artwork/implementation-review-2026-10-28/06-timeline.png)、[方案编辑转场半屏](artwork/implementation-review-2026-10-28/07-plan-editor.png)、[已存微病历](artwork/implementation-review-2026-10-28/08-saved-record.png)。这9张已由主审目视核对；方案编辑图不覆盖全表单，也不覆盖后续新增PDF/ZIP交互。本批不重排我的首屏；真实OCR仍未实现。

## 本轮清爽方向概念样图

- [打卡：滑杆、标签与微病历](artwork/review-mockups-fresh/01-checkin.png)
- [就诊：三标签、筛选与记录卡](artwork/review-mockups-fresh/02-care.png)
- [治疗：主辅方案、含当前阶段的时间线与快捷选择](artwork/review-mockups-fresh/03-treatment.png)

这三张是暖白＋绿蓝方向的概念图，已获准作为本批实施参考，**仍不是当前 App 截图，也未覆盖全部 48 条**。动物和文字仅作概念占位，落地沿用已有精细角色资源并核对实际文案。微病历图表现获准新增的保存后摘要组合体验，源码接入状态见第20条，不能视为原型自动弹出行为；治疗时间线含当前阶段，代码已补齐第23条所列业务缺口。

生成提示词归档：[prompts.json](artwork/review-mockups-fresh/prompts.json)、[treatment-edit.json](artwork/review-mockups-fresh/treatment-edit.json)。

## 建议先评审的取舍

**P1：最终实屏仍须逐项核对的五件事。** 13/14 滑杆与标签的可用状态；19/20 保存前核对与保存后微病历各做什么；22/23/24 主辅层级、含当前阶段的完整治疗时间线及快捷方案名称；29/30/33 就诊三标签、卡片与筛选的清爽表达；43 我的首屏本轮保持结构，仅跟随背景色与既有rest/头像，不擅自下沉重排。其中滑杆、两阶段微病历、含当前时间线、快捷名称及就诊卡字段已入源码；分批测试与9张实屏已取得，仍不能宣称48项全部对齐。

**P2：连带但不要遗漏。** 12 两套出血字段如何兼容显示，15 标签顺序，17 未服确认后的阅读态，26 注射周期快捷项，37 档案内嵌趋势与独立趋势入口的取舍，42 跳过是否保留当前选择。先在原型中明确，再决定代码变更。

**保留既定规则，不在视觉回合倒退。** 中性统计、未知不补零、停药不判异常、历史片段保留、真实保存才显示完成、同名阶段日期重叠阻止、报告单位/病灶隔离、真实备份与通知边界，以及已授权三动物资源、多项目模板。

**明确后续，不凑作本轮完成度。** 40 真正 OCR、报告参考区间结构化核对、自动生成 PDF 复诊摘要、加密/云备份和身体对照仍需另行实现/验证；PDF 附件与 ZIP 原件备份按当前批次单独核验。原型的模拟识别或固定医学阈值不是可复制的真实能力。

## 引用索引

以下是直接核对的源文件；表内函数/组件名称用于定位实际流程，独立新版问题和检查优先于就诊整合文件中的旧副本。

| 代号 | 文件 |
| --- | --- |
| H | [首页及二级页](../待合并/首页/首页+二级页面---v2.html) |
| C | [独立日历与趋势](../待合并/首页/二级页面/二级页面-v2.html) |
| T | [治疗方案原型](../待合并/首页/方案编辑/方案编辑.html) |
| D | [打卡原型v3](../待合并/打卡/打卡-v3.html) |
| V | [就诊记录原型](../待合并/就诊合并/就诊记录tab1/tab1-就诊记录-v2.html) |
| Q | [问题清单原型v3](../待合并/就诊合并/问题清单tab2/tab2-问题清单v3.html) |
| X | [检查档案原型v2](../待合并/就诊合并/检查档案tab3/tab3-档案v2.html) |
| O | [首次引导原型](../待合并/我的/首次引导进入.html) |
| M | [非首次我的原型](../待合并/我的/非初次进入.html) |
| APP / A | [DIEHealthApp.swift](DIEHealth/App/DIEHealthApp.swift) |
| HOME | [HomeView.swift](DIEHealth/Features/HomeView.swift) |
| CAL | [HealthCalendarView.swift](DIEHealth/Features/HealthCalendarView.swift) |
| F | [DailyFields.swift](DIEHealth/Features/DailyFields.swift) |
| E | [Editors.swift](DIEHealth/Features/Editors.swift) |
| J | [JournalView.swift](DIEHealth/Features/JournalView.swift) |
| TREAT | [TreatmentView.swift](DIEHealth/Features/TreatmentView.swift) |
| CARE | [CareView.swift](DIEHealth/Features/CareView.swift) |
| QUEST | [QuestionList.swift](DIEHealth/Features/QuestionList.swift) |
| REPORT | [ReportsView.swift](DIEHealth/Features/ReportsView.swift) |
| PICK | [ExamTemplatePicker.swift](DIEHealth/Features/ExamTemplatePicker.swift) |
| EXAM | [ExamTemplates.swift](DIEHealth/Models/ExamTemplates.swift) |
| TREND | [ExamTrends.swift](DIEHealth/Models/ExamTrends.swift) |
| DATA | [LocalDetails.swift](DIEHealth/Models/LocalDetails.swift) |
| PERSON | [PersonalProfileView.swift](DIEHealth/Features/PersonalProfileView.swift) |
| PROFILE | [ProfileView.swift](DIEHealth/Features/ProfileView.swift) |
| REM | [RemindersView.swift](DIEHealth/Features/RemindersView.swift) |
| RESTORE | [RestoreView.swift](DIEHealth/Features/RestoreView.swift) |
| THEME | [CompanionTheme.swift](DIEHealth/Design/CompanionTheme.swift) |
