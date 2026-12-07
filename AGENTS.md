# Omnipo 项目约束

## 技术与架构

- Swift 6、macOS 14+、单一 Xcode macOS App Target。优先 SwiftUI，系统交互确有需要时使用 AppKit。
- UI 通过 `App/Services/` 的协议调用业务能力，系统 API 和持久化实现在 `App/Infrastructure/`，可注入依赖由 `App/Application/` 装配。完整约定见 [项目文档](openspec/project.md)。
- 涉及删除、隐私权限、微信数据或 TCC 数据库时，在技术方案中单列风险、系统限制与降级策略。保持本地数据和日志的隐私边界。

## 构建与验证

- 从仓库根目录运行 `./script/build_and_run.sh build`、`test` 或 `verify`。`verify` 包含 Debug 构建和全量 XCTest，`run` 用于启动本机交互验收。
- 系统权限、窗口交互等行为按任务要求补本机验收。现有能力契约见 [规格索引](openspec/specs/README.md)，任务与验收记录见 [任务入口](tasks/README.md)。
