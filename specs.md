# workspace-for-agents — Specification

## What is this

`workspace_agents` is a Python script that turns a directory convention into a running tmux session with AI coding agents. Each directory level maps to a tmux concept: tabs, panes, and vertical splits.

## Directory convention

```
working_agents/
  CLAUDE.md                    Shared context for ALL agents (project overview, team rules)
  config.yamls                 Workspace config (tmux_session name)

  01_Persona/                  Level 1 → tmux TAB
    CLAUDE.md                  Persona identity (inherited by all roles in this tab)
    config.yaml                Optional tab-level config (tab_name override)

    01_Role/                   Level 2 → tmux PANE (column)
      CLAUDE.md                Role-specific instructions
      config.yaml              Agent config (type, flags, session_id)

    02_SplitRole/              Level 2 with Level 3 → tmux PANE with vertical splits
      01_SubRole/              Level 3 → ROW (vertical split, top)
        CLAUDE.md
        config.yaml
      02_SubRole/              Level 3 → ROW (vertical split, bottom)
        config.yaml
```

**Rules:**
- Numeric prefixes (`01_`, `02_`) control ordering and are stripped from display names
- Level 1 directories become tmux tabs (left to right)
- Level 2 directories become panes (columns, left to right)
- Level 3 directories become vertical splits within a pane
- Hidden directories (starting with `.`) are ignored
- The `.comms/` directory is reserved for the comms messaging system

## Agent config.yaml

Each agent pane requires a `config.yaml`:

```yaml
type: claude          # claude | codex | cmd
flags: ""             # extra CLI flags (for claude type)
session_id: ""        # managed by save/recover — UUID of live session
model: ""             # for codex: model name (e.g. o3)
cmd: ""               # for cmd: shell command to run (e.g. lazygit)
```

**Agent types:**
- `claude` — Launches Claude Code CLI. Supports `flags` and `session_id` for resume.
- `codex` — Launches OpenAI Codex CLI. Supports `model` and `session_id`.
- `cmd` — Runs an arbitrary shell command. Used for tools (lazygit, file managers, TUI dashboards).

## Workspace config.yamls

At `working_agents/config.yamls`:

```yaml
tmux_session: agents_myproject
```

This sets the tmux session name. Required — the script will not run without it.

## CLAUDE.md inheritance

Claude Code inherits CLAUDE.md files from the working directory up to the git root. When an agent launches from its role folder, it picks up:

1. `working_agents/CLAUDE.md` — project-wide shared context
2. `working_agents/01_Persona/CLAUDE.md` — persona identity
3. `working_agents/01_Persona/01_Role/CLAUDE.md` — role-specific instructions

This layered inheritance means shared rules go in the root CLAUDE.md, persona-level identity in the tab CLAUDE.md, and role-specific behavior in the pane CLAUDE.md.

## Tab naming

Tab display names are resolved in order:
1. `tab_name` key in the tab's `config.yaml` (if present)
2. Folder name with numeric prefix stripped (e.g. `01_Reviewer` → `Reviewer`)

## Persona extraction

The persona name (used by comms for routing) is extracted from the first line of the tab's `CLAUDE.md`:

```markdown
# PersonaName — Description
```

The regex `^#\s+(\w+)\s+[—–\-]` captures `PersonaName`. This is how comms knows which tab belongs to which persona.

## Commands

### open

```bash
workspace_agents open
```

Scans `working_agents/`, builds the tmux session, and attaches. If the session already exists, attaches to it.

### create

```bash
workspace_agents create
```

Creates a default `working_agents/` tree from the bundled seed template. Only runs if the directory doesn't exist or is empty.

### save

```bash
workspace_agents save
```

Finds running Claude/Codex agents by walking tmux pane PIDs, extracts their session IDs, and writes them to each agent's `config.yaml`. Used before shutdown to enable `--resume` on restart.

### reload

```bash
workspace_agents reload
```

Re-scans the directory tree, diffs against the live tmux session, and applies changes:
- New tabs → added
- Removed tabs → killed (with session save first)
- Structural changes (pane count mismatch) → tab rebuilt
- Order changes → tab rebuilt
- Config changes → agent restarted

Prompts for confirmation before applying.

### recover

```bash
workspace_agents recover
```

Kills the existing session and rebuilds from scratch using `config.yaml` files. Agents with `session_id` are launched with `--resume`.

### status

```bash
workspace_agents status
```

Shows all agents, their types, session IDs, and whether their tmux panes are alive.

## Pane index mapping

The script computes tmux pane indices to match the directory layout:

1. Each Level 2 directory gets a column index starting from `pane-base-index`
2. For split panes (Level 3), the first row keeps the column's index
3. Additional rows get sequential indices starting after all columns

This mapping is shared with `comms` and `comms-tui` for message delivery to the correct pane.

## Pane titles

Each pane gets a title in the format `Persona — Role`. For `cmd` type agents, the title is just the role name. Pane titles are visible in tmux's border display.

## Session lifecycle

```
create → open → [work] → save → [shutdown]
                                     ↓
                              recover (resume)
```

Or during development:

```
open → [modify working_agents/ dirs] → reload → [applies diff]
```

## Integration with comms

After creating a workspace with `workspace_agents`, install the comms messaging system from [comms-for-agents](https://github.com/josemlopez/comms-for-agents). The workspace provides the agent structure, comms provides the communication protocol.

The comms system reads the same `working_agents/` directory tree to discover agents and route messages to the correct tmux panes.

## Requirements

- Python 3.10+
- PyYAML
- tmux
- Claude Code CLI and/or Codex CLI (for the agents)
