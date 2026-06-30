# Package Management

The `Brewfile` has been **removed** as of v1.4.0. All dependencies are now declared as a structured `Dep` list in [`dots.py`](https://github.com/CtrlUserKnown/dotfiles/blob/main/src/zsh/zsh/dots.py), which supports Homebrew (macOS), DNF (Fedora), and APT (Debian/Ubuntu).

## Symlinks

`dots.py --repair-symlinks` manages the following symlinks:

| Target | Source |
|--------|--------|
| `~/.config/zsh/` | `src/zsh/zsh/` |
| `~/.zshrc` | `src/zsh/.zshrc` |
| `~/.config/bat/` | `src/bat/` |
| `~/.config/fastfetch/` | `src/fastfetch/` |
| `~/.config/ghostty/` | `src/ghostty/` |
| `~/.config/herdr/` | `src/herdr/` |

## `dots.py` Dependency System

Dependencies are defined in three tiers:

| Category   | Included | Examples |
|------------|----------|----------|
| **Required** | Always installed | eza, bat, fzf, fastfetch, zoxide, neovim |
| **Optional** | Prompted during setup | herdr, btop, lazygit, yazi, carapace |
| **Personal** | Prompted during setup | go, rust, crystal, lua, docker, ffmpeg, rectangle, maccy, blender |

Install them via the CLI:

```bash
python3 ~/.config/zsh/dots.py --install-deps       # required
python3 ~/.config/zsh/dots.py --install-optional   # optional
python3 ~/.config/zsh/dots.py --install-personal   # personal
```

## Health Checks

Check which tools are installed from the command line:

```bash
python3 ~/.config/zsh/dots.py --health
```

## Per-Package Timeouts

Each package installation in `setup.sh` is given a **120-second timeout**, preventing a single hanging dependency from blocking the entire setup process.

---
[Home](home)
