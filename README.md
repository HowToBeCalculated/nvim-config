# nvim-config

Personal Neovim configuration.

## Install

Install the basics in Termux:

```sh
pkg install git neovim ripgrep fd nodejs python
```

Clone this repo:

```sh
git clone https://github.com/HowToBeCalculated/nvim-config ~/.config/nvim
```

Start Neovim:

```sh
nvim
```

The first launch will install plugins through `lazy.nvim`.

## Layout

```text
init.lua
lua/
  config/
    autocmds.lua
    keymaps.lua
    options.lua
  plugins/
    init.lua
```

