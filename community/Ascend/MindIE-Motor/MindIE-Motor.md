---
type: project
name: MindIE-Motor
linked_concepts:
  - "concept/inference/scheduling/Autoscaling"
  - "concept/inference/serving/Disaggregated Serving"
  - "concept/inference/scheduling/Inference Scheduling"
  - "concept/inference/scheduling/KV-Aware Routing"
  - "concept/inference/serving/P-D Disaggregation"
  - "concept/inference/scheduling/Request Routing"
status: active
linked_people:
  - "community/Ascend/MemCache/吕有辉"
last_verified: "2026-12"
companies: ["华为"]
company_relation: company-led
layer: runtime
hardware:
  - "ascend"
areas:
  - "inference-runtime"
  - "ascend-runtime"
integrations: []
linked_companies:
  - "company/华为/华为"
repository: https://gitcode.com/Ascend/MindIE-Motor
code_availability: public
---
# MindIE-Motor

## 项目简介
昇腾侧分布式推理服务与控制面项目，重点覆盖 Coordinator 调度、KV cache affinity、PD 分离、容量规划和 vLLM frontend 接入。

## GitCode
https://gitcode.com/Ascend/MindIE-Motor

## GitHub
未确认官方 GitHub canonical repository；本节点以官方 GitCode 仓库作为源码来源。

## 主要贡献公司
- [[company/华为/华为|华为]]：Ascend/MindIE 官方技术栈的主要开发与维护公司节点。

## 推理优化人物
[[LinWei100]]

## 生态关系
[[vLLM-Ascend]] · [[MindIE-LLM]] · [[Mooncake]]

## 集群自优化生态（2026-12）
Motor 提供多机 PD 实例部署、Coordinator 调度、观测与弹性执行；不能将 PD 配比计算或扩缩容执行直接等同于跨模型、硬件、引擎的持续自治优化。拟议分层：[[community/Ascend/msmodeling/msModeling|msModeling]] 仿真/实测配置搜索、[[community/Ascend/msserviceprofiler/msServiceProfiler|msServiceProfiler]] 真机调参与采集、[[community/cxs0507/AscendRoad/AscendRoad|AscendRoad]] 寻优流程、[[community/Ascend/msagent/msAgent|msAgent]] 集群归因、[[community/InferMatrixLab/InferRSI/InferRSI|InferRSI]] 独立实验门禁、[[community/Ascend/CANNBot/CANNBot|CANNBot]] 算子与引擎优化。除官方 profiling 文档覆盖外，不声明上述系统已完成直接集成。生产级资源隔离、候选晋级与回滚需验证或补充。

<!-- BEGIN AUTO COMMUNITY COMPANY LINKS -->
## 关联公司（自动汇总）

以下关系由公司页与本社区/项目页的显式元数据双向汇总。仅表示可核验的组织级关联，不因员工个人贡献自动推断公司治理或所有权。

- [[company/华为/华为|华为]]：公司页与社区/项目页均有显式记录；关系：`company-led`。

<!-- END AUTO COMMUNITY COMPANY LINKS -->

<!-- BEGIN AUTO PROJECT PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `projects:` / `communities:`（含兼容旧字段）反向汇总，只表示公开可核验的项目或社区参与，不自动推断雇佣、同事或治理关系。

- [[community/Ascend/MemCache/吕有辉|吕有辉]]：在 MindIE-Motor 推进 **MemCache KvEvent → kv-conductor 缓存感知调度**：kv-conductor 订阅 MemCache MetaService 的 KvEvent 广播，结合引擎 offload 事件做缓存匹配，把请求路由到已经缓存共享前缀的节点，从而提高 KV 复用并降低重复 Prefill / TTFT。

<!-- END AUTO PROJECT PEOPLE -->

<!-- BEGIN AUTO PROJECT CONCEPTS -->
## 关联概念（自动汇总）

以下概念由 canonical Concept 节点的 `projects:` 反向汇总。它表示该 Concept 页面已有直接公开证据将本项目列为实现/支持者；本区块是派生视图，不应手工维护，也不会从 `areas` 或关键词自动推断。

- [[concept/inference/scheduling/Autoscaling|Autoscaling]]
- [[concept/inference/serving/Disaggregated Serving|Disaggregated Serving]]
- [[concept/inference/scheduling/Inference Scheduling|Inference Scheduling]]
- [[concept/inference/scheduling/KV-Aware Routing|KV-Aware Routing]]
- [[concept/inference/serving/P-D Disaggregation|P-D Disaggregation]]
- [[concept/inference/scheduling/Request Routing|Request Routing]]

<!-- END AUTO PROJECT CONCEPTS -->
