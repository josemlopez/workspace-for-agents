# workspace-for-agents

Create multi-agent AI teams using directory conventions and tmux sessions.

## What is this

`workspace_agents` turns a directory tree into a running tmux session where each pane is an AI coding agent (Claude Code, Codex, or a custom command). You define your team structure as folders, and the script builds the tmux layout automatically.

```
working_agents/
  01_Reviewer/           → tmux tab
    01_Security/         → tmux pane with Claude Code
    02_CodeQuality/      → tmux pane with Claude Code
    03_CodexAuditor/     → tmux pane with Codex
  02_Developer/          → tmux tab
    01_Critic/           → pane
    02_Implementation/   → pane
  03_Operator/           → tmux tab
    01_Deploy/           → pane
    02_Tools/            → pane with lazygit
  ...
```

## Quick start

```bash
# Clone
git clone https://github.com/josemlopez/workspace-for-agents.git
cd workspace-for-agents

# Symlink the binary
ln -sf "$(pwd)/bin/workspace_agents" ~/.local/bin/workspace_agents

# Create a workspace in your project
cd /path/to/your/project
workspace_agents create    # scaffolds working_agents/ from template
workspace_agents open      # builds tmux session and attaches
```

## Commands

| Command | What it does |
|---------|-------------|
| `workspace_agents` | Open or attach (default) |
| `workspace_agents create` | Scaffold `working_agents/` from template |
| `workspace_agents open` | Build tmux session from directory tree |
| `workspace_agents status` | Show all agents and their state |
| `workspace_agents save` | Save live session IDs to config.yaml |
| `workspace_agents reload` | Diff directory vs tmux, apply changes |
| `workspace_agents recover` | Kill + rebuild with --resume |
| `workspace_agents help` | Show help |

## Directory convention

| Level | Maps to | Example |
|-------|---------|---------|
| Level 1 | tmux **tab** | `01_Reviewer/` |
| Level 2 | tmux **pane** (column) | `01_Security/` |
| Level 3 | tmux **row** (vertical split) | `01_Staging/`, `02_Production/` |

Numeric prefixes control ordering and are stripped from display names.

## Agent configuration

Each agent pane has a `config.yaml`:

```yaml
type: claude          # claude | codex | cmd
flags: ""             # CLI flags for claude
session_id: ""        # auto-managed by save/recover
model: ""             # model for codex (e.g. o3)
cmd: ""               # command for cmd type (e.g. lazygit)
```

## CLAUDE.md inheritance

Claude Code inherits CLAUDE.md files from the agent's directory up to the git root:

```
working_agents/CLAUDE.md              → shared by ALL agents
working_agents/01_Persona/CLAUDE.md   → shared by all roles in this tab
working_agents/01_Persona/01_Role/CLAUDE.md → this role only
```

This layered system lets you put team-wide rules at the top and role-specific instructions at the bottom.

## Integration with comms

This tool creates the team. [comms-for-agents](https://github.com/josemlopez/comms-for-agents) lets them communicate.

1. `workspace_agents create` → scaffold the team
2. `workspace_agents open` → start the tmux session
3. Install the comms skill from comms-for-agents
4. Agents can now send messages, close tasks, and coordinate

## Running this for real

The directory convention and the tmux layout are the easy half. These are the
things that only show up after months of a team running every day, and they are
the reason the conventions look the way they do.

**Continuity is the whole problem.** An agent that forgets is a demo. Each
agent's directory is its home, so give it a `STATE.md` it rewrites at every
checkpoint and a `journal/` it appends to on every wake, and make reading them
the first thing it does. Capability was never the hard part; a memory you can
audit and roll back is.

**A pane is not a heartbeat.** An agent only works while something wakes it. A
workspace with no scheduled tick is a chat window with extra steps, so decide
early who wakes each agent and how often, and write it down next to the agent
rather than in your head.

**Never hand-edit a live `config.yaml`.** Use `workspace_agents save`. The
session holds ids the file does not know about yet, and editing underneath a
running session is how you lose a resume.

**A message can be read and still look unread.** If your agents talk to each
other, they need an acknowledgement path, not just a delivery path. Otherwise
queues fill with things that were already handled, and a queue nobody trusts is
a queue nobody reads.

**One human gate on anything that leaves the box.** Agents can write freely
inside their own tree. Anything outbound, a published page, an email, a commit
to someone else's repo, waits for a person. The gate is what makes the rest of
the freedom affordable.

**The status line is the interface.** One sentence per agent of what it is doing
right now, written by the agent itself, makes a team of a dozen readable at a
glance. Without it you are reading logs to answer "is anything happening".

## Branches

| Branch | Description |
|--------|-------------|
| `main` | Generic workspace tool + seed template |
| `generalization` | Generic persona/role names (Reviewer, Developer, Operator, etc.) |
| `legacy` | Named personas (Threepio, Spock, Scotty, Alfred, Picard) with full personality anchors |

## Requirements

- Python 3.10+
- PyYAML (`pip install pyyaml`)
- tmux
- Claude Code and/or Codex CLI

## Documentation

- [specs.md](specs.md) — Full specification (directory convention, commands, config format, pane mapping)
- [skill/SKILL.md](skill/SKILL.md) — Claude Code skill for workspace management
