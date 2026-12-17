# dsh-flowcore — FlowCore 流程引擎（占位）

FlowCore 是独立于 DSH Agent 的流程运行时服务，技术选型 TypeScript + PostgreSQL。先以平台侧声明式配置（YAML 或 JSON 状态机 + 审批链）实现；管家只调用 `process.*` 系列工具；引擎不主动向外部服务取数，由智能体调用本体工具取数后操作引擎。

- 状态：**占位，未立项、无代码**。设计依据见 [dsh-design](https://github.com/BuleFACE/dsh-design) 的设计基线与《im-mcp 与 FlowCore 落地工作清单》（私有仓）。
- 开工前先读 dsh-design 的 `AGENTS-规则母本.md`：issue ≤ 0.5 人日、文件所有权互斥、PR 指向批次分支、PR 阶段不构建镜像。
