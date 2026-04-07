---
category: GPU Computing & Hardware
tags: [CUDA, kernels, GPU-compilers, optimization, performance]
created: 2026-04-07
updated: 2026-04-07
---

# GPU Programming

CUDA programming, kernel optimization, and GPU compiler development for high-performance computing and ML workloads.

## CUDA Fundamentals

### Building GPU Compiler from Scratch
- **Project**: C-like kernel language compiled to GPU machine code
- **Learning path**: Understand GPU architecture by building toolchain
- **Components**: Lexer, parser, code generation, optimization passes
- **Outcome**: Deep understanding of how CUDA/GPU compilation works

### Kernel Optimization
- **Memory access patterns**: Coalesced vs scattered reads/writes
- **Occupancy**: Balancing threads, registers, shared memory
- **Warp efficiency**: Minimize divergence within warps
- **Instruction throughput**: Use fast math, fused ops

### Advanced CUDA Topics
- **Shared memory**: Fast on-chip memory for thread cooperation
- **Streams**: Concurrent kernel execution
- **Unified memory**: Simplified memory management
- **Multi-GPU**: Scaling across multiple GPUs

## GPU Kernels Deep Dive

### Kernel Design Patterns
- Reduction operations
- Scan (prefix sum)
- Matrix multiplication (GEMM)
- Convolutions for deep learning
- Custom ops for specialized workloads

### Performance Analysis
- **Profiling tools**: NVIDIA Nsight, nvprof
- **Metrics**: Occupancy, memory throughput, arithmetic intensity
- **Bottleneck identification**: Compute vs memory bound
- **Optimization iterations**: Measure, optimize, repeat

### Kernel Libraries
- **cuBLAS**: Linear algebra operations
- **cuDNN**: Deep learning primitives
- **Thrust**: High-level GPU algorithms
- **Custom kernels**: When libraries insufficient

## Practical Projects

### Training on Neural Engine
- **Apple Neural Engine**: ML accelerator on Apple Silicon
- **Direct training**: Train models directly on specialized hardware
- **Memory considerations**: Unified memory architecture
- **Use case**: Edge ML deployment

### Apple Silicon GPU
- **Metal API**: Apple's GPU programming interface
- **Performance**: Competitive with NVIDIA for inference
- **Unified memory**: Shared between CPU and GPU
- See [[llm-inference]] for Apple Silicon inference details

## Advanced Topics

### Parallel Computing Fundamentals
- **Stanford CS149**: Parallel computing course
- **Topics**: Thread-level parallelism, memory hierarchies, synchronization
- **GPU architectures**: Understanding hardware for optimization
- **Distributed GPU**: Multi-node GPU computing

### GPU Compiler Development
- **PTX**: NVIDIA intermediate representation
- **Optimization passes**: Instruction scheduling, register allocation
- **Code generation**: Mapping high-level to low-level instructions

## Related Topics
- [[distributed-gpu-training]] - Multi-GPU training patterns
- [[gpu-hardware]] - Hardware characteristics and selection
- [[llm-training]] - Applying GPU optimization to LLM training
- [[training-optimization]] - Memory and compute optimization

## Sources
- [[2026-02-27-002-Gautam-Ramachandra-built-a-GPU-compiler-from-scratch-that-compiles-a-C-like-kern|Building GPU compiler from scratch]]
- [[2026-03-01-015-Gautam-Ramachandra-built-a-GPU-compiler-from-scratch-that-compiles-a-C-like-kern|GPU compiler from scratch]]
- [[2026-03-06-039-The-video-Kernels-Deep-Dive-by-Ben-Burtenshaw-provides-an-in-depth-exploration|Kernels deep dive]]
- [[2026-03-05-035-The-LinkedIn-post-series-by-Lorenzo-Bradanini-focuses-on-advanced-CUDA-and-GPU-p|Advanced CUDA programming series]]
- [[2026-03-03-032-This-repository-demonstrates-training-neural-networks-directly-on-Apples-Neural|Training on Apple Neural Engine]]
- [[2026-03-11-048-Stanford-CS149-Fall-2025-is-a-course-focused-on-parallel-computing-covering-t|Stanford CS149 parallel computing]]
