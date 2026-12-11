---
type: project
name: "msServiceProfiler"
linked_people: []
layer: optimization
status: active
maturity: unknown
code_availability: public
repository: https://github.com/Ascend/msserviceprofiler
docs: https://github.com/Ascend/msserviceprofiler/blob/master/docs/zh/user_guide/serviceparam_optimizer_instruct.md
areas:
  - serving-profiling
  - serving-autotuning
  - pso-search
  - distributed-deployment
  - benchmark
  - performance-diagnostics
hardware:
  - ascend
last_verified: "2026-12"
linked_companies: []
---

# msServiceProfiler

## 项目简介
MindStudio 服务化性能调优工具，包含请求级性能采集、分析、专家建议及 Serviceparam Optimizer。自动参数寻优属于确定性搜索工具，不要求 LLM Agent 直接决定候选。

## 核心机制
`ms_serviceparam_optimizer/` 提供参数搜索组件。官方使用文档明确提供 `--deploy_policy multiple` 多机部署选项、引擎和 benchmark 策略。配合 PSO、候选剪枝与真实性能测量，形成配置级实验闭环。性能采集支持 MindIE Motor、vLLM-Ascend、SGLang 的文档证据，不应据此断言每个框架都支持所有自动寻优功能。

## 边界
具体优化器版本、引擎、模型和 NPU 型号需逐项核验；950 系列与 DeepSeek V4.1 Flash 不默认视为已验证。多机部署不等于在线全局 PD 配比自动调整或生产级回滚。与 [[community/Ascend/msmodeling/msModeling|msModeling / OptiX]] 存在功能重叠，评估时须按版本区分，不将二者重复当作独立搜索收益。

## 技术关系
[[community/Ascend/MindIE-Motor/MindIE-Motor|MindIE-Motor]]（服务化 profiling 文档覆盖）；[[concept/inference/optimization/Agentic Inference Optimization|Agentic Inference Optimization]] 的确定性搜索子组件候选；[[community/Ascend/msagent/msAgent|msAgent]]（诊断互补）；[[community/cxs0507/AscendRoad/AscendRoad|AscendRoad]]（部署、寻优工作流互补）。除明确文档覆盖外不推断已集成。

## 来源
- https://github.com/Ascend/msserviceprofiler
- https://github.com/Ascend/msserviceprofiler/blob/master/docs/zh/user_guide/serviceparam_optimizer_instruct.md
- https://github.com/Ascend/msserviceprofiler/blob/master/docs/en/dir_structure.md
- https://mindstudio-docs-2610.readthedocs.io/zh-cn/latest/msserviceprofiler/docs/zh/quick_start/
