---
category: AI Agents & Agentic Systems
tags: [LangChain, LangGraph, frameworks, orchestration, state-management]
created: 2026-04-07
updated: 2026-04-07
---

# Agent Frameworks

Frameworks and tools for building, orchestrating, and deploying AI agent systems at scale.

## LangChain

### Core Features
- **Agent harness**: Integrated capabilities for long-running agents
- **Planning tools**: EnterPlanMode, ExitPlanMode for structured reasoning
- **Virtual filesystem**: Persistent storage for agent artifacts
- **Subagents**: Task delegation to specialized agents
- **Context management**: Token-efficient context handling
- **Code execution**: Sandboxed environments for running code
- **Human-in-the-loop**: Controls for agent oversight
- **Skills**: Reusable agent capabilities
- **Memory**: Persistent memory across sessions

### Deep Agents SDK
- Codifies four key primitives: detailed prompts, planning tools, subagents, filesystems
- Production-ready harness for agent development
- Significant performance gains from proper harness design
- See [[agent-architecture]] for harness engineering principles

## LangGraph

### What is LangGraph?
- **Python framework**: Orchestration for complex agentic systems
- **Graph-based**: Workflows as state machines with nodes and edges
- **State management**: Explicit state tracking and updates
- **Open-source**: Flexible, extensible architecture
- **LangChain integration**: Works with LangChain but independent

### Key Capabilities
- **State and memory management**: Structured memory schemas
- **UX features**: Human-in-the-loop, streaming workflows
- **Parallelization**: Run independent operations concurrently
- **Sub-graphs**: Hierarchical agent composition
- **Map-reduce**: Parallel processing patterns
- **Long-term memory**: Persistent agent knowledge
- **LangSmith deployment**: Production deployment via LangSmith

### vs Other Frameworks
- More flexible than rigid agent frameworks
- Graph-based vs sequential orchestration
- Explicit state management
- Better for complex, multi-step workflows

## LangSmith

### Deployment Platform
- Deploy LangGraph agents to production
- Monitoring and observability
- Tracing agent behavior
- Integration with Claude Code (see [[claude-code]])

### Development Tools
- Debug agent execution
- Trace tool calls and state changes
- Compare agent runs
- Dataset-based evaluation

## Slate Framework

### Alternative Approach
- Open-source framework for agentic systems
- Different design philosophy from LangChain
- Worth exploring for specific use cases

## Related Topics
- [[agent-architecture]] - Agent design patterns and harness engineering
- [[agent-memory]] - Memory system implementation
- [[model-context-protocol]] - Tool and resource access
- [[claude-code]] - Alternative agent harness

## Sources
- [[2026-03-27-078-The-LangChain-agent-harness-provides-a-set-of-integrated-capabilities-to-support|LangChain agent harness features]]
- [[2026-03-13-052-The-article-introduces-the-LangGraph-course-which-teaches-how-to-use-LangGraph|LangGraph course introduction]]
- [[2026-03-13-053-The-article-from-Random-Labs-introduces-Slate-a-new-open-source-framework-desig|Slate framework introduction]]
