---
category: RAG & Vector Search
tags: [vector-search, HNSW, indexing, algorithms, performance]
created: 2026-04-07
updated: 2026-04-07
---

# Vector Search

High-performance vector similarity search algorithms, indexing strategies, and scalability patterns for retrieval systems.

## Core Algorithms

### HNSW (Hierarchical Navigable Small World)
- **Most popular**: Best accuracy/speed tradeoff for most use cases
- **Graph-based**: Builds hierarchical graph of nearest neighbors
- **Fast queries**: Logarithmic search complexity
- **Memory**: Requires graph in memory for speed
- **Tuning parameters**: ef_construction, ef_search, M (connections per node)

### Other Algorithms
- **IVF (Inverted File Index)**: Cluster-based search, good for very large datasets
- **Product Quantization**: Compress vectors for memory efficiency
- **LSH (Locality Sensitive Hashing)**: Probabilistic approximate search
- **Flat/Exhaustive**: Exact search, baseline for accuracy

## Large-Scale Vector Search

### Scaling Strategies
- **Sharding**: Distribute vectors across multiple machines
- **Filtering**: Pre-filter by metadata before vector search
- **Quantization**: Compress vectors to reduce memory
- **Hybrid search**: Combine vector and keyword search

### Performance Optimization
- **Index parameters**: Tune for accuracy vs speed tradeoff
- **Batch queries**: Amortize overhead across multiple searches
- **GPU acceleration**: Use GPU for faster similarity computation
- **Caching**: Cache frequent queries

## Production Considerations

### Vector Databases
- **Pinecone**: Fully managed, easy to use
- **Weaviate**: Open-source, good for hybrid search
- **Chroma**: Lightweight, easy local development
- **Milvus**: High performance, scalable
- **Qdrant**: Rust-based, excellent performance

### Indexing Strategies
- **Incremental**: Add vectors one at a time (slower but flexible)
- **Batch**: Build index from scratch periodically (faster but downtime)
- **Online updates**: Support real-time additions without rebuild
- **Versioning**: Manage multiple index versions

### Quality Metrics
- **Recall@k**: Percentage of true neighbors found in top-k
- **Latency**: Query response time (p50, p95, p99)
- **Throughput**: Queries per second
- **Memory usage**: Index size in RAM

## Integration Patterns

### RAG Systems
- Embed query, search for similar documents
- Filter by metadata (date, source, type)
- Rerank results with better model
- See [[rag-systems]] for full pipeline

### Hybrid Search
- **Dense + Sparse**: Combine vector and BM25 scores
- **Weighting**: Balance semantic and keyword matching
- **Best practice**: Often outperforms pure vector search

## Practical Implementation

### HNSW Configuration
- **ef_construction**: Higher = better recall, slower build (typical: 200-400)
- **ef_search**: Higher = better recall, slower search (typical: 50-200)
- **M**: More connections = better recall, more memory (typical: 16-48)
- **Tuning**: Profile with your data and query patterns

### Common Pitfalls
- Under-provisioning memory for index
- Not tuning search parameters for use case
- Ignoring metadata filtering capabilities
- Over-optimizing for synthetic benchmarks

## Related Topics
- [[rag-systems]] - RAG pipeline integration
- [[embedding-models]] - Vector generation
- [[llm-inference]] - Using retrieved context
- [[kv-cache-management]] - Caching retrieved documents

## Sources
- [[2026-03-03-033-The-article-explains-how-to-efficiently-perform-large-scale-vector-search-using|Large-scale vector search with HNSW]]
