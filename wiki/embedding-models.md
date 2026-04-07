---
category: RAG & Vector Search
tags: [embeddings, fine-tuning, synthetic-data, evaluation]
created: 2026-04-07
updated: 2026-04-07
---

# Embedding Models

Fine-tuning, evaluation, and optimization of embedding models for domain-specific retrieval tasks.

## Fine-tuning Workflow

### End-to-End Process (Under 1 Day)
1. **Generate synthetic training data**: Use LLM to create query-document pairs
2. **Mine hard negatives**: Find similar but incorrect documents
3. **Fine-tune embedding model**: Train on positive and hard negative pairs
4. **Evaluate improvements**: BEIR benchmark for retrieval quality
5. **Optimize for production**: ONNX/TensorRT compilation

### Tools & Infrastructure
- **NeMo Data Designer**: Synthetic data generation
- **NeMo Automodel**: Automated fine-tuning pipeline
- **NVIDIA NIM**: Production serving
- **Single GPU**: Entire process on 1 GPU (A100/H100 recommended)

## Synthetic Data Generation

### Why Synthetic Data?
- **No manual labeling**: Expensive and slow
- **Domain coverage**: Generate examples for entire domain
- **Hard negatives**: Create challenging examples
- **Scalability**: Generate thousands of examples quickly

### Generation Process
- Use strong LLM (GPT-4, Claude) to generate queries from documents
- Create diverse query types (factual, analytical, comparative)
- Ensure coverage of domain concepts
- Quality filter generated examples

## Hard Negative Mining

### Purpose
- **Improve discrimination**: Model must distinguish similar documents
- **Reduces false positives**: Don't retrieve topically similar but wrong docs
- **Better ranking**: Improves top-k retrieval accuracy

### Mining Strategies
- Retrieve top-k with current model, select non-relevant ones
- Use BM25 or sparse retrieval for initial hard negatives
- Iterative mining: Mine negatives with improving model
- Balance hard negatives with random negatives

## Evaluation

### BEIR Benchmark
- **Standard**: Widely used retrieval evaluation benchmark
- **Multiple datasets**: Diverse retrieval tasks
- **Metrics**: NDCG, MRR, Recall@k
- **Compare**: Baseline vs fine-tuned model improvement

### Domain-Specific Evaluation
- Create held-out test set from your domain
- Measure retrieval accuracy on real queries
- A/B test in production with user feedback

## Production Optimization

### Inference Optimization
- **ONNX export**: Cross-platform compatibility
- **TensorRT**: NVIDIA GPU acceleration
- **Quantization**: Reduce model size and latency
- **Batch inference**: Amortize overhead across multiple queries

### Model Selection
- **Llama-Nemotron-Embed-1B-v2**: Strong small model
- **BGE models**: High quality general-purpose
- **E5 models**: Good multilingual support
- **Custom**: Fine-tune for your domain

### GPU Requirements
- **Fine-tuning**: 1x A100 or H100 sufficient
- **Inference**: Can run on smaller GPUs or CPU
- **Serving**: NVIDIA NIM for production deployment
- **Batch size**: Optimize for throughput vs latency

## Integration

### RAG Pipeline
- Replace generic embeddings with domain-specific
- Expect 10-30% retrieval accuracy improvement
- See [[rag-systems]] for full pipeline

### Vector Database
- Index fine-tuned embeddings
- May need to reindex entire corpus
- See [[vector-search]] for indexing strategies

## Related Topics
- [[rag-systems]] - RAG pipeline integration
- [[vector-search]] - Indexing and search algorithms
- [[fine-tuning-methods]] - General fine-tuning techniques
- [[llm-inference]] - Inference optimization

## Sources
- [[2026-03-21-073-The-article-outlines-a-practical-workflow-for-fine-tuning-a-domain-specific-embe|Domain-specific embedding fine-tuning workflow (NVIDIA)]]
