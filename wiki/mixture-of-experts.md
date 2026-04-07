---
category: Model Architectures
tags: [MoE, architecture, routing, training, sparse-models]
created: 2026-04-07
updated: 2026-04-07
---

# Mixture of Experts (MoE)

Sparse model architecture that activates only a subset of parameters per input, enabling larger models with similar inference cost.

## Core Concepts

### What is MoE?
- **Sparse activation**: Only some "expert" modules activated per token
- **Router**: Learned gating mechanism selects which experts to use
- **Efficiency**: Large total parameters, but small active parameters per forward pass
- **Trade-off**: More parameters with similar computational cost

### Architecture Components
- **Experts**: Multiple feed-forward networks (FFNs)
- **Router/Gate**: Determines expert selection per token
- **Top-K routing**: Activate K experts per token (often K=1 or 2)
- **Load balancing**: Ensure even distribution across experts

## Building MoE from Scratch

### Implementation Steps
1. **Dataset preparation**: WikiText or domain-specific corpus
2. **Tokenization**: Use Tiktoken or SentencePiece
3. **MoE layer design**: Expert FFNs + routing mechanism
4. **Training**: Standard language modeling objective + load balancing loss
5. **Evaluation**: Perplexity and downstream tasks

### Key Challenges
- **Load balancing**: Prevent all tokens routing to few experts
- **Training stability**: Router can be unstable early in training
- **Expert specialization**: Encouraging diverse expert behavior
- **Inference optimization**: Efficient sparse computation

## Engineering Considerations

### Training MoE Models
- **Memory**: More parameters but can fit on fewer GPUs due to sparsity
- **Throughput**: Can be lower than dense models due to routing overhead
- **Distributed training**: Expert parallelism in addition to data/tensor parallelism
- See [[llm-training]] for distributed training patterns

### Inference Optimization
- **Expert caching**: Cache frequently used experts
- **Batching**: Group tokens by expert routing for efficiency
- **Quantization**: Can quantize inactive experts aggressively
- See [[llm-inference]] for serving patterns

### Integration into Systems
- MoE systems engineering challenges
- Load balancing at serving time
- Dynamic expert loading/unloading
- See [[mlops-infrastructure]] for deployment

## Production Examples

### Notable MoE Models
- Mixtral (Mistral AI): 8x7B experts
- GPT-4 (rumored): Large-scale MoE
- Switch Transformer: Google's 1.6T parameter model
- DeepSeek MoE: Efficient MoE designs

### Use Cases
- **Large capacity**: More parameters for knowledge
- **Efficient inference**: Lower cost per token than dense equivalent
- **Domain specialization**: Experts can specialize in topics
- **Multilingual**: Experts per language

## Related Topics
- [[transformer-architecture]] - Base architecture for MoE
- [[llm-training]] - Training distributed MoE models
- [[llm-inference]] - Serving MoE efficiently
- [[training-optimization]] - Memory and compute optimization

## Sources
- [[2026-03-20-062-The-article-provides-a-step-by-step-guide-to-building-and-training-a-Mixture-of|Building and training MoE from scratch]]
- [[2026-03-04-034-The-article-discusses-the-integration-and-engineering-of-Mixture-of-Experts-MoE|MoE systems engineering]]
