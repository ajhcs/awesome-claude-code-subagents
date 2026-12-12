# Claude Code subagent catalog

Keep agents under the applicable `categories/` folder. Use YAML frontmatter with `name`, a routing `description` and comma-separated `tools`. Describe the role, its communication protocol and development workflow.

- Reviewers use `Read, Grep, Glob`. Researchers also use `WebFetch, WebSearch`.
- Developers use `Read, Write, Edit, Bash, Glob, Grep`. Documentation uses the same set without Bash and adds web fetch and search.

Add the agent file, an alphabetical `- [**agent-name**](path/to/agent.md) - Brief description` in the root README, and a description and Quick Selection Guide row in the category README. Project agents in `.claude/agents/` take precedence over matching `~/.claude/agents/` entries.
