---
type: project
name: ApxInf
linked_people:
  - "community/qhy991/EngineTailor/Haiyan Qin"
layer: inference-engine
status: active
repository: https://github.com/infinigence/ApxInf
areas: [edge-inference, embodied-ai, vla, vlm, world-model, agentic-kernel-optimization, heterogeneous-compute, rust]
hardware: [nvidia, moore-threads, apple-silicon]
companies: ["无问芯穹"]
code_availability: public
last_verified: "2026-12"
linked_companies:
  - "company/无问芯穹/无问芯穹"
---
# ApxInf

无问芯穹公开的 Rust 端侧推理引擎，具身智能 VLA/WAM 优先，采用 backend-specific native dependencies 和 Agent 优化的 CUDA kernel。主仓 Apache-2.0。2026-09 首次发布 Pi0.5 支持；2026-11 README 宣布 Moore Threads MUSA backend；可选 mlx feature 提供 Apple Silicon native Rust/MLX 文本推理（Qwen3-0.6B、MiniCPM5-2B）。HIP/ROCm 不能仅凭 roadmap 视为已支持。

## 研究关系

[[community/qhy991/EngineTailor/EngineTailor|EngineTailor]] 第一作者及仓库 owner 账号 qhy991 对应 [[community/qhy991/EngineTailor/Haiyan Qin|Haiyan Qin]]；其公开主页明确自述 ApxInf core developer。EngineTailor README 记录优化机制移植到个人 namespace 的 apxinf-metal standalone Metal runtime，并以 apxinf-mario-demo 展示。此处保留主仓为 canonical ApxInf，个人派生仓作为证据，不推断特定补丁已进入主仓或两项目共享治理。

## Sources

- https://github.com/infinigence/ApxInf
- https://qhy991.github.io/
- https://github.com/qhy991/EngineTailor
- https://github.com/qhy991/apxinf-metal

<!-- BEGIN AUTO PROJECT PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `projects:` / `communities:`（含兼容旧字段）反向汇总，只表示公开可核验的项目或社区参与，不自动推断雇佣、同事或治理关系。

- [[community/qhy991/EngineTailor/Haiyan Qin|Haiyan Qin]]：https://github.com/infinigence/ApxInf

<!-- END AUTO PROJECT PEOPLE -->

<!-- BEGIN AUTO COMMUNITY COMPANY LINKS -->
## 关联公司（自动汇总）

以下关系由公司页与本社区/项目页的显式元数据双向汇总。仅表示可核验的组织级关联，不因员工个人贡献自动推断公司治理或所有权。

- [[company/无问芯穹/无问芯穹|无问芯穹]]：公司页与社区/项目页均有显式记录。

<!-- END AUTO COMMUNITY COMPANY LINKS -->
