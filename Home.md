# Welcome to the Dots Wiki

This wiki documents the [CtrlUserKnown/dotfiles](https://github.com/CtrlUserKnown/dotfiles) project — a collection of configuration files for macOS, managed via Homebrew and structured for easy maintenance and portability.

**Current Release:** [v1.2.0](https://github.com/CtrlUserKnown/dotfiles)

## Overview

This project automates the setup of a modern terminal workflow with a focus on performance, consistency, and developer experience. It features automated dependency management, symlinking, and Homebrew package tracking.

### Core Programs
- **[ZSH](zsh)**: The primary shell with custom aliases, functions, prompt theme, and plugins.
- **[Ghostty](https://ghostty.org/)**: Modern GPU-accelerated terminal emulator.
- **[FZF](fzf)**: Fuzzy finder with `fzf-tab` integration for completions.
- **[BAT](bat)**: Syntax-highlighted file previewing.
- **[Fastfetch](https://github.com/fastfetch-cli/fastfetch)**: System information display.
- **[Brewfile](brewfile)**: Declarative list of all Homebrew packages, auto-synced via `brew-sync.zsh`.

### Key Features
- **Auto-Update:** Built-in daily update checker prompts for new dotfiles.
- **Brew Sync:** Homebrew install/uninstall changes are automatically captured back to the Brewfile (developer mode).
- **fzf-tab Completions:** Fuzzy-find your way through Zsh completions.
- **Developer Mode:** Auto-enables for the repo author; disables update prompts and enables brew-sync.
- **Resilient Setup:** Timeout logic and shallow clone fallbacks in `setup.sh`.

### Themes
- **Ghostty:** `noir-cat` (default) and `knew-pines` themes.
- **ZSH:** Custom `charModel` prompt theme — adapts display based on tmux context.
- **Bat:** Rose Pine, Rose Pine Moon, and Rose Pine Dawn color schemes.
- **Fastfetch:** Custom crab ASCII art with magenta-accented display.

## Quick Links
- [GitHub Repository](https://github.com/CtrlUserKnown/dotfiles)
- [Ghostty Documentation](https://ghostty.org/docs)
- [Fastfetch Documentation](https://github.com/fastfetch-cli/fastfetch)

---
*Created by CtrlUserKnown / Charlynder*
