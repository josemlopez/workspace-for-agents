# workspace-for-agents

Create multi-agent AI teams using directory conventions and tmux sessions.

## What is this

`workspace_agents` is a Python script that turns a directory structure into a running tmux session with AI coding agents. Each directory becomes a tab, each subdirectory becomes a pane, and each pane runs an agent (Claude Code, Codex, or a custom command).

## Directory convention

```
working_agents/
  01_Lead/                   → tmux Tab "Lead"
    CLAUDE.md                → Persona identity for all agents in this tab
    01_Manager/              → tmux Pane (column 1)
      config.yaml            → type: claude, flags, session_id
      CLAUDE.md              → Role-specific instructions
    02_Planner/              → tmux Pane (column 2)
      config.yaml            → type: codex, model: o3
  02_Developer/              → tmux Tab "Developer"
    CLAUDE.md
    01_Implementation/       → Pane
      config.yaml
    02_Review/               → Pane
      config.yaml
  03_Ops/                    → tmux Tab "Ops"
    CLAUDE.md
    01_Deploy/               → Pane
      01_Staging/            → Row (vertical split, top)
        config.yaml
      02_Production/         → Row (vertical split, bottom)
        config.yaml
    02_Tools/                → Pane
      config.yaml            → type: cmd, cmd: lazygit
```

**Convention:**
- Level 1: folders = **Tabs** (sorted by name → tab order left to right)
- Level 2: folders = **Panes** (columns, sorted → left to right)
- Level 3: folders = **Rows** (vertical split within a column)

Numeric prefixes (`01_`, `02_`) control ordering and are stripped from display names.

## Agent config.yaml

```yaml
type: claude          # claude | codex | cmd
flags: ""             # extra CLI flags for claude
session_id: ""        # managed by save/recover (UUID)
model: ""             # for codex: model name (e.g. o3)
cmd: ""               # for cmd: shell command (e.g. lazygit)
```

## Commands

```bash
workspace_agents              # Scan + open (or attach if running)
workspace_agents open         # Scan directory tree → build tmux session
workspace_agents create       # Create default working_agents tree from template
workspace_agents save         # Save live session IDs to config.yaml
workspace_agents reload       # Re-scan tree, diff vs live, apply changes
workspace_agents recover      # Kill + rebuild from config.yamls (--resume)
workspace_agents status       # Show all agents and their state
workspace_agents help         # Show help
```

## How it relates to comms-for-agents

`workspace-for-agents` creates the team. `comms-for-agents` lets them talk.

1. Run `workspace_agents create` to scaffold the directory tree
2. Run `workspace_agents open` to start the tmux session with agents
3. Install the comms skill from [comms-for-agents](https://github.com/josemlopez/comms-for-agents)
4. Agents can now communicate via `comms send`, `comms done`, etc.

## Installation

```bash
# Clone
git clone https://github.com/josemlopez/workspace-for-agents.git

# Symlink the binary
ln -sf $(pwd)/workspace-for-agents/bin/workspace_agents ~/.local/bin/workspace_agents

# Create a workspace in your project
cd /path/to/your/project
workspace_agents create
workspace_agents open
```

## Requirements

- Python 3.10+
- PyYAML (`pip install pyyaml`)
- tmux
- Claude Code and/or Codex CLI (for the agents themselves)
