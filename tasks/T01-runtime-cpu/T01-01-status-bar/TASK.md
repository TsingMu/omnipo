# TASK: T01-01 — 降低菜单栏状态项的常驻绘制成本

- Task ID：T01-01
- 层级：子 TASK；所属父 TASK：`tasks/T01-runtime-cpu/TASK.md`
- 规划状态：ready。修订：1。完成状态见 [RESULT](RESULT.md)。
- 规模：Medium；风险：medium（常驻 AppKit 绘制与辅助功能，保留采样并发契约）
- Review：Codex 聚焦性能证据、关键 diff、视觉与辅助功能回归
- 项目根：`/Users/mouqing/codexProjects/omnipo`
- 关联 SPEC：`openspec/specs/application-foundation/spec.md` 的菜单栏双行网速、预热/不可用、可见性、交互、辅助功能要求；指纹见父 TASK
- 代码基线：`82f9b54`，规划时工作区无改动
- 前置依赖：无；测量阶段需记录原设置并恢复
- 必要上下文：父 TASK 的性能证据与验收；`openspec/changes/archive/2026-08-17-add-menu-bar-network-speed/design.md` 的 AppKit 展示边界；`Tests/OmnipoTests/MenuBarNetworkSamplingControllerTests.swift`

## 目标与非目标

降低主窗口处于总览或关闭时菜单栏网速的持续 CPU 消耗。保留每秒采样、双行显示、固定宽度、原菜单、预热与错误占位、VoiceOver 描述。不得以减少采样频率或默认隐藏菜单栏实现性能目标。

## 已确认技术方案

1. 先在同一 Release 构建上测量菜单栏可见/隐藏的 CPU 时间差与调用栈，维持相同窗口状态和显示配置。若隐藏后 `_updateReplicants` 仍占主导或 CPU 无明显回落，先定位真实触发源，更新 TASK，不直接替换视图。
2. 优先在 `StatusBarManager.onAvailability` 和 `MenuBarNetworkSpeedView.update(with:)` 比较格式化后的显示文本及辅助功能文本，只在变化时写入。显示语义仍以每秒采样结果为准，原始速率变化但格式化文本不变时可跳过相同的绘制结果。
3. 若重复写入消除后热点仍在多子视图快照绘制，保持 `NSStatusBarButton` 为菜单所有者，把展示层收敛为一个轻量的自绘 `NSView`（或实测等效方案），复用固定宽度、模板图标和系统语义色。`layout()` 只在 bounds 真正变化时调整几何；不要让每秒文本变化重建视图、菜单或状态项。保留 `hitTest(_:) == nil` 与按钮单一辅助功能焦点。
4. 每一步后复测，只有调用栈和 CPU 时间差证明确有收益才保留复杂化改动；若系统状态项自身复制快照仍是瓶颈，记录 macOS 版本、显示器配置及剩余路径，向父 TASK 提供下一轮决策证据。

## 涉及文件

| 路径/符号 | 计划操作 |
| --- | --- |
| `App/Infrastructure/StatusBar/StatusBarManager.swift` / `onAvailability` | 避免无变化的 UI/AX 写入，保留可见性与菜单契约 |
| `App/Infrastructure/StatusBar/MenuBarNetworkSpeedView.swift` / `update`, `layout` | 精简绘制和布局，按实测决定是否单视图绘制 |
| `App/Infrastructure/StatusBar/MenuBarNetworkRateMonitor.swift` | 原则上不改；仅核对 1 秒采样与取消 |
| `Tests/OmnipoTests/MenuBarNetworkSamplingControllerTests.swift` 及相关展示测试 | 覆盖状态转换、同文本不触发绘制、可见性竞态等真实回归风险 |

## 验收与验证

| 编号 | 关联 SPEC | 可观察结果 | 验证 |
| --- | --- | --- | --- |
| T01-01-AC-1 | 双行实时网速 | 静止及变化网络下仍每秒读取计数并显示正确状态；重复显示字符串不产生重复绘制 | 可控采样测试 + 手动 UI；NOT_RUN |
| T01-01-AC-2 | 菜单与辅助功能 | 整块状态项可点击，菜单打开时更新不重建菜单；VoiceOver 读出方向与速率且不主动打断 | 手动暗/亮、缩放、VoiceOver 验收；NOT_RUN |
| T01-01-AC-3 | 可见性生命周期 | 隐藏立即停采样，重显预热；旧代次结果不覆盖新状态 | 既有 `MenuBarNetworkRateMonitorTests` 与 `MenuBarNetworkSamplingControllerTests`；NOT_RUN |
| T01-01-AC-4 | CPU | 同条件总览页、菜单栏可见时 CPU 时间消耗较原基线下降至少 50%；热点调用栈可解释 | Release 构建 30 秒对照与 10 秒采样，记录原始数据；NOT_RUN |

必要命令（项目根，待执行）：`./script/build_and_run.sh build`、`./script/build_and_run.sh test`；Release 用 README 所列 `xcodebuild` 构建命令。性能测量记录 PID、构建、macOS、显示配置、场景、CPU 时间/墙钟时间、采样路径与恢复后的设置。测试后不得留下被改变的菜单栏显示偏好。

## 约束与 RESULT 交接

不得用普通多行 `NSStatusBarButton.title` 代替当前视图（历史设计明确排除）；不得更改网络速率数据语义、采样间隔或日志隐私边界。RESULT 交付可见/隐藏的前后 CPU 对照、关键栈、逐项验收、修改文件、未测项及对 T01-02 基线的影响。若 50% 门槛未达，状态为 `partial` 并给出剩余热点，不以功能测试通过替代性能验收。
