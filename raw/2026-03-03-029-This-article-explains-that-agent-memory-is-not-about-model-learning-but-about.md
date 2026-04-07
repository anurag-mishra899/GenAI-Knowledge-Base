---
source: https://theagentstack.substack.com/p/openclaw-architecture-part-3-memory
date: 2026-03-03
type: Web Article
sender: Anurag Mishra
topics: agent memory, state ownership, rehydration, OpenClaw, session vs memory, durable storage, memory flush, compaction, hybrid search, vector similarity, BM25, memory index, invariants, context management
extracted: true
---

# This article explains that agent "memory" is not about model learning, but about

## Source Information
- **URL**: https://theagentstack.substack.com/p/openclaw-architecture-part-3-memory
- **Date Shared**: 2026-03-03
- **Content Type**: Web Article
- **Domain**: theagentstack.substack.com

## Summary
This article explains that agent "memory" is not about model learning, but about managing state ownership and rehydration—ensuring important information is durably stored, properly owned, and selectively re-injected into the agent's context. It details how OpenClaw separates session (hot) and memory (durable) stores, enforces invariants like "flush before discard," and uses tool-shaped APIs for targeted memory retrieval, emphasizing that robust memory systems rely on ownership models and explicit rehydration mechanisms rather than model recall alone.

## Key Topics
agent memory, state ownership, rehydration, OpenClaw, session vs memory, durable storage, memory flush, compaction, hybrid search, vector similarity, BM25, memory index, invariants, context management

## Notes
- Original source shared by Anurag Mishra
- Extracted: 2026-03-03
- Status: Successfully extracted

---
*This is a raw source file. Do not edit manually. Maintained by AI.*
