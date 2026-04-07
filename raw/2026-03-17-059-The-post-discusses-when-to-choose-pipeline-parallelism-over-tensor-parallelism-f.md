---
source: https://www.linkedin.com/posts/nagraj-desai_llm-machinelearning-distributedsystems-share-7439388622132359168-2MzJ?utm_source=share&utm_medium=member_ios&rcm=ACoAABjhTGgBfcORudLuR1yY-QnmR8xfIw2dgSs
date: 2026-03-17
type: LinkedIn Article/Post
sender: Anurag Mishra
topics: pipeline parallelism, tensor parallelism, distributed inference, large language models, GPU interconnect, NVLink, PCIe, InfiniBand, hybrid parallelism, model serving, ML infrastructure
extracted: true
---

# The post discusses when to choose pipeline parallelism over tensor parallelism f

## Source Information
- **URL**: https://www.linkedin.com/posts/nagraj-desai_llm-machinelearning-distributedsystems-share-7439388622132359168-2MzJ?utm_source=share&utm_medium=member_ios&rcm=ACoAABjhTGgBfcORudLuR1yY-QnmR8xfIw2dgSs
- **Date Shared**: 2026-03-17
- **Content Type**: LinkedIn Article/Post
- **Domain**: www.linkedin.com

## Summary
The post discusses when to choose pipeline parallelism over tensor parallelism for running large language models (LLMs) like 70B parameter models, emphasizing that the choice depends on GPU interconnect speed and deployment architecture. Pipeline parallelism is preferred across multiple nodes with slower interconnects, while tensor parallelism suits single-node setups with fast links like NVLink; in practice, a hybrid approach is often used to balance throughput and latency.

## Key Topics
pipeline parallelism, tensor parallelism, distributed inference, large language models, GPU interconnect, NVLink, PCIe, InfiniBand, hybrid parallelism, model serving, ML infrastructure

## Notes
- Original source shared by Anurag Mishra
- Extracted: 2026-03-17
- Status: Successfully extracted

---
*This is a raw source file. Do not edit manually. Maintained by AI.*
