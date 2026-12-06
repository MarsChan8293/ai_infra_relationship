---
type: company
name: NVIDIA
linked_people:
  - "community/ai-dynamo/Dynamo/Alec Flowers"
  - "community/ai-dynamo/Dynamo/Ishan Dhanani"
  - "community/ai-dynamo/Dynamo/Julien Mancuso"
  - "community/ai-dynamo/Dynamo/Karen Chung"
  - "community/ai-dynamo/Dynamo/Matej Kosec"
  - "community/ai-dynamo/Dynamo/Ryan McCormick"
  - "community/ai-dynamo/Dynamo/Stefan Schimanski"
  - "community/ai-dynamo/Dynamo/Sungsoo Ha"
  - "community/ai-dynamo/NIXL/Adit Ranadive"
  - "community/ai-dynamo/NIXL/Efraim Eygin"
  - "community/ai-dynamo/NIXL/Ilia Yastrebov"
  - "community/ai-dynamo/NIXL/Mikhail Brinskiy"
  - "community/ai-dynamo/NIXL/Tomer Davidor"
  - "community/flashinfer-ai/FlashInfer/aleozlx"
  - "community/flashinfer-ai/FlashInfer/Brian K. Ryu"
  - "community/flashinfer-ai/FlashInfer/Jingfan Sun"
  - "community/flashinfer-ai/FlashInfer/Yang Xu"
  - "community/flashinfer-ai/FlashInfer/叶子豪 Zihao Ye"
  - "community/NVIDIA/TensorRT-LLM/Anurag Mukkara"
  - "community/NVIDIA/TensorRT-LLM/Brian Nguyen"
  - "community/NVIDIA/TensorRT-LLM/Chang Liu"
  - "community/NVIDIA/TensorRT-LLM/Faraz Khoubsirat"
  - "community/NVIDIA/TensorRT-LLM/Xiao Wang"
  - "community/NVIDIA/TensorRT-LLM/Xin He"
  - "community/NVIDIA/TensorRT-LLM/Yao Yao"
  - "community/NVIDIA/TensorRT-LLM/Yi Zhang"
  - "community/NVIDIA/TensorRT-LLM/Yibin Li"
  - "community/NVIDIA/TensorRT-LLM/Zhaoyang Wang"
  - "community/triton-inference-server/Triton-Inference-Server/Akhil Saraswathi"
  - "community/triton-inference-server/Triton-Inference-Server/Sai Kiran Polisetty"
  - "community/triton-inference-server/Triton-Inference-Server/Yingge He"
  - "university/北京大学/Yining Shi"
projects:
  - "Dynamo"
  - "NIXL"
  - "TensorRT-LLM"
  - "Triton Inference Server"
  - "HAMi"
  - "TokenSpeed"
  - "llm-d"
  - "CUTLASS"
  - "NCCL"
  - "NVIDIA GPU Operator"
  - "NVIDIA k8s-device-plugin"
  - "Megatron-LM"
  - "KDA"
  - "AVO"
  - "KernelBlaster"
  - "TileGym"
  - "Flare"
  - "TensorRT Edge-LLM"
  - "TensorRT"
  - "TensorRT-RTX"
  - "FasterTransformer"
  - "TensorRT-LLM Backend"
  - "vLLM Backend"
  - "ModelExpress"
  - "Model Optimizer"
  - "Torch-TensorRT"
linked_projects:
  - "community/NVIDIA/AVO/AVO"
  - "community/NVIDIA/CUTLASS/CUTLASS"
  - "community/NVIDIA/FasterTransformer/FasterTransformer"
  - "community/NVIDIA/Flare/Flare"
  - "community/Project-HAMi/HAMi/HAMi"
  - "community/NVIDIA/KDA/KDA"
  - "community/NVIDIA/KernelBlaster/KernelBlaster"
  - "community/llm-d/llm-d/llm-d"
  - "community/NVIDIA/Megatron-LM/Megatron-LM"
  - "community/NVIDIA/Model-Optimizer/Model-Optimizer"
  - "community/ai-dynamo/ModelExpress/ModelExpress"
  - "community/NVIDIA/NCCL/NCCL"
  - "community/ai-dynamo/NIXL/NIXL"
  - "community/ai-dynamo/Dynamo/Dynamo"
  - "community/NVIDIA/GPU-Operator/NVIDIA-GPU-Operator"
  - "community/NVIDIA/k8s-device-plugin/NVIDIA-k8s-device-plugin"
  - "community/NVIDIA/TensorRT/TensorRT"
  - "community/NVIDIA/TensorRT-Edge-LLM/TensorRT-Edge-LLM"
  - "community/NVIDIA/TensorRT-LLM/TensorRT-LLM"
  - "community/triton-inference-server/TensorRT-LLM-Backend/TensorRT-LLM-Backend"
  - "community/NVIDIA/TensorRT-RTX/TensorRT-RTX"
  - "community/NVIDIA/TileGym/TileGym"
  - "community/lightseekorg/TokenSpeed/TokenSpeed"
  - "community/pytorch/Torch-TensorRT/Torch-TensorRT"
  - "community/triton-inference-server/Triton-Inference-Server/Triton-Inference-Server"
  - "community/triton-inference-server/vLLM-Backend/vLLM-Backend"
---
# NVIDIA

## 公司简介
NVIDIA 是当前 AI 计算基础设施最核心的 GPU、互联与软件平台厂商，CUDA、NCCL、TensorRT 等构成大量模型训练与推理系统的底座。其 AI Infra 版图已经从芯片/kernel 扩展到 LLM runtime、data movement 与集群级 inference orchestration。

## 主要贡献的社区项目
- [[community/ai-dynamo/Dynamo/Dynamo|Dynamo]]：**发起 / 主导**，数据中心级 distributed inference orchestration。
- [[community/ai-dynamo/NIXL/NIXL|NIXL]]：**发起 / 主导**，inference data movement / memory abstraction。
- [[community/NVIDIA/TensorRT-LLM/TensorRT-LLM|TensorRT-LLM]]：**公司主导维护**的 LLM runtime / kernel stack。
- [[community/NVIDIA/Flare/Flare|Flare]]：**公司开源研究原型**，面向 SM120/SM121 工作站与本地 Agent 推理。
- [[community/NVIDIA/TensorRT-Edge-LLM/TensorRT-Edge-LLM|TensorRT Edge-LLM]]：**NVIDIA 边缘 LLM/VLM Runtime**，聚焦 Jetson/DRIVE/DGX Spark 与 C++ Serving。
- [[TensorRT]]：通用神经网络推理 SDK；GitHub 提供 OSS 插件、ONNX Parser 和示例，**并非完整 GA SDK 开源**。
- [[TensorRT-RTX]]：面向 RTX PC/工作站的 TensorRT SDK 和 Runtime JIT 方案；仓库为配套开源组件。
- [[FasterTransformer]]：历史 CUDA Transformer 推理实现，README 明确表示后续开发转向 TensorRT-LLM。
- [[community/NVIDIA/Model-Optimizer/Model-Optimizer|Model Optimizer]]：NVFP4/FP8 量化、模型剪枝、蒸馏和优化导出工具，非 Serving Engine。
- [[ModelExpress]]：归属 ai-dynamo 组织，提供权重/JIT Cache 分发与启动加速（NIXL/RDMA/GDS）。
- [[TensorRT-LLM-Backend]] / [[vLLM-Backend]]：Triton 的引擎接入层，不应误当两套独立计算引擎。
- [[Torch-TensorRT]]：PyTorch 社区仓库，NVIDIA 参与维护的 PyTorch → TensorRT 编译/部署集成。

- [[community/NVIDIA/KDA/KDA|KDA]]：**NVLabs 项目**，面向 CUDA kernel research / implementation / verification / profiling / benchmark 的 agent-centric optimization workflow。
- [[community/triton-inference-server/Triton-Inference-Server/Triton-Inference-Server|Triton Inference Server]]：**公司主导维护**的 production inference server。
- [[community/Project-HAMi/HAMi/HAMi|HAMi]]：**跨公司 maintainer / accelerator ecosystem contributor**，不是 NVIDIA 独占项目。
- [[community/lightseekorg/TokenSpeed/TokenSpeed|TokenSpeed]]：LightSeek Foundation 治理下的**共同创建/工程协作方**，并通过 Dynamo 提供 day-0 backend 支持。

## 图谱中的连接
[[TensorRT-LLM]] · [[TensorRT]] · [[TensorRT-RTX]] · [[TensorRT-Edge-LLM]] · [[Model-Optimizer]] · [[ModelExpress]] · [[Torch-TensorRT]] · [[TensorRT-LLM-Backend]] · [[vLLM-Backend]] · [[community/NVIDIA/KDA/KDA|KDA]] · [[community/triton-inference-server/Triton-Inference-Server/Triton-Inference-Server|Triton Inference Server]] · [[Dynamo]] · [[NIXL]] · [[FlashInfer]] · [[vLLM]] · [[SGLang]]。其中 TensorRT-LLM/Triton 是 NVIDIA 主导项目，Dynamo/NIXL 在 ai-dynamo 组织开放开发；与 vLLM/SGLang 的关系则更多是生态适配与合作，需按人物证据单独建边。

<!-- BEGIN AUTO COMPANY PEOPLE -->
## 关联人物（自动汇总）

以下人物由其 `current_affiliations:` 与/或 `public_email` 企业域名规则反向汇总。邮箱域名证据表示可核验的组织关联，但不会单独推断当前任职、职级、直属汇报或团队归属。

- [[community/ai-dynamo/Dynamo/Alec Flowers|Alec Flowers]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/Dynamo/Ishan Dhanani|Ishan Dhanani]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]：Senior Deep Learning Algorithms Engineer
- [[community/ai-dynamo/Dynamo/Julien Mancuso|Julien Mancuso]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/Dynamo/Karen Chung|Karen Chung]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/Dynamo/Matej Kosec|Matej Kosec]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]：Senior Deep Learning Algorithms Engineer
- [[community/ai-dynamo/Dynamo/Ryan McCormick|Ryan McCormick]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]：AI inference systems
- [[community/ai-dynamo/Dynamo/Stefan Schimanski|Stefan Schimanski]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]] Dynamo Engineering
- [[community/ai-dynamo/Dynamo/Sungsoo Ha|Sungsoo Ha]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/NIXL/Adit Ranadive|Adit Ranadive]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]：Senior Software Architect，Networking Software Advanced Development Group
- [[community/ai-dynamo/NIXL/Efraim Eygin|Efraim Eygin]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/NIXL/Ilia Yastrebov|Ilia Yastrebov]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/NIXL/Mikhail Brinskiy|Mikhail Brinskiy]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/ai-dynamo/NIXL/Tomer Davidor|Tomer Davidor]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/flashinfer-ai/FlashInfer/aleozlx|Alex Yang]]：人物页 `current_affiliations:` 明确记录。
- [[community/flashinfer-ai/FlashInfer/Brian K. Ryu|Brian K. Ryu]]：人物页 `current_affiliations:` 明确记录。
- [[community/flashinfer-ai/FlashInfer/Jingfan Sun|Jingfan Sun]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]：Software Engineer
- [[community/flashinfer-ai/FlashInfer/Yang Xu|Yang Xu]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/flashinfer-ai/FlashInfer/叶子豪 Zihao Ye|叶子豪（Zihao Ye）]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]：AI Compiler 工程方向
- [[community/NVIDIA/TensorRT-LLM/Anurag Mukkara|Anurag Mukkara]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Brian Nguyen|Brian Nguyen]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Chang Liu|Chang Liu]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Faraz Khoubsirat|Faraz Khoubsirat]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Xiao Wang|Xiao Wang]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Xin He|Xin He]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Yao Yao|Yao Yao]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Yi Zhang|Yi Zhang]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Yibin Li|Yibin Li]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/NVIDIA/TensorRT-LLM/Zhaoyang Wang|Zhaoyang Wang]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/triton-inference-server/Triton-Inference-Server/Akhil Saraswathi|Akhil Saraswathi]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/triton-inference-server/Triton-Inference-Server/Sai Kiran Polisetty|Sai Kiran Polisetty]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[community/triton-inference-server/Triton-Inference-Server/Yingge He|Yingge He]]：人物页 `current_affiliations:` 明确记录；[[NVIDIA]]
- [[university/北京大学/Yining Shi|Yining Shi]]：人物页 `current_affiliations:` 明确记录。

<!-- END AUTO COMPANY PEOPLE -->

<!-- BEGIN AUTO COMPANY COMMUNITY LINKS -->
## 社区 / 开源项目关联（自动汇总）

以下关系由公司页与社区/项目页的显式元数据双向汇总。员工个人参与不会自动升级为公司官方关系。

- [[community/NVIDIA/AVO/AVO|AVO]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/CUTLASS/CUTLASS|CUTLASS]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/FasterTransformer/FasterTransformer|FasterTransformer]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/Flare/Flare|Flare]]：公司页与社区/项目页均有显式记录。
- [[community/Project-HAMi/HAMi/HAMi|HAMi]]：公司页与社区/项目页均有显式记录；关系：`cross-company-maintainer-network`。
- [[community/NVIDIA/KDA/KDA|KDA]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/KernelBlaster/KernelBlaster|KernelBlaster]]：公司页与社区/项目页均有显式记录。
- [[community/llm-d/llm-d/llm-d|llm-d]]：公司页与社区/项目页均有显式记录；关系：`founding-contributors`。
- [[community/NVIDIA/Megatron-LM/Megatron-LM|Megatron-LM]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/Model-Optimizer/Model-Optimizer|Model Optimizer]]：公司页与社区/项目页均有显式记录。
- [[community/ai-dynamo/ModelExpress/ModelExpress|ModelExpress]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/NCCL/NCCL|NCCL]]：公司页与社区/项目页均有显式记录。
- [[community/ai-dynamo/NIXL/NIXL|NIXL]]：公司页与社区/项目页均有显式记录；关系：`company-led`。
- [[community/ai-dynamo/Dynamo/Dynamo|NVIDIA Dynamo]]：公司页与社区/项目页均有显式记录；关系：`company-led`。
- [[community/NVIDIA/GPU-Operator/NVIDIA-GPU-Operator|NVIDIA GPU Operator]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/k8s-device-plugin/NVIDIA-k8s-device-plugin|NVIDIA k8s-device-plugin]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/TensorRT/TensorRT|TensorRT]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/TensorRT-Edge-LLM/TensorRT-Edge-LLM|TensorRT Edge-LLM]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/TensorRT-LLM/TensorRT-LLM|TensorRT-LLM]]：公司页与社区/项目页均有显式记录；关系：`company-led`。
- [[community/triton-inference-server/TensorRT-LLM-Backend/TensorRT-LLM-Backend|TensorRT-LLM Backend]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/TensorRT-RTX/TensorRT-RTX|TensorRT-RTX]]：公司页与社区/项目页均有显式记录。
- [[community/NVIDIA/TileGym/TileGym|TileGym]]：公司页与社区/项目页均有显式记录。
- [[community/lightseekorg/TokenSpeed/TokenSpeed|TokenSpeed]]：公司页与社区/项目页均有显式记录；关系：`cross-company-co-creation`。
- [[community/pytorch/Torch-TensorRT/Torch-TensorRT|Torch-TensorRT]]：公司页与社区/项目页均有显式记录。
- [[community/triton-inference-server/Triton-Inference-Server/Triton-Inference-Server|Triton Inference Server]]：公司页与社区/项目页均有显式记录；关系：`company-led`。
- [[community/triton-inference-server/vLLM-Backend/vLLM-Backend|vLLM Backend]]：公司页与社区/项目页均有显式记录。

<!-- END AUTO COMPANY COMMUNITY LINKS -->
