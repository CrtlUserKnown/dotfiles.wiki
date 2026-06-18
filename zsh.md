# ZSH Configuration

The ZSH shell is the backbone of the developer experience in this project, featuring custom aliases, sophisticated functions, and a rich plugin ecosystem.

## Key Changes

- **Homebrew Integration**: Automatically initialized on shell startup.
- **Enhanced History**: 10,000-line history file, shared across sessions, duplicates ignored.
- **Completion System**: Replaced standard `compinit` completions with `fzf-tab` for fuzzy-find powered tab completion.
- **Theme**: Custom `charModel` prompt — adapts display based on whether running inside tmux.
- **Plugins** (via Homebrew): `zsh-syntax-highlighting`, `zsh-autosuggestions`, `zsh-history-substring-search`.
- **Auto-LS Hook**: Automatically lists directory contents when entering `~/.config` or `~/development`.

## Developer Mode

Auto-enables for the repo author (`$USER == "christian"`). When active:
- Skips daily update prompts.
- Enables `brew-sync.zsh` — automatically regenerates the Brewfile on `brew install`/`uninstall`/`tap`/`untap`.

## Auto-Update

An `update-check.zsh` script runs once per day in interactive shells. If new commits are detected upstream, the user is prompted to pull and re-symlink all configurations (bat, fastfetch, ghostty, tmux, zsh).

## Custom Aliases

| Alias | Command | Description |
|---|---|---|
| `ls`, `la`, `ll`, `lla` | `eza` | File listings with colors/icons |
| `cls` | `clear` | Clear terminal |
| `reload` | `source ~/.zshrc` | Reload ZSH config |
| `y` | `yazi` | Terminal file manager |
| `f` | `fzf` | Fuzzy finder |
| `b` | `btop` | Resource monitor |
| `mux` | `tmux` | Tmux (if installed) |
| `lz` | `lazygit` | Git TUI |
| `opc` | `opencode` | AI coding assistant |
| `llama` | `ollama` | Local LLM runner |
| **Suffix aliases** | `$EDITOR` | `.md`, `.rs`, `.swift`, `.py`, `.c`, `.cr` open in Neovim |

## Functions

- `commands` — Lists system commands (via `fzf` with man page preview); `commands custom` shows categorized user aliases and functions.
- `config` — Interactive menu to edit ZSH, Ghostty, or Aliases configuration files.
- `create` — Scaffolds new Swift, Java/Maven, Rust/Cargo, or Git projects.
- `attach` — FZF-powered tmux session attacher (requires tmux).
- `duplicate` — Safely clones files or folders with optional rename.
- `download` — Downloads URLs via `curl` or `wget`.

## Integrations (Overlaps)

- **[FZF](fzf)**: Deeply integrated via `fzf-tab` for completions and custom previews.
- **[BAT](bat)**: Used as the default file previewer.
- **[Fastfetch](https://github.com/fastfetch-cli/fastfetch)**: Runs on interactive shell start (cached per session).
- **Editor**: Neovim as `$EDITOR` and `$VISUAL`.
- **[Zoxide](https://github.com/ajeetdsouza/zoxide)**: Smarter `cd` with FZF integration.
- **[Carapace](https://carapace.sh/)**: Shell completion framework loaded for additional completions.

---
[Home](home)
