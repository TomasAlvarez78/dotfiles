# Dotfiles (chezmoi)

Cross-platform macOS + Arch/CachyOS Linux dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## What's Included

- **Kitty** (`~/.config/kitty/`): Catppuccin Mocha (`catppuccin-mocha.conf`), `JetBrainsMono Nerd Font` (`14.0` on macOS, `12.0` on Linux), `0.85` opacity + blur, bottom slanted powerline tab bar, Wayland integration on Linux, and OS-aware tab shortcuts (`cmd` on macOS, `alt`/`ctrl+alt`/`ctrl+shift` on Linux).
- **Starship** (`~/.config/starship.toml`): Catppuccin Mocha powerline prompt with OS symbols for macOS, CachyOS, Arch, and Linux.
- **Zsh + Oh My Zsh** (`~/.zshrc`, `~/.zshenv`): Starship Catppuccin Mocha prompt (falls back to `agnoster` if Starship is unavailable), OMZ dev plugins (`git`, `fzf`, `docker`, `kubectl`, `mvn`, `python`, `npm`, `sudo`, `copypath`, `extract`, `colored-man-pages`, plus `brew` on macOS), `zsh-autosuggestions`, `zsh-history-substring-search`, `zsh-syntax-highlighting`, Catppuccin Mocha `fzf` + `fd`, modern CLI aliases (`eza`, `bat`, `zoxide`, `lazygit`, `btop`, `nvim`), Arch/CachyOS pacman helpers on Linux, NVM, SDKMAN, and automatic sourcing of untracked `~/.zshrc.local` for machine-local secrets/overrides.
- **LazyVim** (`~/.config/nvim/`): Catppuccin Mocha transparent theme (with transparent floats & full plugin integrations), Snacks hidden/ignored file picker settings, Markdown extra (`lazyvim.json`), and `lazy-lock.json`.
- **Herdr CLI & Herdr App** (`~/.config/herdr/`, `~/.config/herdr-app/`): Catppuccin Mocha theme (`catppuccin-mocha.json` + CLI `catppuccin`), `JetBrainsMono Nerd Font` (`14` / zoom `1.2` on macOS, `12` / zoom `1.0` on Linux), custom `bento-glass` frosted-card layout (plus `main-insights` backup) with configurable **Settings → Look** controls, and community/custom mods (`insights` with OS-auto-detected `runtime.json.tmpl`, `pr-reviews`, `agenttrail`, `sheet-tabs-custom`).
- **Git** (`~/.gitconfig`): user config and Git LFS filter.
- **Bootstrap script** (`run_once_before_install-packages.sh.tmpl`): installs packages (`kitty`, `neovim`, `starship`, `eza`, `bat`, `fzf`, `fd`, `ripgrep`, `zoxide`, `lazygit`, `btop`, `git-lfs`, Zsh plugins), `JetBrainsMono Nerd Font`, and Oh My Zsh on macOS (`brew`) and Arch/CachyOS (`pacman`).

## Setup on a New Machine

### Arch / CachyOS Linux
```bash
sudo pacman -S --needed chezmoi git
chezmoi init --apply TomasAlvarez78
```

### macOS
```bash
brew install chezmoi
chezmoi init --apply TomasAlvarez78
```

## Day-to-Day Usage

```bash
# Edit a managed config directly via chezmoi
chezmoi edit ~/.zshrc
chezmoi diff
chezmoi apply

# Or, if you edited a non-template file in $HOME directly, pull changes back into chezmoi:
chezmoi re-add

# Commit and push changes to GitHub:
chezmoi cd
git add -A && git commit -m "Update configs" && git push

# Sync latest changes onto another machine:
chezmoi update
```
