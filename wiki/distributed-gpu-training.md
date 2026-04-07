---
category: GPU Computing & Hardware
tags: [distributed-training, multi-GPU, parallelism, networking]
created: 2026-04-07
updated: 2026-04-07
---

# Distributed GPU Training

Multi-GPU and multi-node training configurations, network topology, and orchestration patterns.

## Multi-GPU Strategies

### Parallelism Types
- **Data parallelism**: Replicate model, distribute data (most common)
- **Tensor parallelism**: Split model layers across GPUs (very large models)
- **Pipeline parallelism**: Split model stages across GPUs
- **Hybrid**: Combine multiple strategies
- See [[llm-training]] for FSDP details

### When to Use Each
- **Pipeline**: Model layers don't fit in single GPU memory
- **Tensor**: Individual layers are too large
- **Data**: Model fits in GPU, want faster training
- **Hybrid**: Very large models + large datasets

## Network Topology

### GPU Cluster Provisioning
- **NVLink**: High-bandwidth GPU-to-GPU within node
- **InfiniBand**: Fast inter-node communication
- **Network design**: Critical for multi-node scaling
- **Bandwidth**: Often bottleneck in distributed training

### Cluster Orchestration
- Provisioning GPU clusters
- Resource management and scheduling
- Fault tolerance and recovery
- See [[mlops-infrastructure]] for Kubernetes patterns

## Bottleneck Analysis

### Common Bottlenecks
- **CPU**: Data preprocessing, see [[llm-training]]
- **Network**: Inter-GPU communication
- **GPU memory**: Model and batch size limitations
- **Storage**: Data loading from disk

### Monitoring
- Per-GPU utilization and memory
- Network bandwidth usage
- CPU usage and data loader performance
- Stragglers and slow nodes

## Related Topics
- [[llm-training]] - Training techniques and FSDP
- [[gpu-hardware]] - Hardware selection
- [[gpu-programming]] - GPU optimization
- [[mlops-infrastructure]] - Cluster management

## Sources
- [[2026-03-12-051-The-article-details-the-process-of-provisioning-networking-and-orchestrating-a|GPU cluster provisioning and orchestration]]
- [[2026-03-17-059-The-post-discusses-when-to-choose-pipeline-parallelism-over-tensor-parallelism-f|Pipeline vs tensor parallelism]]
