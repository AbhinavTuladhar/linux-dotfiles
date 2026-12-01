# 🐧 Linux Dotfiles

Personal Linux desktop configuration built around a modern Wayland setup — Hyprland, Niri and Umbriel — with a matching terminal, shell and system-utility stack.

## 📦 Included Configs

| Config              | Description                                                        |
| ------------------- | ------------------------------------------------------------------ |
| **btop**            | Resource monitor (CPU, memory, network, disks) with custom themes  |
| **Burn-My-Windows** | Window open/close animations                                       |
| **caelestia**       | Desktop shell configuration for Hyprland (Midnight Shell fork)     |
| **cava**            | Audio visualizer for the terminal, with shaders and themes         |
| **fastfetch**       | System information fetcher                                         |
| **hypr**            | Hyprland window manager (modular Lua-based config)                 |
| **hyprpanel**       | Custom panel for Hyprland **(unused)**                             |
| **kitty**           | GPU-accelerated terminal emulator                                  |
| **niri**            | Scrollable-tiling Wayland compositor (modular KDL config)          |
| **noctalia**        | Customisable Wayland shell, plugins and colorschemes               |
| **nvim**            | Neovim editor configuration (LazyVim)                              |
| **strawberry**      | Strawberry music player settings                                   |
| **umbriel**         | Umbriel compositor configuration (TOML modules)                    |
| **waybar**          | Highly customizable Wayland status bar **(unused)**                |
| **wlogout**         | Wayland logout menu **(unused)**                                   |
| **wofi**            | Application launcher / menu for Wayland **(unused)**               |
| **zsh**             | Zsh shell config (`.zshrc`) and Powerlevel10k prompt (`.p10k.zsh`) |

## 🛠️ Requirements

At minimum you need a Wayland-compatible compositor:

- **[Hyprland](https://hyprland.org/)** — primary setup (Caelestia / Hyprpanel / Waybar)
- **[Niri](https://github.com/YaLTeR/niri)** — scrollable tiling (Noctalia)
- **Umbriel** — alternative compositor (config included under `.config/umbriel`)

Common tooling:

- `git`
- `GNU stow` (recommended for symlinking the dotfiles)
- A Nerd Font (e.g. JetBrainsMono Nerd Font)

Shells:

- **Noctalia Shell V5** — works with both Hyprland and Niri
- **Caelestia Shell** _(Hyprland only)_ — this repo uses the fork [Midnight Shell](https://github.com/dim-ghub/midnight-shell)
  - Arch-based: `paru -S midnight-shell-git` or `yay -S midnight-shell-git`

## 🚀 Installation

Clone the repo and symlink the configs with GNU Stow:

```bash
git clone https://github.com/AbhinavTuladhar/linux-dotfiles.git
cd linux-dotfiles
stow --target="$HOME" --ignore='README.md' --ignore='.gitignore' .
```

Or copy the files manually:

```bash
cp -r .config/* ~/.config/
cp .zshrc .p10k.zsh ~/
```

Reload Zsh afterwards:

```bash
source ~/.zshrc
```

## 📁 Repository Layout

```text
.
├── .config/
│   ├── btop/              # btop config + Catppuccin/Noctalia themes
│   ├── burn-my-windows/   # animation profiles
│   ├── caelestia/         # shell settings + per-monitor overrides
│   ├── cava/              # visualizer config, shaders, themes
│   ├── fastfetch/         # fastfetch config and assets
│   ├── hypr/              # hyprland.conf + modular Lua config
│   ├── hyprpanel/         # panel config, modules and styles
│   ├── kitty/             # kitty.conf + active theme
│   ├── niri/              # config.kdl + modules + animation-rotate/
│   ├── noctalia/          # shell config, plugins, colorschemes
│   ├── nvim/              # LazyVim-based Neovim config
│   ├── strawberry/        # music player config
│   ├── umbriel/           # compositor configuration (TOML)
│   ├── waybar/            # bar config + styles
│   ├── wlogout/           # logout layout, icons and styles
│   └── wofi/              # launcher config + styles
├── .gitignore
├── .p10k.zsh              # Powerlevel10k prompt
├── .zshrc                 # Zsh configuration
└── README.md
```
