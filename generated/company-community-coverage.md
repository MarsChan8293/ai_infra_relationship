# Company ↔ Community / Project Coverage

由 `scripts/audit-company-community-links.py` 自动生成。人工事实来自公司 `projects:` / `communities:` 与社区/项目 `companies:` / `company:`；派生镜像分别写入 `linked_projects:` 与 `linked_companies:`。员工个人参与不会自动升级为公司级关系。模型团队/模型项目会被识别为合法的公司项目值，但不进入本社区关系层。

- Company nodes: 58
- Companies with ≥1 linked project/community: 46
- Project/community nodes: 299
- Project/community nodes with ≥1 linked company: 137
- Bidirectional association pairs: 156
- Explicitly asserted on both sides: 156
- Company-side only explicit assertions: 0
- Entity-side only explicit assertions: 0
- Recognized non-community project targets: 4
- Unresolved explicit source values: 0
- Audit errors: 0

| Company | Community / project | Type | Relation | Explicit source |
| --- | --- | --- | --- | --- |
| [[company/AMD/AMD\|AMD]] | [[community/AMD-AGI/GEAK/GEAK\|GEAK]] | project |  | both |
| [[company/AMD/AMD\|AMD]] | [[community/AMD-AGI/Hyperloom/Hyperloom\|Hyperloom]] | project |  | both |
| [[company/AMD/AMD\|AMD]] | [[community/ROCm/RCCL/RCCL\|RCCL]] | project |  | both |
| [[company/AMD/AMD\|AMD]] | [[community/lightseekorg/TokenSpeed/TokenSpeed\|TokenSpeed]] | project | cross-company-co-creation | both |
| [[company/Anyscale/Anyscale\|Anyscale]] | [[community/ray-project/Ray-Serve/Ray-Serve\|Ray Serve]] | project | core-commercial-ecosystem | both |
| [[company/CoreWeave/CoreWeave\|CoreWeave]] | [[community/llm-d/llm-d/llm-d\|llm-d]] | project | founding-contributors | both |
| [[company/Google/Google\|Google]] | [[community/llm-d/llm-d/llm-d\|llm-d]] | project | founding-contributors | both |
| [[company/GPUStack/GPUStack\|GPUStack]] | [[community/gpustack/gguf-parser-go/gguf-parser-go\|GGUF Parser]] | project |  | both |
| [[company/GPUStack/GPUStack\|GPUStack]] | [[community/gpustack/GPUStack/GPUStack\|GPUStack]] | project |  | both |
| [[company/GPUStack/GPUStack\|GPUStack]] | [[community/gpustack/community-inference-backends/community-inference-backends\|GPUStack Community Inference Backends]] | project |  | both |
| [[company/GPUStack/GPUStack\|GPUStack]] | [[community/gpustack/gpustack-operator/gpustack-operator\|GPUStack Operator]] | project |  | both |
| [[company/GPUStack/GPUStack\|GPUStack]] | [[community/gpustack/runner/runner\|GPUStack Runner]] | project |  | both |
| [[company/GPUStack/GPUStack\|GPUStack]] | [[community/gpustack/runtime/runtime\|GPUStack Runtime]] | project |  | both |
| [[company/HPE/HPE\|HPE]] | [[community/ai-dynamo/NIXL/NIXL\|NIXL]] | project | company-led | both |
| [[company/Hugging Face/Hugging Face\|Hugging Face]] | [[community/ggml-org/ggml/ggml\|ggml]] | project | joined-hugging-face-maintainer-team | both |
| [[company/Hugging Face/Hugging Face\|Hugging Face]] | [[community/ggml-org/llama.cpp/llama.cpp\|llama.cpp]] | project | joined-hugging-face-maintainer-team | both |
| [[company/Hugging Face/Hugging Face\|Hugging Face]] | [[community/huggingface/Transformers/Transformers\|Transformers]] | project |  | both |
| [[company/Hugging Face/Hugging Face\|Hugging Face]] | [[community/vllm-project/vLLM/vLLM\|vLLM]] | project | cross-company-core-contributors | both |
| [[company/IBM/IBM\|IBM]] | [[community/llm-d/llm-d/llm-d\|llm-d]] | project | founding-contributors | both |
| [[company/Inferact/Inferact\|Inferact]] | [[community/vllm-project/vLLM/vLLM\|vLLM]] | project | cross-company-core-contributors | both |
| [[company/Intel/Intel\|Intel]] | [[company/Intel/OpenVINO\|OpenVINO]] | project | company-led | both |
| [[company/Intel/Intel\|Intel]] | [[company/Intel/OpenVINO GenAI\|OpenVINO GenAI]] | project | company-led | both |
| [[company/Intel/Intel\|Intel]] | [[company/Intel/xFasterTransformer\|xFasterTransformer]] | project | company-led | both |
| [[company/Meta/Meta\|Meta]] | [[community/meta-pytorch/KernelAgent/KernelAgent\|KernelAgent]] | project |  | both |
| [[company/Meta/Meta\|Meta]] | [[community/Meta/KernelEvolve/KernelEvolve\|KernelEvolve]] | project |  | both |
| [[company/Meta/Meta\|Meta]] | [[community/vllm-project/vLLM/vLLM\|vLLM]] | project | cross-company-core-contributors | both |
| [[company/Naive AI/Naive AI\|Naive AI]] | [[company/Naive AI/Naive-N0.5-Flash\|Naive-N0.5-Flash]] | project |  | both |
| [[company/Naive AI/Naive AI\|Naive AI]] | [[company/Naive AI/NaiveRT\|NaiveRT]] | project |  | both |
| [[company/Neural Magic/Neural Magic\|Neural Magic]] | [[community/vllm-project/vLLM/vLLM\|vLLM]] | project | cross-company-core-contributors | both |
| [[company/Novita AI/Novita AI\|Novita AI]] | [[community/novitalabs/chord/chord\|Chord]] | project |  | both |
| [[company/Novita AI/Novita AI\|Novita AI]] | [[community/novitalabs/autotuner/autotuner\|LLM Autotuner]] | project |  | both |
| [[company/Novita AI/Novita AI\|Novita AI]] | [[community/novitalabs/NovitaBox/NovitaBox\|NovitaBox]] | project |  | both |
| [[company/Novita AI/Novita AI\|Novita AI]] | [[community/novitalabs/pegaflow/pegaflow\|PegaFlow]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/AVO/AVO\|AVO]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/CUTLASS/CUTLASS\|CUTLASS]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/FasterTransformer/FasterTransformer\|FasterTransformer]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/Flare/Flare\|Flare]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/Project-HAMi/HAMi/HAMi\|HAMi]] | project | cross-company-maintainer-network | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/KDA/KDA\|KDA]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/KernelBlaster/KernelBlaster\|KernelBlaster]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/llm-d/llm-d/llm-d\|llm-d]] | project | founding-contributors | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/Megatron-LM/Megatron-LM\|Megatron-LM]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/Model-Optimizer/Model-Optimizer\|Model Optimizer]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/ai-dynamo/ModelExpress/ModelExpress\|ModelExpress]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/NCCL/NCCL\|NCCL]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/ai-dynamo/NIXL/NIXL\|NIXL]] | project | company-led | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/ai-dynamo/Dynamo/Dynamo\|NVIDIA Dynamo]] | project | company-led | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/GPU-Operator/NVIDIA-GPU-Operator\|NVIDIA GPU Operator]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/k8s-device-plugin/NVIDIA-k8s-device-plugin\|NVIDIA k8s-device-plugin]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/TensorRT/TensorRT\|TensorRT]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/TensorRT-Edge-LLM/TensorRT-Edge-LLM\|TensorRT Edge-LLM]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/TensorRT-LLM/TensorRT-LLM\|TensorRT-LLM]] | project | company-led | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/triton-inference-server/TensorRT-LLM-Backend/TensorRT-LLM-Backend\|TensorRT-LLM Backend]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/TensorRT-RTX/TensorRT-RTX\|TensorRT-RTX]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/NVIDIA/TileGym/TileGym\|TileGym]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/lightseekorg/TokenSpeed/TokenSpeed\|TokenSpeed]] | project | cross-company-co-creation | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/pytorch/Torch-TensorRT/Torch-TensorRT\|Torch-TensorRT]] | project |  | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/triton-inference-server/Triton-Inference-Server/Triton-Inference-Server\|Triton Inference Server]] | project | company-led | both |
| [[company/NVIDIA/NVIDIA\|NVIDIA]] | [[community/triton-inference-server/vLLM-Backend/vLLM-Backend\|vLLM Backend]] | project |  | both |
| [[company/Ollama/Ollama\|Ollama]] | [[community/ollama/Ollama/Ollama\|Ollama]] | project | company-originated | both |
| [[company/RadixArk/RadixArk\|RadixArk]] | [[community/radixark/Miles/Miles\|Miles]] | project | company-led | both |
| [[company/RadixArk/RadixArk\|RadixArk]] | [[community/sgl-project/SGLang/SGLang\|SGLang]] | project | core-maintainer-network | both |
| [[company/Red Hat/Red Hat\|Red Hat]] | [[community/llm-d/llm-d/llm-d\|llm-d]] | project | founding-contributors | both |
| [[company/Red Hat/Red Hat\|Red Hat]] | [[community/vllm-project/vLLM/vLLM\|vLLM]] | project | cross-company-core-contributors | both |
| [[company/SemiAnalysis/SemiAnalysis\|SemiAnalysis]] | [[community/SemiAnalysisAI/InferenceX/InferenceX\|InferenceX]] | project |  | both |
| [[company/TensorMesh/TensorMesh\|TensorMesh]] | [[community/LMCache/LMCache/LMCache\|LMCache]] | project | research-to-startup-core-network | both |
| [[company/TensorMesh/TensorMesh\|TensorMesh]] | [[community/vllm-project/vLLM/vLLM\|vLLM]] | project | cross-company-core-contributors | both |
| [[company/Together AI/Together AI\|Together AI]] | [[company/Together AI/Ladder Residual\|Ladder Residual]] | project | research-collaboration | both |
| [[company/Together AI/Together AI\|Together AI]] | [[community/lightseekorg/TokenSpeed/TokenSpeed\|TokenSpeed]] | project | cross-company-co-creation | both |
| [[company/一流科技/一流科技\|一流科技]] | [[community/Oneflow-Inc/OneFlow/OneFlow\|OneFlow]] | project | company-originated | both |
| [[company/华为/华为\|华为]] | [[community/MindSpore/AKG Agents/AKG Agents\|AKG Agents]] | project |  | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/agent-skills/Ascend Agent Skills\|Ascend Agent Skills]] | project |  | both |
| [[company/华为/华为\|华为]] | [[community/南京大学/AscendCraft/AscendCraft\|AscendCraft]] | project |  | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/CANN/CANN\|CANN]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/CANNBot/CANNBot\|CANNBot]] | project |  | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/CANNBot-DSL/CANNBot-DSL\|CANNBot-DSL]] | project |  | both |
| [[company/华为/华为\|华为]] | [[community/华为/Compiler-Grounded Hierarchical Diagnosis/Compiler-Grounded Hierarchical Diagnosis\|Compiler-Grounded Hierarchical Diagnosis]] | project |  | both |
| [[company/华为/华为\|华为]] | [[community/Project-HAMi/HAMi/HAMi\|HAMi]] | project | cross-company-maintainer-network | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/MemCache/MemCache\|MemCache]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/MemFabric/MemFabric\|MemFabric]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/MindIE-LLM/MindIE-LLM\|MindIE-LLM]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/MindIE-Motor/MindIE-Motor\|MindIE-Motor]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/MindIE-SD/MindIE-SD\|MindIE-SD]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/msModelSlim/msModelSlim\|msModelSlim]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/openEuler/openYuanRong/openYuanRong\|openYuanRong]] | project | company-originated-open-source | both |
| [[company/华为/华为\|华为]] | [[community/Ascend/ops-transformer/ops-transformer\|ops-transformer]] | project | company-led | both |
| [[company/华为/华为\|华为]] | [[community/vllm-project/vLLM-Ascend/vLLM-Ascend\|vLLM-Ascend]] | project | hardware-ecosystem-core-contributor | both |
| [[company/商汤科技/商汤科技\|商汤科技]] | [[community/ModelTC/LightLLM/LightLLM\|LightLLM]] | project | community-led | both |
| [[company/基流科技/基流科技\|基流科技（InfraWaves）]] | [[company/基流科技/Expert-as-a-Service\|Expert-as-a-Service]] | project |  | both |
| [[company/基流科技/基流科技\|基流科技（InfraWaves）]] | [[company/基流科技/HetCCL\|HetCCL]] | project |  | both |
| [[company/基流科技/基流科技\|基流科技（InfraWaves）]] | [[community/sii-research/VCCL/VCCL\|VCCL]] | project | industry-research-co-development | both |
| [[company/基流科技/基流科技\|基流科技（InfraWaves）]] | [[company/基流科技/Venus\|Venus]] | project |  | both |
| [[company/天数智芯/天数智芯\|天数智芯]] | [[community/Deep-Spark/DeepSparkInference/DeepSparkInference\|DeepSparkInference]] | project | company-originated | both |
| [[company/天数智芯/天数智芯\|天数智芯]] | [[community/Deep-Spark/iluvatar-corex-ixrt/iluvatar-corex-ixrt\|iluvatar-corex-ixrt]] | project | company-led | both |
| [[company/天数智芯/天数智芯\|天数智芯]] | [[community/Deep-Spark/lmcache-iluvatar/lmcache-iluvatar\|lmcache-iluvatar]] | project | company-originated | both |
| [[company/字节跳动/字节跳动\|字节跳动]] | [[community/vllm-project/AIBrix/AIBrix\|AIBrix]] | project | company-originated | both |
| [[company/字节跳动/字节跳动\|字节跳动]] | [[community/BytedTsinghua-SIA/CUDA-Agent/CUDA-Agent\|CUDA-Agent]] | project |  | both |
| [[company/密瓜智能/密瓜智能\|密瓜智能]] | [[community/Project-HAMi/HAMi/HAMi\|HAMi]] | project | cross-company-maintainer-network | both |
| [[company/摩尔线程/摩尔线程\|摩尔线程]] | [[community/MooreThreads/MATE/MATE\|MATE]] | project | company-led | both |
| [[company/摩尔线程/摩尔线程\|摩尔线程]] | [[community/MooreThreads/torch_musa/torch_musa\|torch_musa]] | project | company-led | both |
| [[company/摩尔线程/摩尔线程\|摩尔线程]] | [[community/MooreThreads/vllm-musa/vllm-musa\|vllm-musa]] | project | company-led | both |
| [[company/无问芯穹/无问芯穹\|无问芯穹]] | [[community/infinigence/ApxInf/ApxInf\|ApxInf]] | project |  | both |
| [[company/无问芯穹/无问芯穹\|无问芯穹]] | [[community/qhy991/EngineTailor/EngineTailor\|EvoEngine]] | project |  | both |
| [[company/无问芯穹/无问芯穹\|无问芯穹]] | [[community/infinigence/EvoInfer/EvoInfer\|EvoInfer]] | project |  | both |
| [[company/无问芯穹/无问芯穹\|无问芯穹]] | [[community/infinigence/EvoKernel/EvoKernel\|EvoKernel]] | project |  | both |
| [[company/月之暗面/月之暗面\|月之暗面]] | [[company/月之暗面/checkpoint-engine\|Checkpoint Engine]] | project |  | both |
| [[company/月之暗面/月之暗面\|月之暗面]] | [[community/kvcache-ai/KVCache.AI/KVCache.AI\|KVCache.AI]] | community | industry-academia-co-development | both |
| [[company/月之暗面/月之暗面\|月之暗面]] | [[community/kvcache-ai/Mooncake/Mooncake\|Mooncake]] | project | industry-academia-co-development | both |
| [[company/月之暗面/月之暗面\|月之暗面]] | [[company/月之暗面/MoonEP\|MoonEP]] | project |  | both |
| [[company/月之暗面/月之暗面\|月之暗面]] | [[company/月之暗面/Seer\|Seer]] | project | industry-academia-research-collaboration | both |
| [[company/杭州先进编译科技有限公司/杭州先进编译科技有限公司\|杭州先进编译科技有限公司]] | [[community/flagos-ai/FlagGems/FlagGems\|FlagGems]] | project | community-led | both |
| [[company/杭州先进编译科技有限公司/杭州先进编译科技有限公司\|杭州先进编译科技有限公司]] | [[community/flagos-ai/FlagTree/FlagTree\|FlagTree]] | project | community-led | both |
| [[company/沐曦/沐曦\|沐曦]] | [[community/MetaX-MACA/mcoplib/mcoplib\|mcoplib]] | project | company-led | both |
| [[company/沐曦/沐曦\|沐曦]] | [[community/MetaX-MACA/MXDeepEP/MXDeepEP\|MXDeepEP]] | project | company-led | both |
| [[company/沐曦/沐曦\|沐曦]] | [[community/MetaX-MACA/vLLM-metax/vLLM-metax\|vLLM-metax]] | project | company-led | both |
| [[company/爱特思/深圳爱特思信息技术有限公司\|深圳爱特思信息技术有限公司]] | [[company/爱特思/国产化人工智能算力平台异构并行加速项目\|国产化人工智能算力平台异构并行加速项目]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/3FS\|3FS]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/clangd-ascend\|clangd-ascend]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepEP\|DeepEP]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepEP-Ascend\|DeepEP-Ascend]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepGEMM\|DeepGEMM]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepGEMM-Ascend\|DeepGEMM-Ascend]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepInfer/DeepInfer\|DeepInfer]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepJIT\|DeepJIT]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Harness/DeepSeek-Harness\|DeepSeek Harness]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepSeek-Infra\|DeepSeek Infra]] | project-collection | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/deepseek-recipe\|deepseek-recipe]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DeepSelect\|DeepSelect]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSpec/DeepSpec\|DeepSpec]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DualPath/DualPath\|DualPath]] | project | industry-academia-research-collaboration | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/DualPipe\|DualPipe]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/Engram/Engram\|Engram]] | project |  | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/EPLB\|EPLB]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/FlashMLA\|FlashMLA]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/LPLB\|LPLB]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/profile-data\|profile-data]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/smallpond\|smallpond]] | project | company-led | both |
| [[company/深度求索/深度求索\|深度求索]] | [[community/deepseek-ai/DeepSeek-Infra/TileKernels\|TileKernels]] | project | company-led | both |
| [[company/清程极智/清程极智\|清程极智]] | [[community/QingCheng-AI/ascend-kernel/ascend-kernel\|ascend-kernel]] | project | company-led | both |
| [[company/清程极智/清程极智\|清程极智]] | [[community/thu-pacman/BaGuaLu/BaGuaLu\|BaGuaLu]] | project | company-led | both |
| [[company/清程极智/清程极智\|清程极智]] | [[community/thu-pacman/Chitu/Chitu\|Chitu]] | project | company-originated-and-jointly-open-sourced-with-tsinghua | both |
| [[company/潞晨科技/潞晨科技\|潞晨科技]] | [[community/hpcaitech/Colossal-AI/Colossal-AI\|Colossal-AI]] | project | company-originated | both |
| [[company/燧原科技/燧原科技\|燧原科技]] | [[community/LancerLab/Croqtile/Croqtile\|Croqtile]] | project |  | both |
| [[company/硅基流动/硅基流动\|硅基流动]] | [[community/siliconflow/OneDiff/OneDiff\|OneDiff]] | project | company-led | both |
| [[company/硅基流动/硅基流动\|硅基流动]] | [[community/siliconflow/SiliconLLM/SiliconLLM\|SiliconLLM]] | project | company-led | both |
| [[company/第四范式/第四范式\|第四范式]] | [[community/Project-HAMi/HAMi/HAMi\|HAMi]] | project | cross-company-maintainer-network | both |
| [[company/腾讯/腾讯\|腾讯]] | [[community/taco-project/FlexKV/FlexKV\|FlexKV]] | project | company-led | both |
| [[company/腾讯/腾讯\|腾讯]] | [[community/Tencent/HPC-Ops/HPC-Ops\|HPC-Ops]] | project | company-led | both |
| [[company/超聚变/超聚变\|超聚变数字技术股份有限公司]] | [[university/华南理工大学/异构计算平台并行加速解决方案\|异构计算平台并行加速解决方案]] | project | research-collaboration | both |
| [[company/趋境科技/趋境科技\|趋境科技]] | [[community/kvcache-ai/KTransformers/KTransformers\|KTransformers]] | project | industry-academia-core-network | both |
| [[company/趋境科技/趋境科技\|趋境科技]] | [[community/kvcache-ai/KVCache.AI/KVCache.AI\|KVCache.AI]] | community | industry-academia-co-development | both |
| [[company/趋境科技/趋境科技\|趋境科技]] | [[community/kvcache-ai/Mooncake/Mooncake\|Mooncake]] | project | industry-academia-co-development | both |
| [[company/道客/道客\|道客]] | [[community/Project-HAMi/HAMi/HAMi\|HAMi]] | project | cross-company-maintainer-network | both |
| [[company/阿里巴巴/阿里巴巴\|阿里巴巴]] | [[community/alibaba/Atrex Kernel Agent/Atrex Kernel Agent\|Atrex Kernel Agent]] | project |  | both |
| [[company/阿里巴巴/阿里巴巴\|阿里巴巴]] | [[community/lightseekorg/TokenSpeed/TokenSpeed\|TokenSpeed]] | project | cross-company-co-creation | both |
| [[company/面壁智能/面壁智能\|面壁智能]] | [[company/面壁智能/ForgeTrain\|ForgeTrain]] | project |  | both |

## Recognized non-community project targets

- company/阿里巴巴/阿里巴巴.md → `Qwen`
- company/阿里巴巴/阿里巴巴.md → `Qwen3`
- company/阿里巴巴/阿里巴巴.md → `Qwen-Coder`
- company/面壁智能/面壁智能.md → `MiniCPM`
