# SSH

## Install

```bash
# macOS — already included
# Ubuntu/Debian
sudo apt install openssh-client   # client only
sudo apt install openssh-server   # if you want to receive connections too
```

## Generate a key

```bash
# Ed25519 (recommended, fast, secure)
ssh-keygen -t ed25519 -C "your@email.com"

# If you need RSA (older systems)
ssh-keygen -t rsa -b 4096 -C "your@email.com"
```

Keys are saved to `~/.ssh/id_ed25519` (private) and `~/.ssh/id_ed25519.pub` (public).

## Connect to a server

```bash
ssh user@host                   # default port 22
ssh user@host -p 2222           # custom port
ssh -i ~/.ssh/mykey user@host   # specific key
```

## Copy your public key to a server

```bash
ssh-copy-id user@host
# or manually:
cat ~/.ssh/id_ed25519.pub | ssh user@host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

## SSH Config (`~/.ssh/config`)

Avoid typing long commands every time:

```
Host myserver
  HostName 192.168.1.100
  User deploy
  Port 2222
  IdentityFile ~/.ssh/id_ed25519

Host github
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
```

Now just: `ssh myserver`

## Tunnels (port forwarding)

```bash
# Local forward: access remote_host:5432 via localhost:5432
ssh -L 5432:localhost:5432 user@remote_host

# Remote forward: expose your local port 3000 on remote as port 8080
ssh -R 8080:localhost:3000 user@remote_host

# SOCKS proxy (browse through the server)
ssh -D 1080 user@remote_host
```

## Copy files

```bash
# scp (simple)
scp file.txt user@host:/path/to/dest/
scp -r folder/ user@host:/path/to/dest/
scp user@host:/remote/file.txt ./local/

# rsync (better for large/repeated transfers)
rsync -avz ./local/ user@host:/remote/path/
rsync -avz user@host:/remote/path/ ./local/
```

## Agent forwarding

Use your local keys on a remote server (so you can git pull on the server using your local GitHub key):

```bash
ssh -A user@host
```

Or in config:

```
Host myserver
  ForwardAgent yes
```

## Useful flags

| Flag | What |
|------|------|
| `-v` | verbose (debug connection issues) |
| `-N` | no shell, just tunnel |
| `-f` | go to background |
| `-o StrictHostKeyChecking=no` | skip host key check (use only for ephemeral/test servers) |

## Managing known hosts

```bash
# Remove a stale entry (e.g. after server rebuild)
ssh-keygen -R hostname_or_ip
```

## GitHub SSH

```bash
# Test connection
ssh -T git@github.com

# Add key to GitHub
gh ssh-key add ~/.ssh/id_ed25519.pub --title "my machine"
# or paste the content of id_ed25519.pub in GitHub > Settings > SSH keys
```
