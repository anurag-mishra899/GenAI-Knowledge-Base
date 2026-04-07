---
category: AI Agents & Agentic Systems
tags: [agents, harness-engineering, ReAct, architecture, Claude-Code]
created: 2026-04-07
updated: 2026-04-07
---

# Agent Architecture

Design patterns and architectural principles for building reliable, long-running AI agent systems that go beyond simple prompt engineering.

## Harness Engineering

### Core Concept
- **Beyond prompts**: The system around the model (the "harness") matters more than the model itself
- **New discipline**: Harness engineering is the architectural layer above context and prompt engineering
- **Impact**: Proper harness design yields 2-3x performance gains without changing the model
- **Focus**: Tools, memory, planning, and execution environment

### Four Key Primitives (LangChain Deep Agents)
1. **Detailed prompts**: Rich context and instructions
2. **Planning tools**: EnterPlanMode, ExitPlanMode for structured reasoning
3. **Subagents**: Delegate specialized work to focused agents
4. **Filesystems**: Persistent memory and artifact storage

### Terminal Bench 2.0 Results
- Harness optimization > model improvements for many tasks
- Claude with optimized harness outperforms larger models with poor harness
- Proves architecture matters more than model size for agentic tasks

## Design Patterns

### ReAct Pattern
- **Reasoning + Acting**: Interleave thought and action
- **Transparency**: Makes agent decision process visible
- **Debugging**: Easier to diagnose failures
- **Standard**: Widely adopted for agent implementations

### Subagent Architecture
- **Specialization**: Delegate to focused agents for specific tasks
- **Parallelization**: Run independent queries concurrently
- **Context protection**: Keep main context clean
- **When to use**: Broad exploration, research, or specialized tooling

### Progressive Disclosure
- **Context management**: Show only what agent needs now
- **Token efficiency**: Reduce unnecessary context
- **Focus**: Keep agent attention on relevant information

## Production Patterns

### Agent Harness Components
- **Tool layer**: Function calling, API access, filesystem operations
- **Memory system**: Short-term context, long-term storage
- **Planning layer**: Task decomposition and execution strategy
- **Skills**: Reusable agent capabilities (see [[claude-code]])
- **Middleware**: Hooks, permissions, sandboxing

### Autonomous Operation
- **Long-running agents**: Operate unattended for hours/days
- **Error recovery**: Graceful handling of failures
- **Checkpointing**: Save state and resume
- **Monitoring**: Track progress and detect issues

### Security & Sandboxing
- **Tool permissions**: Careful control over agent actions
- **Sandboxing**: Isolate agent execution (Docker, VMs)
- **Audit logging**: Track all agent actions
- **Rate limiting**: Prevent runaway behavior

## Real-World Implementations

### Claude Code Architecture
- Built on harness engineering principles
- Extensive tool ecosystem
- Memory management with auto memory
- Skills system for reusable capabilities
- See [[claude-code]] for detailed analysis

### OpenAI's Operator Experiment
- Building software products with agents
- Full development lifecycle automation
- Lessons on agent reliability and handoffs
- Real shipping products built by agents

### Agent Identity & Delegation
- **agent-auth**: Cryptographic identity for agents
- Secure delegation of permissions
- Trust chains for multi-agent systems
- Critical for production agent deployments

## Evaluation

### Agentic Evaluations
- Traditional benchmarks insufficient for agents
- Need to evaluate full workflows, not just single outputs
- Task completion, error recovery, resource usage
- Terminal Bench, SWE-bench for coding agents

## Related Topics
- [[agent-frameworks]] - LangChain, LangGraph implementation details
- [[agent-memory]] - Memory and context management
- [[claude-code]] - Production agent harness analysis
- [[model-context-protocol]] - Tool and resource access patterns

## Sources
- [[2026-03-16-057-The-article-discusses-the-emergence-of-harness-engineering-as-a-critical-archi|Harness engineering deep dive]]
- [[2026-03-27-077-The-article-discusses-strategies-developed-by-Anthropic-to-improve-the-effective|Anthropic agent strategies]]
- [[2026-03-27-081-The-article-discusses-strategies-developed-by-Anthropic-to-improve-the-effective|Anthropic effective agents]]
- [[2026-03-27-079-The-article-describes-OpenAIs-experiment-in-building-and-shipping-a-software-pr|OpenAI Operator experiment]]
- [[2026-03-17-058-agent-auth-provides-cryptographic-identity-and-delegation-for-AI-agents-enablin|agent-auth cryptographic identity]]
- [[2026-03-21-071-The-Agentic-Evaluations-Workshop-Deep-Dive-on-the-Future-on-Evals-for-Agents|Agentic evaluations workshop]]
- [[2026-03-20-063-NVIDIA-has-launched-the-Agent-Toolkit-an-open-platform-for-building-and-deployi|NVIDIA Agent Toolkit]]
- [[2026-03-30-090-nanoAgent-is-a-minimal-Python-implementation-of-an-AI-agent-that-uses-OpenAIs-f|nanoAgent minimal implementation]]
