# FZF Configuration

[FZF](https://github.com/junegunn/fzf) is a general-purpose fuzzy finder deeply integrated into the shell experience.

## Default Command

Uses `fd` for fast, recursive file searching (hidden files included, `.git` excluded):

```
fd --type f --hidden --follow --exclude .git
```

## Preview Window

File previews are powered by `bat` with syntax highlighting and line numbers.

- **File preview:** `bat --style=numbers --color=always {}`
- **Directory preview:** `tree -C {} | head -200`
- **History preview:** Raw command text (3-line wrap)

## Keybindings

| Binding | Action |
|---|---|
| `Ctrl-T` | Insert file path into command line |
| `Alt-C` | `cd` into selected directory |
| `Ctrl-R` | Search shell history |
| `Alt-Enter` | Open selected file in Neovim (from FZF) |

## fzf-tab Integration

Replaces standard Zsh completions with FZF-powered fuzzy selection:

- **Tab completion**: All commands, arguments, and paths use FZF for interactive selection.
- **CD preview**: Shows directory contents via `eza` when tab-completing `cd`.
- **Zoxide preview**: Directory preview when completing `z` (zoxide) paths.
- **File preview**: Shows file contents via `bat` during tab completion.
- **Command preview**: Shows man page / path info for command completions.
- **Group switching**: `<` and `>` keys switch between completion groups.

## Color Scheme

Custom Rose Pine-inspired color palette applied to both FZF and fzf-tab.

## Integrations (Overlaps)

- **[BAT](bat)**: Primary file previewer for FZF.
- **[ZSH](zsh)**: Keybindings and fzf-tab integration are configured in `.zshrc`.
- **[eza](https://eza.rocks/)**: Directory previews in fzf-tab.

---
[Home](home)
