---
category: GPU Computing & Hardware
tags: [H100, GPU-benchmarks, hardware-selection, performance]
created: 2026-04-07
updated: 2026-04-07
---

# GPU Hardware

GPU hardware selection, benchmarking, and performance characteristics for ML/AI workloads.

## H100 Instance Types

### Performance Comparison
- **SXM**: Highest performance, best for training (NVLink connectivity)
- **PCIe**: Standard PCIe interface, lower bandwidth than SXM
- **NVLink**: High-bandwidth GPU-to-GPU communication
- **Real-world benchmarks**: Actual performance varies significantly

### Benchmarking Best Practices
- **Real workloads**: Test with actual models and data, not synthetic
- **End-to-end**: Measure complete training/inference pipeline
- **Cost-performance**: Consider price per performance unit
- See [[llm-training]] and [[llm-inference]] for workload patterns

## GPU Stragglers

### Problem
- **Failed/slow GPUs**: In large clusters, some GPUs perform poorly
- **Impact**: Significantly slows distributed training
- **Detection**: Monitor per-GPU performance metrics
- **Mitigation**: Replace or remove straggler nodes

## Hardware Selection

### For Training
- **H100 SXM**: Best for large-scale distributed training
- **A100**: Still excellent, more widely available
- **Multi-GPU**: NVLink for fast inter-GPU communication
- See [[distributed-gpu-training]] for multi-GPU patterns

### For Inference
- **H100 PCIe**: Good balance of performance and cost
- **A100**: Solid for most inference workloads
- **Apple Silicon**: Viable for development and light production
- **Optimization focus**: Memory bandwidth often more critical than compute

## Related Topics
- [[llm-training]] - Training workload requirements
- [[llm-inference]] - Inference workload characteristics
- [[distributed-gpu-training]] - Multi-GPU configurations
- [[gpu-programming]] - Understanding GPU architecture

## Sources
- [[2026-03-05-037-The-post-discusses-benchmarking-different-H100-GPU-instance-types-SXM-PCIe-NV|H100 instance type benchmarking]]
- [[2026-03-05-038-The-article-explores-the-issue-of-GPU-stragglers-in-large-scale-distributed-mach|GPU straggler analysis]]
