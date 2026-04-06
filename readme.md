# dotfiles

Minimal zsh setup for new servers.

This repo keeps a small, repeatable shell environment:
- `.zshrc` for shell config
- `bootstrap.sh` to install dependencies and link files
- `.p10k.zsh` if you want the same Powerlevel10k prompt everywhere

## Setup

Clone the repo and run the bootstrap script:

```bash
git clone <your-repo-url> ~/.dotfiles
bash ~/.dotfiles/bootstrap.sh
exec zsh
```

## Files

- `bootstrap.sh` installs Oh My Zsh, Powerlevel10k, and zsh plugins
- `.zshrc` contains the main zsh configuration
- `.p10k.zsh` is optional and stores prompt styling

## Notes

- History is stored in `~/.zsh_history` so it can be shared across sessions
- `~/.zshrc.local` can be used for machine-specific settings and is not required
- Existing `~/.zshrc` and `~/.p10k.zsh` are backed up before replacement
