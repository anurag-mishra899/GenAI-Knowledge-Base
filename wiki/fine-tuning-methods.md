---
category: LLM Training & Fine-tuning
tags: [GRPO, RLHF, DPO, LoRA, PEFT, reinforcement-learning]
created: 2026-04-07
updated: 2026-04-07
---

# Fine-tuning Methods

Modern techniques for adapting pre-trained language models to specific tasks, domains, or behaviors through efficient training strategies.

## Reinforcement Learning Methods

### GRPO (Guided Reward Policy Optimization)
- **Pure RL approach**: Uses verifiable rewards (e.g., math problem correctness) without supervised data
- **Key insight**: Extensive ablation studies reveal critical hyperparameter choices
- **Performance**: Significant accuracy improvements on math reasoning tasks (Qwen 2.5-Math-1.5B)
- **Resource efficiency**: Can run on single NVIDIA RTX 4090 with proper optimization
- **Implementation**: From-scratch implementation with Modal, PyTorch, vLLM integration
- **Tooling**: Weights & Biases for experiment tracking, Hugging Face for model sharing

### RLHF (Reinforcement Learning from Human Feedback)
- Standard approach for alignment and preference learning
- Requires reward model training from human preferences
- More complex pipeline than pure RL approaches

### DPO (Direct Preference Optimization)
- Simplified alternative to RLHF
- Directly optimizes for preferences without explicit reward model
- See [[training-optimization]] for memory-efficient implementations

## Parameter-Efficient Methods

### LoRA (Low-Rank Adaptation)
- Train small adapter matrices instead of full model
- Dramatically reduces memory and compute requirements
- Popular for domain adaptation and instruction tuning

### PEFT (Parameter-Efficient Fine-Tuning)
- Umbrella term for various efficient fine-tuning techniques
- Includes LoRA, prefix tuning, adapter layers
- Critical for fine-tuning very large models

### Full RL on Consumer Hardware
- **Unsloth implementation**: Enables full reinforcement learning on single GPU
- Can now run complete RL training without distributed setup
- Makes experimentation more accessible

## Post-Training Techniques

### Alignment and Safety
- Techniques for aligning model behavior with desired outcomes
- Safety constraints and guardrails
- See dedicated post-training optimization resources

## Practical Considerations

### Ablation Studies
- Testing design choices systematically
- Understanding hyperparameter sensitivity
- Critical for reproducing results and understanding what matters

### Training Infrastructure
- Modal for on-demand GPU access
- vLLM for efficient inference during RL rollouts
- Experiment tracking with W&B

### Model Selection
- Smaller models (1.5B) can achieve strong results with RL
- Focus on verifiable domains (math, code) for pure RL
- Choose base model with good reasoning capabilities

## Related Topics
- [[llm-training]] - Base distributed training techniques
- [[training-optimization]] - Memory and performance optimization
- [[llm-inference]] - Inference optimization for RL rollouts
- [[agent-architecture]] - Using fine-tuned models in agents

## Sources
- [[2026-02-27-006-Aayush-Garg-details-his-implementation-of-GRPO-Guided-Reward-Policy-Optimizatio|GRPO implementation and ablation studies]]
- [[2026-02-27-003-Aayush-Garg-details-his-implementation-of-GRPO-Guided-Reinforcement-Policy-Opti|GRPO implementation]]
- [[2026-02-27-005-Aayush-Garg-describes-implementing-GRPO-Generalized-Reinforcement-Policy-Optimi|GRPO implementation details]]
- [[2026-03-01-016-Aayush-Garg-details-his-implementation-of-GRPO-Guided-Reward-Policy-Optimizatio|GRPO from scratch]]
- [[2026-03-03-031-Paolo-Perrone-highlights-Unsloths-new-implementation-that-enables-full-reinforc|Unsloth full RL on single GPU]]
- [[2026-03-07-043-This-presentation-introduces-post-training-techniques-for-optimizing-large-langu|Post-training techniques overview]]
