# TASK T02 — 剪贴板图片预览验收

- 状态 `ready`，修订 1，单级 TASK。规模 Medium。风险 medium，涉及主窗口与浮动面板的异步行状态、失败降级和现有剪贴板操作。
- 依据 [图片预览 SPEC](../../openspec/changes/preview-clipboard-images/specs/clipboard/spec.md)，SHA-256 `432b79fff17c7d529d8459078d45bd887de2c7ebe0f3a7212e8eef62979bbd49`，以及[原设计](../../openspec/changes/preview-clipboard-images/design.md)和[验收清单](../../openspec/changes/preview-clipboard-images/tasks.md)。
- 基线 `6891039`，规划前工作区干净。候选已包含原实现 `bcd2740`，两次提交之间相关界面和剪贴板测试未变。依赖本机 macOS、Xcode 和可运行的应用，用合成样本及隔离的测试历史验证。

核对两处入口的同一预览行为。主页面与浮动面板分别由 [ClipboardView](../../App/UI/Clipboard/ClipboardView.swift) 和 [ClipboardPanelView](../../App/UI/Clipboard/ClipboardPanelView.swift) 提供行视图，共用 `ClipboardImageThumbnailView`。服务回归见 [DefaultClipboardServiceTests](../../Tests/OmnipoTests/DefaultClipboardServiceTests.swift)。若发现偏差，按现有 SPEC 处理或在 RESULT 记录受影响验收项。

## 验收与验证

采用 L3 本机交互验证，从仓库根目录运行 `./script/build_and_run.sh run`。构建和 XCTest 的既有记录见 RESULT。有影响的修复按范围复测并运行 `./script/build_and_run.sh verify`。

| 验收项 | 操作与通过标准 |
| --- | --- |
| T02-AC-1 | 在主页面和浮动面板用横图、竖图、透明图与非图片记录验证浅色和深色模式。图片在各自固定区域内等比显示，透明内容可辨，非图片保留类型图标，两处的预览和降级一致。 |
| T02-AC-2 | 快速滚动并切换行。预览与当前记录对应，加载时占位稳定，列表交互保持流畅。 |
| T02-AC-3 | 对隔离测试历史中的损坏图片验证通用图标、行仍可见、布局稳定，且无 payload 路径或解码错误。用可用图片验证复制与自动粘贴原行为，在失败样本验证预览失败未禁用记录操作。 |

记录各项结果、候选版本和环境。必要项通过后更新 [剪贴板能力规格](../../openspec/specs/clipboard/spec.md)与 RESULT。
