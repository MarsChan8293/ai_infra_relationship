---
type: project
name: "FlashInfer-Ascend"
linked_people: []
layer: kernel
status: active
repository: https://gitcode.com/Ascend/flashinfer-ascend
areas: ["attention-kernels", "sparse-attention", "kernel-fusion", "quantization", "moe", "llm-inference"]
hardware: ["ascend"]
integrations: ["vLLM-Ascend"]
maturity: unknown
code_availability: public
last_verified: "2026-12"
linked_companies: []
---

# FlashInfer-Ascend

昇腾生态的推理算子库。vLLM-Ascend RFC #28718 明确将上游标识为 Ascend/flashinfer-ascend，并将 CATLASS Python DSL 算子作为 DeepSeek V4.1 的第三套候选后端。官方主仓 URL 尚未直接验证；GitCode 地址为待复核的 canonical locator，公开镜像见 Sources。与 NVIDIA FlashInfer 的代码继承、治理关系尚未核实，不建立 fork 或组织归属关系。

## 技术与集成

- vLLM-Ascend v0.34.0 发布反馈 #26812 将 flashinfer-ascend 0.1.0b2 列入目标依赖栈；不据此推断所有算子已正式发布。
- #28718：950PR/950DT 的 MLA prolog/epilogue、sparse MLA、QLI/QSLI、C2 compressor；拟与 FlashMLA 共用 528B/288B MX 1-byte scale KV 布局，区别于 CANN 默认 544B/320B。原型在 8×950DT、DP8/TP1/EP8、DSpark 5、FULL_DECODE_ONLY 下通过 446 项既有 DSA UT；非生产性能基线。
- #28746：28 Cube 核 950DT 的 MegaMHC/MegaGate，配合独立 Ascend DeepEP MegaMoE；单算子验证已披露，完整 8P+8D 端到端验收仍受上游修复阻塞。
- #25240：计划于 2027 Q1 迁移 Kimi A3/A5 的 KDA、DSA、融合投影等算子，尚非已发布能力。

## 技术关系

CATLASS 是 #28718 明确列出的算子开发依赖；FlashMLA 和 CANN 是该 RFC 中的并列后端。DeepEP 是 #28746 的配套 MoE 通信/融合算子方案，不属于 FlashInfer-Ascend 本体。原版 FlashInfer 与本项目的正式治理及代码继承关系待核实。

## Sources

- https://github.com/vllm-project/vllm-ascend/issues/28718
- https://github.com/vllm-project/vllm-ascend/issues/28746
- https://github.com/vllm-project/vllm-ascend/issues/26812
- https://github.com/vllm-project/vllm-ascend/issues/25240
- https://gitcode.com/glazee/flashinfer-ascend

维护者、许可证、首次开源日期及正式生产支持矩阵待核实。
