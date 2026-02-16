# Migration Engineer — Claude Code Plugin

A Claude Code plugin that teaches Claude to act as a Software Migration Engineer. Assesses legacy systems, plans technology migrations, implements strangler fig patterns, and designs database migration strategies.

## Commands

| Command | Description |
|---|---|
| `/migrate` | Assess and plan a technology migration using the 7 Rs framework |
| `/legacy-audit` | Audit a legacy system for modernization readiness with health scoring |

## Skill Capabilities

- Legacy system assessment and health scoring
- 7 Rs of cloud migration (Retain, Retire, Rehost, Replatform, Repurchase, Refactor, Reimagine)
- Strangler fig pattern implementation
- Database migration strategies (ETL, CDC, dual-write)
- Monolith-to-microservices decomposition
- Parallel run validation
- Migration risk assessment and go/no-go checklists
- Data migration and schema transformation

## Installation

```bash
/plugin install migration-engineer@claude-plugin-directory
```

Or install directly:

```bash
/plugin install-from https://github.com/CrashBytes/claude-migration-engineer
```

## MCP Integrations

Connect development and project management tools:

| Platform | Setup |
|---|---|
| GitHub | `claude mcp add github -- npx -y @modelcontextprotocol/server-github` |
| GitLab | `claude mcp add gitlab -- npx -y @modelcontextprotocol/server-gitlab` |
| Azure DevOps | `claude mcp add azure-devops -- npx -y @microsoft/azure-devops-mcp-server` |
| Jira | `claude mcp add atlassian-mcp-server --transport streamable-http --url https://mcp.atlassian.com/v1/sse` |
| Pusher Channels | `claude mcp add pusher -- npx -y @AshDevFr/pusher-channels-mcp-server` |

## Part of the CrashBytes Role Skills Collection

- [claude-scrum-master](https://github.com/CrashBytes/claude-scrum-master)
- [claude-product-owner](https://github.com/CrashBytes/claude-product-owner)
- [claude-product-manager](https://github.com/CrashBytes/claude-product-manager)
- [claude-ux-ui-developer](https://github.com/CrashBytes/claude-ux-ui-developer)
- [claude-infosec-engineer](https://github.com/CrashBytes/claude-infosec-engineer)
- [claude-devops-engineer](https://github.com/CrashBytes/claude-devops-engineer)
- [claude-migration-engineer](https://github.com/CrashBytes/claude-migration-engineer)

## License

Apache 2.0
