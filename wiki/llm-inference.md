---
category: LLM Inference & Serving
tags: [vLLM, inference-optimization, production, scaling, SGLang]
created: 2026-04-07
updated: 2026-04-07
---

# LLM Inference & Serving

Production deployment, optimization, and scaling of large language model inference systems.

## Inference Engines

### vLLM
- **Most popular open-source inference engine** for LLM serving
- **PagedAttention**: Efficient KV cache management inspired by OS paging
- **Default settings trap**: Out-of-the-box vLLM can be 30%+ slower without tuning
- **Critical parameters**: `max_num_seqs`, `max_num_batched_tokens`, tensor parallelism
- **Reality check**: Hype exceeds reality for many use cases; requires deep tuning
- See [[vllm-deployment]] for detailed configuration

### SGLang
- Alternative to vLLM with RadixAttention
- Better for certain workload patterns
- See [[kv-cache-management]] for comparison

### Building Your Own
- **Nano-vLLM**: Minimal Python reimplementation for learning
- Understanding continuous batching, KV cache, and attention mechanisms
- Educational value in building from scratch
- Simple inference engines possible for specific use cases

## Production Deployment

### Kubernetes Deployment
- Deploy vLLM on Azure Kubernetes Service (AKS)
- Container orchestration for LLM services
- Scaling strategies and resource management
- See [[mlops-infrastructure]] for full deployment patterns

### Apple Silicon Inference
- Macs now viable for high-performance local inference
- Unified memory architecture benefits
- Metal Performance Shaders optimization
- Good for development and small-scale deployment

### Cloud Options
- AWS deployment patterns
- Azure integration
- Cost-performance tradeoffs
- Instance type selection (see [[gpu-hardware]])

## Optimization Techniques

### Memory Management
- KV cache is the primary memory bottleneck
- Offloading strategies to storage/RAM
- See [[kv-cache-management]] for deep dive

### Batching Strategies
- Continuous batching for throughput
- Dynamic batching for mixed workloads
- Request scheduling and prioritization

### Model Optimization
- Quantization for reduced memory
- Model compilation and kernel fusion
- TensorRT/ONNX optimization paths

## Scaling Challenges

### Multi-Tenant Serving
- Isolating workloads
- Fair scheduling across users
- Resource allocation strategies

### Long Context
- Managing very long context windows
- KV cache growth with sequence length
- Storage-backed cache for extremely long contexts

### Real-World Performance
- **Benchmarking is critical**: Synthetic benchmarks don't reflect production
- Test with real traffic patterns
- Measure end-to-end latency, not just inference time
- Monitor GPU utilization, memory, and request queuing

## LLMOps Considerations

### Monitoring
- GPU metrics (utilization, memory, temperature)
- Request latency distribution
- Throughput and queue depth
- Error rates and timeout tracking

### Complexity at Scale
- LLM serving is harder than traditional ML
- State management across requests
- Dynamic compute requirements
- See [[mlops-infrastructure]] for production patterns

## Related Topics
- [[kv-cache-management]] - Memory optimization deep dive
- [[vllm-deployment]] - Detailed vLLM configuration
- [[mlops-infrastructure]] - Production deployment patterns
- [[gpu-hardware]] - Hardware selection for inference
- [[training-optimization]] - Techniques applicable to inference

## Sources
- [[2026-02-27-008-The-post-critiques-the-hype-around-vLLM-for-LLM-inference-arguing-that-many-inf|vLLM hype vs reality]]
- [[2026-03-01-019-The-post-critiques-the-hype-around-vLLM-especially-among-influencers-who-may-no|vLLM hype critique]]
- [[2026-03-03-028-The-post-by-Abi-Aryan-highlights-that-deploying-vLLM-with-default-settings-can-l|Default vLLM settings performance trap]]
- [[2026-03-09-046-The-article-explains-how-Apple-Silicon-Macs-can-now-serve-as-high-performance-lo|Apple Silicon for LLM inference]]
- [[2026-03-20-070-This-guide-details-how-to-deploy-AI-models-using-vLLM-on-Azure-Kubernetes-Servic|vLLM on Azure Kubernetes]]
- [[2026-03-20-068-This-article-provides-a-step-by-step-beginners-guide-to-deploying-Large-Languag|Beginner's guide to LLM deployment]]
- [[2026-03-20-067-The-article-introduces-nano-vLLM-a-lightweight-and-minimal-Python-based-reimple|nano-vLLM minimal implementation]]
- [[2026-03-20-066-The-article-provides-a-step-by-step-guide-on-building-a-simple-inference-engine|Building simple inference engine]]
- [[2026-03-08-045-The-article-discusses-how-large-language-model-LLM-inference-has-evolved-into|LLM inference evolution and complexity]]
- [[2026-03-06-040-The-post-discusses-the-complexities-of-serving-large-language-models-LLMs-at-s|Serving LLMs at scale challenges]]
- [[2026-02-28-009-The-post-discusses-real-world-benchmarking-of-the-GPT-OSS-120B-large-language-mo|Real-world LLM benchmarking]]
- [[2026-03-01-020-The-post-discusses-real-world-benchmarking-of-a-large-language-model-LLM-spec|LLM benchmarking]]
