# Brewfile Configuration

The `Brewfile` (located in `assets/Brewfile`) contains a declarative list of all Homebrew packages, casks, and taps required to reproduce this environment. In developer mode, it is **auto-synced** — any `brew install`/`uninstall` automatically regenerates the Brewfile.

## Brew Sync

A custom `brew-sync.zsh` hook wraps the `brew` command. When `DEVELOPER_MODE` is active, running `brew install`, `uninstall`, `tap`, or `untap` automatically runs `brew bundle dump --force` to update the Brewfile. Go and Cargo entries are preserved during the sync.

## Package Highlights

### Taps
- `charmbracelet/tap` — Gum, Crush
- `jandedobbeleer/oh-my-posh`
- `joshmedeski/sesh`
- `sinelaw/fresh`

### Shell & Terminal
- **[ZSH](zsh)**: With autosuggestions, syntax highlighting, history-substring-search, and completions.
- **Ghostty**: GPU-accelerated terminal emulator.
- **zoxide**: Smarter `cd` command.
- **fzf**: Fuzzy finder.
- **carapace**: Shell completion framework.

### CLI Utilities
- **[FZF](fzf)**: Fuzzy finder.
- **[BAT](bat)**: Syntax-highlighted cat.
- **eza**: Modern `ls` replacement.
- **fd / ripgrep**: Fast searching tools used as backends for FZF.
- **yazi**: Terminal file manager.
- **btop**: Resource monitor.
- **glow**: Markdown rendering.
- **lazygit**: Git TUI.

### Development Tools
- **Neovim**: Core text editor.
- **Python 3.13**, **Ruby 3.4**, **Go**, **Rust**, **Crystal**, **Java/Maven**, **Swift**
- **LLVM**, **cmake**, **ninja**
- **gh** (GitHub CLI), **gum**, **crush**
- **typst**: Typesetting system
- **yt-dlp**, **ffmpeg**: Media tools

### Essential Casks
- **Ghostty**: Primary terminal emulator.
- **Maccy**: Clipboard manager.
- **Rectangle**: Window management.
- **OBS**: Screen recording.
- **Warp**: Alternative terminal.
- **localsend**: File sharing.
- **font-symbols-only-nerd-font**

### Additional
- **Go entry:** `gopls` (Go language server)
- **Cargo entry:** `rustlings` (Rust learning exercises)

## Per-Package Timeouts

Each package installation in `setup.sh` is given a **120-second timeout**, preventing a single hanging dependency from blocking the entire setup process.

---
[Home](home)
