---
category: LLM Training & Fine-tuning
tags: [distributed-training, FSDP, parallelism, optimization]
created: 2026-04-07
updated: 2026-04-07
---

# LLM Training

Distributed training techniques for large language models, focusing on memory-efficient strategies that enable training multi-billion parameter models across multiple GPUs.

## Core Concepts

### Fully Sharded Data Parallelism (FSDP)
- **Two-dimensional splitting**: Shards parameters, gradients, and optimizer states across GPUs
- **Memory efficiency**: Reduces per-GPU memory footprint compared to naive data parallelism
- **ZeRO-based approach**: Similar to DeepSpeed ZeRO but native to PyTorch
- **Practical usage**: Works with PyTorch and Ray Train for distributed orchestration
- FSDP enables training Vision Transformers and large models like Qwen3-TTS efficiently

### Parallelism Strategies
- **Data parallelism**: Replicate model, split data across GPUs
- **Tensor parallelism**: Split individual tensors/layers across GPUs (for very large models)
- **Pipeline parallelism**: Split model layers across GPUs in pipeline stages
- **Choice criteria**: Pipeline parallelism when model layers don't fit in GPU memory; tensor parallelism for very wide layers

### GPU Utilization
- **High CPU usage is normal** during training with lower GPU utilization
- CPU handles data preprocessing, augmentation, and feeding data to GPU
- Bottleneck analysis: Monitor both CPU and GPU to identify true bottlenecks
- Solution: Use multiple dataloader workers, prefetching, and pinned memory

## Production-Scale Training

### 7B Vision-Language Model Training
- Architecture design for multimodal models
- Training infrastructure at scale
- Data pipeline optimization
- Model checkpointing strategies

### GPU Hardware Considerations
- **H100 instance types**: SXM vs PCIe vs NVLink performance comparison
- **Benchmarking matters**: Real-world inference/training benchmarks reveal true performance
- **Cost vs performance**: SXM provides best performance but at premium cost
- **Straggler GPUs**: Failed or slow GPUs in large clusters impact training time significantly

## Related Topics
- [[fine-tuning-methods]] - Techniques built on top of base training
- [[training-optimization]] - Memory and performance optimization
- [[distributed-gpu-training]] - Hardware and network configuration
- [[gpu-hardware]] - Hardware selection and benchmarking

## Sources
- [[2026-03-01-023-The-article-provides-an-in-depth-explanation-of-Fully-Sharded-Data-Parallelism|FSDP deep dive with Ray Train]]
- [[2026-02-28-012-The-article-provides-an-in-depth-explanation-of-Fully-Sharded-Data-Parallelism|FSDP with PyTorch]]
- [[2026-03-05-037-The-post-discusses-benchmarking-different-H100-GPU-instance-types-SXM-PCIe-NV|H100 GPU instance benchmarking]]
- [[2026-03-05-038-The-article-explores-the-issue-of-GPU-stragglers-in-large-scale-distributed-mach|GPU straggler analysis]]
- [[2026-02-28-010-The-post-explains-why-high-CPU-usage-alongside-lower-GPU-utilization-is-common-d|High CPU usage during training]]
- [[2026-03-01-021-The-post-explains-why-high-CPU-usage-alongside-lower-GPU-utilization-is-common-w|High CPU with lower GPU]]
- [[2026-03-17-059-The-post-discusses-when-to-choose-pipeline-parallelism-over-tensor-parallelism-f|Pipeline vs tensor parallelism]]
- [[2026-02-27-004-The-article-details-a-production-scale-architecture-for-training-a-7B-vision-lan|7B vision-language model architecture]]
- [[2026-03-01-017-The-article-details-a-production-scale-architecture-for-training-a-7B-vision-lan|7B VLM training architecture]]
