# Welcome to the Dots Wiki

This wiki documents the [CtrlUserKnown/dotfiles](https://github.com/CtrlUserKnown/dotfiles) project — a collection of configuration files for macOS, managed via Homebrew and structured for easy maintenance and portability.

**Current Release:** [v1.4.0](https://github.com/CtrlUserKnown/dotfiles)

## Overview

This project automates the setup of a modern terminal workflow with a focus on performance, consistency, and developer experience. It features automated dependency management, symlinking, and an interactive TUI for day-to-day dotfiles management.

### Core Programs
- **[ZSH](zsh)**: The primary shell with custom aliases, functions, prompt theme, and plugins.
- **[Ghostty](https://ghostty.org/)**: Modern GPU-accelerated terminal emulator with built-in theme picker.
- **[FZF](fzf)**: Fuzzy finder with `fzf-tab` integration for completions.
- **[BAT](bat)**: Syntax-highlighted file previewing.
- **[Fastfetch](https://github.com/fastfetch-cli/fastfetch)**: System information display.
- **[dots.py](https://github.com/CtrlUserKnown/dotfiles/blob/main/src/zsh/zsh/dots.py)**: Dotfiles manager — TUI and CLI for health checks, theme selection, settings, git operations, and dependency management.

### Key Features
- **`dots` Command:** Interactive TUI — run `dots` to check health, pick a Ghostty theme, manage settings, edit configs, add aliases, run git operations, and more.
- **Auto-Update:** Built-in update checker (polls every 10 minutes) prompts for new dotfiles.
- **Package Tiers:** Dependencies are organized as required, optional, and personal — you choose what to install during setup.
- **Cross-Platform Deps:** `dots.py` supports Homebrew (macOS), DNF (Fedora), and APT (Debian/Ubuntu).
- **Developer Mode:** Create `~/.dots/.developer` to opt out of update prompts and unlock advanced menu items (edit configs, add alias, git, logs, reset).
- **Resilient Setup:** Timeout logic and shallow clone fallbacks in `setup.sh`.

### Themes
- **Ghostty:** Pick from 200+ built-in themes via `dots` → Theme. Includes [noir-cat](https://github.com/CtrlUserKnown/dotfiles/blob/main/src/ghostty/themes/noir-cat) and [knew-pines](https://github.com/CtrlUserKnown/dotfiles/blob/main/src/ghostty/themes/knew-pines) configs.
- **ZSH:** Custom `charModel` prompt theme with SSH awareness (shows `∧` in remote sessions).
- **Bat:** Rose Pine, Rose Pine Moon, and Rose Pine Dawn color schemes.
- **Fastfetch:** Custom crab ASCII art with magenta-accented display.

## Quick Links
- [GitHub Repository](https://github.com/CtrlUserKnown/dotfiles)
- [Ghostty Documentation](https://ghostty.org/docs)
- [Fastfetch Documentation](https://github.com/fastfetch-cli/fastfetch)

---
*Created by CtrlUserKnown / Charlynder*
