# 萌宠手绘插画与主题

2026-10-26 使用内置 image_gen 编辑原有透明 PNG，保留动物形象和水彩铅笔风格，换为三种独立配色：猫咪鼠尾草绿、兔兔晴空雾蓝、狗狗奶油杏黄。PNG 原始 alpha 保留，资源均已复制进项目。

使用位置：首次建档六步引导、首页、个人空间。配套主题定义在 `Design/CompanionTheme.swift`；设置中的陪伴伙伴切换会即时更新全应用配色。

## 最终资源与编辑提示词

### cat

资源：`companion-cat.imageset/companion.png`

Use case: precise-object-edit. Edit target: attached cat companion illustration. Preserve its adorable animal identity, entire silhouette, two paws resting, facial expression and watercolor colored-pencil hand drawn storybook style. Replace the predominantly pink decorative palette with sage green scarf and sage green floating hearts, little ivory daisies with ochre centers and sage green leaves, green pencil ground stroke. Fur remains natural cream white (dog caramel ears), brown pencil outlines, very subtle peach cheeks only. Remove all pink flowers, pink accessories and pink hearts. Clean genuinely transparent background, NO colored haze or glow outside the painted animal, no text, no UI, no frame. Entire animal fully visible, wide compact centered production app illustration.

### rabbit

资源：`companion-rabbit.imageset/companion.png`

Use case: precise-object-edit. Edit target: attached rabbit companion illustration. Preserve its adorable animal identity, entire silhouette, two paws resting, facial expression and watercolor colored-pencil hand drawn storybook style. Replace the predominantly pink decorative palette with mist blue little bow and blue floating hearts, little pale blue flowers with ochre centers, blue pencil ground stroke. Fur remains natural cream white (dog caramel ears), brown pencil outlines, very subtle peach cheeks only. Remove all pink flowers, pink accessories and pink hearts. Clean genuinely transparent background, NO colored haze or glow outside the painted animal, no text, no UI, no frame. Entire animal fully visible, wide compact centered production app illustration.

### dog

资源：`companion-dog.imageset/companion.png`

Use case: precise-object-edit. Edit target: attached dog companion illustration. Preserve its adorable animal identity, entire silhouette, two paws resting, facial expression and watercolor colored-pencil hand drawn storybook style. Replace the predominantly pink decorative palette with ochre golden yellow bandana and small golden hearts, small ivory daisies with golden centers and olive leaves, warm ochre ground stroke. Fur remains natural cream white (dog caramel ears), brown pencil outlines, very subtle peach cheeks only. Remove all pink flowers, pink accessories and pink hearts. Clean genuinely transparent background, NO colored haze or glow outside the painted animal, no text, no UI, no frame. Entire animal fully visible, wide compact centered production app illustration.


## 动作插画与动物图标扩展（2026-10-27）

保留现有三张迎宾插画及各自配色。本轮已使用内置 `image_gen` 生成并入库三张新动作插画，均为 1536 × 1024 RGBA PNG，旧迎宾资源不覆盖。实际动作如下：

| 伙伴 | 已入库资源 | 实际动作 |
| --- | --- | --- |
| 猫咪 | `companion-cat-record.imageset/companion.png` | 坐姿、鼠尾草绿围巾，拿笔在本子上记录 |
| 兔兔 | `companion-rabbit-record.imageset/companion.png` | 晴空雾蓝蝴蝶结，抱着蓝色手记挥手 |
| 狗狗 | `companion-dog-record.imageset/companion.png` | 杏色垂耳、黄色花领巾，抱着本子 |

三张保持原伙伴角色、奶油色毛发、棕色铅笔轮廓和水彩质感。源文件已入库不等于应用接入和视觉验收完成；构建、截图及测试结果按 iOS README 单独记录。精确生成参数与提示词归档如下。

| 位置 | 使用规范 |
| --- | --- |
| 首次引导欢迎、首页迎宾、个人伙伴 | 保留原迎宾形象；引导记录模板步骤可使用新增记录动作 |
| 每日打卡 | 新增记录动作，放标题附近作为小型陪伴插画；字段与保存操作保持首要层级 |
| 无身体记录的空状态 | 可使用记录动作，搭配清楚的新增记录入口；不能把既有记录或错误状态替换成插画 |
| 我的底部导航 | 使用当前伙伴的头部小图标，保留“我的”文字；其他导航保持原功能语义 |
| 伙伴选中、记录保存成功 | 使用当前伙伴的小爪作为辅助标识，同时保留选中或保存成功文字，不作健康正常标识 |

头部与爪印用原生矢量绘制，不能把大插画缩到 24 pt 冒充导航图标。猫头用三角耳和短胡须，狗头用垂耳和圆鼻，兔头用长耳；猫爪紧凑圆掌，狗爪较宽，兔用长形脚印。三套都在 20–24 pt 下检查轮廓可辨、线宽与视觉重量一致；不以颜色作为唯一差异。主色随对应伙伴主题变化。

每屏最多一处主插画，选中状态允许一处小爪；五动作扩展后的首页另允许一张小型已完成状态插画。不在每张卡片、每个表单字段上重复堆放。动物图标不替代检查、药物、删除、提醒等功能图标，也不替代错误、警告或勾选控件的语义。装饰插画对辅助阅读隐藏；可操作控件保留完整可访问名称及选中状态。图标不扩大按钮视觉噪声，点击区域仍遵循原生控件要求。

验收：切换三个伙伴后头部、爪印、动作插画和主题同步；透明边缘无白框、裁切或多余底色；打卡首屏仍可读到主要字段；空状态入口可用；保存成功与未保存/失败状态不会混淆；迎宾旧资源仍保留。实际构建、截图及测试结果以 iOS README 为准。


## 记录动作资源：原始生成参数与提示词

工具：内置 `image_gen`；三次均设置 `transparent_background: true`，各使用对应旧迎宾 `companion.png` 作为 `referenced_image_paths`，生成新动作而不覆盖原图。

### cat-record

参考图：`companion-cat.imageset/companion.png`  
产物：`companion-cat-record.imageset/companion.png`

```text
Use case: illustration-story. Create a NEW companion illustration asset for a gentle health journal app, using the attached cat as character/style reference, not an edit of the original pose. Same ivory fluffy kitten, pale ginger forehead stripes, pointy ears, warm brown pencil outlines, sage-green scarf, soft colored-pencil and watercolor children's book texture. New pose: sitting upright with a small sage-green open notebook in its lap and holding a short pencil with one front paw, looking warmly at viewer. Whole body and curled tail visible, compact centered silhouette, big readable face; only a tiny leaf beside it, no large background decorations. True transparent background, clean alpha around drawing, no backdrop, no glow or shadow rectangle. All ears/tail/paws fully within canvas with generous clear margin. No words, lettering, logo or watermark. Palette ivory/sage/soft warm brown, blush only on cheeks. Single character, not a sprite sheet. Landscape 3:2 composition, subject fills 80 percent.
```

### rabbit-record

参考图：`companion-rabbit.imageset/companion.png`  
产物：`companion-rabbit-record.imageset/companion.png`

```text
Use case: illustration-story. NEW health journal companion asset using attached rabbit as character/style reference. Same ivory fluffy bunny with long ears, blue bow by one ear, warm brown colored pencil outlines, soft watercolor/colored pencil texture. New pose: sitting gently with long oval furry feet visible, holding a small CLOSED mist-blue diary to chest with one front paw, other front paw waving encouragement. Friendly calm open eyes and smile. Diary has only a tiny embossed leaf, no lettering. Compact silhouette, whole ears/body/feet inside canvas, generous clear margin; one tiny blue flower beside bunny. True transparent background with clean alpha, no backdrop/glow/shadow rectangle. Ivory, sky mist-blue, warm brown, small blush on cheeks only. No text/logo/watermark. Single character, not a sheet. Landscape 3:2 composition, fills 80 percent, readable at small app card size.
```

### dog-record

参考图：`companion-dog.imageset/companion.png`  
产物：`companion-dog-record.imageset/companion.png`

```text
Use case: illustration-story. NEW health journal companion illustration using attached puppy as identity/style reference. Same fluffy ivory puppy with apricot floppy ears, round dark brown eyes, yellow daisy bandana, warm brown colored pencil outlines and soft watercolor texture. New pose: sitting upright, gently hugging a small cream-and-apricot closed diary with both front paws, head tilted slightly, cheerful calm expression, little curved fluffy tail and rounded feet visible. Diary has tiny daisy motif only. Single character, compact centered full-body silhouette, generous transparent margin, all ears/paws/tail inside canvas. One tiny daisy beside puppy. Truly transparent background, no glow/backdrop/rectangle/shadow field. Ivory/apricot/honey yellow/warm brown, little cheek blush. No text/logo/watermark. Landscape 3:2, fills 80 percent; readable at small app card size.
```


## 接入与验证结果（2026-10-27）

记录动作已接入打卡表单；“我的” Tab 使用 `ImageRenderer` 生成的透明空心动物头轮廓，个人页使用填色动物头，主题说明与已保存状态使用对应小爪。猫、兔、狗分别保持可辨轮廓，狗头为圆顶垂耳；原迎宾插画继续保留。本次仅调整视觉资源与呈现，不改变健康记录业务规则。

最终版本构建通过，三主题切换 UI 测试 1 项通过、0 失败（27.538 秒），结果为 `TEST SUCCEEDED`。日志：`/tmp/dyj-companion-test-outline.log`；测试结果：`/tmp/dyj-companion-build/Logs/Test/Test-DIEHealth-2026.10.27_12-06-40-+0800.xcresult`。已截取各主题首页与我的页，狗狗示例首页 `/tmp/dyj-dog-demo-home.png` 已完成目视确认。该结果验证本次视觉调整，不等同重新执行全部业务回归。


## 五动作扩展（2026-10-27 后续批次）

用户追加每只动物多张、分位置使用。每只最终对应 welcome、record、archive、rest、complete 五种动作，共 15 张；保留已经入库的 6 张 welcome/record，本批新增 archive/rest/complete 共 9 张。九张新动作现已全部生成入库并接入对应页面，均为 1536 × 1024 RGBA PNG；狗狗三张重试后生成成功。九张动作及风格已完成目视核对，每只动物现在有五张，共 15 张。原始九段提示词已归档于 [companion-scenes-prompts.json](../../artwork/companion-scenes-prompts.json)；本批构建已通过；三主题 × 三场景的自动化验证通过（1 项循环 UI 测试，不是 9 项测试），日志 `/tmp/dyj-scenes-test.log` 为 `TEST SUCCEEDED`。页面截图正在导出并等待最终目视确认，不沿用前一批测试结果，也不表示重新完成全量业务回归。

| 角色 | 整理资料 archive | 休息陪伴 rest | 完成记录 complete |
| --- | --- | --- | --- |
| 猫咪 | `companion-cat-archive.imageset/companion.png` | `companion-cat-rest.imageset/companion.png` | `companion-cat-complete.imageset/companion.png` |
| 兔兔 | `companion-rabbit-archive.imageset/companion.png` | `companion-rabbit-rest.imageset/companion.png` | `companion-rabbit-complete.imageset/companion.png` |
| 狗狗 | `companion-dog-archive.imageset/companion.png` | `companion-dog-rest.imageset/companion.png` | `companion-dog-complete.imageset/companion.png` |

- **archive**：在检查档案标题旁使用 72–90 pt 左右的小插画，或在首次无报告空态使用较大插画，同屏二选一。整理纸页、本子或文件夹，不穿医生制服、不拿听诊器，不表现审核医学结论。就诊既往记录空态可复用，但不逐行装饰报告列表。
- **rest**：本批实际选择提醒设置页作为落点；不在历史或日历空态新增休息插画。保持轻松陪伴动作，不表示无症状、正常或康复，不依据痛分或缺记录触发。提醒开关、时间、授权和调度信息继续清晰展示，不改变提醒规则或引导调整治疗。
- **complete**：用于首页已保存完整打卡卡，或完整打卡真正提交成功后的摘要。必须以持久化成功/既有完整打卡为依据；仅疼痛速记、草稿和保存失败不能触发。与“已保存完整打卡”文字同显，不能仅靠庆祝动作解释状态，不能表述为“今日健康”。
- **welcome / record**：迎宾留首页问候和引导开场，记录姿势留打卡编辑；新增动作按语义替换相应落点，不在原插画旁不断叠加。首页至多一张迎宾主图及一张小状态图，其余页面优先一处主图。图表、字段和操作按钮不缩小为插画腾位置。

三类新增动作继续使用同角色、同主题色、同水彩铅笔风格与透明背景，避免大块环境或可读医疗文字。原始九段生成提示词引用本批 JSON 归档，不用设计描述代替精确 prompt。头部/爪印图标继续保持原生功能落点，新增动作不引入业务流程。

九张新资源的动作与风格已完成目视核对；本批最终验证仍需检查三动物 × 三新增动作可加载、切换伙伴后各落点同步；welcome/record旧资源仍可见；有完整打卡、仅速记、无记录、未保存和保存失败的状态各自正确；长表单、报告列表与提醒设置可用；透明边缘、耳尾完整及小尺寸可读性通过目视检查。当前自动化测试已通过；最终页面截图目视确认仍待完成，不将资源图片核对等同页面布局验收。


## 手绘头像替换（2026-10-27 最新批次）

用户反馈几何线条狗头粗糙，本批将三个动物头统一替换为 `image_gen` 生成的透明手绘头像。个人页及“我的” Tab 均使用原彩头像，保留与迎宾插画一致的毛绒彩铅、水彩质感及各自角色特征，不再使用几何头部轮廓或 `ImageRenderer` 空心头作为最终头像。前文原生头图标及透明空心头的说明、验证属于先前版本，不作为本批实现标准；小爪图标和既有五动作插画保留。

| 动物 | 头像资源 | 当前生成状态 |
| --- | --- | --- |
| 猫咪 | `companion-cat-head.imageset/companion.png` | 已入库 |
| 兔兔 | `companion-rabbit-head.imageset/companion.png` | 已入库 |
| 狗狗 | `companion-dog-head.imageset/companion.png` | 已入库 |

三张头像资源与代码接入均已完成，资源为 1254 × 1254 RGBA PNG，原彩手绘与各自角色一致。个人页显示尺寸为 90 × 76 pt，“我的” Tab 为 30 pt，均保留原彩。当前构建与截图工具尚未返回本批新结果，模拟器验证待执行权限；不记录本批构建或测试通过。

原始生成提示词引用 [companion-heads-prompts.json](../../artwork/companion-heads-prompts.json)。头像采用透明背景和紧凑头部构图，猫三角耳、狗毛绒垂耳、兔长耳需完整保留，清晰可辨。Tab 按原彩渲染，不使用模板着色把水彩头像变为单色剪影；选中状态仍由导航文字及系统状态表达。个人页使用较大头像，不裁掉耳朵，保持三者视觉大小一致。

本批验证需覆盖三种头像在个人页和 Tab 的实际加载、选中/未选中可辨性、透明边缘、小尺寸可读性及主题切换；保留“我的”文字和可访问名称。当前尚未取得本批构建、截图及模拟器验证结果；此前几何头像和五动作回归仅为历史证据，不能用于宣称本批头像替换通过。旧 welcome/record/archive/rest/complete 共 15 张保持独立用途，不被头像替换覆盖。
