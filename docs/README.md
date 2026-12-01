# DYJ-BB 文档导航

整理日期：2026-12-02。本次入库范围为项目文档和 prompt，保留原有目录结构；不是完整源码交付，也不代表重新构建、测试或部署了项目。远端根 README 保持原样。

## 阅读顺序

| 文档 | 用途 |
| --- | --- |
| [项目说明](../项目说明.md) | 产品定位、初期范围、健康数据边界与推进方向 |
| [iOS 运行与实现记录](../ios/README.md) | 客户端已实现能力、运行方式、分批验证及未完成项 |
| [iOS 设计方案](../ios/DESIGN.md) | 页面与交互目标，不能直接当作已实现清单 |
| [九份原型对照](../ios/PROTOTYPE_ALIGNMENT.md) | 原型与实现之间的差异、保留项和待评审项 |
| [体验走查](../ios/REVIEW.md) | 使用虚构示例数据进行功能评审的路线 |
| [后端说明](../backend/README.md) | 公共 API、模板发布、运行方式与边界 |
| [后端与管理后台架构](../backend/docs/ARCHITECTURE.md) | 目标架构、阶段安排及待实施能力 |
| [管理工作台说明](../admin/README.md) | 公共资料查询、浏览器本地草稿及当前限制 |
| [模板资源说明](../ios/DIEHealth/Resources/README.md) | 检查与病症组合模板的格式和语义 |
| [插画与主题说明](../ios/DIEHealth/Assets.xcassets/README.md) | 角色资源用途、生成提示词与历史验收记录 |

第三方声明保留在 [admin/THIRD_PARTY_NOTICES.md](../admin/THIRD_PARTY_NOTICES.md) 和 [admin/public/THIRD_PARTY_NOTICES.txt](../admin/public/THIRD_PARTY_NOTICES.txt)。

## Prompt 索引

- [开发交接 chat prompt](../prompts/development-handoff.md)：根据现有文档和本次用户约定整理，可填写具体任务后用于新聊天；不是历史聊天逐字导出。
- [伙伴场景生成提示词](../ios/artwork/companion-scenes-prompts.json)
- [伙伴头像生成提示词](../ios/artwork/companion-heads-prompts.json)
- [评审概念图提示词](../ios/artwork/review-mockups/prompts.json)
- [评审概念图最终提示词](../ios/artwork/review-mockups/final-prompts.json)
- [清爽方向概念图提示词](../ios/artwork/review-mockups-fresh/prompts.json)

绘图 prompt 是已有生成记录。使用时可能需要原始参考图片；仅有提示词不保证能复现原图，也不表示概念图已经成为运行界面。

## 如何理解文档中的状态

文档保留原有内容和历史日期。以下说明用于避免将不同批次的记录混为当前结论：

1. 《项目说明》及架构文档第 2 节仍有“未接入 iOS”的早期表述。两端 README 的 2026-11-02 记录和架构文档顶部已补充：公共模板 API、不可变发布包及 iOS 本地缓存已接通。这不包括患者健康数据上传。
2. 当前后端仍提供公共资料服务；管理前端只调用公共 GET API，编辑保存为浏览器本地草稿。管理员认证、服务端权限、审核发布工作流和患者云同步属于后续设计，不能据此宣称已交付或自动开始实施。
3. 客户端文档记录了图片/PDF 原件、明文 ZIP 备份及恢复。PDF 保存不等于 OCR，ZIP 和摘要校验不等于加密；OCR、加密备份和云同步仍应按未完成项处理。
4. 历史构建、定向测试、截图核对和全量回归是不同证据。不能将多批通过记录合并宣称为最新版本全量通过；文档中的“当前运行”仅指记录当时的环境。

## 本次快照的使用边界

现有文档引用的 Swift/Python/TypeScript 源码、HTML 原型、模板数据、图片、测试日志、构建产物和示例备份不属于本次文档与 prompt 的交付范围。相关相对路径可能在此仓库不可用；`/tmp/` 和 `/Users/markqin/` 链接指向原作者本机，不是可公开下载的仓库资源。

需要继续开发、运行命令或核验实现时，先取得并检查完整本地工程。不要根据这份文档快照推断源码存在、服务正在运行或历史测试产物仍然可访问。
