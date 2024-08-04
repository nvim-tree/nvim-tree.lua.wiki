# Getting Started

[Fork](https://github.com/nvim-tree/nvim-tree.lua/fork) this repo and read through [CONTRIBUTING.md](https://github.com/nvim-tree/nvim-tree.lua/blob/master/CONTRIBUTING.md)

# Clean Room

It is strongly advised to develop in a "clean room" using the minimal configuration, so that your plugins and other customisations don't interfere with nvim-tree.

See [bug report](https://github.com/nvim-tree/nvim-tree.lua/issues/new?assignees=&labels=bug&template=bug_report.yml) for some background on the minimal configuration.

```sh
cp .github/ISSUE_TEMPLATE/nvt-min.lua /tmp
```

Change

```lua
      "nvim-tree/nvim-tree.lua",
```

to your fork e.g.

```lua
      "~/src/nvim-tree.lua.myfork",
```

Run with

```sh
nvim -nu /tmp/nvt-min.lua
```

# Lua Language Server

[luals](https://luals.github.io) is strongly advised during development. It provides autocomplete, navigation etc. as well as diagnostics.

`scripts/luals-check-.sh` is run during CI and must return no issues.

See [https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md#lua_ls](nvim-lspconfig quickstart config)

# Debug Logging

Using `print` can be a little problematic when there are many messages.

See `:help nvim-tree.log`

Enable dev type:
```lua
    log = {
      enable = true,
      truncate = true,
      types = {
        all = false,
        config = false,
        copy_paste = false,
        dev = true,
        diagnostics = false,
        git = false,
        profile = false,
        watcher = false,
      },
    },
```

Require the logger:
```lua
local log = require "nvim-tree.log"
```

Add string.format style log lines e.g.:
```lua
log.line("dev", "do_copy uid %d '%s' -> '%s'", source_stats.uid, source, destination)
```

Watch:
```sh
tail -F ${XDG_STATE_HOME}/nvim/nvim-tree.log
```

# Re-running setup

Setup may be run many times by the user and you are encouraged to test it.

```lua
:lua _G.setup()
```

# OS Feature Flags

[Script](https://github.com/nvim-tree/nvim-tree.lua/issues/2467#issuecomment-1763229460) run by [various users ~2023 10](https://github.com/nvim-tree/nvim-tree.lua/issues?q=is%3Aissue+has.lua.gz) to evaluate `vim.fn.has` for all known feature flags from [src/nvim/eval/funcs.c](https://github.com/neovim/neovim/blob/a6e74c1f0a2bbf03f5b99c167b549018f4c8fb0d/src/nvim/eval/funcs.c#L3052)

Notable:

## Linux

```
linux=1
mac=0
macunix=0
osx=0
osxdarwin=0
unix=1
win32=0
win64=0
wsl=0
```

## WSL

```
linux=1
mac=0
macunix=0
osx=0
osxdarwin=0
unix=1
win32=0
win64=0
wsl=1
```

## PowerShell

```
linux=0
mac=0
macunix=0
osx=0
osxdarwin=0
unix=0
win32=1
win64=1
wsl=0
```

nvim-qt also: `gui_running=1`

## macOS

```
linux=0
mac=1
macunix=1
osx=1
osxdarwin=1
unix=1
win32=0
win64=0
wsl=0
```

## Cygwin

Unknown

## msys2

```
linux=0
mac=0
macunix=0
osx=0
osxdarwin=0
unix=0
win32=1
win64=1
wsl=0
```
