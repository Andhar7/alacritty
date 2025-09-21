# Alacritty Configuration

This repository contains configuration files and themes for [Alacritty](https://alacritty.org/), a fast, cross-platform, OpenGL terminal emulator.

## 📁 Repository Structure

```
.
├── README.md               # This documentation file
├── setup.md               # Complete setup guide for Alacritty
├── alacritty.toml         # Main Alacritty configuration file
└── themes/                # Collection of Alacritty themes
    ├── LICENSE            # License for the themes collection
    ├── README.md          # Themes documentation
    ├── print_colors.sh    # Script to preview theme colors
    ├── images/            # Theme preview images
    │   ├── acme.png
    │   ├── afterglow.png
    │   ├── catppuccin_mocha.png
    │   ├── dracula.png
    │   ├── gruvbox_dark.png
    │   └── ... (100+ theme previews)
    └── themes/            # Theme configuration files
        ├── acme.toml
        ├── afterglow.toml
        ├── catppuccin_mocha.toml
        ├── coolnight.toml
        ├── dracula.toml
        ├── gruvbox_dark.toml
        └── ... (100+ themes)
```

## 📄 File Documentation

### `alacritty.toml`

The main configuration file for Alacritty written in TOML format. This file contains:

- **General Settings**: Theme imports and global configuration
- **Environment Variables**: Terminal environment setup
- **Window Configuration**: Padding, dimensions, decorations, and opacity
- **Font Settings**: Font family and size configuration

#### Current Configuration Highlights:

```toml
[general]
import = ["~/.config/alacritty/themes/themes/coolnight.toml"]

[env]
TERM = "xterm-256color"

[window]
padding.x = 10
padding.y = 10
dimensions = { columns = 181, lines = 42 }
decorations = "Buttonless"
opacity = 0.7
blur = true
option_as_alt = "Both"

[font]
normal.family = "MesloLGS Nerd Font Mono"
size = 18
```

### `setup.md`

A comprehensive step-by-step guide for setting up Alacritty on macOS. The guide covers:

1. **Prerequisites**: Terminal setup and zsh configuration
2. **Dependencies**: Homebrew, Git, and Nerd Fonts installation
3. **Alacritty Installation**: Installation via Homebrew
4. **Configuration**: Creating and customizing the config file
5. **Theming**: Setting up colorschemes and themes
6. **Shell Enhancement**: Powerlevel10k, zsh plugins, and utilities
7. **Terminal Multiplexing**: tmux setup and configuration

**Source**: Based on [Josean Martinez's tutorial](https://www.josean.com/posts/how-to-setup-alacritty-terminal)

### `themes/` Directory

This directory contains the official [Alacritty Theme Collection](https://github.com/alacritty/alacritty-theme) with:

- **100+ Themes**: A wide variety of color schemes for different preferences
- **Preview Images**: Visual previews of each theme in the `images/` folder
- **Theme Files**: TOML configuration files for each theme
- **Preview Script**: `print_colors.sh` for testing themes in terminal

#### Popular Themes Include:

- **Dark Themes**: Dracula, Gruvbox Dark, Catppuccin Mocha, Nord, Tokyo Night
- **Light Themes**: Gruvbox Light, Catppuccin Latte, Solarized Light
- **Custom Themes**: Coolnight (featured in setup guide)

## 🚀 Quick Start

1. **Follow the Setup Guide**: Read `setup.md` for complete installation instructions
2. **Clone Themes** (if not already done):
   ```bash
   cd ~/.config/alacritty
   git clone https://github.com/alacritty/alacritty-theme themes
   ```
3. **Choose a Theme**: Browse `themes/images/` for visual previews
4. **Apply a Theme**: Edit the import section in `alacritty.toml`:
   ```toml
   [general]
   import = ["~/.config/alacritty/themes/themes/YOUR_THEME.toml"]
   ```

## 🎨 Theme Usage

### Applying a Theme

To change themes, modify the import section in your `alacritty.toml`:

```toml
[general]
import = [
    "~/.config/alacritty/themes/themes/dracula.toml"
]
```

### Popular Theme Examples

```toml
# Dark themes
import = ["~/.config/alacritty/themes/themes/dracula.toml"]
import = ["~/.config/alacritty/themes/themes/gruvbox_dark.toml"]
import = ["~/.config/alacritty/themes/themes/catppuccin_mocha.toml"]

# Light themes
import = ["~/.config/alacritty/themes/themes/gruvbox_light.toml"]
import = ["~/.config/alacritty/themes/themes/catppuccin_latte.toml"]

# Custom theme
import = ["~/.config/alacritty/themes/themes/coolnight.toml"]
```

### Preview Themes

Use the included script to preview themes:

```bash
cd ~/.config/alacritty/themes
./print_colors.sh
```

## ⚙️ Configuration Tips

### Font Configuration

Ensure you have a Nerd Font installed for proper icon display:

```bash
# Install Meslo Nerd Font (recommended)
brew install font-meslo-lg-nerd-font

# Other popular Nerd Fonts
brew install font-fira-code-nerd-font
brew install font-jetbrains-mono-nerd-font
```

### Window Settings

Customize window appearance:

```toml
[window]
padding.x = 10              # Horizontal padding
padding.y = 10              # Vertical padding
decorations = "Buttonless"  # Remove title bar buttons
opacity = 0.7               # Window transparency (0.0 - 1.0)
blur = true                 # Background blur effect
```

### Performance Optimization

For better performance on older hardware:

```toml
[window]
opacity = 1.0    # Disable transparency
blur = false     # Disable blur effects
```

## 🔗 Related Resources

- **Alacritty Official Documentation**: [https://alacritty.org/config-alacritty.html](https://alacritty.org/config-alacritty.html)
- **TOML Format Guide**: [https://toml.io/en/v1.0.0](https://toml.io/en/v1.0.0)
- **Alacritty Theme Repository**: [https://github.com/alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
- **Nerd Fonts**: [https://www.nerdfonts.com/](https://www.nerdfonts.com/)
- **Powerlevel10k**: [https://github.com/romkatv/powerlevel10k](https://github.com/romkatv/powerlevel10k)

## 📝 License

- **Configuration Files**: Personal configuration files are provided as-is
- **Themes Collection**: Licensed under the terms specified in `themes/LICENSE`
- **Setup Guide**: Content adapted from [Josean Martinez's tutorial](https://www.josean.com/posts/how-to-setup-alacritty-terminal)

## 🤝 Contributing

Feel free to:

- Suggest improvements to the configuration
- Report issues with the setup guide
- Share custom theme configurations
- Submit documentation improvements

---

**Last Updated**: September 2025  
**Alacritty Version**: 0.13.x compatible  
**Platform**: macOS (primarily), with cross-platform compatibility
