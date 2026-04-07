---
source: https://krish-mahajan.github.io/blog/streaming-architecture/
date: 2026-03-01
type: Web Article
sender: Anurag Mishra
topics: vision-language model training, MosaicML Streaming (MDS), data streaming, shard caching, cloud object storage, S3, GPU utilization, distributed training, sample-level checkpointing, multimodal data, large-scale ML infrastructure
extracted: true
---

# The article details a production-scale architecture for training a 7B vision-lan

## Source Information
- **URL**: https://krish-mahajan.github.io/blog/streaming-architecture/
- **Date Shared**: 2026-03-01
- **Content Type**: Web Article
- **Domain**: krish-mahajan.github.io

## Summary
The article details a production-scale architecture for training a 7B vision-language model on 20+ TB of multimodal data using 160 GPUs, leveraging MosaicML Streaming (MDS) to efficiently stream and cache data from cloud storage without downloading the entire dataset. It explains how MDS overcomes the limitations of naive data loading by using shard-based caching, prefetching, and a global index for fault-tolerant, high-throughput training across decoupled pipelines.

## Key Topics
vision-language model training, MosaicML Streaming (MDS), data streaming, shard caching, cloud object storage, S3, GPU utilization, distributed training, sample-level checkpointing, multimodal data, large-scale ML infrastructure

## Notes
- Original source shared by Anurag Mishra
- Extracted: 2026-03-01
- Status: Successfully extracted

---
*This is a raw source file. Do not edit manually. Maintained by AI.*
