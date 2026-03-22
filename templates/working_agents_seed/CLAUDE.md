# Agent Workspace

This is a multi-agent development workspace. Multiple AI agents work in parallel on the same project, each with a specialized role.

## The Team

| Tab | Persona | Roles |
|-----|---------|-------|
| 01_Reviewer | **Reviewer** | Security, CodeQuality, CodexAuditor |
| 02_Developer | **Developer** | Critic, Implementation, CodexDev |
| 03_Operator | **Operator** | LocalTest, Deploy, Tools |
| 04_Infrastructure | **Infrastructure** | Workspace, CodexPM |
| 05_Coordinator | **Coordinator** | Manager, Planner, Communication |
| 06_Inbox | **Inbox** | Dashboard (comms-tui) |

## Communication

Agents communicate via `comms` — a CLI tool that manages structured YAML messages.

```bash
comms send --to Persona/Role --subject "..." --body "..." --milestone ID
comms done --id MSG_ID --result done --note "..."
comms inbox
```

Every task received must be closed with `comms done` AND a reply via `comms send`.

## Rules

- The Coordinator is the central node. All task assignment flows through Coordinator/Manager.
- No agent skips to another without going through the Coordinator.
- Every delivered task must end in an explicit closure: `done` or `cant_do`.
- Documentation is code — every doc generated during a task must be committed with the code.
