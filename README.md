# Dotfiles 🛠️
![CI Tests](https://github.com/klee1611/dotfiles/actions/workflows/CI.yml/badge.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)

Personal dotfiles for macOS — automated setup for Neovim, Zsh, and Tmux using [dotbot](https://github.com/anishathalye/dotbot).

📖 **Docs:** https://klee1611.github.io/dotfiles/

## 📁 Structure

```
dotfiles/
├── _scripts/
│   ├── init.sh          # Install Homebrew packages, Go, Python, Node
│   ├── zsh_init.sh      # Install oh-my-zsh and plugins
│   └── nvim_cleanup.sh  # Remove corrupted Neovim caches
├── nvim/                # Neovim configuration (Lua)
│   ├── init.lua
│   └── lua/
│       ├── core/        # options, keymaps
│       └── plugins/     # one file per plugin
├── tmux/
│   ├── tmux.conf        # Base config (gpakosz/.tmux)
│   └── tmux.conf.local  # Local overrides
├── zsh/
│   ├── aliases          # Shell aliases
│   ├── zsh_functions    # Shell functions
│   ├── load_secrets     # Keychain secret helpers (secret-set, secret-run, …)
│   └── secrets.list     # Names of secrets stored in Keychain
├── website/             # Documentation site (VitePress)
├── dotbot/              # Dotbot submodule
├── install.conf.yaml    # Symlink manifest
└── install.sh           # Entry point
```

## Chezmoi migration (preview)

The existing Dotbot installer remains the default. The `home/` directory contains an initial chezmoi source tree for macOS and WSL2. It does not change Dotbot, which continues to link the original files at the repository root.

Install chezmoi v2.75.1 from its release assets and verify the archive against the release checksums file before using it. The `.chezmoiroot` file points chezmoi to `home/`, and `home/.chezmoiversion` declares the minimum chezmoi version.

Preview the changes without applying them:

```bash
chezmoi init --source "$PWD"
chezmoi managed --source "$PWD"
chezmoi diff --source "$PWD"
chezmoi apply --dry-run --verbose --source "$PWD"
```

Do not apply this preview on an existing machine until the migration has been verified. Applying chezmoi replaces Dotbot symlinks with regular files.

chezmoi must never manage credentials or conversation history. Add only reviewed individual files with `chezmoi add ~/.zshrc`; never add a directory or the whole home directory. Credential directories are excluded entirely. Until Dotbot is retired, keep any necessary configuration changes in sync between the original Dotbot files and `home/`.

## 🚀 Installation

### Prerequisites
- macOS
- Homebrew

### Steps

```bash
git clone https://github.com/klee1611/dotfiles.git
cd dotfiles
./install.sh
```

This will:
1. Install Homebrew packages (`git`, `nvim`, `nvm`, `pyenv`, `pnpm`, `asdf`, `curl`, `wget`, `ripgrep`, `pipx`, `uv`)
2. Install gvm and Go 1.25.7 (binary install) as the default
3. Install Python 3.10.0 via pyenv as the global version
4. Set up oh-my-zsh with plugins
5. Symlink all config files via dotbot

Then restart your shell:

```bash
source ~/.zshrc
```

### Symlinks created

| Symlink | Source |
|---|---|
| `~/.zshrc` | `zshrc` |
| `~/.config/zsh/` | `zsh/*` |
| `~/.config/nvim/` | `nvim/*` |
| `~/.tmux.conf` | `tmux/tmux.conf` |
| `~/.tmux.conf.local` | `tmux/tmux.conf.local` |

## ⚙️ Zsh

**Shell framework**: oh-my-zsh  
**Plugins**: `zsh-completions`, `zsh-syntax-highlighting`, `zsh-autosuggestions`, `git`, `autojump`, `asdf`

**Startup optimizations:**
- `HOMEBREW_PREFIX` detected via path check — no `brew --prefix` subprocess
- NVM default node version prepended to `PATH` directly from `$NVM_DIR/alias/default` — node is available to all processes (including nvim plugins) without sourcing nvm.sh
- `nvm` command lazy-loads full NVM shell integration on first use
- `pyenv` shims prepended to `PATH` directly — no `eval "$(pyenv init --path)"` subprocess
- GVM lazy-loaded on first use of `gvm` or `go`

**Editor**: `vi`, `vim`, `$EDITOR`, `$VISUAL` all point to `nvim`

## 🔐 Secrets Management

Static API tokens live in **macOS Keychain** and are handed to one command at a
time. Nothing is exported into your shell, nothing is written to files, and
values are never passed as command arguments.

`zsh/secrets.list` (committed) lists only the **names** you expect to have stored.

### Prefer a login over a stored key

Where a CLI has a login flow, use it — there is no long-lived secret to store or leak:

| Service | Login |
|---|---|
| Claude Code / Avante | `claude login` |
| AWS | `aws configure sso` once, then `aws sso login` (short-lived credentials) |
| Google Cloud | `gcloud auth login` and `gcloud auth application-default login` |

Only tokens with no login flow (e.g. `KAGGLE_API_TOKEN`) belong in `secrets.list`.

### Setup

```zsh
secret-set KAGGLE_API_TOKEN       # prompts for the value (hidden, with confirmation)
```

### Use

```zsh
secret-run KAGGLE_API_TOKEN -- python train.py
```

Only that command (and what it starts) sees the token. Each read shows a macOS
Keychain dialog asking for your login password — choose **Allow**, not
**Always Allow** (that re-trusts `security` and makes reads silent again).
Only approve a dialog right after running something that needs a secret.

### Commands

| Command | Description |
|---|---|
| `secret-set VAR` | Store or replace a secret (prompts; never pass the value inline) |
| `secret-run VAR... -- cmd` | Run one command with those secrets in its environment |
| `secret-get VAR` | Print a secret's value |
| `secret-del VAR` | Remove a secret from Keychain |
| `secret-list` | Show which tracked secrets are stored (never reads values) |

To add a token, append its name to `zsh/secrets.list` and run `secret-set` once.

## 🖥️ Tmux

Based on [gpakosz/.tmux](https://github.com/gpakosz/.tmux). Customizations in `tmux/tmux.conf.local`:

| Keybinding | Action |
|---|---|
| `Ctrl+b` / `Ctrl+a` | Prefix (either works) |
| `prefix` `h` `j` `k` `l` | Move between panes |
| `prefix` `-` / `\|` | Split top-bottom / side-by-side |
| `prefix` `n` / `p` | Next / previous window (`p` restored from the base config's paste) |
| `prefix` `P` | Choose a buffer to paste |

Mouse support and vi copy mode are enabled. Selection is copied to the system clipboard via `pbcopy`.

## 📝 Neovim

**Plugin manager**: [lazy.nvim](https://github.com/folke/lazy.nvim)  
**Leader key**: `,`

### Key mappings

| Key | Action |
|---|---|
| `F2` | Toggle file explorer (nvim-tree) |
| `F3` | Toggle code outline (aerial) |
| `,f` | Refresh file explorer |
| `,n` | Find current file in explorer |
| `,ff` | File browser (Telescope) |
| `,fg` | Live grep (Telescope) |
| `,fb` | Buffers (Telescope) |
| `,fh` | Help tags (Telescope) |
| `,t` | Open terminal in split |
| `Ctrl+↑ / ↓` | Increase / decrease split height |
| `Ctrl+← / →` | Increase / decrease split width |
| `tc` / `tn` / `tp` / `tk` | New / next / previous / close tab |
| `t1`–`t9`, `t0` | Jump to tab 1–10 |

### Plugins

| Plugin | Purpose |
|---|---|
| [lazy.nvim](https://github.com/folke/lazy.nvim) | Plugin manager |
| [mason.nvim](https://github.com/williamboman/mason.nvim) | LSP/DAP/formatter/linter installer |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) | LSP server configs (basedpyright, gopls, lua_ls, …) |
| [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) | Completion engine |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) | Syntax highlighting |
| [conform.nvim](https://github.com/stevearc/conform.nvim) | Formatting (prettier, stylua, ruff) |
| [nvim-lint](https://github.com/mfussenegger/nvim-lint) | Linting (ruff, mypy, eslint_d) |
| [nvim-dap](https://github.com/mfussenegger/nvim-dap) | Debugger |
| [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) | Fuzzy finder |
| [nvim-tree](https://github.com/nvim-tree/nvim-tree.lua) | File explorer |
| [aerial.nvim](https://github.com/stevearc/aerial.nvim) | Code outline |
| [diffview.nvim](https://github.com/sindrets/diffview.nvim) | Git diff viewer |
| [copilot.lua](https://github.com/zbirenbaum/copilot.lua) + copilot-cmp | GitHub Copilot in completion |
| [avante.nvim](https://github.com/yetone/avante.nvim) | AI sidebar; drives Claude Code over ACP |

### AI: Claude Code via Avante

`nvim/lua/plugins/ai.lua` points [avante.nvim](https://github.com/yetone/avante.nvim)
at the local Claude Code CLI over [ACP](https://agentclientprotocol.com) (Agent
Client Protocol), so the sidebar runs the same agent as the `claude` terminal —
same tools, same session history, same `claude login` credentials. No
`ANTHROPIC_API_KEY` required.

Prerequisite (once):

```bash
npm install -g @agentclientprotocol/claude-agent-acp
claude login   # if you have not already
```

| Key | Action |
|---|---|
| `,aa` | Ask — open the sidebar and prompt Claude Code |
| `,an` | New conversation |
| `,at` | Toggle the sidebar |
| `,af` | Focus the sidebar |
| `,az` | Zen mode (full-screen, CLI-like) |
| `,ae` | Edit the visual selection in place |
| `,aS` | Stop the running agent |
| `,ar` | Refresh the sidebar |
| `,ac` | Add the current buffer as context |
| `,aB` | Add all open buffers as context |
| `,ah` | Browse conversation history |
| `,aM` | Pick the Claude Code model |
| `,am` | Pick the permission mode (`default`, `acceptEdits`, `plan`, `auto`, `bypassPermissions`) |
| `,aC` | Toggle selection hints |
| `,as` | Toggle inline suggestions |
| `,ad` | Toggle debug output |
| `,aR` | Toggle the repo map |

Inside the sidebar:

| Key | Action |
|---|---|
| `<CR>` / `Ctrl+s` | Submit (normal / insert mode) |
| `Tab` / `Shift+Tab` | Switch between input and response windows |
| `Shift+Tab` | Expand a tool-use block |
| `A` / `a` | Apply all diffs / apply diff at cursor |
| `r` / `e` | Retry / edit your last request |
| `@` / `d` | Add / remove a context file |
| `x` | Toggle the code window |
| `q` | Close the sidebar |

Reviewing the diffs Claude produces:

| Key | Action |
|---|---|
| `]x` / `[x` | Next / previous conflict |
| `co` / `ct` | Keep ours / theirs |
| `ca` / `cb` / `cc` | Keep all theirs / both / the block at the cursor |

`:AvanteSwitchProvider claude` falls back to the plain Anthropic HTTP API
(needs `ANTHROPIC_API_KEY` — run `secret-set ANTHROPIC_API_KEY` and paste it at
the prompt; Avante reads it from Keychain on demand);
`:AvanteSwitchProvider claude-code` returns to ACP.

### First launch

```bash
nvim  # lazy.nvim installs all plugins automatically
```

Then install LSP servers, formatters, and linters:

```vim
:Mason
```

### Troubleshooting

**Mason fails to install gopls:**
```bash
go version          # should show go1.25.7
go install golang.org/x/tools/gopls@latest
```

**Treesitter parser errors:**
```bash
./_scripts/nvim_cleanup.sh
nvim  # reinstalls parsers on next launch
```

## 📜 License

MIT


## ☕ Support This Project

If you find this project helpful, consider supporting its development:

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/yellow_img.png)](https://www.buymeacoffee.com/klee1611)

Or visit: https://www.buymeacoffee.com/klee1611

Happy coding! 🚀

