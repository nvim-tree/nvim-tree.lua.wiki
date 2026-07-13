# Plugins

Required

* `nvim-tree/nvim-tree.lua`

Recommended

* `nvim-tree/nvim-web-devicons` file icons 

Optional

* [Integrations](./Integrations-And-Extension-Plugins#integrations)
* [Extension Plugins](./Integrations-And-Extension-Plugins#extension-plugins)
* [Color Schemes](./Integrations-And-Extension-Plugins#color-schemes)

## Neovim Plugin Manager

### [vim.pack](https://neovim.io/doc/user/pack.html#vim.pack) - Neovim 0.12+ Native Plugin Manager - Preferred
```lua
vim.pack.add({
  { src = 'https://github.com/nvim-tree/nvim-web-devicons' }, -- optional
  { src = 'https://github.com/nvim-tree/nvim-tree.lua' },
})

```

## Operating System Package

Ensure that your neovim plugin manager is not managing these plugins.

### [Arch Linux](https://archlinux.org/)

* [neovim-tree-lua-git](https://aur.archlinux.org/packages/neovim-tree-lua-git)
* [neovim-web-devicons-git](https://aur.archlinux.org/packages/neovim-web-devicons-git) (optional)

# Lazy Loading

Lazy loading is not recommended.

nvim-tree `setup` is very inexpensive, doing little more than validating and setting configuration. There's no performance benefit for lazy loading.

Lazy loading can be problematic due to the somewhat nondeterministic startup order of plugins, session managers, netrw, `"VimEnter"` event etc.

# Older neovim Versions

If you cannot use the required version of nvim-tree you may use an older version via tag:

* `compat-nvim-0.9`
* `compat-nvim-0.8`
* `compat-nvim-0.7`
* `compat-nvim-0.6`

Please note that these compatibility versions are not maintained or updated.

