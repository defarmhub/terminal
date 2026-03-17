# iTerm2

macOS terminal emulator. Download from [iterm2.com](https://iterm2.com/) or:

```bash
brew install --cask iterm2
```

## Essential shortcuts

### Tabs and windows

| Shortcut | Action |
|----------|--------|
| `Cmd + T` | new tab |
| `Cmd + N` | new window |
| `Cmd + W` | close tab/pane |
| `Cmd + 1-9` | switch to tab N |
| `Cmd + Left/Right` | prev/next tab |

### Panes (splits)

| Shortcut | Action |
|----------|--------|
| `Cmd + D` | split vertical |
| `Cmd + Shift + D` | split horizontal |
| `Cmd + Option + Arrow` | move between panes |
| `Cmd + Shift + Enter` | maximize/restore pane |

### Text and navigation

| Shortcut | Action |
|----------|--------|
| `Cmd + F` | find |
| `Cmd + Shift + H` | paste history |
| `Cmd + ;` | autocomplete |
| `Cmd + K` | clear buffer |
| `Cmd + /` | find cursor (when lost in splits) |
| `Cmd + Option + B` | instant replay (scroll back in time) |

### Selection

| Shortcut | Action |
|----------|--------|
| `Cmd + click` | open URL or file path |
| Double-click | select word |
| Triple-click | select line |
| `Cmd + Shift + C` | copy without trailing newline |

## Recommended settings

### Preferences > General
- **Startup**: Open default window arrangement (save your layout with `Cmd + Shift + S` as default)

### Preferences > Profiles > General
- **Working Directory**: "Reuse previous session's directory" — new tabs open in the same dir

### Preferences > Profiles > Terminal
- **Scrollback Lines**: increase to 10,000+ or unlimited

### Preferences > Profiles > Keys > Key Mappings
- **Left Option key**: set to `Esc+` — enables Option as Meta key (for Alt shortcuts in bash/zsh, like `Option + B` to go back a word)

### Preferences > Profiles > Colors
- Use a color preset: `Cmd + I` > Colors > Color Presets

## Shell integration

Install iTerm2 shell integration for extra features (marks, command history, file download):

```bash
curl -L https://iterm2.com/shell_integration/zsh -o ~/.iterm2_shell_integration.zsh
echo "source ~/.iterm2_shell_integration.zsh" >> ~/.zshrc
```

Features you get:
- **Command marks** — click the blue triangle to jump between commands
- **Recent directories** — `Cmd + Shift + Option + U`
- **Download with `it2dl`** — download files from remote servers

## Profiles

Create different profiles for different contexts (e.g., production = red background, dev = default). Switch with `Cmd + O` (profiles panel).

## Tips

- **Broadcast input**: `Cmd + Shift + I` — type in all panes simultaneously (useful for multi-server ops)
- **Triggers**: Preferences > Profiles > Advanced > Triggers — highlight patterns (e.g., color "ERROR" red)
- **Badge**: Preferences > Profiles > General > Badge — show host/user in the background of each tab
- **Hotkey window**: Preferences > Keys > Hotkey > "Show/hide all windows" — system-wide terminal toggle (e.g., Option + Space)
- **Status bar**: Preferences > Profiles > Session > Status bar — show CPU, memory, git branch, etc.
