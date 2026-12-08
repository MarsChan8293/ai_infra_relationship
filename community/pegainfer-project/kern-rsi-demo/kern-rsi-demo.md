---
type: project
name: kern-rsi-demo
linked_people: []
linked_concepts:
  - "concept/inference/optimization/Agentic Inference Optimization"
  - "concept/kernel/optimization/Agentic Kernel Optimization"
layer: optimization
status: active
maturity: research-prototype
code_availability: public
repository: https://github.com/pegainfer-project/kern-rsi-demo
docs: https://github.com/pegainfer-project/kern-rsi-demo/tree/main/loop
areas: [agentic-inference-optimization, agentic-kernel-optimization, inference-rsi, workload-weighted-benchmark, correctness-gate, performance-gate]
hardware: [nvidia]
integrations: [Kern, FlashInfer, Humanize]
companies: []
last_verified: "2026-12"
linked_companies: []
---

# kern-rsi-demo

## 项目简介

由 pegainfer-project 发布的单 GPU、多 coding agent 推理优化演示，基于 [[community/pegainfer-project/kern/kern|Kern]] 的声明式模型 Manifest，将 Qwen3-4B 的执行图、CUDA kernel 与真实流量 Shape 加权成本纳入独立验收闭环。Adapted from kern-qwen3；Kern 和 FlashInfer 为显式 Git submodule。Apache-2.0。2026-12-08 用户人工批准收录。

## 工程机制

- 目标函数为固定 workload 的 GPU seconds：每个 Prefill/Decode Shape 的执行成本乘以真实流量频次后求和。作者使用 8.3 小时公开 Agent 服务 trace，缩放至 8k context；可替换为自有 workload。
- Coordinator 按 op 成本、优化空间分解 brief；各 Worker 在独立 Git clone/branch 中修改、编译、检查及 ABBA 测量，通过单 GPU 文件锁 Lease 序列化 GPU 工作。
- Orchestrator 以 main 自身验收脚本重新 squash、构建、验证及测量；通过后 fast-forward，保存 HISTORY 和 notes。连续两轮无晋级或耗尽预算则停止。
- 三道门禁：成本至少下降 0.5%；任何 guard Shape 不得慢于基线超过 2%；数值检查 PASS，重放变更 call，端到端 logits KL 容差 1e-2。该容差不是 logits/KV bitwise 一致。
- 官方使用 Humanize 的 chat/ralph_loop，支持 Claude Code、Codex 等 coding agent；FlashInfer 用于 attention/sampling。

## 硬件与实测边界

README 声明 NVIDIA Ampere 至 Blackwell（SM80/86/89/90/100/103/120/121）、至少 16 GB、CUDA 13.3 driver 及 NVIDIA Docker toolkit。GB300 初始 workload 成本 1635 GPU·s，cuBLASLt GEMM 48%、FlashInfer prefill attention 14%、decode attention 12%；峰值 13.3 GB。以上为作者的初始基线，不是优化收益，未独立复现。未确认 Ascend、跨节点 PD/EP 或生产级 SLA 支持。

## 生态与组织关系

- [[community/pegainfer-project/kern/kern|Kern]]：同一 upstream namespace，直接 submodule/Runtime 依赖。
- [[community/flashinfer-ai/FlashInfer/FlashInfer|FlashInfer]]、[[community/humanfia/humanize/Humanize|Humanize]]：直接依赖/编排工具。
- [[community/qhy991/EngineTailor/EngineTailor|EngineTailor]]、[[community/alibaba/Atrex Kernel Agent/Atrex Kernel Agent|Atrex Kernel Agent]]、[[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]]：技术邻接，不声称集成或共同作者。
- [[community/pegainfer-project/infront/infront|infront]]：同一组织下互补的 Serving 前端项目，未确认本 demo 直接使用它。

官方上游为 pegainfer-project；未核实个人核心维护者身份、首次公开日期或当前公司归属。License：Apache-2.0（README；依赖另行核验）。

## Sources

- https://github.com/pegainfer-project/kern-rsi-demo
- https://github.com/pegainfer-project/kern-rsi-demo/blob/main/loop/README.md
- https://github.com/pegainfer-project/kern-rsi-demo/blob/main/loop/land
- https://github.com/pegainfer-project/kern-rsi-demo/blob/main/.gitmodules
- https://github.com/pegainfer-project/kern-rsi-demo/blob/main/workload.toml
- https://github.com/pegainfer-project/kern-rsi-demo/commits/main/

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]]
- [[concept/kernel/optimization/Agentic Kernel Optimization|Agentic Kernel Optimization]]

<!-- END AUTO PROJECT CONCEPTS -->
