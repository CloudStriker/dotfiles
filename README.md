# dotfiles

Personal Linux shell configuration and Antigravity (`agy`) setup, applied manually with symlinks and copies.

Third-party skills and their licenses are listed in `THIRD-PARTY.md` and `LICENSES/`.

## Directory structure

```text
dotfiles/
├── shell/
│   ├── bashrc.custom                # PATH, Oh My Posh init, fzf, zoxide
│   └── clicknow.omp.json            # Oh My Posh prompt theme (needs a Nerd Font on the terminal)
├── antigravity/
│   ├── AGENTS.md                    # Global workflow rules for Antigravity
│   ├── settings.example.json        # Antigravity CLI settings template (model, sandbox, deny guards)
│   ├── mcp_config.example.json      # Antigravity MCP template (no real keys)
│   ├── agents/
│   │   ├── architect.md             # Read-only architecture advisor (model: inherit)
│   │   ├── reviewer.md              # Read-only second-opinion reviewer (model: inherit)
│   │   ├── worker.md                # Read-only coding worker (model: inherit)
│   │   └── pr-writer.md             # Writes PR.md from git diff (model: inherit)
│   └── skills/                      # Portable Agent Skills (SKILL.md)
├── LICENSES/                        # Third-party skill licenses
└── THIRD-PARTY.md                   # Attribution for third-party skills
```

## Manual setup

Clone the repo:

```bash
git clone git@github.com:CloudStriker/dotfiles.git ~/workspace/personal/dotfiles
```

### Shell and CLI tools

Install the CLI tools you need:

```bash
sudo apt update && sudo apt install -y ca-certificates curl unzip btop fzf zoxide
curl -LsSf https://astral.sh/uv/install.sh | sh
curl -fsSL https://ohmyposh.dev/install.sh | bash -s
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Link the shell config and Oh My Posh theme:

```bash
ln -sfn ~/workspace/personal/dotfiles/shell/bashrc.custom ~/.bashrc.custom
grep -qxF '[ -f ~/.bashrc.custom ] && . ~/.bashrc.custom' ~/.bashrc \
  || printf '\n[ -f ~/.bashrc.custom ] && . ~/.bashrc.custom\n' >> ~/.bashrc

mkdir -p ~/.config/oh-my-posh/themes
ln -sfn ~/workspace/personal/dotfiles/shell/clicknow.omp.json \
  ~/.config/oh-my-posh/themes/clicknow.omp.json
```

Optional Catppuccin Mocha theme for `btop` (MIT, `catppuccin/btop`):

```bash
mkdir -p ~/.config/btop/themes
curl -fsSL https://raw.githubusercontent.com/catppuccin/btop/main/themes/catppuccin_mocha.theme \
  -o ~/.config/btop/themes/catppuccin_mocha.theme
```

Then set `color_theme = "catppuccin_mocha"` in `~/.config/btop/btop.conf`.

### Antigravity rules, skills, and subagents

Link global rules and subagents:

```bash
mkdir -p ~/.gemini/config/agents
ln -sfn ~/workspace/personal/dotfiles/antigravity/AGENTS.md ~/.gemini/AGENTS.md

for f in ~/workspace/personal/dotfiles/antigravity/agents/*.md; do
  ln -sfn "$f" ~/.gemini/config/agents/"$(basename "$f")"
done
```

Point `~/.gemini/config/skills.json` directly at `antigravity/skills/` (`<<EOF` expands `$HOME` to your absolute path):

```bash
cat <<EOF > ~/.gemini/config/skills.json
{
  "entries": [
    {
      "path": "$HOME/workspace/personal/dotfiles/antigravity/skills"
    }
  ]
}
EOF
```

### Antigravity CLI settings

Copy `settings.example.json` rather than symlinking it, because `agy` writes model changes and newly trusted workspaces back to this file. The `sed` command below replaces `/home/YOUR_USER` with `$HOME` automatically.

```bash
mkdir -p ~/.gemini/antigravity-cli
sed "s|/home/YOUR_USER|$HOME|g" \
  ~/workspace/personal/dotfiles/antigravity/settings.example.json \
  > ~/.gemini/antigravity-cli/settings.json
chmod 600 ~/.gemini/antigravity-cli/settings.json
```

### MCP servers

Copy the template, replace `YOUR_CONTEXT7_KEY` and `YOUR_EXA_KEY` with your real keys, and lock down permissions. Never commit `~/.gemini/config/mcp_config.json`.

```bash
cp ~/workspace/personal/dotfiles/antigravity/mcp_config.example.json ~/.gemini/config/mcp_config.json
chmod 600 ~/.gemini/config/mcp_config.json
```

Firecrawl authenticates via browser OAuth inside Antigravity (`/mcp`), and `arxiv` runs locally through `uvx arxiv-mcp-server`.
