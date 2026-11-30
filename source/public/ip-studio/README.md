# 椰奶 IP 内容工作室

两个互通的轻量网页工具，部署在现有个人网站内：

- `/idea-library/`：IP 灵感脚本库
- `/content-planner/`：IP 内容排期台

## 功能与边界

灵感库支持选题、开头、金句、人设故事、脚本五种类型；标题、正文、标签检索；置顶；来源链接；可填写的脚本提纲；将内容复制为排期计划。
排期台支持周日历、六阶段看板、全部计划列表；按平台、阶段、关键词筛选；拖动改期或改阶段；四项发布前检查；发布链接记录；ICS 日历导出。
两个工具共享当前网站 origin 下的 localStorage 数据。备份导出同时包含 notes 和 plans，导入经过结构校验并按 ID 合并，保留已有记录。同一来源灵感可生成多个平台计划，之后独立编辑，不双向覆盖。编辑保存前检查其他窗口的修改冲突。
示例空间数据仅在内存存在，与正式资料隔离。个人空间初始为空。无后台账号、跨设备同步、自动发布、后台提醒和 AI 自动生成能力。请定期导出 JSON 备份。

## 来源与拆解

研究参考：

- [Postiz](https://github.com/gitroomhq/postiz-app)（AGPL-3.0）：`apps/frontend/src/components/launches/calendar.tsx`、`calendar.context.tsx`。原项目按平台集成、日期范围与发布状态组织内容，包含日/周/月/列表视图、编辑操作、拖动更新与服务端数据读取。本工具将流程简化为个人运营的六阶段看板及周排期，不包含其服务端或平台授权。
- [Memos](https://github.com/usememos/memos)（MIT）：`web/src/components/MemoEditor/MemoEditor.tsx`、`web/src/components/MemoEditor/README.md`。原项目将笔记阅读、编辑会话、草稿与保存分离，以笔记、标签和时间线组织内容。本工具采用五类 IP 素材卡片、标签检索和手动保存，并加入脚本到排期的转换。

本版本为独立编写的 HTML / CSS / JavaScript 适配实现，不复制上述项目源码、品牌素材，也不是原项目的完整部署。SVG 图标为本项目新建。原项目的许可证适用于原项目；若后续直接引入其代码，需逐项保留和遵循其相应许可。

## 运行

在个人网站 `source/public` 目录启动任意静态 HTTP 服务。进入 `/idea-library/` 或 `/content-planner/`。生产通过个人网站已有 GitHub Pages 流程发布。全部资源使用相对路径，支持 `/yenai-portfolio` 子路径。

共享文件位于 `ip-studio/`，两个 HTML 入口通过 `body[data-app]` 选择工具。数据结构版本为 1，存储键为 `yenai.ip-studio.v1`。以此键隔离于其他已存在的小工具，禁止清除整个 origin 存储。
