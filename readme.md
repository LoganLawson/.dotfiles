# Dotfiles

Personal config for Windows + WSL. Started from this [udemy course](https://www.udemy.com/course/dotfiles-from-start-to-finish-ish/).

## What's here

| File | Where it goes | How |
|---|---|---|
| `packages.winget.yaml` | Windows apps | `winget configure` |
| `zshrc` | `~/.zshrc` (WSL) | dotbot (`./install`) |
| `gitconfig` | `~/.gitconfig` (WSL) | dotbot (`./install`) |

## Windows

On a fresh machine:

```powershell
winget install Git.Git
git clone https://github.com/LoganLawson/.dotfiles.git $HOME\.dotfiles
winget configure -f $HOME\.dotfiles\packages.winget.yaml
```

Day to day:

- **Add an app:** add a block to `packages.winget.yaml`, then re-run `winget configure -f packages.winget.yaml`.
- **Remove an app:** set `ensure: Absent` on its entry, re-run, then delete the entry. Deleting the entry alone does *not* uninstall it.
- **Update everything:** `winget upgrade --all`.
- **Preview / check:** `winget configure show -f ...` / `winget configure validate -f ...`.

IT-managed apps (Office, Teams, Edge, etc.) and runtimes are deliberately left out — see the comment at the top of the YAML.

## WSL

Clone separately inside WSL (don't use the Windows copy via `/mnt/c`):

```bash
git clone --recursive https://github.com/LoganLawson/.dotfiles.git ~/.dotfiles
cd ~/.dotfiles && ./install
```

dotbot symlinks the rc files into `~`, configured in `install.conf.yaml`.
