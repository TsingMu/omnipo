# TASK: T01 — 降低 Omnipo 持续 CPU 占用

- Task ID：T01
- 层级：父 TASK
- 规划状态：ready（修订 1 的实施计划）。完成状态见 [父 RESULT](RESULT.md)。
- 修订：1
- 规模：Large（菜单栏与系统监控两个独立运行时边界）
- 风险：high；理由：涉及常驻状态项和并发采样的生命周期，错误会造成显示停更、后台任务泄漏或辅助功能退化
- Review：子任务按各自风险完成确认；父任务执行组合场景集成验收
- 项目根：`/Users/mouqing/codexProjects/omnipo`
- 关联 SPEC：`openspec/specs/application-foundation/spec.md`（SHA-256 `1525fedc1ecc2b94d2cb16c35a59a53f8628dd84671514d5d223414328360630`；菜单栏双行网速、预热与不可用、可见性、交互、辅助功能）；`openspec/specs/system-monitor/spec.md`（SHA-256 `cae8ebfea53d412fec5a7ecdd282afdb4ba935c0dbb965dfda7403cd0e0b9439`；受控采样、标签切换、APP 排行与隐私）
- 用户需求：2026-10-25 对持续约 60% CPU 占用提出优化要求，维持既有功能
- 代码基线：`82f9b54`；规划开始时 `git status --short` 为空
- 前置依赖：无

## 目标与非目标

在保持菜单栏每秒实时网速、双行布局、菜单点击与 VoiceOver，以及系统监控默认 5 秒采样和页面生命周期语义的前提下，显著降低常驻 CPU 与系统监控页增量 CPU。性能优化不得通过降低已有采样频率、停用功能、隐藏错误状态或改写产品需求实现。

## 证据与技术契约

- 已安装的 `/Applications/Omnipo.app` 版本 `0.1.0 (1)`、PID 61994，在 2026-10-25 两次系统监控页 5 秒 `sample` 中，主线程分别出现 541/514 个 `NSStatusItem._updateReplicants` 样本和约 672/785 个 SwiftUI 图更新样本；APP 使用采样路径约 20/24 个样本。
- 当前主窗口切到总览后，系统监控采样路径消失，但又一次 5 秒样本中有 1043 个 `NSStatusItem._updateReplicants` 样本、598 个 `_redrawReplicantSnapshot` 样本。`ps` 当时显示约 50% CPU。`sample` 的样本数是热点证据，不能直接作为精确 CPU 百分比。
- 菜单栏 `StatusBarManager` 每秒写两行 `NSTextField.stringValue` 和按钮辅助功能值；`MenuBarNetworkSpeedView.layout()` 每次布局都重设子视图 frame。状态项快照重绘是首要优化目标，但必须先做显隐对照确认可归因的 CPU 差值。
- `SystemMonitorView.body` 在根层读取快照、APP 使用列表与排序结果；`AppUsageSnapshot.init` 已排序，`SystemMonitorStore.applyAppUsage`、`sortedAppUsageRecords` 又排序，专项列表按维度再次排序。对 UI 改动以复测后的独立增量为依据。
- 保持 `MenuBarNetworkRateMonitor` 与 `DefaultSystemMonitorService` 独立生命周期；不得合并采样源或按标签重新启动整机采样。维持已有取消/代次隔离、当前快照和隐私边界。

## 子任务与模块集成验收

| ID | 目标 | 结果 | 依赖 |
| --- | --- | --- | --- |
| T01-01 | 对照测量并优化菜单栏状态项绘制与重复写入 | [RESULT](T01-01-status-bar/RESULT.md) | 无 |
| T01-02 | 复测并优化系统监控页面的视图更新与排序 | [RESULT](T01-02-system-monitor-ui/RESULT.md) | T01-01 RESULT 和复测数据，确认独立增量热点 |

顺序：先完成 T01-01，记录菜单栏显隐和总览页的同机对照；再以优化后的菜单栏为基线执行 T01-02。T01-02 若复测不再显示显著页面增量，记录证据并调整范围，不进行无依据的 UI 重构。

模块验收场景：菜单栏可见/隐藏 × 总览/系统监控纵览/CPU/内存页；每种场景在同一 Release 构建、同一显示器配置、相近网络负载下预热后测量至少 30 秒 CPU 时间差与 10 秒 Time Profiler 或 `sample` 调用栈。比较每个场景的基线与优化后数据，记录中位数/波动、主线程热点变化及采样次数。建议工程门槛：菜单栏可见的总览页 CPU 时间消耗较同条件基线下降至少 50%，系统监控页相对总览页的增量下降至少 50%；若未达到，不标记对应子任务完成，依据新热点再规划。该门槛是技术验收建议，不替代用户另行指定的性能目标。

## 原定验收与验证

实际验收与验证见 [父 RESULT](RESULT.md)。

| 编号 | 可观察结果 | 验证方法与状态 |
| --- | --- | --- |
| T01-AC-1 | 总览页保持菜单栏实时网速且常驻 CPU 明显下降 | 同机同构建显隐对照、优化前后 CPU 时间差与调用栈；NOT_RUN，待实施 |
| T01-AC-2 | 系统监控页面显示、排序、刷新与离开即停保持正确，独立页面增量下降 | 同机组合场景和既有单元测试；NOT_RUN，待实施 |
| T01-AC-3 | 预热、不可用、暗/亮外观、全状态项菜单点击、VoiceOver、窗口关闭后停采样无回归 | 手动 UI 验证与相关 XCTest；NOT_RUN，待实施 |

必要验证：`./script/build_and_run.sh build`、`./script/build_and_run.sh test`（均尚未执行；脚本的构建产物在项目 `build/DerivedData`）。性能数据须在 Release 构建复核；Debug 与 Release 数值不能直接比较。实施前后保存工作区状态，收尾执行 diff 检查。

## 约束与未决项

SPEC 已确认的 1 秒菜单栏采样、1–30 秒系统监控间隔、APP 使用当前态、无隐私日志和可访问描述不得改变。`NSStatusBarButton` 仍拥有菜单点击；不采用普通多行标题，历史设计已记录其跨系统版本布局不稳定。性能门槛作为工程建议，若用户给出更严格目标，以用户目标更新本 TASK。当前未做菜单栏隐藏的因果对照，因此 T01-01 的第一步是测量，不预先认定单一控件为全部原因。
