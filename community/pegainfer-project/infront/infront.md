---
type: project
name: infront
linked_people: []
linked_concepts:
  - "concept/inference/scheduling/Inference Scheduling"
layer: runtime
status: active
maturity: research-prototype
code_availability: public
repository: https://github.com/pegainfer-project/infront
docs: https://github.com/pegainfer-project/infront
areas: [inference-serving, serving-frontend, scheduler-interface, request-lifecycle, enginecore-protocol, rust, python-binding]
hardware: []
integrations: [vLLM]
companies: []
last_verified: "2026-12"
linked_companies: []
---

# infront

## 项目简介

由 pegainfer-project 从 pegainfer 抽出的 Rust Serving frontend adapter。自研引擎只需实现 Scheduler contract，即可经 vLLM Rust frontend 暴露 OpenAI-compatible HTTP API、Tokenizer、Chat Template、reasoning/tool-call parsing 和 Prometheus metrics。核心 contract 不依赖 HTTP、CUDA 或 wire format；它不是完整模型执行引擎或分布式路由器。2026-12-08 用户人工批准收录。

## 架构

- infront-engine：Scheduler trait（submit、step、metrics）、RequestLedger、Engine、共享 drive loop；每个 Scheduler 固定 OS thread，账本约束请求恰好一次终止并禁止终止后的写入。
- infront-vllm：通过本地 IPC 的 ZMQ + MsgPack EngineCore protocol 将 EngineCoreRequest/Outputs 与自身 Request/StepOutputs 互转，复用原生 vLLM Rust frontend。
- infront-py：Python binding，Rust HTTP/tokenization/bridge 不受 GIL 限制；factory 可在 Scheduler 自己线程初始化 thread-affine 状态。
- 能力协商：ServeOptions 显式声明 sampling/logprobs 等，未支持能力在请求到达引擎前拒绝。当前 contract 不携带 transfer params 等，不能据 API 外观推断完整 vLLM 功能等价。

## 生态与技术价值

- [[community/vllm-project/vLLM/vLLM|vLLM]]：直接代码依赖；Cargo.toml 的 Rust crates 固定同一 Git revision 6e6d799e0a9345a298d10ce4d6cddb8fd3e9aff2。协议演进与上游版本兼容是维护风险。
- [[community/pegainfer-project/kern/kern|Kern]]、[[community/pegainfer-project/kern-rsi-demo/kern-rsi-demo|kern-rsi-demo]]：同一 GitHub 组织的互补组件；README 明确 infront 抽自 pegainfer，不据此声称与 Kern 或 demo 已直接集成。
- [[community/qhy991/EngineTailor/EngineTailor|EngineTailor]]、[[community/deepseek-ai/DeepInfer/DeepInfer|DeepInfer]]：技术邻接。可借鉴共享 Serving frontend + 可替换 Scheduler/Runtime contract，避免专用硬件后端重复开发服务接口。
- [[concept/inference/scheduling/Inference Scheduling|Inference Scheduling]]：提供调度执行契约与请求生命周期基础设施，不提供通用最优调度策略。
- [[concept/inference/optimization/Model-Specialized Inference Engine|Model-Specialized Inference Engine]]：可为专用引擎复用服务层，非专用引擎生成器。

## 成熟度与边界

官方 README 标注 Early；Cargo workspace version 0.1.0 不等于已发布稳定版本。提供无需 GPU 的 Rust/Python echo server；未确认 Ascend 或实际模型吞吐、PD 分离、EP、生产 SLA，SGLang gRPC adapter 仅是可扩展方向。硬件无关 contract 不等于所有芯片均已适配。组织身份明确，个人核心维护者、首次公开日期及公司归属待核实。Apache-2.0（Cargo.toml 与 README）。

## Sources

- https://github.com/pegainfer-project/infront
- https://github.com/pegainfer-project/infront/blob/main/Cargo.toml
- https://github.com/pegainfer-project/infront/tree/main/infront-engine
- https://github.com/pegainfer-project/infront/tree/main/infront-vllm
- https://github.com/pegainfer-project/infront/tree/main/infront-py
- https://github.com/pegainfer-project/infront/commits/main/
- https://github.com/vllm-project/vllm/tree/main/rust

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/scheduling/Inference Scheduling|Inference Scheduling]]

<!-- END AUTO PROJECT CONCEPTS -->
