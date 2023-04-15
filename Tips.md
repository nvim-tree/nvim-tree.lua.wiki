# Create A Directory

You can add a directory by adding a `/` at the end of the path.

Entering multiple directories `BASE/foo/bar/baz` will add directory foo, then bar and add a file baz to it.

# Change Window Options

You can update tree local window options for the tree by setting

```lua
require("nvim-tree.view").View.winopts.MY_OPTION = MY_OPTION_VALUE
```

# Toggle Tree Without Focusing Explorer

`toggle()` takes table as an argument, `focus` key (`boolean`, `true` by default), controls whether explorer should be focused after opening, see `:help nvim-tree.api.tree.toggle()`

```lua
require("nvim-tree.api").tree.toggle({focus=false})
```

# Vinegar

You can allow nvim-tree to behave like vinegar: `:help nvim-tree-vinegar`

# Open On The Left

If you `:set nosplitright`, the files will open on the left side of the tree, placing the tree window in the right side of the file you opened.

# Hide .git Directory

You can hide the `.git` folder via a custom filter, see `:help nvim-tree.filters.custom`

```lua
filters = { custom = { "^.git$" } }
```

# Disable Icons

To disable the display of icons see `:help nvim-tree.renderer.icons.show`

# Netrw Keeps Popping Up

Eagerly disable Netrw: `:help nvim-tree.disable_netrw`

# Open vim-startify along with nvim-tree.lua on startup/setup


If you are using `init.lua`:
```lua
require("nvim-tree").setup{
  open_on_setup = true,
  ignore_buffer_on_setup = true,
}
```

If you are using `init.vim`:
```vim
lua << EOF
require("nvim-tree").setup{
  open_on_setup = true,
  ignore_buffer_on_setup = true,
}
EOF
```

Why this? Because, only `open_on_setup = true,` opens nvim-tree.lua on startup but doesn't open vim-startify

While `open_on_setup = true,` **&** `ignore_buffer_on_setup = true,` opens vim-startify along with nvim-tree.lua and puts the cursor in the vim-startify window

# Don't Open nvim-tree When Creating Git Commit Message

Opening nvim-tree on setup adds little value when executing `git commit ...` and can be annoying when using `update_focused_file`. Stop it:

```lua
open_on_setup = true,
open_on_setup_file = true,
ignore_ft_on_setup = {
  "gitcommit",
},
```

# Fixing vertical split in windows terminal

Windows terminal uses `ctrl-v` for paste which conflicts with the default mapping for vertical split in nvim-tree resulting in the following error: `Error executing lua: vim/_editor.lua:0: Vim:E21: Cannot make changes, 'modifiable' is off^@stack traceback:^@^I[C]: in function 'nvim_put'^@^Ivim/_editor.lua: in function <vim/_editor.lua:0>` when trying to perform a vertical split. This can be fixed by remapping paste in windows terminal.

Go to Windows Terminal Settings -> Actions and then change the mapping for paste from `ctrl-v` to `ctrl-shift-v`.
