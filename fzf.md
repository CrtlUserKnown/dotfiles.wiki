# TMUX Configuration

Tmux serves as the primary environment for multi-window development and terminal management.

## Key Changes

- **Prefix Key**: Rebound from `C-b` to `C-a` for better ergonomics.
- **Mouse Support**: Fully enabled for pane selection, resizing, and scrolling.
- **Window/Pane Index**: Starts at `1` (instead of `0`) for easier switching with number keys.
- **Split Keybindings**:
  - `/`: Vertical split (side-by-side)
  - `-`: Horizontal split (top-bottom)
- **Popup Management**: 
  - `p`: Opens a centered popup shell (80% width/height).
  - `M-Escape`: Force-closes the popup.

## TPM Plugins

- **[tpm](https://github.com/tmux-plugins/tpm)**: The Tmux Plugin Manager.
- **[tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)**: Persist and restore Tmux sessions.
- **[vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator)**: Seamless navigation between Tmux panes and Neovim splits.
- **[tmux-fzf](https://github.com/sainnhe/tmux-fzf)**: Use [fzf](fzf) to manage Tmux sessions, windows, and more.
- **[tmux-fzf-url](https://github.com/wfxr/tmux-fzf-url)**: Fast URL opening from the terminal buffer via [fzf](fzf).
- **[rose-pine/tmux](https://github.com/rose-pine/tmux)**: Applied the Rose Pine theme for a consistent look.

## Custom Status Bar

The status bar is highly customized with:
- **Left**: Current session name and window count.
- **Right**: Current Git branch, active directory name, and local time.
- **Colors**: Uses a custom **Rose Pine** palette.

## Integrations (Overlaps)

- **[FZF](fzf)**: Used for URL searching and session/window management within Tmux.
- **Neovim**: Integrates with Neovim through `vim-tmux-navigator` for fluid movement across both tools.
- **Docs**: [Tmux Wiki](https://github.com/tmux/tmux/wiki) | [Neovim Docs](https://neovim.io/doc/)

---
[Home](home)
