# ZSH Configuration

The ZSH shell is the backbone of the developer experience in this project, featuring custom aliases, sophisticated functions, and a rich plugin ecosystem.

## Key Changes

- **Homebrew Integration**: Automatically initialized on shell startup.
- **Enhanced History**: 10,000-line history file, shared across sessions, duplicates ignored.
- **Completion System**: Replaced standard `compinit` completions with `fzf-tab` for fuzzy-find powered tab completion.
- **Theme**: Custom `charModel` prompt — compact SSH indicator (`∧`) in remote sessions.
- **Plugins** (via Homebrew): `zsh-syntax-highlighting`, `zsh-autosuggestions`, `zsh-history-substring-search`.
- **Auto-LS Hook**: Automatically lists directory contents when entering `~/.config` or `~/development`.
- **Greeting Toggle**: Fastfetch display on shell start can be toggled on/off via `dots` → Settings.
- **Herdr Config**: `~/.config/herdr/config.toml` symlinked from `src/herdr/` with `allow_nested = true`.

## Developer Mode

Create the marker file to enable developer mode:

```bash
touch ~/.dots/.developer   # enable
rm ~/.dots/.developer      # disable
```

When active:
- Skips update prompts.
- Unlocks advanced menu items in `dots`: Edit Configs, Add Alias, Personal Pkgs, Git, View Logs, Reset.

## Auto-Update

An `update-check.zsh` script runs periodically in interactive shells. Behavior is controlled by `~/.dots/.settings`:

- **`update_check`** (bool): Enable/disable background checks entirely.
- **`update_frequency`** (minutes): Configurable from **Every hour** (60) to **Weekly** (10080). Default is **Daily** (1440).

Settings are managed via `dots` → Settings. When enabled, if new commits are detected upstream, the user is prompted to pull and re-symlink all configurations via `dots.py --repair-symlinks`. Version comparison uses `sort -V` for proper semver ordering, so patch/feature bumps are correctly detected.

A manual update check is also available:
- From the **dots TUI**: `dots` → Settings → "Check for updates"
- From the **SSM TUI**: Press `u` in the session list

## Custom Aliases

| Alias | Command | Description |
|---|---|---|
| `ls`, `la`, `ll`, `lla` | `eza` | File listings with colors/icons |
| `cls` | `clear` | Clear terminal |
| `reload` | `source ~/.zshrc` | Reload ZSH config |
| `y` | `yazi` | Terminal file manager |
| `f` | `fzf` | Fuzzy finder |
| `b` | `btop` | Resource monitor |
| `mux` | `herdr` | Terminal multiplexer (replaces tmux) |
| `attach` | `herdr` | Attach to a session |
| `opc` | `opencode` | AI coding assistant |
| `llama` | `ollama` | Local LLM runner |
| `dots` | `dots.py` | Open the dots manager TUI |
| **Suffix aliases** | `$EDITOR` | `.md`, `.rs`, `.swift`, `.py`, `.c`, `.cr` open in Neovim |

## Functions

- `commands` — Lists system commands (via `fzf` with man page preview); `commands custom` shows aliases parsed live from `.aliases` (never out of date).
- `dots` — Opens the interactive dots manager TUI (health, themes, settings, git, etc.).
- `create <lang> <name>` — Scaffolds new Swift, Java/Maven, Rust/Cargo, Crystal, or Git projects.
- `duplicate` — Safely clones files or folders with optional rename.
- `download <url>` — Downloads URLs via `curl` or `wget`.
- `ssm` — SSH session manager with TUI for managing connections, including an update view (`u` key) to fetch and pull dotfiles on remote hosts.

## Integrations (Overlaps)

- **[FZF](fzf)**: Deeply integrated via `fzf-tab` for completions and custom previews.
- **[BAT](bat)**: Used as the default file previewer.
- **[Fastfetch](https://github.com/fastfetch-cli/fastfetch)**: Runs on interactive shell start (cached per session).
- **Editor**: Neovim as `$EDITOR` and `$VISUAL`.
- **[Zoxide](https://github.com/ajeetdsouza/zoxide)**: Smarter `cd` with FZF integration.
- **[Carapace](https://carapace.sh/)**: Shell completion framework loaded for additional completions.

---
[Home](home)
