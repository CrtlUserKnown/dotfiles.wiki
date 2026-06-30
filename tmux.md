# TMUX Configuration

> **Note:** Tmux has been removed from the dotfiles project as of v1.2.0 (2026-06-17).
> The configuration files and TPM plugin manager are no longer maintained in this repo.
> Users who wish to use tmux can install it via Homebrew (`brew install tmux`) and
> configure it independently.

## Historical Configuration

When tmux was part of this project, the following changes were in place:

- **Prefix Key**: Rebound from `C-b` to `C-a` for better ergonomics.
- **Mouse Support**: Fully enabled for pane selection, resizing, and scrolling.
- **Window/Pane Index**: Starts at `1` (instead of `0`).
- **Split Keybindings**:
  - `/`: Vertical split (side-by-side)
  - `-`: Horizontal split (top-bottom)
- **Popup Management**:
  - `p`: Opens a centered popup shell (80% width/height).
  - `M-Escape`: Force-closes the popup.

### TPM Plugins (Removed)
- **tpm**: The Tmux Plugin Manager.
- **tmux-resurrect**: Persist and restore Tmux sessions.
- **vim-tmux-navigator**: Seamless navigation between Tmux panes and Neovim splits.
- **tmux-fzf**: Use FZF to manage Tmux sessions and windows.
- **tmux-fzf-url**: Fast URL opening from the terminal buffer via FZF.
- **rose-pine/tmux**: Rose Pine theme.

### Custom Status Bar

The status bar was highly customized with:
- **Left**: Current session name and window count.
- **Right**: Current Git branch, active directory name, and local time.
- **Colors**: Used a custom Rose Pine palette.

## Remnants

The `mux` alias now points to `herdr` (declared as an optional dependency in `dots.py`). Herdr is managed via `src/herdr/config.toml` (symlinked to `~/.config/herdr/config.toml`) with `allow_nested = true` for launching herdr from inside herdr-managed panes. On SSH connections, the SSM TUI sets `HERDR_AUTOSTART=1` to suppress nested herdr, and `.zshrc` auto-launches herdr on SSH start (`herdr; exit` so the session survives if herdr crashes). Users who prefer tmux can install it via Homebrew (`brew install tmux`) independently.

---
[Home](home)
