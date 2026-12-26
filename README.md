<h1 align="center">Hi there, I'm Jaydev! 👋</h1>
<h3 align="center">Inference Research & Development at <a href="https://jarvislabs.ai">JarvisLabs.ai</a>, Kaggle Competitions Expert, MSc in Computer Science</h3>

<p align="center">Currently spending most of the time in Deep learning. Specifically Transformer's models(Encoders, LLM's) training and understanding different architectures.</p>

<p align="center">
<a href="https://github.com/jaytonde"></a>
<a href="https://x.com/JaydevTonde"><img src="https://img.shields.io/badge/Twitter-%231DA1F2.svg?style=for-the-badge&logo=Twitter&logoColor=white" width="70" height="20" /></a>
<a href="https://www.linkedin.com/in/jaydevtonde"><img src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" width="70" height="20" /></a>
<a href="https://www.kaggle.com/jaytonde"><img src="https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge&logo=kaggle&logoColor=white" width="60" height="20" /></a>
<br>
</p>

### Competitions
**Global**
- CIBMTR - Equity in post-HCT Survival Predictions - **22th / 3,325 (Top 1\%)** **(Silver Medal)** ([Experiments](https://wandb.ai/jaytonde05/AES/reports/Learning-Agency-Lab-Automated-Essay-Scoring-2-0--Vmlldzo4OTEyNDg5)) ([Kaggle](https://www.kaggle.com/competitions/equity-post-HCT-survival-predictions)) [MAR 2025]
- Stanford RNA 3D Folding - **77th / 1516 (Top 6\%)** **(Bronze Medal)** ([Kaggle](https://www.kaggle.com/competitions/stanford-rna-3d-folding)) [SEPT 2025]
- Learning Agency Lab - Automated Essay Scoring 2.0 - **1212th / 2706 (Top 45\%)** ([Experiments](https://wandb.ai/jaytonde05/AES/reports/Learning-Agency-Lab-Automated-Essay-Scoring-2-0--Vmlldzo4OTEyNDg5)) ([Kaggle](https://www.kaggle.com/competitions/learning-agency-lab-automated-essay-scoring-2))  [APR 2024]
- HMS - Harmful Brain Activity Classification - **1231th / 1206 (Top 45\%)**  ([Kaggle](https://www.kaggle.com/competitions/hms-harmful-brain-activity-classification))  [JAN 2024]
- UBC Ovarian Cancer Subtype Classification and Outlier Detection (UBC-OCEAN) - **1118th / 1326 (Top 85\%)**  ([Kaggle](https://www.kaggle.com/competitions/UBC-OCEAN))  [OCT 2023]
- NeurIPS 2024 - Predict New Medicines with BELKA - **231th / 1336 (Top 12\%)**  ([Kaggle](https://www.kaggle.com/competitions/leash-BELKA))  [APR 2024]
- NeurIPS 2023 - Machine Unlearning - **164th / 1336 (Top 14\%)**  ([Kaggle](https://www.kaggle.com/competitions/neurips-2023-machine-unlearning))  [SEP 2023]


### LLM Inference
- Quantization Aware Training and Post training quantization using unsloth ang torchAO : ([Link](https://www.e2enetworks.com/blog/train-4bit-llms-qat-unsloth))
- Speculative Decoding in vLLM: Complete Guide to Faster LLM Inference : ([Link](https://jarvislabs.ai/blog/speculative-decoding-vllm-faster-llm-inference))
  - draft model,n-gram, suffix, mlp speculators, eagle techniques  
- The Complete Guide to LLM Quantization with vLLM: Benchmarks & Best Practices : ([Link](https://jarvislabs.ai/blog/vllm-quantization-complete-guide-benchmarks))
  - AWQ, GPTQ, Marlin-AWQ, Marlin-AWQ, GGUF, BnB.
- vLLM Optimization Techniques: 5 Practical Methods to Improve Performance : ([Link](https://jarvislabs.ai/blog/vllm-optimization-techniques))
  - Prefix caching, kv-cache quantization, CPU offloading, Disaggregated prefill/decode, zero reload sleep mode. 
- Scaling LLM Inference: Data, Pipeline & Tensor Parallelism in vLLM : ([Link](https://jarvislabs.ai/blog/scaling-llm-inference-dp-pp-tp))
  - Tensor Parallelism, Data Parallelism, Pipeline Parallelism
- Expert Parallelism and Mixed Parallelism Strategies in vLLM : ([Link](https://jarvislabs.ai/blog/expert-parallelism-mixed-strategies-vllm))
  - Expert Parallelism (EP), mixed PP+DP and PP+TP strategies, H100 benchmarks on Qwen3.5-35B-A3B and dense models.
- SGLang vs vLLM: H100 Benchmarks, with TensorRT-LLM : ([Link](https://jarvislabs.ai/blog/vllm-sglang-trtllm-comparison))
  - H100 throughput, TTFT, and decode latency benchmarks across SGLang, vLLM, and TensorRT-LLM.
- What NVFP4 Gets You on the RTX PRO 6000 Blackwell : ([Link](https://jarvislabs.ai/blog/nvfp4-rtxpro-6000))
  - BF16, FP8, and NVFP4 serving benchmarks on RTX PRO 6000 Blackwell with ShareGPT throughput and GPQA/ARC accuracy.
- Four Blackwell Formats, One Model: Quantizing Qwen3-32B on RTX PRO 6000 : ([Link](https://jarvislabs.ai/blog/blackwell-dtypes-qwen3-32b))
  - FP8, MXFP8, NVFP4, and MXFP4 quantization with AWQ, quality evaluation, and vLLM serving benchmarks.
- KV Cache Quantization, Measured: What FP8 and NVFP4 Cost in Accuracy : ([Link](https://jarvislabs.ai/blog/kv-cache-quantization-fp8-nvfp4))
  - FP8 and NVFP4 KV-cache quantization in vLLM on H200 (Qwen3.8-27B & Gemma 4 31B), capacity gains vs long-context accuracy.


### Tokn : LLM Inference server
- Developing my own LLM Server from scratch for learning purpose ([Link](https://github.com/jaytonde/Tokn))

  
### My Blogs ([NeuroBits](https://substack.com/@jaydevtonde))
- DPO - Direct Preference Optimization using Huggingface TRL ([Link](https://jaydevtonde.substack.com/p/dpo-direct-preference-optimization))
- MatFormer : One model, many sizes ([Link](https://jaydevtonde.substack.com/p/matformer-one-model-many-sizes))
- Understanding Model Memory Calculations  ([Link](https://jaydevtonde.substack.com/p/understanding-model-memory-calculations))
- RNA Transformer : Encoder modeling RNA Sequnces to predict 3D Structure ([Link](https://jaydevtonde.substack.com/p/rna-transformer))
- Optimizing PyTorch Model Training: Balancing Speed and Memory Efficiency  ([Link](https://jaydevtonde.substack.com/p/optimizing-pytorch-model-training))
- RhoFold+: A Revolutionary Framework for RNA 3D Structure Prediction  ([Link](https://jaydevtonde.substack.com/p/rhofold-a-revolutionary-framework))

#### LLM Reasoning 
- LLM Reasoning the Emergent Capability ([Link](https://jaydevtonde.substack.com/p/llm-reasoning-the-emergent-capability)).
- GRPO(Group Relative Policy Optimization) ([Link](https://jaydevtonde.substack.com/p/grpogroup-relative-policy-optimization)).

#### AI Agents
- AI Agent Frameworks Quick View  ([Link](https://jaydevtonde.substack.com/p/ai-agents-frameworks?r=1tjy7m))
- SHADE Arena : Evaluating Sabotage and Monitoring in AI Agnets. ([Link](https://jaydevtonde.substack.com/p/shade-arena-evaluating-disruption)).


### Achivements
- Standing Ovation Award - January 2025 by Wolters Kluwer
- Wolters Kluwer - Code Games 2023 Winner - First runner up
  
### Major developements
- Experiementation pipeline for image classification. Used to performe 50+ experiments in kaggle competiton named ISIC ([Link](https://github.com/jaytonde/Kaggle-ISIC-2024))
- Experiementation pipeline for text classification. Used to performe 50+ experiments in kaggle competiton named Automated Essay Scoring  ([Link](https://github.com/jaytonde/Kaggle-AES-2024))
- Developed VLM from scratch in Pytorch  ([Link](https://github.com/jaytonde/vlm-from-scratch))

