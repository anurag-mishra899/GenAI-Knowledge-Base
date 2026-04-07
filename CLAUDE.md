# Knowledge Base Schema

## What This Is
A personal knowledge base focused on GenAI, LLMs, AI Agents, and ML Infrastructure. This captures articles, tutorials, research papers, and technical content shared via WhatsApp from February to April 2026.

## How It's Organized
- `raw/` contains unprocessed source material from URLs. **Never modify these files.**
- `wiki/` contains the organized wiki. **AI maintains this entirely.**
- `outputs/` contains generated reports, answers, and analyses.

## Wiki Rules
1. Every topic gets its own `.md` file in `wiki/`
2. Every wiki file starts with a one-paragraph summary
3. Link related topics to each other using `[[topic-name]]` format (Obsidian-compatible)
4. Maintain an `INDEX.md` in `wiki/` that lists every topic with a one-line description
5. When new raw sources are added, update the relevant wiki articles
6. Use YAML frontmatter with tags for easy filtering
7. Include source references at the bottom of each article

## Topic Categories
The knowledge base is organized into these main categories:

### 1. LLM Training & Fine-tuning
- Model training techniques (FSDP, distributed training)
- Fine-tuning methods (LoRA, PEFT, DPO, GRPO, RLHF)
- Training optimizations and best practices

### 2. LLM Inference & Serving
- Inference engines (vLLM, SGLang)
- Optimization techniques (KV cache, PagedAttention, RadixAttention)
- Production deployment and scaling

### 3. AI Agents & Agentic Systems
- Agent architectures (ReAct, harness engineering)
- Agent development frameworks (LangChain, LangGraph)
- Memory systems and context management
- Model Context Protocol (MCP)

### 4. GPU Computing & Hardware
- CUDA programming and kernel optimization
- GPU architectures and compilers
- Distributed GPU training
- Hardware efficiency

### 5. RAG & Vector Search
- Vector databases and search algorithms (HNSW)
- RAG pipeline design
- Graph RAG and knowledge graphs
- Embedding models

### 6. Model Architectures
- Transformers and attention mechanisms
- Mixture of Experts (MoE)
- State Space Models (Mamba)
- Vision-language models

### 7. Tools & Infrastructure
- Development tools (Claude Code, Cursor, Obsidian)
- MLOps and LLMOps
- Cloud infrastructure (AWS, Azure)
- Monitoring and observability

### 8. Research & Learning
- Interview preparation
- LeetCode patterns
- Academic papers and courses
- Building projects from scratch

## Content Processing Guidelines

### When Adding New Content
1. Save raw content to `raw/` with descriptive filename: `YYYY-MM-DD-source-title.md`
2. Extract key information: main topic, technologies, key insights
3. Identify which wiki article(s) should be updated
4. Add source reference with date and URL
5. Update cross-links if new relationships are discovered

### When Creating Wiki Articles
1. **Title**: Clear, specific topic name
2. **Frontmatter**: Include tags, category, date created/updated
3. **Summary**: One paragraph explaining what this topic covers
4. **Main Content**: Organized into logical sections
5. **Key Concepts**: Bullet points of essential ideas
6. **Sources**: List of raw sources that informed this article
7. **Related Topics**: Links to related wiki articles

### Quality Standards
- Summaries should be 2-3 sentences, not verbose
- Focus on practical insights and technical details
- Avoid marketing language or hype
- Link to source material for verification
- Update articles when contradictions are found
- Mark uncertain or conflicting information clearly

## My Interests
This knowledge base focuses on:
1. **Production AI Systems** - Real-world deployment, scaling, and optimization
2. **Hands-on Implementation** - Code, tutorials, and building from scratch
3. **Performance & Efficiency** - GPU optimization, inference speed, memory efficiency
4. **Agent Engineering** - Building reliable, long-running AI agents
5. **Infrastructure & Operations** - MLOps, LLMOps, deployment patterns

## Maintenance
- Run health checks monthly to find contradictions and gaps
- Keep INDEX.md updated as new articles are added
- Archive outdated content rather than deleting it
- Track which raw sources have been processed
- Note when information needs verification or update

## Usage Patterns
This knowledge base is designed for:
- Quick reference when building systems
- Deep dives into specific topics
- Interview preparation
- Finding related concepts and connections
- Tracking evolving best practices in AI/ML

## Attribution
All content is sourced from shared articles, papers, and tutorials. Original authors are credited in source references.
