# Dev Tools

Essential tools for a fresh machine setup.

## Package manager

### macOS — Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Ubuntu/Debian — apt

Already there. Just keep it updated:

```bash
sudo apt update && sudo apt upgrade
```

## Shell — Zsh + Oh My Zsh

macOS ships with zsh. On Linux:

```bash
sudo apt install zsh
chsh -s $(which zsh)
# Log out and back in
```

Oh My Zsh (optional, adds themes and plugins):

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Useful zsh plugins:

```bash
# zsh-autosuggestions — suggests commands as you type
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# zsh-syntax-highlighting — colors valid/invalid commands
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

Add to `~/.zshrc`:

```bash
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

## Node.js — nvm

Manage multiple Node versions:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
# Restart shell, then:
nvm install --lts
nvm use --lts
```

## Python — pyenv

Manage multiple Python versions:

```bash
# macOS
brew install pyenv

# Linux
curl https://pyenv.run | bash
# Add to ~/.zshrc:
# export PATH="$HOME/.pyenv/bin:$PATH"
# eval "$(pyenv init -)"

pyenv install 3.12
pyenv global 3.12
```

## Go

```bash
# macOS
brew install go

# Linux — download from https://go.dev/dl/
wget https://go.dev/dl/go1.23.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.23.0.linux-amd64.tar.gz
# Add to ~/.zshrc: export PATH=$PATH:/usr/local/go/bin
```

## Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## GitHub CLI

```bash
# macOS
brew install gh

# Linux
# https://github.com/cli/cli/blob/trunk/docs/install_linux.md
sudo apt install gh

# Authenticate
gh auth login
```

## Useful CLI tools

```bash
# jq — JSON processor
brew install jq           # or: sudo apt install jq
echo '{"a":1}' | jq .

# htop — better top
brew install htop         # or: sudo apt install htop

# tree — directory tree view
brew install tree         # or: sudo apt install tree

# bat — better cat (syntax highlighting)
brew install bat          # or: sudo apt install bat

# ripgrep — fast grep
brew install ripgrep      # or: sudo apt install ripgrep
rg "pattern" ./src

# fd — fast find
brew install fd           # or: sudo apt install fd-find

# fzf — fuzzy finder
brew install fzf          # or: sudo apt install fzf
# Ctrl+R for fuzzy history search, Ctrl+T for fuzzy file finder

# tldr — simplified man pages
brew install tldr         # or: sudo apt install tldr
tldr tar

# watch — repeat a command
watch -n 2 'docker ps'   # run every 2 seconds

# curl + httpie — HTTP requests
brew install httpie       # or: sudo apt install httpie
http GET https://api.example.com/data
```

## Editors

```bash
# VS Code
brew install --cask visual-studio-code

# Neovim
brew install neovim       # or: sudo apt install neovim
```

## Databases

```bash
# PostgreSQL client
brew install libpq        # or: sudo apt install postgresql-client
psql -h localhost -U postgres

# Redis client
brew install redis        # or: sudo apt install redis-tools
redis-cli
```

## Quick setup checklist

New machine? Run these in order:

1. Install Homebrew (macOS) or update apt (Linux)
2. Install zsh + Oh My Zsh
3. Install tmux + TPM + plugins (see [tmux.md](tmux.md))
4. Install nvm + Node LTS
5. Install Docker
6. Install gh + `gh auth login`
7. Set up SSH keys (see [ssh.md](ssh.md))
8. Install iTerm2 (macOS) (see [iterm2.md](iterm2.md))
9. Install your editor
10. Clone your repos
