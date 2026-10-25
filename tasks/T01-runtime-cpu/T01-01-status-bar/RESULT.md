# RESULT: T01-01 — 菜单栏状态项 CPU 优化

- 层级：子 TASK；父任务：`tasks/T01-runtime-cpu/TASK.md`
- 对应 TASK 修订：1
- 状态：partial（性能与自动验证通过；菜单栏实际画面、整块点击及 VoiceOver 人工验收未完成）
- 实施基线：`82f9b54`；开始时工作区无改动
- 环境：macOS 26.5，MacBook Air arm64；本地 Release 构建与已安装 0.1.0(1) 旧版对照

## 实施

- `App/Infrastructure/StatusBar/MenuBarNetworkSpeedView.swift`：上传/下载改为单视图自绘，保留模板图标；格式化后的文本相同则不标记重绘；外观变化时重绘；图标 frame 仅在几何变化时更新。状态栏按钮、固定宽度、点击穿透和采样频率不变。
- `App/Infrastructure/StatusBar/StatusBarManager.swift`：辅助功能速率文本相同则跳过按钮 value 写入；预热和隐藏生命周期保持原控制器处理。
- `Tests/OmnipoTests/MenuBarNetworkRateFormatterTests.swift`：新增显示精度边界及重复文本跳过重绘的行为测试。

## 验收证据

| 编号 | 状态 | 证据 |
| --- | --- | --- |
| T01-01-AC-1 | PASS | 新测试覆盖预热、相同格式化文本及跨精度边界；原速率采样与格式化测试通过。菜单栏显示设置保持 `on`。 |
| T01-01-AC-2 | NOT_RUN | 代码 Review 确认 `NSStatusBarButton` 仍持有菜单，展示视图 `hitTest` 仍返回 nil，按钮仍提供速率辅助功能值；当前 UI 自动化无法访问 macOS 状态项实际画面和 VoiceOver 焦点，人工暗/亮、整块点击与播报尚待验收。 |
| T01-01-AC-3 | PASS | `MenuBarNetworkRateMonitorTests` 和 `MenuBarNetworkSamplingControllerTests` 均通过；显隐对照后设置已恢复为 `on`。 |
| T01-01-AC-4 | PASS | 旧版总览状态项可见时约 49%–60% CPU，隐藏状态项约 1.4%；旧版冷启动仍约 60%，排除重启因素。最终 Release 构建 PID 1029 总览页 CPU 时间从 0:00.88（运行 00:10）到 0:01.06（运行 00:46），增加 0.18 秒/36 秒，约 0.5%。旧版系统监控页 5 秒样本中 `_updateReplicants` 为 973 个；优化版同页为 8 个。样本数只用于定位热点，不当作 CPU 百分比。 |

## 验证

- PASS：项目根运行 `xcodebuild -quiet -project Omnipo.xcodeproj -scheme Omnipo -configuration Debug -derivedDataPath build/DerivedData -destination 'platform=macOS' test`，退出码 0，614/614 通过。
- PASS：同参数 `-configuration Release build`，退出码 0；仅有原有未使用值警告。
- PASS：`git diff --check`，退出码 0。
- 环境偏差：沙箱内 `./script/build_and_run.sh build` 因 Swift 宏插件被 `sandbox-exec` 拒绝而失败；使用获准的非沙箱 `xcodebuild` 完成同一工程构建和测试。首次新增测试因零尺寸、未附着窗口的 `NSView.needsDisplay` 不可观察而失败；改为验证 `update` 返回的可重绘决策后通过。

## Review 与遗留

Codex 聚焦审查了状态项生命周期、采样频率、预热/错误状态、固定宽度、菜单所有权、点击穿透、辅助功能值去重和相关 diff。未发现需阻止代码合入的问题。仍需在真实菜单栏确认双行文本、图标、暗/亮外观、整块点击和 VoiceOver 播报。2026-10-25 用户明确授权后，Release 构建已部署到 `/Applications/Omnipo.app`；未提交或推送。

后续 T01-02 使用本地 Release 构建作为新基线；若页面增量已很低，不实施无证据的布局重构。
