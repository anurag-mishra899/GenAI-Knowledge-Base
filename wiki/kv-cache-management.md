---
category: LLM Inference & Serving
tags: [kv-cache, PagedAttention, RadixAttention, memory-optimization, inference]
created: 2026-04-07
updated: 2026-04-07
---

# KV Cache Management

Key-value cache management has evolved from a GPU memory concern to a critical storage and data management challenge for production LLM inference.

## Evolution of KV Cache

### From GPU Memory to Storage
- **Initially**: KV cache treated purely as GPU memory optimization
- **Now**: Broader storage and data management problem at scale
- **Drivers**: Longer contexts, multi-tenant workloads, cost optimization
- **Solution space**: Offloading to storage, sharing across requests, intelligent caching

## Core Techniques

### PagedAttention (vLLM)
- **Inspiration**: Operating system virtual memory paging
- **Mechanism**: Divide KV cache into fixed-size blocks that can be moved
- **Benefits**: Reduces memory fragmentation, enables sharing of common prefixes
- **Impact**: Dramatically improves memory efficiency and throughput
- **Implementation**: Core innovation in vLLM inference engine

### RadixAttention (SGLang)
- **Structure**: Radix tree for organizing KV cache
- **Advantage**: Better prefix sharing than PagedAttention for certain patterns
- **Use case**: Workloads with many overlapping prefixes (e.g., multi-turn conversations)
- **Evolution**: Represents next step beyond PagedAttention

## Storage Integration

### IBM Fusion and Enterprise Storage
- **Offloading**: Move KV cache from GPU to storage tier
- **RDMA**: Fast network transfer between GPU and storage
- **Multi-tenant**: Share KV cache across multiple inference requests
- **Scale**: Enables much longer contexts and more concurrent users

### Memory Hierarchy
- **L1: GPU HBM**: Active computation, highest speed
- **L2: System RAM**: Overflow and staging
- **L3: NVMe/Network**: Long-term cache storage
- **Strategy**: Intelligent movement between tiers based on access patterns

## Optimization Strategies

### Cache Sharing
- Detect common prefixes across requests
- Share KV cache blocks between related requests
- Particularly effective for RAG systems with shared context

### Compression
- Quantize cached key-value pairs
- Trade slight accuracy for memory savings
- More aggressive compression for older tokens

### Eviction Policies
- LRU (Least Recently Used)
- Token importance scoring
- Context window management
- Sliding window attention for very long sequences

## Production Implications

### Multi-Tenant Challenges
- Isolate cache between users for privacy
- Fair resource allocation
- Prevent cache thrashing

### RAG Integration
- KV cache for retrieved documents
- Reuse cached retrieval results
- See [[rag-systems]] for integration patterns

### Cost Optimization
- GPU memory is expensive; storage is cheap
- Offload inactive cache to reduce GPU requirements
- Balance latency vs cost

## Performance Considerations

### Prefill vs Decode
- **Prefill**: Initial processing of prompt (compute-bound)
- **Decode**: Token generation (memory-bound, KV cache critical)
- Different optimization strategies for each phase

### Monitoring
- KV cache hit rate
- Memory pressure and eviction rate
- Latency impact of cache misses

## Related Topics
- [[llm-inference]] - Overall inference optimization
- [[vllm-deployment]] - vLLM configuration and tuning
- [[rag-systems]] - RAG-specific caching patterns
- [[gpu-hardware]] - Hardware memory characteristics

## Sources
- [[2026-03-03-030-The-post-discusses-how-KV-cache-management-for-LLM-inference-has-evolved-from-be|KV cache evolution to storage problem]]
- [[2026-03-03-028-The-post-by-Abi-Aryan-highlights-that-deploying-vLLM-with-default-settings-can-l|PagedAttention and vLLM default settings]]
- [[2026-03-19-060-Parth-Kalkar-discusses-a-major-memory-optimization-for-large-language-model-LLM|Memory optimization techniques]]
