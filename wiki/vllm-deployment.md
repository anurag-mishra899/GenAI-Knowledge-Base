---
category: LLM Inference & Serving
tags: [vLLM, deployment, configuration, tuning, production]
created: 2026-04-07
updated: 2026-04-07
---

# vLLM Deployment

Detailed configuration, tuning, and deployment strategies for vLLM inference engine in production environments.

## Configuration Essentials

### Critical Parameters
- **max_num_seqs**: Maximum sequences processed simultaneously (default often too low)
- **max_num_batched_tokens**: Total tokens in batch (key for throughput)
- **tensor_parallel_size**: Split model across GPUs
- **gpu_memory_utilization**: Percentage of GPU memory to use (default: 0.9)
- **swap_space**: CPU memory for KV cache overflow

### Default Settings Trap
- **30%+ slower**: Out-of-the-box vLLM without tuning
- **Must tune**: Default settings NOT optimized for production
- **Workload-specific**: Optimal settings vary by use case
- **Benchmarking required**: Test with your traffic patterns

## Deployment Patterns

### Kubernetes Deployment
- Deploy on Azure Kubernetes Service (AKS)
- Container orchestration for scaling
- Load balancing across replicas
- Auto-scaling based on GPU utilization
- See [[mlops-infrastructure]] for full patterns

### Standalone Deployment
- Single-node deployment for development
- Docker containers for consistency
- Systemd service for production
- Nginx reverse proxy for load balancing

## Performance Tuning

### Throughput Optimization
- Increase `max_num_seqs` for batch processing
- Balance `max_num_batched_tokens` with memory
- Use tensor parallelism for large models
- Monitor GPU utilization and queue depth

### Latency Optimization
- Reduce `max_num_seqs` for lower latency
- Prioritize small batch sizes
- Use pipeline parallelism carefully
- Consider dedicated low-latency instances

### Memory Management
- Tune `gpu_memory_utilization` based on model size
- Enable KV cache offloading if needed
- See [[kv-cache-management]] for advanced techniques
- Monitor OOM errors and adjust

## Production Best Practices

### Monitoring
- GPU metrics: utilization, memory, temperature
- Request metrics: latency (p50, p95, p99), throughput
- Queue metrics: depth, wait time
- Error rates and timeout tracking

### Benchmarking
- Test with real traffic patterns, not synthetic
- Measure end-to-end latency, not just inference
- Profile different workloads (short/long prompts, generation lengths)
- Compare configurations systematically

### Common Pitfalls
- Using default settings in production
- Not monitoring queue depth
- Ignoring memory fragmentation
- Over-optimizing for synthetic benchmarks
- Following hype without testing

## Reality Check

### When vLLM Shines
- High-throughput batch inference
- Multiple concurrent users
- Long-running services
- Models that fit memory with PagedAttention benefits

### When to Consider Alternatives
- Single-user, low-latency requirements
- Very small models where overhead dominates
- Specialized hardware (Apple Silicon, etc.)
- Custom inference requirements

## Related Topics
- [[llm-inference]] - Overall inference optimization
- [[kv-cache-management]] - Memory management deep dive
- [[mlops-infrastructure]] - Kubernetes and production deployment
- [[gpu-hardware]] - Hardware selection for vLLM

## Sources
- [[2026-02-27-008-The-post-critiques-the-hype-around-vLLM-for-LLM-inference-arguing-that-many-inf|vLLM hype vs reality]]
- [[2026-03-01-019-The-post-critiques-the-hype-around-vLLM-especially-among-influencers-who-may-no|vLLM hype critique]]
- [[2026-03-03-028-The-post-by-Abi-Aryan-highlights-that-deploying-vLLM-with-default-settings-can-l|Default vLLM settings trap]]
- [[2026-03-20-070-This-guide-details-how-to-deploy-AI-models-using-vLLM-on-Azure-Kubernetes-Servic|vLLM on Azure Kubernetes]]
- [[2026-03-20-067-The-article-introduces-nano-vLLM-a-lightweight-and-minimal-Python-based-reimple|nano-vLLM for learning]]
