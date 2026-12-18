# dotfiles

My Linux (CachyOS + niri) config backup. Everything lives in `configs/`, one folder per app, mirroring `~/.config/<app>`.

| Folder | App |
|---|---|
| `niri` | Wayland compositor (split into `cfg/*.kdl`) |
| `noctalia` | Shell / bar |
| `nvim` | Neovim (LazyVim) |
| `fish` | Fish shell |
| `starship.toml` | Prompt |
| `alacritty` | Terminal |
| `zellij`, `tuios` | Multiplexers |
| `lazygit`, `micro`, `umbriel` | Tools / editors |
| `easyeffects`, `dconf` | Audio, GNOME settings (`dconf load / < configs/dconf/user`) |
| `rog`, `environment.d`, `mimeapps.list`, `git`, `gitconfig` | Misc system/user config |

## Restore

```sh
git clone https://github.com/ishanshre/Hyprland-dots.git ~/my-dots
cd ~/my-dots/configs
for d in */ ; do ln -sfn "$PWD/${d%/}" ~/.config/"${d%/}"; done
ln -sf "$PWD/starship.toml" ~/.config/starship.toml
ln -sf "$PWD/mimeapps.list" ~/.config/mimeapps.list
ln -sf "$PWD/gitconfig" ~/.gitconfig   # re-add your user.email
```

Back up your existing `~/.config/<app>` folders first. The loop replaces them with symlinks.
