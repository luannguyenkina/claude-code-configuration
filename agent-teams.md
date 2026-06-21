# Agent Teams — Step by Step Guide

## Mode A: In-process (recommended for stability)

### 1. Enable the feature

Add to `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "teammateMode": "in-process"
}
```

### 2. Start Claude

```bash
claude
```

No tmux needed.

### 3. Create a team

```
Create an agent team with 3 teammates to [your task].
```

### 4. Navigate between agents

| Shortcut         | Action                              |
| ---------------- | ----------------------------------- |
| `Shift+Up/Down`  | Cycle between lead & teammates      |
| `Enter`          | View selected teammate's session    |
| `Escape`         | Interrupt a teammate                |
| `Ctrl+T`         | Toggle task list                    |
| `Shift+Tab`      | Delegate mode (lead can't code)     |

### 5. Monitor progress

- Ask the lead: `What's the status of all tasks?`
- Or press `Ctrl+T` to see the task list
- Or `Shift+Down` to select a teammate and see their output

### 6. Fix stuck teammates

```
# In the lead's pane:
Send a message to [teammate-name] to start working on their task
```

Or select the teammate with `Shift+Down`, then type instructions directly.

### 7. Shut down the team

```
# In the lead's pane:
Shut down all teammates
```

Wait for them to stop, then:

```
Clean up the team
```

Then `/exit` to quit Claude.

### 8. Clean up leftover files (if needed)

```bash
rm -rf ~/.claude/teams/ ~/.claude/tasks/
```

---

## Mode B: tmux Split Panes (visual, see all agents at once)

### 1. Prerequisites

```bash
# Install tmux
brew install tmux

# For iTerm2 native panes (optional but recommended on macOS)
uv tool install it2
# Then enable: iTerm2 → Settings → General → Magic → Enable Python API
```

### 2. Enable the feature

Add to `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "teammateMode": "tmux"
}
```

### 3. Start a tmux session

```bash
# Option A: tmux control mode in iTerm2 (recommended on macOS)
# Native iTerm2 panes, no Ctrl+B prefix needed
tmux -CC new -s claude-team

# Option B: regular tmux (works in any terminal)
tmux new -s claude-team
```

### 4. Start Claude inside tmux

```bash
claude
```

### 5. Create a team

```
Create an agent team with 3 teammates to [your task].
```

Each teammate appears as a **separate pane** — click any pane to interact with that agent.

### 6. Monitor progress

- **Click into any pane** to see that teammate's live output
- Ask the lead: `What's the status of all tasks?`
- Talk to any teammate directly by clicking their pane

### 7. Fix stuck teammates

If a teammate is idle or can't see tasks, click into their pane and type:

```
Check the task list and start working on your assigned task
```

Or in the lead's pane:

```
Send a message to [teammate-name] to start working on their task
```

### 8. Shut down the team

In the lead's pane:

```
Shut down all teammates
```

Wait for them to stop, then:

```
Clean up the team
```

Then `/exit` to quit Claude.

### 9. Kill the tmux session

```bash
tmux kill-session -t claude-team
```

### 10. Clean up leftover files (if needed)

```bash
rm -rf ~/.claude/teams/ ~/.claude/tasks/
```

### tmux quick reference

| Command                            | What it does                    |
| ---------------------------------- | ------------------------------- |
| `tmux -CC new -s claude-team`      | Start new session (iTerm2)      |
| `tmux new -s claude-team`          | Start new session (any terminal)|
| `tmux -CC attach -t claude-team`   | Reattach to session (iTerm2)    |
| `tmux attach -t claude-team`       | Reattach to session (any terminal)|
| `tmux ls`                          | List all sessions               |
| `tmux kill-session -t claude-team` | Kill a specific session         |
| `tmux kill-server`                 | Kill ALL tmux sessions          |

### tmux -CC breakdown

| Part              | Meaning                                                   |
| ----------------- | --------------------------------------------------------- |
| `tmux`            | Terminal multiplexer                                      |
| `-CC`             | Control mode for iTerm2 (native panes, no tmux UI)        |
| `new`             | Create a new session                                      |
| `-s claude-team`  | Name the session `claude-team`                            |

> **Warning**: tmux split-pane messaging can be unreliable. If teammates aren't picking up tasks, switch to in-process mode or click into each pane and give instructions directly.

---

---

## Communication

### How teammates talk to each other

| Method              | Flow                                  | Use case                           |
| ------------------- | ------------------------------------- | ---------------------------------- |
| Through the lead    | Teammate A → Lead → Teammate B        | Default, most common               |
| Direct messaging    | Teammate A ↔ Teammate B               | Peer discussion, debate            |
| Broadcast           | Teammate A → ALL                      | Critical issues only (expensive)   |
| Shared task list    | Teammate marks done → others see it   | Indirect coordination              |

### Who to talk to

| Scenario                          | Talk to              |
| --------------------------------- | -------------------- |
| New task / feature request        | Lead                 |
| Change priorities or scope        | Lead                 |
| Redirect a specific teammate      | That teammate        |
| Ask about one teammate's progress | That teammate        |

---

## Tips

- **Always talk to the lead** for new tasks — it handles delegation
- **Use delegate mode** (`Shift+Tab`) to stop the lead from coding itself
- **Tell the lead upfront**: "Always use the shared task list tools to create and assign tasks"
- **Click into a teammate** (or `Shift+Down`) to give mid-task corrections directly
- **Agent teams are experimental** — if messaging breaks, talk to teammates directly
- **Token cost**: each teammate is a full Claude instance. A 3-agent team uses ~3-4x the tokens of a single session
- **Best for**: research, code review, debugging with competing hypotheses, cross-layer coordination
- **Not ideal for**: sequential tasks, same-file edits, simple/routine work

---

## Troubleshooting

| Problem                          | Fix                                                                 |
| -------------------------------- | ------------------------------------------------------------------- |
| Teammates idle, not working      | Click into their pane and tell them to check the task list          |
| Teammates can't see tasks        | Tell lead: "Create tasks again using the shared task list tools"    |
| Lead coding instead of delegating| Press `Shift+Tab` for delegate mode                                 |
| Permission prompts blocking work | Use `--dangerously-skip-permissions` or pre-approve tools           |
| Orphaned tmux sessions           | `tmux ls` then `tmux kill-session -t <name>`                       |
| Team files left over             | `rm -rf ~/.claude/teams/ ~/.claude/tasks/`                          |

---

## Install tools

| Tool | Install | Note |
| ---- | ------- | ---- |
| tmux | `brew install tmux` | Required for split-pane mode |
| it2 | `uv tool install it2` | For iTerm2 native panes (optional) |

> **Important**: Use `uv tool install it2` not `uvx it2`. `uvx` only runs temporarily and won't persist the command.
