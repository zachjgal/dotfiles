# dotfiles

My macOS dotfiles, managed with [chezmoi](https://www.chezmoi.io).

## New machine setup

Run these in order in Terminal.

**1. Install Homebrew**

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**2. Install the tools these configs expect**

```bash
brew install chezmoi gh starship zsh-syntax-highlighting && brew install --cask kitty
```

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended --keep-zshrc
```

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
```

**3. Apply the dotfiles**

```bash
chezmoi init --apply zachjgal
```

**4. Sign in to GitHub** (`.gitconfig` uses `gh` for git credentials)

```bash
gh auth login
```

Open a new terminal and you're done.

## Day to day

| Task | Command |
| --- | --- |
| Edit a managed file | `chezmoi edit ~/.zshrc` then `chezmoi apply` |
| Pick up edits made directly to a file | `chezmoi re-add` |
| Start tracking a new file | `chezmoi add ~/.config/foo` |
| See what `apply` would change | `chezmoi diff` |
| Commit and push | `chezmoi cd`, then `git add -A && git commit -m "..." && git push` |
| Pull changes onto another machine | `chezmoi update` |
