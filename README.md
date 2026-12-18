# dotfiles

My config backup, cleaned up for macOS. Everything lives in `configs/`, one folder per app, mirroring `~/.config/<app>`.

| Folder | App |
|---|---|
| `nvim` | Neovim (LazyVim) |
| `fish` | Fish shell (portable: Linux + macOS) |
| `starship.toml` | Prompt |
| `alacritty` | Terminal |
| `zellij`, `tuios` | Multiplexers |
| `micro`, `umbriel`, `umbriel_back` | Editors / tools |
| `git`, `gitconfig` | Git config |

## Restore (copy, no symlinks)

```sh
cd configs
cp fish/config.fish ~/.config/fish/
cp starship.toml ~/.config/starship.toml
cp -R zellij ~/.config/zellij
mkdir -p ~/.config/git && cp git/ignore ~/.config/git/ignore
cp gitconfig ~/.gitconfig   # then: git config --global user.email <you>
```
