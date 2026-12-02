# Dotfiles (chezmoi)

Cross-platform macOS + Arch/Manjaro Linux dotfiles managed with [chezmoi](https://www.chezmoi.io/).

## What's Included

- **Kitty** (`~/.config/kitty/`): Catppuccin Mocha theme, `JetBrainsMono Nerd Font`, transparency/blur, rounded powerline tab bar, and OS-aware tab shortcuts (`cmd` on macOS, `alt`/`ctrl+alt` on Linux).
- **Zsh + Oh My Zsh** (`~/.zshrc`, `~/.zshenv`): `agnoster` theme, `zsh-syntax-highlighting`, `zsh-autosuggestions`, NVM, SDKMAN, aliases (`top=btop`, `vi/vim=nvim`), and automatic sourcing of untracked `~/.zshrc.local` for machine-local secrets/overrides.
- **LazyVim** (`~/.config/nvim/`): Catppuccin Mocha transparent theme, Snacks hidden/ignored file picker settings, and `lazy-lock.json`.
- **Git** (`~/.gitconfig`): user config and Git LFS filter.
- **Bootstrap script** (`run_once_before_install-packages.sh.tmpl`): installs packages, `JetBrainsMono Nerd Font`, and Oh My Zsh on macOS (`brew`) and Arch/Manjaro (`pacman`).

## Setup on a New Machine

### Arch / Manjaro Linux
```bash
sudo pacman -S --needed chezmoi git
chezmoi init --apply <your-github-username>
```

### macOS
```bash
brew install chezmoi
chezmoi init --apply <your-github-username>
```

## Day-to-Day Usage

```bash
# Edit a managed config directly via chezmoi
chezmoi edit ~/.zshrc
chezmoi diff
chezmoi apply

# Or, if you edited a file in $HOME directly, pull changes back into chezmoi:
chezmoi re-add

# Commit and push changes to GitHub:
chezmoi cd
git add -A && git commit -m "Update configs" && git push

# Sync latest changes onto another machine:
chezmoi update
```
