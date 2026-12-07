# 能力规格

此目录沿用 Omnipo 已有规格路径，保存已实现并验收的能力。CSF 工作可以直接引用相关规范和场景。

## 已实现能力

- [`application-foundation`](application-foundation/spec.md) — 应用入口、桌面导航、依赖装配、Settings/Logging 横切服务与统一模型(AppError、TaskProgress、OperationLog)。Phase 0 完成于 2026-06-19。
- [`launcher`](launcher/spec.md) — 全局快捷键、独立浮动搜索面板、主窗口内嵌工作台、应用/Spotlight 文件/六命令搜索、查询代次与取消、隐私边界。完成于 2026-06-21(核心)+ 2026-06-24(主窗口工作台)。
- [`main-dashboard`](main-dashboard/spec.md) — 分组侧栏导航、启动磁盘状态卡(真实容量摘要)、快捷入口纯导航、外观适配、侧栏焦点反馈。完成于 2026-06-20(重设计)+ 2026-06-24(容量摘要升级)。
- [`disk-analysis`](disk-analysis/spec.md) — 启动卷只读容量概览、显式刷新、大文件列表(NSOpenPanel 授权 + security-scoped bookmark)、保守扫描边界(跳过 Library/Caches/node_modules 等)、未实现能力标注。完成于 2026-06-24。
- [`system-monitor`](system-monitor/spec.md) — 五维度只读系统概览(CPU/内存/能耗/磁盘/网络)、受控采样与显式刷新、页面活跃期采样、公开 API 边界、隐私保护与无障碍适配。完成于 2026-06-26。
- [`clipboard`](clipboard/spec.md) — 本地剪切板历史、首次确认、文本/RTF/HTML/图片/文件路径记录、搜索/收藏/删除/写回、自动粘贴降级、快捷键悬浮面板和 clippy-style 设置。完成于 2026-07-06。
- [`permission-audit`](permission-audit/spec.md) — 本地只读隐私授权审计、TCC 状态读取、不可读取降级、权限申请引导、类别/应用筛选、中文应用名与真实图标展示、日志隐私边界。完成于 2026-07-07。

- [`app-uninstaller`](app-uninstaller/spec.md) — 应用发现、关联文件归属、风险复核与移入废纸篓。
- [`wechat-storage`](wechat-storage/spec.md) — 本地微信空间、文件分类和匿名会话占用的只读分析。

待验收的需求及其交接见 [CSF 任务入口](../../tasks/README.md)。涉及能力变化时，在确认需求后引用相应增量 SPEC，并在验收通过后更新本目录。
