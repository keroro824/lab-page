- title: "GPULake: Pooling Fragmented GPUs for Many Coding Agents"
  description: "GPULake pools a lab's scattered GPUs, from shared servers to owned machines and clouds, for many coding agents in sandboxes with no GPU. Agents submit short GPU jobs that carry their own files and software, so a GPU is held only while it computes. With real Claude Code and Codex agents, the median wait for a first GPU fell from 49 minutes to 0.4, and four agents sharing one L40 for five hours each beat SGLang on their task."
  link:
    url: https://github.com/Infini-AI-Lab/GPULake
    blog: https://infini-ai-lab.github.io/GPULake/
    display: GitHub
  highlight: 1
- title: "TVA: AI Agents Prove Triton Kernels Correct"
  description: "TVA is a Lean 4 library for proving Triton kernels correct. AI agents write the proofs in a sandbox, and Lean checks them. Agents proved all 60 claims we wrote with TVA, including 46 production kernels from SGLang, vLLM and flash-linear-attention, and refuted 15 false ones."
  link:
    url: https://github.com/Infini-AI-Lab/TVA
    blog: https://infini-ai-lab.github.io/TVA/
    display: GitHub
  highlight: 1
- title: "Singularity-Bench: Can Agents Build Agents?"
  description: "Singularity-Bench is an open-ended benchmark for autonomous AI development. Six end-to-end tasks span pre-training, mid-training, post-training, inference, the agent harness, and cluster orchestration. Each task requires agents to implement core systems from a minimal starting point and evaluates them against mature, human-engineered baselines on identical hardware. Our red-teaming exposes reward-hacking vulnerabilities in the Harbor framework, and Breakwater, our extension of Harbor, blocks every attack we tested."
  authors: Yang Zhou*, Krish Agarwal*, Zhuoming Chen*, Zerui Wang, Zhenyu Zhang, Wenshuang Li, Xinpeng Wei, Zhichen Zeng, Jingyu Liu, Jue Wang, Sen Wu, Ziheng Jiang, Zhen Dong, Han Cai, Binhang Yuan, Ying Sheng, Ce Zhang, Bo Li, Beidi Chen
  link:
    url: https://arxiv.org/abs/2611.16591
    blog: https://infini-ai-lab.github.io/singularity-bench/
    display: arXiv
  highlight: 1
- title: "CompressionBench: How can your coding agents compress LLMs?"
  description: "LLM weights fill scarce GPU memory (HBM), and every generated token reads them again, which costs far more energy than the arithmetic they feed. CompressionBench asks coding agents to cut those bytes: given a BF16 checkpoint, a storage limit, one GPU, and eight hours, an agent must deliver compressed weights plus the inference code that runs them. Independent verification checks likelihood, answer accuracy, storage on disk and in GPU memory, and execution. Across six agents and six tasks, 29 of 36 models pass; agent-built models shrink 120B-class MoE models from ~240 GB to 32-48 GiB of GPU memory, on a single GPU at 2-4 bits per weight, and the best design per task stays within 3.4% of BF16 perplexity on average."
  authors: Xinrui Zhong, Zhifeng Li, Zhiming Wang, Yongqi Liu, Shanglin Yang, Yang Zhou, Zikun Li, Zhuoming Chen, Beidi Chen
  link:
    url: https://arxiv.org/abs/2611.06858
    blog: https://infini-ai-lab.github.io/Compression-Bench/
    display: arXiv
  highlight: 1
- title: "ServerBench: How can your coding agents design specialized LLM serving systems?"
  description: "ServerBench is a benchmark in which coding agents build a complete LLM serving system for a given model, GPU allocation, and workload, and decide how much workload it serves. Systems are replayed against real coding-agent trajectories with shared context, multi-turn dependencies, and parallel subagents; scored in dollars per dollar, the latency-qualified token value per dollar of GPU cost; and counted only after independent verification of p90 TTFT/TPOT targets, generation fidelity, and complete workload execution. Across 11 coding-agent models and three deployments, the best agent-built servers reach up to 4.87× the strongest SGLang or vLLM baseline, yet only 22 of 33 runs deliver a verified system."
  authors: Xinrui Zhong, Zhiming Wang, Yongqi Liu, Zhaohui Wang, Shanglin Yang, Zikun Li, Zhuoming Chen, Beidi Chen
  link:
    url: https://arxiv.org/abs/2611.06841
    blog: https://infini-ai-lab.github.io/Server-Bench/
    display: arXiv
  highlight: 1
- title: "FlashRT: Agent Harness for Guiding Agents to Deploy Real-Time Multimodal Applications"
  description: Real-time multimodal applications each deserve their own serving systems. Multimodal applications are often quite complicated. Each sits at its own set of tradeoffs on key metrics like latency and throughput, and balancing these metrics can require different hardware budgets for each application. Each application also consists models compute that differently: autoregressive LLMs, diffusion transformers, etc. Ultimately, no shared serving stack can fit them all. Instead, we introduce FlashRT, an agent harness that guides a coding agent to customize a system for each application. From a plain user-provided reference, it directs the agent to develop a customized system to serve it. The specialization pays off: Across five real-time applications, on both NVIDIA B200 and AMD MI355X GPUs, FlashRT reaches up to 70× lower latency and 3.6× higher throughput, all with no hand-written serving code.
  link:
    url: https://arxiv.org/abs/2607.18171
    blog: https://infini-ai-lab.github.io/flashrt-blog/
    display: Arxiv
  highlight: 1
- title: "Vortex: Democratizing Sparse Attention"
  description: "Vortex is a lightweight, modular framework for building custom sparse attention algorithms for LLM inference. It exists to make it easy for researchers and engineers to prototype, extend, and deploy advanced sparsity patterns on modern inference backends such as SGLang—without modifying core model code. Vortex allows you to express novel sparse attention concisely while relying on an optimized execution engine."
  link:
    url: https://github.com/Infini-AI-Lab/vortex_torch/
    blog: https://infini-ai-lab.github.io/ai-environment-architect/
    display: Arxiv
  highlight: 1
- title: "MonarchRT: Efficient Attention for Real-Time Video Generation"
  description: We introduce MonarchRT, a method that sparsely parameterizes attention maps in video generation DiTs as Monarch matrices. Specifically, it addresses three key limitations of existing work on Monarch-style attention to make it feasible for video: (1) video dimension block alignment, (2) monotonic refinement with compute via tiled Monarch parameterization, and (3) linear iterative refinement overhead, mitigated by 1-iteration + finetuning and custom Triton kernels. Empirically, MonarchRT reaches up to 95% effective attention sparsity with no quality loss and achieves speedups over FlashAttention(-2, -3, -4) kernels in the range of 1.4–11.8×. Notably, this enables, for the first time, true real-time 16 FPS video generation with Self-Forcing on a single RTX 5090.
  authors: Krish Agarwal, Zhuoming Chen, Cheng Luo, Yongqi Chen, Haizhong Zheng, Xun Huang, Atri Rudra, Beidi Chen
  link:
    url: https://arxiv.org/abs/2602.12271
    blog: https://infini-ai-lab.github.io/MonarchRT/
    display: Arxiv
  highlight: 1
- title: "Kinetics: Rethinking Test-Time Scaling Laws"
  description: "We introduce Kinetics, which challenges the traditional test-time scaling (TTS) laws by adopting a practical efficiency perspective. It reveals that prior compute-optimal approaches overlook major key-value memory access bottlenecks in various TTS strategies. By jointly considering memory and compute, the Kinetics scaling law shows that it is more efficient to scale model size up to a threshold before investing more compute in test-time scaling. Motivated by this, we propose a new scaling paradigm centered on sparse attention, which fundamentally reshapes the scaling law. According to our Sparse Kinetics scaling law, sparse attention significantly enhances the scalability and performance of TTS and becomes increasingly valuable in high-cost scenarios."
  authors: Ranajoy Sadhukhan, Zhuoming Chen, Haizhong Zheng, Yang Zhou, Emma Strubell, Beidi Chen
  link:
    url: https://arxiv.org/abs/2506.05333
    blog: https://infini-ai-lab.github.io/Kinetics/
    display: Arxiv
  highlight: 1
- title: "Multiverse: Your Language Models Secretly Decide How to Parallelize and Merge Generation"
  description: "We introduce Multiverse, a new generative model that enables natively parallel generation. Multiverse internalizes a MapReduce paradigm through three stages: (i) a Map stage for adaptive task splitting, (ii) a Process stage for parallel subtask execution, and (iii) a Reduce stage for lossless result merging. Next, we build a real-world Multiverse model with a co-design of data, algorithm, and system, enabling rapid and seamless transfer from frontier AR-LLMs. For data creation, we develop Multiverse Curator, an automated LLM-assisted pipeline that transforms sequential chains into MapReduce structures. Algorithmically, we design Multiverse Attention to separate parallel steps while ensuring training efficiency. Systematically, we implement Multiverse Engine to dynamically switches between sequential and parallel generation. After a 3-hour fine-tuning with 1K examples, Multiverse-32B is the only open-sourced non-AR model to match the performance of leading AR-LLMs of the same scale, scoring 54% and 46% on AIME24 & 25, respectively. Moreover, it exhibits superior scaling, outperforming AR-LLMs by 1.87% on average, which results in up to a 2x speedup."
  authors: Xinyu Yang, Yuwei An, Hongyi Liu, Tianqi Chen, Beidi Chen
  link:
    url: https://arxiv.org/pdf/2506.09991 
    blog: https://multiverse4fm.github.io/
    display: Arxiv
  highlight: 1
- title: "GSM-Infinite: How Do Your LLMs Behave over Infinitely Increasing Context Length and Reasoning Complexity?"
  description: We develop GSM-infinite, a grade-school math problem generator capable of producing arithmetic problems with infinite difficulty and context length under fine-grained control. GSM-infinite benchmark provides a scalable and controllable testbed for quantitatively evaluating and advancing LLM reasoning abilities with increasing reasoning difficulty and increasing context length. Specifically, we found these observations. 1. LLMs reasoning performance drops exponentially (sigmoid on realistic context) as reasoning complexity increases. 2. LLMs reasoning performance sharply decreases when context length increases. 3. LLMs consistently better at forward-thinking problems (constructive logic) than backward-thinking problems given the same reasoning complexity. 4. When we scale repeated sampling computation exponentially, LLM performance on GSM-infinite grows linearly.
  authors: Yang Zhou, Hongyi Liu, Zhuoming Chen, Yuandong Tian, Beidi Chen
  link:
    url: https://arxiv.org/abs/2502.05252 
    blog: https://infini-ai-lab.github.io/gsm_infinite/
    display: Arxiv
  highlight: 1
- title: "APE: Faster and Longer Context-Augmented Generation via Adaptive Parallel Encoding"
  description: Context-augmented generation, including RAG and ICL, require the efficient combination of multiple contexts to generate responses. Directly inputting them sequentially increase computational cost by re-encoding the combined selection of contexts for every request. To address this, we propose Adaptive Parallel Encoding (APE) to pre-compute and cache the KV states of each context independently, enabling direct loading of cached states during inference and accommodating more contexts through position reuse across contexts. With the shared prefix, attention temperature, and scaling factor, APE further align the distribution of parallel encoding with sequential encoding for better accuracy. Our method can preserve 98% and 93% sequential encoding performance on RAG and ICL tasks, while achieving a 4.5× speedup by reducing 28× prefilling time for a 128K-length context.
  authors: Xinyu Yang, Tianqi Chen, Beidi Chen
  link:
    url: https://arxiv.org/abs/2502.05431 
    blog: https://infini-ai-lab.github.io/APE-Page/
    display: Arxiv
  highlight: 1
- title: "MagicPIG: LSH Sampling for Efficient LLM Generation"
  description: MagicPIG leverages sampling for efficient attention estimation, utilizing CPUs as augmented memory to significantly enhance inference throughput. This approach stands out by combining computational efficiency with scalability, making it well-suited for handling resource-intensive tasks. Unlike conventional TopK attention mechanisms, which can struggle with maintaining both precision and performance as context lengths grow, MagicPIG excels in processing complex tasks such as long-context reasoning. By effectively distributing memory and computation between CPUs and accelerators, MagicPIG not only ensures high throughput but also maintains the fidelity of attention mechanisms over extended sequences.
  authors: Zhuoming Chen, Ranajoy Sadhukhan, Zihao Ye, Yang Zhou, Jianyu Zhang, Niklas Nolte, Yuandong Tian, Matthijs Douze, Leon Bottou, Zhihao Jia, Beidi Chen
  link:
    url: https://arxiv.org/abs/2410.16179
    blog: https://www.lsh-ai.com
    display: Arxiv
  highlight: 1
- title: "S2FT: Efficient, Scalable and Generalizable LLM Fine-tuning by Structured Sparsity"
  description: Structured Sparse Fine-Tuning (S2FT) is a novel PEFT family for LLMs that achieves high quality, efficient training, and scalable serving simultaneously. It accomplishes this by "selecting sparsely and computing densely". Compared to LoRA，S2FT enhances generalization ability on both commonsense and arithmetic reasoning with 4.6% and 1.3% average improvements while reduce 10% training time and memory. Furthermore, S2FT's enables scalable effective fusion, fast switch, and efficient parallelism for serving multiple adapters. These features make S2FT particularly valuable for the large-scale, real-world deployment of foundation models in various domains.
  authors: Xinyu Yang, Jixuan Leng, Geyang Guo, Jiawei Zhao, Ryumei Nakada, Linjun Zhang, Huaxiu Yao, Beidi Chen
  link:
    url: https://arxiv.org/abs/2412.06289 
    blog: https://infini-ai-lab.github.io/S2FT-Page/
    display: Arxiv
  highlight: 1
- title: "Sirius: Contextual Sparsity with Correction for Efficient LLMs"
  description: Contextual Sparsity (CS) is appealing for its training-free nature and its ability to reach a higher compression ratio seemingly without quality degradation. However, in this paper, we find that although CS succeeds in prompt-understanding tasks, CS significantly degrades the model performance for reasoning, deduction, and knowledge-based tasks. This paper introduces Sirius, an efficient correction mechanism, which significantly recovers CS models quality on reasoning tasks while maintaining its efficiency gain. We comprehensively evaluate Sirius on 6 models across 8 complex generation tasks. Also, we develop system implementation for Sirius to achieve around 20% speedup for Llama-3-8B-Instruct on-chip and 35% on Llama-3-70B-Instruct offloading. 
  authors: Yang Zhou; Zhuoming Chen; Zhaozhuo Xu; Victoria Lin; Beidi Chen 
  link:
    url: https://www.arxiv.org/pdf/2409.03856
    blog: https://infini-ai-lab.github.io/Sirius/
    display: Arxiv
  highlight: 1
- title: "MagicDec-part1: Breaking the Latency-Throughput Tradeoff for Long Context Generation with Speculative Decoding"
  description: MagicDec studies the speculative decoding in the regime of long context and large batch serving and illustrate the potential of speculative decoding in improving throughput. MagicDec also proposes to use sparse attention for draft models, which is of vital importance for large batch serving. For moderate to long sequences, we demonstrate up to 2x speedup for LLaMA-2-7B-32K and 1.84x speedup for LLaMA-3.1-8B when serving batch sizes ranging from 32 to 256 on 8 NVIDIA A100 GPUs.  
  authors: Jian Chen, Vashisth Tiwari, Ranajoy Sadhukhan, Zhuoming Chen, Jinyuan Shi, Ian En-Hsu Yen, Avner May, Beidi Chen
  link:
    url: https://arxiv.org/abs/2408.11049v3
    blog: https://infini-ai-lab.github.io/MagicDec-part1/
    display: Arxiv
  highlight: 1
- title: "MagicDec-part2: Breaking the Latency-Throughput Tradeoff for Long Context Generation with Speculative Decoding"
  description: MagicDec studies the speculative decoding in the regime of long context and large batch serving and illustrate the potential of speculative decoding in improving throughput. MagicDec also proposes to use sparse attention for draft models, which is of vital importance for large batch serving. For moderate to long sequences, we demonstrate up to 2x speedup for LLaMA-2-7B-32K and 1.84x speedup for LLaMA-3.1-8B when serving batch sizes ranging from 32 to 256 on 8 NVIDIA A100 GPUs.  
  authors: Jian Chen, Vashisth Tiwari, Ranajoy Sadhukhan, Zhuoming Chen, Jinyuan Shi, Ian En-Hsu Yen, Beidi Chen
  link:
    url: https://arxiv.org/abs/2408.11049v3
    blog: https://infini-ai-lab.github.io/MagicDec-part2/
    display: Arxiv
  highlight: 1
- title: "TriForce: Lossless Acceleration of Long Sequence Generation with Hierarchical Speculative Decoding"
  description: With large language models (LLMs) deployed for long content generation, the growing key-value (KV) cache size has become a bottleneck, leading to low computational core utilization and high latency. TriForce, a hierarchical speculative decoding system, addresses this by using dynamic sparse KV cache via retrieval and a smaller model for speculative decoding, achieving up to 2.31× speedup on an A100 GPU and notable efficiency on RTX 4090 GPUs. TriForce also outperforms DeepSpeed-Zero-Inference by 4.86× on a single RTX 4090 GPU, maintaining robust performance across various temperatures.
  authors: Hanshi Sun, Zhuoming Chen, Xinyu Yang, Yuandong Tian, Beidi Chen
  link:
    url: https://arxiv.org/abs/2404.11912
    blog: https://infini-ai-lab.github.io/TriForce/
    display: Arxiv
  highlight: 1
- title: "Sequoia: Scalable, Robust, and Hardware-aware Speculative Decoding"
  description: Sequoia offers a scalable, robust, and hardware-aware solution for speculative decoding. Sequoia uses a dynamic programming algorithm for optimal token tree structures, a novel sampling and verification method for robust performance across temperatures, and a hardware-aware optimizer for maximum efficiency. Evaluations show Sequoia significantly speeds up decoding, improving Llama2-7B, Llama2-13B, and Vicuna-33B performance on an A100 by up to 4.04×, 3.73×, and 2.27×, respectively, and achieving impressive speedups in offloading settings.
  authors: Zhuoming Chen, Avner May, Ruslan Svirschevski, Yuhsun Huang, Max Ryabinin, Zhihao Jia, Beidi Chen
  link:
    url: https://arxiv.org/abs/2402.12374
    blog: https://infini-ai-lab.github.io/Sequoia-Page/
    display: Arxiv
  highlight: 1
