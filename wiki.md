# Installation

Follow these steps to install and configure NEOVIM-config on your system.

## Prerequisites
- Neovim installed.
- Git installed.

## Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/damianp91/NEOVIM-config.git ~/.config/nvim


#### **Basic Configuration**
```markdown
# Basic Configuration

Learn how to customize your NEOVIM-config setup.

## Keybindings
- `<Leader>` is set to `,` (comma).
- Use `,fs` to save a file.
- Use `,q` to quit Neovim.

## Customization
Edit the `init.lua` file in `~/.config/nvim` to customize your setup.

# Recommended Plugins

Here are some plugins included in NEOVIM-config, managed by **lazy.nvim**:

- **lazy.nvim**: Plugin manager.
- **nvim-tree.lua**: File explorer.
- **telescope.nvim**: Fuzzy finder.
- **nvim-cmp**: Auto-completion.
- **mason.nvim**: Package manager for LSPs, linters, and formatters.