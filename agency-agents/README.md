# Agency Agents

A collection of Claude Code sub-agents for specialized development tasks.

## Available Agents

| Agent | Description |
|-------|-------------|
| `frontend-developer` | React, TypeScript, CSS, UI components |
| `backend-developer` | REST APIs, databases, authentication |
| `devops-engineer` | CI/CD, Kubernetes, Terraform, cloud |
| `security-auditor` | Vulnerability review, OWASP, hardening |
| `data-engineer` | SQL, ETL pipelines, data modeling |
| `code-reviewer` | PR reviews, code quality, best practices |

## Installation

```bash
cp -r agency-agents/* ~/.claude/agents/
```

## Usage

Activate any agent in your Claude Code session:

```
Hey Claude, activate Frontend Developer mode and help me build a React component
```

Or reference them directly:

```
Use the security-auditor agent to review this authentication code
```

## Adding New Agents

Create a new `.md` file in `agency-agents/` with the following frontmatter:

```markdown
---
name: agent-name
description: When to use this agent (Claude reads this to decide when to invoke it)
---

Your agent's system prompt here...
```
