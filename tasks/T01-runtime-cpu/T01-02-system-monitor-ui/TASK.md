# TASK: T01-02 — 降低系统监控页面的增量布局成本

- Task ID：T01-02
- 层级：子 TASK；所属父 TASK：`tasks/T01-runtime-cpu/TASK.md`
- 候选方案规划状态：draft。修订：1。实际复测与结项见 [RESULT](RESULT.md)。
- 规模：Medium；风险：medium（视图状态边界与排行数据，可能影响实时显示和排序）
- Review：Codex 聚焦 SPEC 语义、关键 diff 与性能对照
- 项目根：`/Users/mouqing/codexProjects/omnipo`
- 关联 SPEC：`openspec/specs/system-monitor/spec.md` 的受控采样、标签切换、APP 当前排行、隐私与无障碍要求；指纹见父 TASK
- 代码基线：`82f9b54`，规划时工作区无改动
- 前置依赖：T01-01 的 RESULT 与优化后相同条件的总览/系统监控页面 CPU 对照，确认页面独立增量
- 必要上下文：父 TASK；`openspec/changes/archive/2026-06-29-revise-system-monitor-tabbed-app-usage/design.md` 的单一采样源与排序约定；`Tests/OmnipoTests/SystemMonitorStoreTests.swift`

## 目标与非目标

降低系统监控页相对于总览页的 CPU 增量，保持整机指标与 APP 使用当前快照、默认 5 秒与可调 1–30 秒、显式刷新、标签切换不重启采样、离开即停。不得以改慢采样、取消 APP 当前态或降低卡片可访问性实现目标。

## 候选技术方案（复测后定稿）

1. 先在菜单栏优化后的 Release 构建中复测纵览、CPU、内存页，并用 Time Profiler 将页面增量归因到视图计算、布局、排序或材质绘制；如果页面增量已很小，则取消无依据的 UI 重构，更新本 TASK 的验收结论。
2. 若根视图是热点，把 `SystemMonitorView.body` 中对 `snapshot`、`appUsage`、`sortedAppUsageRecords` 的读取移到对应内容子视图，使顶部 Hero、控制区、标签选择器不因每轮指标变化整体失效。避免在纵览或不支持 APP 排行的标签中急切取得排序后的所有记录。
3. `AppUsageSnapshot.init` 已默认排序；核对后移除 `SystemMonitorStore.applyAppUsage` 和计算属性中的重复默认排序。CPU/内存维度排序只在新 APP 快照或标签变化时计算，继续保持 SPEC 指定的稳定排序规则。若列表本身仍是主要布局热点，再评估惰性行容器；不能仅因文件大就做无关视图重构。
4. 保持采样器与视图分离。`DefaultAppUsageSampler` 在现有采样中样本很少，暂不动其公开 API、采样频率或应用归属逻辑。材质、渐变和图标若被性能工具证实为显著热点，再做最小局部调整并复核外观。

## 涉及文件

| 路径/符号 | 计划操作 |
| --- | --- |
| `App/UI/SystemMonitor/SystemMonitorView.swift` / 根视图、内容列表 | 收窄观察与布局范围，按复测决定是否惰性布局 |
| `App/Application/SystemMonitorStore.swift` / `applyAppUsage`, `sortedAppUsageRecords` | 避免重复排序，保持代次与取消契约 |
| `App/Models/AppUsage.swift` / `AppUsageSnapshot` | 核对单次排序来源与稳定规则，尽量不改模型契约 |
| `Tests/OmnipoTests/SystemMonitorStoreTests.swift` 及相关排序测试 | 覆盖新快照、标签切换、刷新、离开后的旧结果隔离 |

## 验收与验证

| 编号 | 关联 SPEC | 可观察结果 | 验证 |
| --- | --- | --- | --- |
| T01-02-AC-1 | 五维度与 APP 排行 | 纵览无 APP 列表；CPU/内存按当前维度排序；降级原因、刷新值与 VoiceOver 正确 | 相关 XCTest + 手动 UI；NOT_RUN |
| T01-02-AC-2 | 采样生命周期 | 标签切换不新增采样任务，离开/关窗停止两条采样链，旧结果不回写 | `SystemMonitorStoreTests` 与手动验证；NOT_RUN |
| T01-02-AC-3 | CPU | 同构建同条件下系统监控页相对总览的 CPU 增量比原基线降低至少 50%，热点调用栈说明收益来源 | Release 构建 30 秒对照与 10 秒采样；NOT_RUN |

必要命令（项目根，待执行）：`./script/build_and_run.sh build`、`./script/build_and_run.sh test`；Release 构建与性能测量按父 TASK。若复测证明主要开销不在视图和排序，先修订技术方案与 TASK 状态，不实施候选改动。

## 约束、RESULT 与未决项

不改变整机/APP 采样的独立生命周期、真实值/不可用语义、隐私日志与排序契约。RESULT 交付页面增量的前后数据、关键栈、逐项验收与未测项。未决项：T01-01 完成后的页面独立增量尚未测得，因此本 TASK 暂为 `draft`，不可直接实施。
