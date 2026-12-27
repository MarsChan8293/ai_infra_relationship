# Software Project Index

Automatically generated from every canonical Markdown node with `type: project` under `company/`, `community/`, and `university/`.

- Projects: 289
- Source roots: community 261 · company 14 · university 14
- Fine-grained `layer` metadata is preserved in the table; portal sections fold those layers into a stable navigation taxonomy.
- Concepts are not included; they remain in `ai_infra_docs/software/concepts`.

## Browse by technology layer

| Layer | Projects |
| --- | ---: |
| [Inference Engine](#inference-engine) | 48 |
| [Distributed Serving](#distributed-serving) | 32 |
| [Gateway / Routing](#gateway) | 4 |
| [KV Cache](#kv-cache) | 12 |
| [Storage](#storage) | 4 |
| [Communication / Data Movement](#communication) | 15 |
| [Runtime / Framework](#runtime) | 41 |
| [Kernel / Operator](#kernel) | 14 |
| [Compiler / DSL](#compiler) | 17 |
| [Training / Post-training](#training) | 16 |
| [Scheduler / Orchestration](#scheduler) | 8 |
| [Device / Resource](#device-resource) | 6 |
| [Benchmark / Profiling](#benchmark) | 8 |
| [Ecosystem](#ecosystem) | 2 |
| [Inference Optimization](#optimization) | 54 |
| [Other](#other) | 8 |

## inference-engine

**Inference Engine** · 48 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/infinigence/ApxInf/ApxInf]] | inference-engine | active | edge-inference, embodied-ai, vla, vlm, world-model | `infinigence` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ApxInf) |
| [[community/Avarok-Cybersecurity/Atlas/Atlas]] | inference-engine | active | rust-runtime, dedicated-inference-engine, dgx-spark, nvfp4, fp8 | `Avarok-Cybersecurity` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Atlas) |
| [[community/jesdga95/Basalt/Basalt]] | inference-engine | active | blackwell-sm120, moe-expert-offload, nvidia-cuda, low-vram-inference, cpu-gpu-hybrid | `jesdga95` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Basalt) |
| [[community/thu-pacman/Chitu/Chitu]] | inference-engine |  | llm-serving, inference-engine, heterogeneous-compute, quantization, distributed-serving | `thu-pacman` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Chitu) |
| [[community/JustVugg/Colibri/Colibri]] | inference-engine | active | local-inference, moe-expert-offload, ssd-streaming, cpu-gpu-hybrid, dgx-spark | `JustVugg` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Colibri) |
| [[community/deepseek-ai/DeepInfer/DeepInfer]] | inference-engine | active | deepseek-v4.1-flash, llm-inference, attention-data-parallel, context-parallelism, expert-parallelism | `deepseek-ai` | 5 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepInfer) |
| [[community/HawkBearPig/DGPP/DGPP]] | inference-engine | active | dgx-spark, cpp-cuda-runtime, tensor-parallel, roce, nvfp4 | `HawkBearPig` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DGPP) |
| [[community/antirez/ds4/ds4]] | inference-engine | active | dedicated-inference-engine, llm-inference, cuda-kernel, ssd-streaming, dgx-spark | `antirez` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ds4) |
| [[community/tpurtell/DS41RT/DS41RT]] | inference-engine | active | heterogeneous-inference, attention-ffn-disaggregation, dgx-spark, rtx-pro-6000, roce | `tpurtell` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DS41RT) |
| [[community/Edge0-AI/Edge0/Edge0]] | inference-engine | active | moe-inference, ssd-expert-offload, expert-streaming, routing-prediction, int4 | `Edge0-AI` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Edge0) |
| [[community/rdaum/Eider/Eider]] | inference-engine | active | dgx-spark, rust-runtime, cuda-kernel, nvfp4, low-footprint | `rdaum` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Eider) |
| [[community/NVIDIA/FasterTransformer/FasterTransformer]] | inference-engine | deprecated | transformer-inference, cuda-kernels, legacy-inference-engine | `NVIDIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FasterTransformer) |
| [[community/NVIDIA/Flare/Flare]] | inference-engine | active | local-inference, agent-serving, model-preparation, cuda-graph, kv-cache | `NVIDIA` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Flare) |
| [[university/浙江大学/FloE]] | inference-engine |  | llm-inference, moe, memory-optimization, parameter-offload, pcie | `university:浙江大学` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FloE) |
| [[community/FlashML-org/FreeToken/FreeToken]] | inference-engine |  | llm-inference, moe-inference, edge-inference, cpu-gpu-coexecution, expert-caching | `FlashML-org` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FreeToken) |
| [[community/kindlingai/gr8/gr8]] | inference-engine | active | dgx-spark, native-cuda, roce, tensor-parallel, glm | `kindlingai` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=gr8) |
| [[university/浙江大学/HMI]] | inference-engine |  | multi-tenant-serving, memory-management, parameter-swapping, prefetch, pipeline | `university:浙江大学` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=HMI) |
| [[community/gpillon/Ignis/Ignis]] | inference-engine | active | rtx-pro-6000, blackwell-sm120, agent-serving, rust-runtime, nvfp4 | `gpillon` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Ignis) |
| [[community/InfiniTensor/InfiniLM]] | inference-engine |  | llm-inference, paged-attention, cuda-graph, tensor-parallel, pipeline-parallel | `InfiniTensor` | 0 | 7 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniLM) |
| [[community/InfiniTensor/InfiniTensor]] | inference-engine |  | inference-engine, tensor-compiler, hardware-backend, heterogeneous-compute, cuda-graph | `InfiniTensor` | 0 | 7 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniTensor) |
| [[community/pegainfer-project/kern/kern]] | inference-engine | active | llm-inference, dedicated-inference-engine, inference-framework-generation, agentic-inference-optimization, inference-rsi | `pegainfer-project` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Kern) |
| [[community/kvcache-ai/KTransformers/KTransformers]] | inference-engine | active | heterogeneous-inference, cpu-gpu-offload, moe-inference | `kvcache-ai` | 0 | 18 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KTransformers) |
| [[company/Together AI/Ladder Residual]] | inference-engine |  | llm-inference, tensor-parallelism, communication-overlap, distributed-inference, tensor-parallel-inference | `company:Together AI` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Ladder%20Residual) |
| [[community/ModelTC/LightLLM/LightLLM]] | inference-engine | active | llm-serving, distributed-inference, token-generation | `ModelTC` | 0 | 9 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LightLLM) |
| [[university/香港中文大学/LiveServe]] | inference-engine |  | realtime-serving, multimodal-serving, kv-cache, scheduling, audio-serving | `university:香港中文大学` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LiveServe) |
| [[community/ggml-org/llama.cpp/llama.cpp]] | inference-engine | active | llm-inference, vlm-inference, local-inference, edge-inference, quantization | `ggml-org` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=llama.cpp) |
| [[community/InternLM/LMDeploy/LMDeploy]] | inference-engine |  | llm-inference, model-serving, quantization, cuda-kernels, kv-cache | `InternLM` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LMDeploy) |
| [[community/Metrale/Metrale-Engine/Metrale-Engine]] | inference-engine | active | rust-runtime, cuda-kernel, dgx-spark, dedicated-inference-engine, nvfp4 | `Metrale` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Metrale%20Engine) |
| [[community/Ascend/MindIE-LLM/MindIE-LLM]] | inference-engine | active | llm-inference, ascend-inference | `Ascend` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MindIE-LLM) |
| [[community/Ascend/MindIE-SD/MindIE-SD]] | inference-engine | active | diffusion-inference, ascend-inference | `Ascend` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MindIE-SD) |
| [[university/UC Berkeley/MoE-Lightning]] | inference-engine |  | moe-inference, heterogeneous-inference, cpu-gpu-offloading, memory-optimization | `university:UC Berkeley` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MoE-Lightning) |
| [[community/ollama/Ollama/Ollama]] | inference-engine |  | local-inference, hybrid-inference, model-serving, model-management, gguf | `ollama` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Ollama) |
| [[company/Intel/OpenVINO GenAI]] | inference-engine |  | llm-inference, genai, continuous-batching, kv-cache, speculative-decoding | `company:Intel` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=OpenVINO%20GenAI) |
| [[community/open-agent-infra/RSInfer/RSInfer]] | inference-engine | active | llm-inference, agentic-inference-optimization, model-specialized-inference-engine, transactional-hot-reload, modular-runtime | `open-agent-infra` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=RSInfer) |
| [[community/sgl-project/SGLang/SGLang]] | inference-engine | active | continuous-batching, radix-attention, prefix-caching, tensor-parallel, expert-parallel | `sgl-project` | 5 | 31 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SGLang) |
| [[community/siliconflow/SiliconLLM/SiliconLLM]] | inference-engine |  |  | `siliconflow` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SiliconLLM) |
| [[community/gittensor-ai-lab/SparkInfer/SparkInfer]] | inference-engine | active | rtx-pro-6000, blackwell-sm120, native-cuda, moe-inference, automated-optimization | `gittensor-ai-lab` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SparkInfer) |
| [[community/incoai/Splash/Splash]] | inference-engine | active | local-inference, apple-silicon, metal-kernels, speculative-decoding, continuous-batching | `incoai` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Splash) |
| [[community/interestingLSY/swiftLLM/swiftLLM]] | inference-engine |  | llm-serving, inference-engine, triton, paged-attention, scheduling | `interestingLSY` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SwiftLLM) |
| [[community/ashhart/TensorFold/TensorFold]] | inference-engine | active | local-inference, openai-compatible-api, model-specific-kernels, speculative-decoding, multi-token-prediction | `ashhart` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorFold) |
| [[community/NVIDIA/TensorRT-Edge-LLM/TensorRT-Edge-LLM]] | inference-engine | active | edge-inference, llm-inference, multimodal-inference, cpp-runtime, nvfp4 | `NVIDIA` | 2 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorRT%20Edge-LLM) |
| [[community/NVIDIA/TensorRT-LLM/TensorRT-LLM]] | inference-engine | active | tensorrt-engine, quantization, speculative-decoding, tensor-parallel, expert-parallel | `NVIDIA` | 4 | 10 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorRT-LLM) |
| [[community/sf-stav/veloGB10/veloGB10]] | inference-engine | active | dgx-spark, rust-runtime, tensor-parallel, roce, nvfp4 | `sf-stav` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=veloGB10) |
| [[community/vllm-project/vLLM/vLLM]] | inference-engine | active | continuous-batching, paged-kv-cache, prefix-caching, speculative-decoding, tensor-parallel | `vllm-project` | 8 | 29 | 6 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vLLM) |
| [[community/vllm-project/vLLM-Ascend/vLLM-Ascend]] | inference-engine | active | ascend-inference, vllm-backend | `vllm-project` | 1 | 17 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vLLM-Ascend) |
| [[community/vllm-project/vLLM-Omni/vLLM-Omni]] | inference-engine |  | multimodal-inference, disaggregated-inference, diffusion-serving, realtime-serving, data-transfer | `vllm-project` | 0 | 7 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vLLM-Omni) |
| [[community/ThinkFlowLab/vllm-rlt/vllm-rlt]] | inference-engine | active | recurrent-language-model, loop-level-continuous-batching, adaptive-compute, depth-aware-kv-cache, prefix-caching | `ThinkFlowLab` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vllm-rlt) |
| [[community/xLLM-AI/xLLM/xLLM]] | inference-engine | active | llm-inference, heterogeneous-inference, chinese-ai-accelerators, service-engine-decoupling, kv-cache | `xLLM-AI` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=xLLM) |

## distributed-serving

**Distributed Serving** · 32 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/openJiuwen-ai/AgentInfer/AgentInfer]] | distributed-serving | active | agentic-inference, agent-aware-scheduling, semantic-routing, request-routing, kv-cache-management | `openJiuwen-ai` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AgentInfer) |
| [[community/vllm-project/AIBrix/AIBrix]] | distributed-serving | active | llm-infrastructure, model-serving, autoscaling, request-routing, kubernetes | `vllm-project` | 1 | 7 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AIBrix) |
| [[community/bentoml/BentoML/BentoML]] | distributed-serving | active | model-serving, api-service, autoscaling, packaging | `bentoml` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=BentoML) |
| [[company/月之暗面/checkpoint-engine]] | distributed-serving | active | reinforcement-learning, weight-transfer, checkpoint-loading, distributed-training, inference-serving | `company:月之暗面` | 3 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Checkpoint%20Engine) |
| [[community/LLMServe/DistServe/DistServe]] | distributed-serving |  | llm-serving, prefill-decode-disaggregation, scheduling, slo, distributed-inference | `LLMServe` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DistServe) |
| [[community/mit-han-lab/Evolving Infra/Evolving Infra]] | distributed-serving | active | agent-adaptive-serving, dynamic-pd-allocation, inference-scheduling, agent-aware-kv-management, distributed-kv-cache | `mit-han-lab` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Evolving%20Infra) |
| [[company/基流科技/Expert-as-a-Service]] | distributed-serving | unknown | moe-serving, expert-disaggregation, elastic-serving, fault-tolerance, p2p-communication | `company:基流科技` | 0 | 5 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Expert-as-a-Service) |
| [[community/lmsys-org/FastChat/FastChat]] | distributed-serving |  | llm-serving, openai-compatible-api, model-serving, distributed-serving, evaluation | `lmsys-org` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FastChat) |
| [[university/清华大学/FastDecode]] | distributed-serving |  | llm-serving, heterogeneous-inference, kv-cache, cpu-gpu-pipeline | `university:清华大学` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FastDecode) |
| [[university/Carnegie Mellon University/Catalyst Group/FlexFlow Serve]] | distributed-serving | active | llm-serving, speculative-decoding, distributed-inference, cpu-offload, quantization | `university:Carnegie Mellon University` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlexFlow%20Serve) |
| [[community/kubernetes-sigs/Gateway-API-Inference-Extension/Gateway-API-Inference-Extension]] | distributed-serving | active | inference-pool, inference-aware-routing, gateway-api, multi-cluster-routing, kubernetes | `kubernetes-sigs` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Gateway%20API%20Inference%20Extension) |
| [[community/gpustack/GPUStack/GPUStack]] | distributed-serving | active | gpu-cluster, model-serving, inference-orchestration, heterogeneous-compute, model-gateway | `gpustack` | 9 | 5 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GPUStack) |
| [[community/openFuyao/InferNex/InferNex]] | distributed-serving | active | distributed-inference, inference-scheduling, kv-aware-routing, autoscaling, ascend-inference | `openFuyao` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InferNex) |
| [[community/kserve/KServe/KServe]] | distributed-serving | active | kubernetes-model-serving, llm-inference-service, autoscaling, inference-routing, kubernetes | `kserve` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KServe) |
| [[university/上海交通大学/KunServe]] | distributed-serving |  | llm-serving, memory-management, kv-cache, resource-management, elasticity | `university:上海交通大学` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KunServe) |
| [[community/BerriAI/LiteLLM/LiteLLM]] | distributed-serving | active | llm-gateway, provider-routing, rate-limiting, cost-tracking, openai-compatible-proxy | `BerriAI` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LiteLLM) |
| [[community/llm-d/llm-d/llm-d]] | distributed-serving | active | request-routing, kv-aware-routing, pd-disaggregation, worker-pool-orchestration, kubernetes | `llm-d` | 4 | 15 | 5 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=llm-d) |
| [[community/Etelis/llm-d-resiliency-manager/llm-d-resiliency-manager]] | distributed-serving | active | fault-tolerance, failure-recovery, expert-parallel, rank-exclusion, routing-coordination | `Etelis` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=llm-d-resiliency-manager) |
| [[community/LoongServe/LoongServe/LoongServe]] | distributed-serving |  | llm-serving, long-context, sequence-parallelism, kv-cache, scheduling | `LoongServe` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LoongServe) |
| [[community/ai-dynamo/ModelExpress/ModelExpress]] | distributed-serving | active | weight-loading, model-startup, p2p-rdma, jit-cache-transfer, gpudirect-storage | `ai-dynamo` | 5 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ModelExpress) |
| [[community/modelsphere/ModelSphere/ModelSphere]] | distributed-serving | active | kubernetes, llm-serving, cache-aware-routing, autoscaling, pd-disaggregation | `modelsphere` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ModelSphere) |
| [[community/ai-dynamo/Dynamo/Dynamo]] | distributed-serving | active | distributed-inference, disaggregated-serving, kv-aware-routing, cache-management, autoscaling | `ai-dynamo` | 5 | 11 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NVIDIA%20Dynamo) |
| [[community/ome-projects/OME/OME]] | distributed-serving | unknown | inference-serving | `ome-projects` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=OME) |
| [[community/ray-project/Ray-Serve/Ray-Serve]] | distributed-serving | active | distributed-serving, autoscaling, multi-model, pd-disaggregation, prefix-aware-routing | `ray-project` | 2 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Ray%20Serve) |
| [[community/lmsys-org/S-LoRA/S-LoRA]] | distributed-serving |  | llm-serving, lora, adapter-serving, memory-management, batching | `lmsys-org` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=S-LoRA) |
| [[community/spark-arena/SparkRun/SparkRun]] | distributed-serving | active | dgx-spark, deployment, multi-node-inference, recipe-management, cluster-management | `spark-arena` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SparkRun) |
| [[community/hyukudan/TensorMeld/TensorMeld]] | distributed-serving | active | heterogeneous-inference, pd-disaggregation, placement-planning, kv-transfer, topology-aware-scheduling | `hyukudan` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorMeld) |
| [[community/triton-inference-server/TensorRT-LLM-Backend/TensorRT-LLM-Backend]] | distributed-serving | maintenance | triton-backend, model-serving, inflight-batching, tensorrt-llm | `triton-inference-server` | 2 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorRT-LLM%20Backend) |
| [[community/triton-inference-server/Triton-Inference-Server/Triton-Inference-Server]] | distributed-serving | active | model-serving, dynamic-batching, multi-framework-serving | `triton-inference-server` | 3 | 4 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Triton%20Inference%20Server) |
| [[community/triton-inference-server/vLLM-Backend/vLLM-Backend]] | distributed-serving | active | triton-backend, vllm-serving, inflight-batching, paged-attention | `triton-inference-server` | 2 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vLLM%20Backend) |
| [[community/vllm-project/production-stack/vLLM Production Stack]] | distributed-serving | active | vllm-production-deployment, kubernetes, request-routing, kv-cache-offloading, observability | `vllm-project` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vLLM%20Production%20Stack) |
| [[community/xLLM-AI/xLLM-service/xLLM-service]] | distributed-serving | active | cluster-serving, request-scheduling, pd-disaggregation, epd-disaggregation, online-offline-scheduling | `xLLM-AI` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=xLLM-service) |

## gateway

**Gateway / Routing** · 4 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/BuoyantIO/gateway/Buoyant Gateway]] | gateway | active | kubernetes, request-routing, llm-serving | `BuoyantIO` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Buoyant%20Gateway) |
| [[community/deepseek-ai/DeepSeek-Infra/deepseek-recipe]] | gateway |  | llm-serving, api-protocol, prompt-encoding, response-parsing, rust | `deepseek-ai` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=deepseek-recipe) |
| [[community/Kinference-AI/kinference/Kinference]] | gateway | active | kubernetes, llm-serving, request-routing, kv-aware-routing, load-aware-routing | `Kinference-AI` | 3 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Kinference) |
| [[community/lmsys-org/RouteLLM/RouteLLM]] | gateway |  | llm-routing, inference-cost, model-selection, preference-learning, serving | `lmsys-org` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=RouteLLM) |

## kv-cache

**KV Cache** · 12 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/deepseek-ai/DualPath/DualPath]] | kv-cache |  | agentic-inference, llm-serving, kv-cache, disaggregated-serving, storage-io | `deepseek-ai` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DualPath) |
| [[community/taco-project/FlexKV/FlexKV]] | kv-cache |  | kv-cache, distributed-storage, multi-level-cache, rdma, data-movement | `taco-project` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlexKV) |
| [[community/vllm-project/Jenga/Jenga]] | kv-cache |  | llm-serving, memory-management, kv-cache, heterogeneous-models, heterogeneous-memory-management | `vllm-project` | 0 | 5 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Jenga) |
| [[community/thu-pacman/Lethe/Lethe]] | kv-cache |  | llm-serving, kv-cache, reasoning-models, cache-pruning, memory-efficiency | `thu-pacman` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Lethe) |
| [[community/LMCache/LMCache/LMCache]] | kv-cache | active | kv-cache, distributed-kv-cache, offloading, storage-backend, p2p | `LMCache` | 3 | 19 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LMCache) |
| [[community/Deep-Spark/lmcache-iluvatar/lmcache-iluvatar]] | kv-cache |  |  | `Deep-Spark` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=lmcache-iluvatar) |
| [[community/Ascend/MemCache/MemCache]] | kv-cache |  | kv-cache, distributed-storage, prefix-cache, memory-pooling, disaggregated-serving | `Ascend` | 0 | 14 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MemCache) |
| [[community/MiniMax-AI/MFlashKV/MFlashKV]] | kv-cache | active | kv-cache, gpu-storage, nvme, ssd-offload, storage-runtime | `MiniMax-AI` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MFlashKV) |
| [[community/kvcache-ai/Mooncake/Mooncake]] | kv-cache | active | kv-cache, disaggregated-serving, rdma, data-movement, distributed-storage | `kvcache-ai` | 2 | 21 | 2 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Mooncake) |
| [[community/novitalabs/pegaflow/pegaflow]] | kv-cache | active | kv-cache, kv-offloading, tiered-cache, rdma, ssd-cache | `novitalabs` | 3 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=PegaFlow) |
| [[community/xPU-IO/Tutti/Tutti]] | kv-cache |  | kv-cache, gpu-storage, nvme, ssd-offload, llm-serving | `xPU-IO` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Tutti) |
| [[community/openEuler/openYuanRong/YuanRong DataSystem]] | kv-cache |  | distributed-cache, kv-cache, hbm, dram, ssd | `openEuler` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=YuanRong%20DataSystem) |

## storage

**Storage** · 4 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/deepseek-ai/DeepSeek-Infra/3FS]] | storage | active | distributed-file-system, high-throughput-storage, linux | `deepseek-ai` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=3FS) |
| [[university/厦门大学/GeminiFS]] | storage |  | gpu-storage, filesystem, nvme, direct-storage, ml-systems | `university:厦门大学` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GeminiFS) |
| [[community/pegainfer-project/pegastore/pegastore]] | storage | active | topology-aware-storage, numa, gpu-memory, rdma, kv-cache | `pegainfer-project` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=pegastore) |
| [[community/xPU-IO/Phoenix/Phoenix]] | storage |  | gpu-storage, direct-storage-io, nvme, p2p-dma, kv-cache | `xPU-IO` | 2 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Phoenix) |

## communication

**Communication / Data Movement** · 15 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/deepseek-ai/DeepSeek-Infra/DeepEP]] | communication | active | expert-parallel, all-to-all, moe-dispatch, moe-combine, low-latency | `deepseek-ai` | 1 | 9 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepEP) |
| [[community/deepseek-ai/DeepSeek-Infra/DeepEP-Ascend]] | communication | active | expert-parallel, all-to-all, moe-dispatch, moe-combine, pipeline-communication | `deepseek-ai` | 4 | 8 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepEP-Ascend) |
| [[community/flagos-ai/FlagCX/FlagCX]] | communication | active | collective-communication, heterogeneous-computing, distributed-training, distributed-inference, heterogeneous-communication | `flagos-ai` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagCX) |
| [[company/基流科技/HetCCL]] | communication | unknown | collective-communication, heterogeneous-communication, mixed-vendor, rdma, distributed-training | `company:基流科技` | 0 | 4 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=HetCCL) |
| [[community/InfiniTensor/InfiniCCL]] | communication |  | collective-communication, distributed-systems, nccl, hccl, cncl | `InfiniTensor` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniCCL) |
| [[community/Ascend/MemFabric/MemFabric]] | communication |  | memory-pooling, data-movement, disaggregated-serving, kv-cache, rdma | `Ascend` | 0 | 6 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MemFabric) |
| [[company/月之暗面/MoonEP]] | communication | active | expert-parallelism, communication, moe | `company:月之暗面` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MoonEP) |
| [[community/MetaX-MACA/MXDeepEP/MXDeepEP]] | communication |  |  | `MetaX-MACA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MXDeepEP) |
| [[community/NVIDIA/NCCL/NCCL]] | communication | active | all-reduce, all-gather, reduce-scatter, broadcast, point-to-point | `NVIDIA` | 3 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NCCL) |
| [[community/ai-dynamo/NIXL/NIXL]] | communication | active | point-to-point-transfer, memory-storage-abstraction, plugin-backends, gpu-direct, storage | `ai-dynamo` | 4 | 9 | 2 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NIXL) |
| [[community/ROCm/RCCL/RCCL]] | communication | active | all-reduce, all-gather, reduce-scatter, all-to-all, point-to-point | `ROCm` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=RCCL) |
| [[community/kvcache-ai/Mooncake/TENT]] | communication |  | data-movement, rdma, heterogeneous-interconnect, fault-tolerance, disaggregated-serving | `kvcache-ai` | 0 | 5 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TENT) |
| [[community/OpenUCX/UCX/UCX]] | communication | active | rdma, tcp, shared-memory, gpu-memory, communication-abstraction | `OpenUCX` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=UCX) |
| [[community/sii-research/VCCL/VCCL]] | communication | active | collective-communication, accelerator-communication | `sii-research` | 0 | 6 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=VCCL) |
| [[community/openEuler/openYuanRong/YuanRong TransferEngine]] | communication |  | data-transfer, rdma, roce, npu, kv-transfer | `openEuler` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=YuanRong%20TransferEngine) |

## runtime

**Runtime / Framework** · 41 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/Ascend/CANN/CANN]] | runtime |  |  | `Ascend` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CANN) |
| [[community/cloud-hypervisor/Cloud-Hypervisor/Cloud-Hypervisor]] | runtime | unknown | agent-sandbox | `cloud-hypervisor` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Cloud%20Hypervisor) |
| [[community/cordiverse/Cordis/Cordis]] | runtime | active | plugin-meta-framework, spatiotemporal-composability, dependency-injection, typed-events, reversible-effects | `cordiverse` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Cordis) |
| [[community/NVIDIA/CUTLASS/CUTLASS]] | runtime | active | gemm, cute, cuda-templates, python-dsl | `NVIDIA` | 1 | 7 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CUTLASS) |
| [[community/deepseek-ai/DeepSeek-Infra/DeepGEMM]] | runtime | active | gemm, fp8, fp4, moe-kernels, jit | `deepseek-ai` | 1 | 11 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepGEMM) |
| [[community/deepseek-ai/DeepSeek-Infra/DeepGEMM-Ascend]] | runtime | active | gemm, grouped-gemm, fp8, fp4, moe-kernels | `deepseek-ai` | 4 | 13 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepGEMM-Ascend) |
| [[community/deepseek-ai/DeepSeek-Harness/DeepSeek-Harness]] | runtime | active | agent-harness, plugin-runtime, agent-loop, tool-orchestration, session-runtime | `deepseek-ai` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepSeek%20Harness) |
| [[community/Deep-Spark/DeepSparkInference/DeepSparkInference]] | runtime |  |  | `Deep-Spark` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepSparkInference) |
| [[community/e2b-dev/E2B/E2B]] | runtime | unknown | agent-sandbox | `e2b-dev` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=E2B) |
| [[community/firecracker-microvm/Firecracker/Firecracker]] | runtime | unknown | agent-sandbox | `firecracker-microvm` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Firecracker) |
| [[community/flagos-ai/FlagAttention/FlagAttention]] | runtime | active | attention, triton, kernels, llm-inference, heterogeneous-computing | `flagos-ai` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagAttention) |
| [[community/flagos-ai/FlagGems/FlagGems]] | runtime | active | triton, kernels, heterogeneous-computing, performance-optimization, operator-library | `flagos-ai` | 0 | 7 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagGems) |
| [[community/Dao-AILab/FlashAttention/FlashAttention]] | runtime | active | exact-attention, io-aware-attention, memory-efficient-attention | `Dao-AILab` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlashAttention) |
| [[community/flashinfer-ai/FlashInfer/FlashInfer]] | runtime | active | attention-kernels, paged-attention, lora-kernels, kernel-generation | `flashinfer-ai` | 2 | 11 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlashInfer) |
| [[community/deepseek-ai/DeepSeek-Infra/FlashMLA]] | runtime | active | attention-kernels, mla-optimization, sparse-attention, deepseek-sparse-attention | `deepseek-ai` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlashMLA) |
| [[community/ggml-org/ggml/ggml]] | runtime |  | tensor-runtime, local-inference, edge-inference, quantization, gguf | `ggml-org` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ggml) |
| [[community/gpustack/runner/runner]] | runtime | active | inference-runtime, container-images, backend-packaging, heterogeneous-inference, vllm | `gpustack` | 4 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GPUStack%20Runner) |
| [[community/gpustack/runtime/runtime]] | runtime | active | gpu-detection, workload-runtime, heterogeneous-accelerators, device-management, docker | `gpustack` | 1 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GPUStack%20Runtime) |
| [[community/google/gVisor/gVisor]] | runtime | unknown | agent-sandbox | `google` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=gVisor) |
| [[community/humanfia/humanize/Humanize]] | runtime | active | agent-harness, agent-flow, coding-agent-orchestration, multi-backend-agent, deepseek-harness | `humanfia` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Humanize) |
| [[community/Deep-Spark/iluvatar-corex-ixrt/iluvatar-corex-ixrt]] | runtime |  |  | `Deep-Spark` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=iluvatar-corex-ixrt) |
| [[community/InfiniTensor/InfiniCore]] | runtime |  | heterogeneous-compute, runtime, operators, collective-communication, hardware-backend | `InfiniTensor` | 0 | 6 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniCore) |
| [[community/InfiniTensor/InfiniRT]] | runtime |  | runtime, device-abstraction, memory-management, heterogeneous-compute, cuda | `InfiniTensor` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniRT) |
| [[community/pegainfer-project/infront/infront]] | runtime | active | inference-serving, serving-frontend, scheduler-interface, request-lifecycle, enginecore-protocol | `pegainfer-project` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=infront) |
| [[community/Ascend/MindIE-Motor/MindIE-Motor]] | runtime | active | inference-runtime, ascend-runtime | `Ascend` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MindIE-Motor) |
| [[community/sgl-project/mini-SGLang/mini-SGLang]] | runtime |  | llm-serving, radix-cache, chunked-prefill, overlap-scheduling, tensor-parallelism | `sgl-project` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=mini-SGLang) |
| [[company/Naive AI/NaiveRT]] | runtime | active | single-stream-decode, long-context-rl, speculative-decoding, mega-kernel-fusion, programmatic-dependent-launch | `company:Naive AI` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NaiveRT) |
| [[community/novitalabs/NovitaBox/NovitaBox]] | runtime | active | agent-sandbox, microvm, container-sandbox, gpu-sandbox, isolation | `novitalabs` | 4 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NovitaBox) |
| [[company/Intel/OpenVINO]] | runtime |  | inference-runtime, llm-inference, genai, cpu, gpu | `company:Intel` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=OpenVINO) |
| [[community/openEuler/openYuanRong/openYuanRong]] | runtime |  | serverless, distributed-runtime, scheduling, distributed-data, ai-infrastructure | `openEuler` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=openYuanRong) |
| [[community/Ascend/ops-transformer/ops-transformer]] | runtime | active | transformer-operators, ascend-kernels | `Ascend` | 0 | 3 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ops-transformer) |
| [[community/flagos-ai/sglang-plugin-FL/sglang-plugin-FL]] | runtime | active | sglang, heterogeneous-inference, hardware-backend, llm-serving, sglang-plugin | `flagos-ai` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=sglang-plugin-FL) |
| [[community/NVIDIA/TensorRT/TensorRT]] | runtime | active | inference-compiler, engine-builder, onnx-parser, plugin-runtime, quantization | `NVIDIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorRT) |
| [[community/NVIDIA/TensorRT-RTX/TensorRT-RTX]] | runtime | active | rtx-inference, jit-optimization, engine-portability, model-deployment | `NVIDIA` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TensorRT-RTX) |
| [[community/lightseekorg/TokenSpeed/TokenSpeed]] | runtime | active | inference-optimization, performance-tooling | `lightseekorg` | 0 | 1 | 4 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TokenSpeed) |
| [[community/MooreThreads/torch_musa/torch_musa]] | runtime |  |  | `MooreThreads` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=torch_musa) |
| [[community/huggingface/Transformers/Transformers]] | runtime | active | model-runtime, text-generation, assisted-generation, speculative-decoding | `huggingface` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Transformers) |
| [[community/MetaX-MACA/vLLM-metax/vLLM-metax]] | runtime |  |  | `MetaX-MACA` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vLLM-metax) |
| [[community/MooreThreads/vllm-musa/vllm-musa]] | runtime |  |  | `MooreThreads` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vllm-musa) |
| [[community/flagos-ai/vllm-plugin-FL/vllm-plugin-FL]] | runtime | active | vllm, heterogeneous-inference, hardware-backend, llm-serving, vllm-plugin | `flagos-ai` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=vllm-plugin-FL) |
| [[company/Intel/xFasterTransformer]] | runtime |  | llm-inference, cpu, xeon, distributed-inference, quantization | `company:Intel` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=xFasterTransformer) |

## kernel

**Kernel / Operator** · 14 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/QingCheng-AI/ascend-kernel/ascend-kernel]] | kernel |  | ascend, kernels, llm-inference, heterogeneous-compute | `QingCheng-AI` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ascend-kernel) |
| [[community/novitalabs/chord/chord]] | kernel | active | gemm, moe-kernels, w4a16, int4, quantization | `novitalabs` | 3 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Chord) |
| [[community/deepseek-ai/DeepSeek-Infra/DeepSelect]] | kernel |  | topk, sparse-attention, sampling, cuda, gpu-kernels | `deepseek-ai` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepSelect) |
| [[community/Ascend/FlashInfer-Ascend/FlashInfer-Ascend]] | kernel | active | attention-kernels, sparse-attention, kernel-fusion, quantization, moe | `Ascend` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlashInfer-Ascend) |
| [[community/Tencent/HPC-Ops/HPC-Ops]] | kernel |  | llm-inference, kernels, attention, moe, gemm | `Tencent` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=HPC-Ops) |
| [[community/inclusionAI/humming/humming]] | kernel | active | gemm, quantization, moe-kernels, w4a16, w4a8 | `inclusionAI` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Humming) |
| [[community/InfiniTensor/InfiniOps]] | kernel |  | operator-library, gpu-kernels, attention, kv-cache, quantization | `InfiniTensor` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniOps) |
| [[community/MooreThreads/MATE/MATE]] | kernel |  |  | `MooreThreads` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MATE) |
| [[community/MetaX-MACA/mcoplib/mcoplib]] | kernel |  |  | `MetaX-MACA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=mcoplib) |
| [[community/InfiniTensor/ntops]] | kernel |  | gpu-kernels, llm-operators, ninetoothed, kernel-dsl | `InfiniTensor` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ntops) |
| [[community/thu-pacman/QFactory/QFactory]] | kernel |  | llm-serving, quantization, kernel-generation, ai-compiler, quantized-serving-kernel-optimization | `thu-pacman` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=QFactory) |
| [[community/deepseek-ai/DeepSeek-Infra/TileKernels]] | kernel |  | gpu-kernels, tilelang, moe, quantization, fp8 | `deepseek-ai` | 0 | 7 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TileKernels) |
| [[community/mlc-ai/TIRx-Kernels/TIRx-Kernels]] | kernel | active | gpu-kernels, gemm, grouped-gemm, sparse-attention, flash-attention | `mlc-ai` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TIRx%20Kernels) |
| [[company/爱特思/国产化人工智能算力平台异构并行加速项目]] | kernel |  | domestic-ai-compute, operator-optimization, kernel, heterogeneous-compute, model-training | `company:爱特思` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=%E5%9B%BD%E4%BA%A7%E5%8C%96%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E7%AE%97%E5%8A%9B%E5%B9%B3%E5%8F%B0%E5%BC%82%E6%9E%84%E5%B9%B6%E8%A1%8C%E5%8A%A0%E9%80%9F%E9%A1%B9%E7%9B%AE) |

## compiler

**Compiler / DSL** · 17 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/research/CAKE/CAKE]] | compiler | unknown | agentic-kernel-optimization, compiler-agent-co-design, gpu-kernel, intermediate-representation, verification | `research` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CAKE) |
| [[community/Ascend/CANNBot-DSL/CANNBot-DSL]] | compiler | active | kernel-dsl, agentic-kernel-optimization, ascend-npu, ascend-950, kernel-codegen | `Ascend` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CANNBot-DSL) |
| [[community/deepseek-ai/DeepSeek-Infra/clangd-ascend]] | compiler | active | developer-tooling, language-server, ascendc, code-completion, diagnostics | `deepseek-ai` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=clangd-ascend) |
| [[community/LancerLab/Croqtile/Croqtile]] | compiler | active | kernel-dsl, gpu-kernels, ai-native-programming, symbolic-shapes, compile-time-verification | `LancerLab` | 0 | 3 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Croqtile) |
| [[community/deepseek-ai/DeepSeek-Infra/DeepJIT]] | compiler | active | jit-compilation, kernel-generation | `deepseek-ai` | 3 | 3 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepJIT) |
| [[university/Carnegie Mellon University/Catalyst Group/Event Tensor]] | compiler | unknown | dynamic-megakernel, persistent-kernel, dynamic-shapes, data-dependent-computation, compiler | `university:Carnegie Mellon University` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Event%20Tensor) |
| [[community/flagos-ai/FlagTree/FlagTree]] | compiler | active | compiler, triton, heterogeneous-computing, multi-backend, kernel-dsl | `flagos-ai` | 0 | 8 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagTree) |
| [[university/Carnegie Mellon University/Catalyst Group/Mirage Persistent Kernel]] | compiler | active | llm-inference, persistent-kernel, megakernel, compiler, gpu-runtime | `university:Carnegie Mellon University` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Mirage%20Persistent%20Kernel) |
| [[community/InfiniTensor/NineToothed]] | compiler |  | compiler, kernel-dsl, triton, tilelang, gpu-kernels | `InfiniTensor` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NineToothed) |
| [[community/siliconflow/OneDiff/OneDiff]] | compiler |  |  | `siliconflow` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=OneDiff) |
| [[community/tile-ai/TileLang/TileLang]] | compiler | active | kernel-dsl, kernel-generation, multi-backend, ascend-950 | `tile-ai` | 3 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TileLang) |
| [[community/tile-ai/TileLang/TileLang-Ascend]] | compiler | active | kernel-dsl, ascend, ascend-a2, ascend-a3, ascendc | `tile-ai` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TileLang-Ascend) |
| [[community/tile-ai/TileLang/TileLang-MLIR-Ascend]] | compiler | active | kernel-dsl, mlir, ascendnpu-ir, ascend, ascend-a2 | `tile-ai` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TileLang-MLIR-Ascend) |
| [[community/mlc-ai/TIRx-Harness/TIRx-Harness]] | compiler | active | agentic-gpu-programming, kernel-authoring, compiler-analysis, correctness-analysis, remote-execution | `mlc-ai` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TIRx%20Harness) |
| [[community/pytorch/Torch-TensorRT/Torch-TensorRT]] | compiler | active | pytorch-compiler, torch-compile, tensorrt-backend, aot-export, gpu-inference | `pytorch` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Torch-TensorRT) |
| [[community/triton-lang/Triton/Triton]] | compiler | active | gpu-kernel-dsl, compiler, jit, mlir | `triton-lang` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Triton) |
| [[community/Lizn-zn/VeriTile/VeriTile]] | compiler | active | formal-verification, triton-style-dsl, kernel-correctness, kernel-refinement, lean4 | `Lizn-zn` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=VeriTile) |

## training

**Training / Post-training** · 16 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/thu-pacman/BaGuaLu/BaGuaLu]] | training |  | distributed-training, parallelism, communication, moe, activation-memory | `thu-pacman` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=BaGuaLu) |
| [[community/hpcaitech/Colossal-AI/Colossal-AI]] | training | active | distributed-training, parallelism, large-model-training | `hpcaitech` | 0 | 5 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Colossal-AI) |
| [[community/deepseek-ai/DeepSeek-Infra/DualPipe]] | training | active | pipeline-parallelism, bidirectional-pipeline, pipeline-scheduling, computation-communication-overlap, dualpipev | `deepseek-ai` | 0 | 3 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DualPipe) |
| [[community/thu-pacman/FastMoE/FastMoE]] | training |  | moe, distributed-training, all-to-all-communication, load-balancing, large-model-training | `thu-pacman` | 0 | 5 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FastMoE) |
| [[community/flagos-ai/FlagScale/FlagScale]] | training | active | distributed-training, heterogeneous-training, llm-inference, auto-tuning, large-model-training | `flagos-ai` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagScale) |
| [[company/面壁智能/ForgeTrain]] | training | active | llm-training, cuda-kernels, triton, distributed-training, performance-optimization | `company:面壁智能` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ForgeTrain) |
| [[university/清华大学/GLM-130B]] | training |  | foundation-models, large-scale-pretraining, distributed-training, heterogeneous-hardware, inference-efficiency | `university:清华大学` | 0 | 8 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GLM-130B) |
| [[community/InfiniTensor/InfiniTrain]] | training |  | distributed-training, tensor-parallel, pipeline-parallel, sequence-parallel, zero | `InfiniTensor` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InfiniTrain) |
| [[community/NVIDIA/Megatron-LM/Megatron-LM]] | training | active | distributed-training, tensor-parallel, sequence-parallel, context-parallel, expert-parallel | `NVIDIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Megatron-LM) |
| [[community/radixark/Miles/Miles]] | training |  | reinforcement-learning, post-training, distributed-training, rollout, sglang | `radixark` | 0 | 4 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Miles) |
| [[community/Oneflow-Inc/OneFlow/OneFlow]] | training | active | deep-learning-framework, distributed-training, tensor-runtime | `Oneflow-Inc` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=OneFlow) |
| [[company/月之暗面/Seer]] | training |  | llm-serving, reinforcement-learning, rollout, scheduling, speculative-decoding | `company:月之暗面` | 0 | 3 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Seer) |
| [[community/vllm-project/Speculators/Speculators]] | training |  | speculative-decoding, online-training, hidden-state-transfer, vllm, distributed-training | `vllm-project` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Speculators) |
| [[community/lightseekorg/TorchSpec/TorchSpec]] | training |  | speculative-decoding, distributed-training, hidden-state-transfer, vllm, sglang | `lightseekorg` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TorchSpec) |
| [[community/Ascend/TransferQueue/TransferQueue]] | training |  | post-training, reinforcement-learning, streaming-data, distributed-data, npu | `Ascend` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TransferQueue) |
| [[community/verl-project/VeRL-Omni/VeRL-Omni]] | training |  | reinforcement-learning, post-training, multimodal, diffusion, rollout | `verl-project` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=VeRL-Omni) |

## scheduler

**Scheduler / Orchestration** · 8 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/deepseek-ai/DeepSeek-Infra/EPLB]] | scheduler |  | moe, expert-parallel, load-balancing, inference, distributed-systems | `deepseek-ai` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=EPLB) |
| [[community/kai-scheduler/KAI-Scheduler/KAI-Scheduler]] | scheduler | active | queue, quota, fair-share, gang-scheduling, preemption | `kai-scheduler` | 2 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KAI-Scheduler) |
| [[university/华南理工大学/Kairos]] | scheduler |  | deep-learning-scheduling, gpu-cluster, ai-compute-management, deterministic-scheduling, preemption | `university:华南理工大学` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Kairos) |
| [[community/cloud-native/Kubernetes/Kubernetes]] | scheduler |  | orchestration, scheduling, cloud-native, distributed-systems | `cloud-native` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Kubernetes) |
| [[community/kubernetes-sigs/Kueue/Kueue]] | scheduler | active | job-queueing, admission-control, cluster-queue, fair-sharing, multi-cluster | `kubernetes-sigs` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Kueue) |
| [[community/deepseek-ai/DeepSeek-Infra/LPLB]] | scheduler |  | moe, expert-parallel, load-balancing, gpu-systems, nvshmem | `deepseek-ai` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LPLB) |
| [[company/基流科技/Venus]] | scheduler | active | cluster-scheduling, inference-serving, post-training, elastic-scaling, fault-tolerance | `company:基流科技` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Venus) |
| [[community/volcano-sh/Volcano/Volcano]] | scheduler | active | batch-scheduling, gang-scheduling, queue, preemption, backfill | `volcano-sh` | 0 | 8 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Volcano) |

## device-resource

**Device / Resource** · 6 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/gpustack/gpustack-operator/gpustack-operator]] | device-resource | active | kubernetes, accelerator-scheduling, gpu-sharing, gpu-slicing, hardware-partitioning | `gpustack` | 1 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GPUStack%20Operator) |
| [[community/Project-HAMi/HAMi/HAMi]] | device-resource | active | gpu-sharing, memory-isolation, device-plugin, heterogeneous-accelerators, topology-aware-allocation | `Project-HAMi` | 2 | 4 | 5 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=HAMi) |
| [[community/cloud-native/Kubernetes-DRA/Kubernetes-DRA]] | device-resource | active | resource-claim, device-class, resource-slice, structured-device-allocation, kubernetes | `cloud-native` | 3 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Kubernetes%20DRA) |
| [[community/NVIDIA/GPU-Operator/NVIDIA-GPU-Operator]] | device-resource | active | gpu-driver-lifecycle, container-toolkit, device-plugin, dcgm, gpu-feature-discovery | `NVIDIA` | 2 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NVIDIA%20GPU%20Operator) |
| [[community/NVIDIA/k8s-device-plugin/NVIDIA-k8s-device-plugin]] | device-resource | active | kubernetes-device-plugin, gpu-discovery, gpu-health, time-slicing, mps | `NVIDIA` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=NVIDIA%20k8s-device-plugin) |
| [[university/华南理工大学/异构计算平台并行加速解决方案]] | device-resource |  | heterogeneous-compute, operator-optimization, ai-model-deployment, openEuler, hpc | `university:华南理工大学` | 0 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=%E5%BC%82%E6%9E%84%E8%AE%A1%E7%AE%97%E5%B9%B3%E5%8F%B0%E5%B9%B6%E8%A1%8C%E5%8A%A0%E9%80%9F%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88) |

## benchmark

**Benchmark / Profiling** · 8 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/ArtificialAnalysis/agentperf-local/agentperf-local]] | benchmark | active | agentic-workload, inference-benchmark, trajectory-replay, latency, throughput | `ArtificialAnalysis` | 5 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=agentperf-local) |
| [[community/flagos-ai/FlagPerf/FlagPerf]] | benchmark | active | benchmark, ai-hardware, training, inference, heterogeneous-computing | `flagos-ai` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagPerf) |
| [[community/sgl-project/genai-bench/genai-bench]] | benchmark | unknown | benchmarking | `sgl-project` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=genai-bench) |
| [[community/gpustack/gguf-parser-go/gguf-parser-go]] | benchmark | active | gguf, memory-estimation, throughput-estimation, model-profiling, resource-planning | `gpustack` | 2 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GGUF%20Parser) |
| [[community/SemiAnalysisAI/InferenceX/InferenceX]] | benchmark | active | llm-inference, agentic-inference, continuous-benchmarking, performance-per-dollar, performance-per-watt | `SemiAnalysisAI` | 4 | 4 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InferenceX) |
| [[community/mindie-agent/mindie-bench/mindie-bench]] | benchmark | active | ascend-agent-benchmark, isolated-evaluation, correctness-gate, performance-gate, behavioral-oracle | `mindie-agent` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=mindie-bench) |
| [[community/deepseek-ai/DeepSeek-Infra/profile-data]] | benchmark |  | profiling, moe, expert-parallel, prefill, decode | `deepseek-ai` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=profile-data) |
| [[community/Gxj230958/TritonAscendBench/TritonAscendBench]] | benchmark | active | kernel-migration, triton-ascend, ascend-910b, correctness, performance | `Gxj230958` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TritonAscendBench) |

## ecosystem

**Ecosystem** · 2 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/flagos-ai/FlagRelease/FlagRelease]] | ecosystem | active | model-porting, deployment, heterogeneous-inference, release-engineering, software-release | `flagos-ai` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlagRelease) |
| [[community/gpustack/community-inference-backends/community-inference-backends]] | ecosystem | active | inference-backend, backend-marketplace, model-serving, extensibility, heterogeneous-inference | `gpustack` | 4 | 1 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GPUStack%20Community%20Inference%20Backends) |

## optimization

**Inference Optimization** · 54 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/StigLidu/AdaExplore/AdaExplore]] | optimization | unknown | agentic-kernel-optimization, failure-memory, tree-search, triton, self-improvement | `StigLidu` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AdaExplore) |
| [[community/research/AgenticCANN/AgenticCANN]] | optimization | unknown | agentic-kernel-optimization, ascendc, knowledge-augmentation, agentic-evolution, operator-generation | `research` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AgenticCANN) |
| [[community/BBuf/AI-Infra-Auto-Driven-SKILLS/AI-Infra-Auto-Driven-SKILLS]] | optimization | active | agent-skills, llm-serving-benchmark, capacity-planning, profiling, pipeline-analysis | `BBuf` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AI-Infra-Auto-Driven-SKILLS) |
| [[community/MindSpore/AKG Agents/AKG Agents]] | optimization | active | agentic-kernel-optimization, multi-agent, kernel-generation, autonomous-research, triton-ascend | `MindSpore` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AKG%20Agents) |
| [[community/Ascend/agent-skills/Ascend Agent Skills]] | optimization | active | agent-skills, agentic-kernel-optimization, ascendc, triton-ascend, catlass | `Ascend` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Ascend%20Agent%20Skills) |
| [[community/南京大学/AscendCraft/AscendCraft]] | optimization | unknown | agentic-kernel-optimization, ascendc, dsl, transcompilation, kernel-generation | `南京大学` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AscendCraft) |
| [[community/research/AscendOptimizer/AscendOptimizer]] | optimization | unknown | agentic-kernel-optimization, ascendc, episodic-memory, profiling-in-the-loop, evolutionary-search | `research` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AscendOptimizer) |
| [[community/cxs0507/AscendRoad/AscendRoad]] | optimization | active | serving-autotuning, pd-disaggregation, distributed-deployment, serving-simulation, agent-skill | `cxs0507` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AscendRoad) |
| [[community/Stanford University/Astra/Astra]] | optimization | unknown | agentic-kernel-optimization, multi-agent, cuda, sglang, profiling | `Stanford University` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Astra) |
| [[community/alibaba/Atrex Kernel Agent/Atrex Kernel Agent]] | optimization | active | agentic-kernel-optimization, measurement-supervisor, profiling, correctness-gate, performance-evaluation | `alibaba` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Atrex%20Kernel%20Agent) |
| [[community/NVIDIA/AVO/AVO]] | optimization | unknown | agentic-kernel-optimization, evolutionary-search, agentic-variation-operators, attention, cuda | `NVIDIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=AVO) |
| [[community/mindie-agent/awesome-mindie-skills/awesome-mindie-skills]] | optimization | active | agent-skill, inference-engineering, pd-disaggregation, benchmark, kv-cache-pooling | `mindie-agent` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=awesome-mindie-skills) |
| [[community/Ascend/CANNBot/CANNBot]] | optimization | active | agentic-inference-optimization, agentic-kernel-optimization, ascendc, triton-ascend, pytorch-npu | `Ascend` | 1 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CANNBot) |
| [[community/华为/Compiler-Grounded Hierarchical Diagnosis/Compiler-Grounded Hierarchical Diagnosis]] | optimization | unknown | agentic-kernel-optimization, triton-ascend, compiler-feedback, ir-diagnosis, profiling | `华为` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Compiler-Grounded%20Hierarchical%20Diagnosis) |
| [[community/crit-labs/Crit/Crit]] | optimization | active | inference-framework-generation, agentic-inference-optimization, model-specialized-inference-engine, agent-harness, kernel-optimization | `crit-labs` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Crit) |
| [[community/BytedTsinghua-SIA/CUDA-Agent/CUDA-Agent]] | optimization | active | agentic-kernel-optimization, agentic-rl, cuda, kernel-generation, correctness-verification | `BytedTsinghua-SIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CUDA-Agent) |
| [[community/清华大学/CUDAMaster/CUDAMaster]] | optimization | unknown | agentic-kernel-optimization, multi-agent, cuda, hardware-aware, profiling | `清华大学` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=CUDAMaster) |
| [[community/deepseek-ai/DeepSpec/DeepSpec]] | optimization |  | llm-inference, speculative-decoding, draft-model, inference-acceleration | `deepseek-ai` | 0 | 4 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=DeepSpec) |
| [[community/UC Berkeley/EAT/EAT]] | optimization | active | multi-agent, agent-team-evolution, supervisor-agent, agentic-kernel-optimization, agentic-inference-optimization | `UC Berkeley` | 0 | 3 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=EAT) |
| [[community/qhy991/EngineTailor/EngineTailor]] | optimization | active | agentic-inference-optimization, model-specialized-inference-engine, kernel-optimization, agent-harness, correctness-gate | `qhy991` | 2 | 7 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=EvoEngine) |
| [[community/infinigence/EvoInfer/EvoInfer]] | optimization | active | agentic-inference-optimization, workload-capture, kernel-fusion, layer-optimization, serving-plugin | `infinigence` | 2 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=EvoInfer) |
| [[community/infinigence/EvoKernel/EvoKernel]] | optimization | active | agentic-kernel-optimization, multi-agent, gpu-resource-pooling, correctness-gate, asynchronous-evaluation | `infinigence` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=EvoKernel) |
| [[community/flashinfer-ai/FlashInfer-Bench/FlashInfer-Bench]] | optimization | active | agentic-kernel-optimization, kernel-benchmark, correctness-validation, production-deployment, llm-inference | `flashinfer-ai` | 3 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=FlashInfer-Bench) |
| [[community/OpenBMB/ForgeKernel/ForgeKernel]] | optimization | active | agentic-kernel-optimization, self-evolving-kernels, architecture-first-curriculum, gpu-profiling, correctness-gate | `OpenBMB` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ForgeKernel) |
| [[community/AMD-AGI/GEAK/GEAK]] | optimization | active | agentic-inference-optimization, agentic-kernel-optimization, multi-agent, deterministic-workflow, vllm | `AMD-AGI` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=GEAK) |
| [[community/AMD-AGI/Hyperloom/Hyperloom]] | optimization | active | agentic-inference-optimization, agentic-kernel-optimization, multi-agent, e2e-validation, recipe-memory | `AMD-AGI` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Hyperloom) |
| [[community/InferMatrixLab/InferRSI/InferRSI]] | optimization | active | agentic-inference-optimization, controlled-benchmark, correctness-gate, performance-evidence, optimization-campaign | `InferMatrixLab` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=InferRSI) |
| [[community/UC Berkeley/K-Search/K-Search]] | optimization | active | agentic-kernel-optimization, world-model, tree-search, cuda, flashinfer | `UC Berkeley` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=K-Search) |
| [[community/NVIDIA/KDA/KDA]] | optimization | active | agentic-kernel-optimization, cuda-kernel, profiling, benchmarking, performance-engineering | `NVIDIA` | 5 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KDA) |
| [[community/pegainfer-project/kern-rsi-demo/kern-rsi-demo]] | optimization | active | agentic-inference-optimization, agentic-kernel-optimization, inference-rsi, workload-weighted-benchmark, correctness-gate | `pegainfer-project` | 3 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=kern-rsi-demo) |
| [[community/meta-pytorch/KernelAgent/KernelAgent]] | optimization | active | agentic-kernel-optimization, triton, multi-agent, ncu, roofline | `meta-pytorch` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KernelAgent) |
| [[community/NVIDIA/KernelBlaster/KernelBlaster]] | optimization | active | agentic-kernel-optimization, memory-augmented-icl, reinforcement-learning, cuda, profiling | `NVIDIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KernelBlaster) |
| [[community/Meta/KernelEvolve/KernelEvolve]] | optimization | unknown | agentic-kernel-optimization, tree-search, evolutionary-search, optimization-memory, production-kernels | `Meta` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=KernelEvolve) |
| [[community/novitalabs/autotuner/autotuner]] | optimization | active | autotuning, inference-optimization, configuration-management, slo, benchmarking | `novitalabs` | 4 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LLM%20Autotuner) |
| [[community/lmsys-org/Lookahead-Decoding/Lookahead-Decoding]] | optimization |  | speculative-decoding, parallel-decoding, llm-inference, latency-optimization | `lmsys-org` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Lookahead%20Decoding) |
| [[community/kaist-flexml-lab/LoopSpec/LoopSpec]] | optimization | active | self-speculative-decoding, recurrent-language-model, looped-transformer, pipelined-decoding, lossless-decoding | `kaist-flexml-lab` | 1 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=LoopSpec) |
| [[community/MetaInfer/MetaInfer]] | optimization | active | llm-inference, inference-framework-generation, ai-infra-agent, kernel-optimization, model-porting | `MetaInfer` | 0 | 7 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MetaInfer) |
| [[community/mindie-agent/mindie-agent/MindIE Agent]] | optimization | active | ascend-coding-agent, remote-npu-execution, inference-engineering, profiling-diagnostics, knowledge-reuse | `mindie-agent` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=MindIE%20Agent) |
| [[community/NVIDIA/Model-Optimizer/Model-Optimizer]] | optimization | active | nvfp4-quantization, fp8-quantization, ptq, qat, pruning | `NVIDIA` | 4 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Model%20Optimizer) |
| [[community/Ascend/msagent/msAgent]] | optimization | active | agent-skill, cluster-profiling, slow-rank-detection, communication-diagnostics, computation-diagnostics | `Ascend` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=msAgent) |
| [[community/Ascend/msmodeling/msModeling]] | optimization | active | ascend-performance-modeling, serving-autotuning, agent-closed-loop-optimization, parallelism-search, serving-simulation | `Ascend` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=msModeling) |
| [[community/Ascend/msModelSlim/msModelSlim]] | optimization | active | model-compression, quantization | `Ascend` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=msModelSlim) |
| [[community/Ascend/msserviceprofiler/msServiceProfiler]] | optimization | active | serving-profiling, serving-autotuning, pso-search, distributed-deployment, benchmark | `Ascend` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=msServiceProfiler) |
| [[community/kaistmm/OmniKVQuant/OmniKVQuant]] | optimization | active | kv-cache-quantization, omni-llm, 2bit-kv-cache, training-free, triton-kernel | `kaistmm` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=OmniKVQuant) |
| [[community/redai-studio/RedRSI-Serve/RedRSI-Serve]] | optimization | active | agentic-inference-optimization, multi-agent, correctness-gate, controlled-benchmark, kernel-optimization | `redai-studio` | 3 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=RedRSI-Serve) |
| [[community/yzygitzh/RoofLang/RoofLang]] | optimization | active | inference-optimization, system-architecture-search, graph-ir, roofline-modeling, discrete-event-simulation | `yzygitzh` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=RoofLang) |
| [[community/OpenRSI-Foundation/RSI-Harness/RSI-Harness]] | optimization | active | recursive-self-improvement, agent-experiment-harness, isolated-judge, long-horizon-optimization, distributed-experiment | `OpenRSI-Foundation` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=RSI-Harness) |
| [[community/smth-fun/SEIS/SEIS]] | optimization | active | self-evolving-inference-system, agentic-code-evolution, kernel-runtime-cooptimization, frozen-benchmark, experiment-memory | `smth-fun` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SEIS) |
| [[community/SakanaAI/ShinkaEvolve/ShinkaEvolve]] | optimization | active | llm-guided-program-evolution, evolutionary-search, agentic-code-mutation, candidate-archive, parallel-evaluation | `SakanaAI` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=ShinkaEvolve) |
| [[community/sgl-project/SpecForge/SpecForge]] | optimization |  | speculative-decoding, draft-model-training, llm-inference, distributed-training | `sgl-project` | 0 | 1 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=SpecForge) |
| [[community/NVIDIA/TileGym/TileGym]] | optimization | active | agentic-kernel-development, agent-skills, cutile, kernel-autotuning, benchmarking | `NVIDIA` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TileGym) |
| [[community/uw-syfi/vibesys/VibeSys]] | optimization | active | llm-inference, dedicated-inference-engine, inference-framework-generation, agentic-inference-optimization, inference-rsi | `uw-syfi` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=VibeSys) |
| [[university/Carnegie Mellon University/Catalyst Group/XGrammar]] | optimization | active | structured-generation, constrained-decoding, llm-inference, speculative-decoding | `university:Carnegie Mellon University` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=XGrammar) |
| [[community/xLLM-AI/xllm-workflow/xLLM Workflow]] | optimization | active | ascend-inference-engineering, agentic-optimization-loop, profiling-analysis, accuracy-validation, benchmark-protocol | `xLLM-AI` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=xLLM%20Workflow) |

## other

**Other** · 8 projects

| Project | Exact layer | Status | Areas | Upstream / source | Integrations | People | Companies | Graph |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| [[community/deepseek-ai/Engram/Engram]] | other | active | conditional-memory, ngram-lookup, static-memory, host-memory-offload, model-system-codesign | `deepseek-ai` | 0 | 0 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Engram) |
| [[community/sail-sg/EnvPool/EnvPool]] | other |  | ai-infrastructure | `sail-sg` | 0 | 0 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=EnvPool) |
| [[community/Project-HAMi/ascend-device-plugin/ascend-device-plugin]] | other |  | ascend, kubernetes, accelerator-scheduling, device-plugin, heterogeneous-computing | `Project-HAMi` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=HAMi%20Ascend%20Device%20Plugin) |
| [[company/Naive AI/Naive-N0.5-Flash]] | other | active | mixture-of-experts, million-token-context, sliding-window-attention, deepseek-sparse-attention, continued-pretraining | `company:Naive AI` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Naive-N0.5-Flash) |
| [[community/ray-project/Ray/Ray]] | other |  | ai-infrastructure, distributed-computing, machine-learning-systems, training, serving | `ray-project` | 0 | 4 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Ray) |
| [[community/deepseek-ai/DeepSeek-Infra/smallpond]] | other |  | data-processing, distributed-query, duckdb, 3fs, parquet | `deepseek-ai` | 0 | 2 | 1 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=smallpond) |
| [[community/apache/Spark/Spark]] | other |  | distributed-computing, data-processing, cluster-computing, ai-data-platform | `apache` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=Spark) |
| [[community/tile-ai/TileScale/TileScale]] | other |  | ai-infrastructure | `tile-ai` | 0 | 2 | 0 | [Graph](https://MarsChan8293.github.io/ai_infra_relationship/graph-explorer/?focus=TileScale) |

## Unmapped fine-grained layers

These project layers currently fold into `other`. Keeping this list visible makes taxonomy cleanup explicit rather than silently losing detail.

- `other`: 8

