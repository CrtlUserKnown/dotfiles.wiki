# ZSH Configuration

The ZSH shell is the backbone of the developer experience in this project, featuring custom aliases, sophisticated functions, and high-quality syntax highlighting.

## Key Changes

- **Homebrew Integration**: Automatically initializes Homebrew on shell startup.
- **Enhanced History**: Configured with a 10,000-line history file, sharing history across sessions and ignoring duplicates.
- **Completion System**: Rich completion styling with menu selection and case-insensitive matching.
- **Theme**: Uses the `charModel` theme for a clean, informative prompt.
- **Syntax & Suggestions**: Loaded via `zsh-syntax-highlighting` and `zsh-autosuggestions` from Homebrew.
- **Auto-LS Hook**: Automatically runs `ls` when navigating into `.config` or `development` directories.

## Custom Aliases

Commonly used aliases include:
- `ls`, `ll`, `lla`: Uses `eza` for better file listings with icons and colors.
- `mux`: Alias for `tmux`.
- `f`: Quick access to `fzf`.
- **Suffix Aliases**: Automatically opens `.md`, `.rs`, `.py`, `.c`, etc., in Neovim when executed directly.

## Powerful Functions

- `commands`: Lists all available commands, with a `custom` flag to show user-defined aliases and functions.
- `config`: An interactive menu to quickly edit ZSH, Tmux, Ghostty, or Aliases.
- `create`: Scaffolds new projects for Swift, Java/Maven, Rust/Cargo, Crystal, or Git.
- `attach`: Uses [FZF](fzf) to interactively select and attach to a Tmux session.
- `duplicate`: Safely clones files or folders.
- `download`: Intelligent downloader using either `curl` or `wget`.

## Integrations (Overlaps)

- **[FZF](fzf)**: Deeply integrated with custom search commands (`fd`) and preview windows.
- **[BAT](bat)**: Used as the default previewer for file searches in FZF.
- **Editor**: Sets Neovim (`nvim`) as the default `$EDITOR` and `$VISUAL`.

---
[Home](home)
