---
category: Tools & Infrastructure
tags: [Claude-Code, agent-harness, development-tools, skills, best-practices]
created: 2026-04-07
updated: 2026-04-07
---

# Claude Code

Agentic coding environment and production agent harness, demonstrating advanced harness engineering principles.

## Architecture Analysis

### Source Code Leak Insights
- **April 2026**: Full source code leaked, revealing architecture
- **Key learning**: Real-world harness engineering implementation
- **Structure**: Tool system, memory management, skills, hooks
- **Value**: Study for building production agent systems

### Harness Components
1. **Tool system**: Extensive built-in tools (Read, Write, Edit, Bash, Grep, Glob, etc.)
2. **Memory system**: Auto memory directory for persistent knowledge
3. **Skills**: Reusable agent capabilities (slash commands)
4. **Hooks**: Automated behaviors triggered by events
5. **Permissions**: Granular control over agent actions

## Best Practices

### Effective Usage Patterns
- **Start simple**: Use basic tools before complex workflows
- **Memory management**: Maintain topic-based memory files
- **CLAUDE.md files**: Project-specific instructions
- **Skills for repetition**: Create skills for repeated workflows
- **Progressive complexity**: Build up from simple to complex tasks

### Memory System
- **Auto memory directory**: `~/.claude/projects/<path>/memory/`
- **MEMORY.md**: Always-loaded core memories (limit 200 lines)
- **Topic files**: Detailed knowledge in separate markdown files
- **Semantic organization**: Topic-based, not chronological
- **Maintenance**: Update incorrect memories immediately

### Project Configuration
- **CLAUDE.md**: Schema, rules, and context for project
- **settings.json**: Harness configuration (model, permissions, hooks, MCP servers)
- **Hooks**: Automate workflows (e.g., commit hooks, task tracking)
- **MCP servers**: External tool integration

## Skills System

### What are Skills?
- **Reusable capabilities**: Pre-packaged agent workflows
- **Slash commands**: Invoke with `/skill-name`
- **Examples**: `/commit`, `/simplify`, `/update-config`, `/claude-api`
- **Custom skills**: Build your own for repeated tasks

### Built-in Skills
- **update-config**: Configure harness (hooks, permissions, env vars)
- **simplify**: Code review and cleanup
- **loop**: Recurring task execution
- **claude-api**: Anthropic API integration

### Building Custom Skills
- Define skill schema and prompt
- Implement as structured workflow
- Distribute via marketplace or local installation
- See skill building guide for details

## Extending Claude Code

### Structuring Extensions
- **Plugins**: Add new capabilities (MCP, LSP servers)
- **Custom tools**: Extend tool ecosystem
- **Templates**: Project scaffolding
- **Workflows**: Multi-step agent patterns

### MCP Integration
- Configure MCP servers in `settings.json`
- Multiple servers supported simultaneously
- Built-in plugins: context7, pyright-lsp, langsmith-tracing
- See [[model-context-protocol]] for MCP details

## Production Lessons

### Harness Engineering Principles
- **Tool layer** is foundation of capability
- **Memory management** enables continuity
- **Skills** reduce redundancy
- **Hooks** automate repetitive workflows
- **Permissions** provide safety guardrails

### LangSmith Tracing
- **Integration**: Trace Claude Code conversations
- **Plugin**: langsmith-tracing for automatic tracing
- **Configuration**: TRACE_TO_LANGSMITH env var
- **Value**: Debug and analyze agent behavior

## Learning Resources

### Claude Code Essentials
- Video guide covering core features
- Setup and configuration
- Common workflows
- Tips and tricks

### Documentation
- Official documentation for tool usage
- Skill building guide
- API integration patterns
- Community examples

## Related Topics
- [[agent-architecture]] - Harness engineering principles
- [[agent-frameworks]] - LangChain comparison
- [[model-context-protocol]] - MCP server integration
- [[development-tools]] - Alternative coding tools

## Sources
- [[2026-03-28-083-The-video-Claude-Code-Essentials-appears-to-focus-on-essential-concepts-and-fe|Claude Code essentials video]]
- [[2026-03-30-091-The-article-outlines-best-practices-for-using-Claude-Code-an-agentic-coding-env|Claude Code best practices]]
- [[2026-03-07-044-The-article-provides-a-comprehensive-guide-to-structuring-and-extending-Claude-C|Structuring Claude Code extensions]]
- [[2026-04-01-098-The-video-discusses-the-leak-of-the-entire-source-code-for-Claude-Code-highligh|Source code leak analysis]]
- [[2026-04-06-100-The-post-discusses-the-recent-leak-of-Claude-Codes-source-code-highlighting-th|Claude Code source code leak discussion]]
- [[2026-04-02-099-This-guide-explains-how-to-automatically-trace-and-send-conversations-from-the-C|LangSmith tracing integration]]
