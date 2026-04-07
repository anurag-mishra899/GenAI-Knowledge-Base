---
source: https://krish-mahajan.github.io/blog/streaming-architecture/
date: 2026-02-27
type: Web Article
sender: Anurag Mishra
topics: Vision-language model training, MosaicML Streaming (MDS), S3 data streaming, shard caching, multimodal data, distributed training, GPU utilization, sample-level checkpointing, decoupled pipelines, large-scale ML infrastructure
extracted: true
---

# The article details a production-scale architecture for training a 7B vision-lan

## Source Information
- **URL**: https://krish-mahajan.github.io/blog/streaming-architecture/
- **Date Shared**: 2026-02-27
- **Content Type**: Web Article
- **Domain**: krish-mahajan.github.io

## Summary
The article details a production-scale architecture for training a 7B vision-language model on 20+ TB of multimodal data using 160 GPUs, leveraging MosaicML Streaming (MDS) to efficiently stream and cache data from S3 without downloading the full dataset. It explains how MDS transforms high-latency cloud storage access into high-throughput, deterministic data delivery, and describes the use of decoupled pipelines for tokenization, training, and validation to ensure operational resilience and fault tolerance.

## Key Topics
Vision-language model training, MosaicML Streaming (MDS), S3 data streaming, shard caching, multimodal data, distributed training, GPU utilization, sample-level checkpointing, decoupled pipelines, large-scale ML infrastructure

## Notes
- Original source shared by Anurag Mishra
- Extracted: 2026-02-27
- Status: Successfully extracted

---
*This is a raw source file. Do not edit manually. Maintained by AI.*
