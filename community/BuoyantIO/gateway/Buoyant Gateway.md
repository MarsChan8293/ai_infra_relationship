---
type: project
name: Buoyant Gateway
linked_people: []
layer: gateway
status: active
repository: https://github.com/BuoyantIO/gateway
docs: https://kinference.buoyant.io/docs/getting-started/
areas: [kubernetes, request-routing, llm-serving]
integrations:
  - "Kinference"
  - "Kubernetes"
code_availability: public
maturity: unknown
last_verified: "2026-12"
linked_companies: []
---
# Buoyant Gateway

BuoyantIO 开源的 Rust Kubernetes Gateway API 实现，Apache-2.0。上游明确说明可与 [[community/Kinference-AI/kinference/Kinference|Kinference]] 配合处理推理流量，也可以独立作为标准 HTTP Gateway 使用。

## 技术定位

- 网关承担 HTTP 请求代理与响应转发；Kinference 提供推理策略、endpoint selection 与负载/KV-aware routing。二者通过公开配套接口集成，不是同一个项目。
- 官方安装指南分别部署 gateway CRDs、gateway 与 Kinference Helm charts。
- 不将其标为 KV Cache 数据面、推理引擎或已验证支持 Ascend；具体版本、模型与部署能力需独立验收。

## Sources

- https://github.com/BuoyantIO/gateway
- https://github.com/Kinference-AI/kinference
- https://kinference.buoyant.io/docs/getting-started/
