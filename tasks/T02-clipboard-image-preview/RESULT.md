# RESULT T02 — 剪贴板图片预览验收

状态 `complete`，依据 TASK 修订 1。2026-12-07 在 Apple Silicon Mac、macOS 26.5 (25F71)、Xcode 26.6 (17F113) 验收。代码基线为 `6891039`，包含原实现 `bcd2740`。开始时工作区已有 CSF 迁移文档改动。

[原清单](../../openspec/changes/preview-clipboard-images/tasks.md)的 4.1–4.3 记录了相关 XCTest、完整 Debug 构建、全量 XCTest 和旧 OpenSpec 严格校验。本次补做 L3 本机交互验收和两组定向 XCTest。

| 验收项 | 结果 | 说明 |
| --- | --- | --- |
| T02-AC-1 | PASS | 主页面与浮动面板在浅色、深色下均显示等比横图、竖图和透明图，文本保留类型图标。损坏图片用同一区域的通用图标降级。 |
| T02-AC-2 | PASS | 两处列表快速往返滚动，预览形状与颜色和当前行对应，选择可用。慢加载模式下截图对照显示，两处预览从通用图标切到缩略图时行高保持稳定。 |
| T02-AC-3 损坏记录、复制与权限降级 | PASS | 损坏记录在两处仍可见、可选，无路径或解码错误显示。实测浮动面板可收藏并取消收藏，记录操作控件可用。有效图片复制成功，缺少辅助功能权限时「复制并粘贴」正确降级为仅复制。 |
| T02-AC-3 授权后自动粘贴 | PASS | 用户批准临时辅助功能权限并完成 macOS 身份验证。以 TextEdit 空白 RTFD 文档为目标，从浮动面板选择合成横图并点击「复制并粘贴」。TextEdit 显示图片附件，保存后的 RTFD 包含 360 × 96 的 TIFF，SHA-256 为 `228ea8f6571c7430a1b7671c5f40344bf631297fbfcdb70a380d6bddb2ed36f4`。 |

## 构建与证据

- 在临时副本用 Xcode Debug 构建，使用独立 bundle ID `com.qing.omnipo.csft02`、临时数据库和 84 条合成记录，关闭实时采集。副本增加了打开原面板和切换应用外观的测试菜单，避免占用已安装应用的快捷键。主要验收副本的主程序 SHA-256 为 `d63eb10229941cf099a75aed2e9f5b19471cb1a8a4c5ca6304c4c011fa9cf0ea`。
- 慢加载副本使用相同 UI，在缩略图读取前加入 3 秒异步延迟，主程序 SHA-256 为 `6bcd54749dab387b73f7de1d1e43296c7234f9debed580c8e306b4811aa527a6`。验收临时改动未进入仓库。
- 从仓库根目录运行 `xcodebuild -project Omnipo.xcodeproj -scheme Omnipo -configuration Debug -derivedDataPath /tmp/omnipo-t02.thylmGKv/RegressionData -destination 'platform=macOS,arch=arm64' -only-testing:OmnipoTests/ClipboardPasteControllerTests -only-testing:OmnipoTests/DefaultClipboardServiceTests test`，退出码 0，30 项通过。临时日志为 `/tmp/omnipo-t02.thylmGKv/regression.log`。
- 默认沙箱构建因 Swift Observation 宏插件启动失败。改用本机 Xcode 执行后构建通过，Launch Services 启动成功。
- 首次授权尝试碰到旧验收签名。使用独立签名的 `com.qing.omnipo.csft02paste` 继续，Debug 业务库 SHA-256 为 `b1e9121960cd6cb3ff8d66804fea5c83a368760b0d3b7da90500e5cddc86100e`。副本通过测试菜单延时打开原面板，TextEdit 保持目标焦点。粘贴证据临时保存在 `/tmp/omnipo-t02.thylmGKv/T02 Paste Receiver.rtfd`。
- 验收后使用 `tccutil reset Accessibility` 分别撤销 `com.qing.omnipo.csft02` 和 `com.qing.omnipo.csft02paste` 的授权，两项均返回成功。用于注册并撤销权限的副本已移出用户 Applications。

## 完成确认

Codex 核对了验收场景、实际操作证据及定向 XCTest。T02 的必要验收全部通过。图片预览增量规格已合并到[剪贴板能力规格](../../openspec/specs/clipboard/spec.md)，原变更清单保留历史记录。
