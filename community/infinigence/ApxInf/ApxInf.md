---
type: project
name: ApxInf
layer: inference-engine
status: active
repository: https://github.com/infinigence/ApxInf
areas: [edge-inference, embodied-ai, vla, vlm, world-model, agentic-kernel-optimization, heterogeneous-compute, rust]
hardware: [nvidia, moore-threads, apple-silicon]
companies: [无问芯穹]
code_availability: public
last_verified: "2026-12"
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
