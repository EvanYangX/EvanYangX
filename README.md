# Hi, I’m Evan

I’m an algorithm engineer at **Ant Group** in Hangzhou, China. I optimize [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) for training multimodal large language models.

My goal is to **increase training throughput** and **reduce memory use per GPU** so we can train larger models efficiently.

[Personal website](https://evanyangx.github.io/)

## Training engine optimization

- **GPU memory and operator fusion** — I use [FlashAttention](https://github.com/Dao-AILab/flash-attention) to avoid storing the full attention matrix in GPU memory. I also fuse operators to reduce reads and writes of intermediate tensors.
- **Communication overlap** — I integrate [DeepEP](https://github.com/deepseek-ai/DeepEP) for token dispatch and output aggregation in mixture-of-experts (MoE) models. I overlap data transfers with independent computation so GPUs spend less time waiting.
- **Parallelism at scale** — I tune how we partition models and distribute work across GPUs, balancing memory use, communication costs, and end-to-end throughput.

## Education

- **University of Science and Technology of China (USTC)** · M.S. in Computer Science and Technology, 2023–2026
- **Northwestern Polytechnical University (NWPU)** · B.E. in Computer Science and Technology, 2019–2023

<details>
<summary>中文介绍</summary>

我是 Evan，在蚂蚁集团（杭州）担任算法工程师，主要优化基于 Megatron-LM 的多模态大模型训练引擎。

我的工作重点是提高训练吞吐量、降低单卡显存占用，支持更大规模的模型训练。

**训练引擎优化**

- **算子优化与显存效率**　接入 FlashAttention，避免在显存中保存完整的注意力矩阵。通过算子融合，减少中间张量的显存读写。
- **通信与计算重叠**　在混合专家模型（MoE）训练中接入 DeepEP，完成 token 分发和专家输出合并。利用数据传输的时间执行不依赖这批数据的计算，减少 GPU 等待。
- **并行策略**　根据模型结构和集群规模调整模型与计算任务的划分方式，在单卡显存、通信开销和端到端训练吞吐量之间做权衡。

我本科毕业于西北工业大学，硕士毕业于中国科学技术大学，专业均为计算机科学与技术。

</details>
