# tmux

Terminal multiplexer — multiple sessions, windows and panes in one terminal. Sessions survive if your terminal closes.

## Install

```bash
# macOS
brew install tmux

# Ubuntu/Debian
sudo apt update && sudo apt install tmux

# Verify
tmux -V
```

## Plugin Manager (TPM)

TPM manages tmux plugins. Install it first:

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

## Config (`~/.tmux.conf`)

```bash
# Plugin list
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'

# Auto-restore last saved session on tmux start
set -g @continuum-restore 'on'

# Initialize TPM (keep this at the very bottom)
run '~/.tmux/plugins/tpm/tpm'
```

After saving the file, either restart tmux or reload:

```bash
tmux source-file ~/.tmux.conf
```

Then install plugins pressing `prefix + I` (capital i) inside tmux.

## What the plugins do

- **tmux-resurrect** — save and restore tmux sessions (windows, panes, layout, working directories)
  - `prefix + Ctrl-s` — save session
  - `prefix + Ctrl-r` — restore session
- **tmux-continuum** — auto-saves sessions every 15 minutes and auto-restores on tmux start (with `@continuum-restore on`)

Together they mean: even if you reboot, your tmux layout and directories come back.

## Key concepts

- **prefix** — default is `Ctrl-b`. You press it, release, then press the next key.
- **session** — a collection of windows. Survives detach.
- **window** — a tab inside a session.
- **pane** — a split inside a window.

## Essential commands

### Sessions

```bash
tmux                        # new session
tmux new -s work            # new named session
tmux ls                     # list sessions
tmux attach -t work         # attach to session "work"
tmux kill-session -t work   # kill session
```

Inside tmux:

| Key | Action |
|-----|--------|
| `prefix + d` | detach (session keeps running) |
| `prefix + s` | list/switch sessions |
| `prefix + $` | rename session |

### Windows

| Key | Action |
|-----|--------|
| `prefix + c` | new window |
| `prefix + ,` | rename window |
| `prefix + n` | next window |
| `prefix + p` | previous window |
| `prefix + 0-9` | go to window N |
| `prefix + &` | kill window |

### Panes

| Key | Action |
|-----|--------|
| `prefix + %` | split vertical |
| `prefix + "` | split horizontal |
| `prefix + arrow` | move between panes |
| `prefix + z` | toggle pane zoom (fullscreen) |
| `prefix + x` | kill pane |
| `prefix + {` / `}` | swap pane left/right |
| `prefix + space` | cycle layouts |

### Copy mode

| Key | Action |
|-----|--------|
| `prefix + [` | enter copy mode (scroll, search) |
| `q` | exit copy mode |
| `/` | search forward (in copy mode) |
| `?` | search backward (in copy mode) |

## Common workflows

```bash
# Start a session, detach, come back later
tmux new -s project
# ... work ...
# prefix + d to detach
tmux attach -t project   # resume later

# List all sessions
tmux ls

# Kill all sessions
tmux kill-server
```

## Tips

- If tmux looks weird after resize, `prefix + D` to choose which client to detach (detach the old-size client).
- Scroll with `prefix + [`, then use arrow keys or Page Up/Down. Press `q` to exit.
- To reload config without restarting: `tmux source-file ~/.tmux.conf`
