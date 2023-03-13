# Plugins

Required

* `nvim-tree/nvim-tree.lua`

Recommended

* `nvim-tree/nvim-web-devicons` file icons 

[Extensions](./Extension-Plugins)

* `antosha417/nvim-lsp-file-operations` LSP file operation handling
* `echasnovski/mini.base16` base16 colours

# Plugin Managers

Please add unlisted plugin managers to this page.

## [packer](https://github.com/wbthomason/packer.nvim)

```lua
use {
  'nvim-tree/nvim-tree.lua',
  requires = {
    'nvim-tree/nvim-web-devicons', -- optional
  },
  tag = 'nightly' -- optional, updated every week. (see issue #1193)
}
```

## [vim-plug](https://github.com/junegunn/vim-plug)

```vim
Plug 'nvim-tree/nvim-web-devicons' " optional
Plug 'nvim-tree/nvim-tree.lua'
```

## [lazy](https://github.com/folke/lazy.nvim.git)

Importing file below or directory it is contained on lazy setup.
```lua
return {
  "nvim-tree/nvim-tree.lua",
  version = "*",
  dependencies = {
    "nvim-tree/nvim-web-devicons",
  },
  config = function()
    require("nvim-tree").setup {}
  end,
}
```