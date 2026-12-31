# Hi, I’m Evan 👋

I’m an algorithm engineer at **Ant Group** in Hangzhou, China. I build AI infrastructure for distributed training of multimodal large language models.

I design custom GPU operators and communication schemes for a training engine built on [Megatron-LM](https://github.com/NVIDIA/Megatron-LM). My goal is to increase training throughput and reduce peak memory use per GPU as models and clusters grow.

I’m curious about how training algorithms interact with the hardware they run on. When a kernel gets faster on one GPU, how much of that speedup carries over to a full training step across the cluster?

[Personal website](https://evanyangx.github.io/) · [Email](mailto:evanyang1119@gmail.com)

## Research & engineering interests

- **Training engines** — I trace how GPUs spend their time during a training step and measure the effect of each change on throughput and model FLOPs utilization (MFU).
- **GPU kernels** — I design operators around the tensor shapes and memory access patterns of each workload. Fusing adjacent operations can eliminate unnecessary reads and writes of intermediate tensors.
- **Distributed communication** — I design how GPUs exchange data as we partition a model across devices. I schedule transfers to overlap with independent computation so GPUs spend less time waiting.
- **Memory efficiency** — I study which activations need to stay in memory, when buffers can be reused, and when recomputing a value is worth the extra work.
- **Hybrid parallelism** — I tune how we split the model and training data across GPUs to balance the workload while keeping memory use and communication costs in check.
- **Open-source infrastructure** — I adapt libraries to our training engine, including [FlashAttention](https://github.com/Dao-AILab/flash-attention) for memory-efficient attention and [DeepEP](https://github.com/deepseek-ai/DeepEP) for expert communication in mixture-of-experts (MoE) models.

## Education

- **University of Science and Technology of China (USTC)** · M.S. in Computer Science and Technology, 2023–2026
- **Northwestern Polytechnical University (NWPU)** · B.E. in Computer Science and Technology, 2019–2023

<details>
<summary>中文介绍</summary>

你好，我是 Evan，目前在蚂蚁集团（杭州）担任算法工程师，从事多模态大模型分布式训练系统的研发。

我主要优化基于 Megatron-LM 的训练引擎，自主设计 GPU 算子和跨卡通信方案，目标是提升训练吞吐量、降低单卡峰值显存占用，让训练任务扩展到更多 GPU 时仍能高效运行。

我喜欢研究训练算法在硬件上是怎样运行的。一个算子在单张 GPU 上跑得更快了，整个集群完成一次训练迭代能节省多少时间？

**研究与工程方向**

- **训练引擎**　分析一次训练迭代的时间开销，结合端到端吞吐量和模型算力利用率（MFU）评估优化效果。
- **高性能算子**　根据张量形状和访存模式设计算子，通过算子融合减少中间张量的读写。
- **分布式通信**　针对不同的模型划分方式设计跨卡通信方案，调整数据传输时机，让通信与计算尽可能重叠。
- **显存优化**　分析哪些激活值需要保留、哪些缓冲区可以复用，以及何时值得用额外的计算换取显存空间。
- **混合并行**　结合模型结构和集群规模选择并行策略，在均衡各卡负载的同时，兼顾显存用量和通信开销。
- **开源组件适配**　将多种开源库接入训练引擎，例如用 FlashAttention 降低注意力计算的显存开销，用 DeepEP 优化混合专家模型（MoE）的专家并行通信。

我本科毕业于西北工业大学，硕士毕业于中国科学技术大学，专业均为计算机科学与技术。

</details>
