Examples of user's setups.

Please add your own, along with a link to the source containing your `require("nvim-tree").setup`

### [@Lutalli](https://github.com/lutalli)

<details>
  <summary>Configuration</summary>
  
```lua
local function open_win_config_func()
    local scr_w = vim.opt.columns:get()
    local scr_h = vim.opt.lines:get()
    local tree_w = 80
    local tree_h = math.floor(tree_w * scr_h / scr_w)
    return {
	border = "double",
	relative = "editor",
	width = tree_w,
	height = tree_h,
	col = (scr_w - tree_w) / 2,
	row = (scr_h - tree_h) / 2
    }
end

require("nvim-tree").setup {
    view = {
	signcolumn = "yes",
	float = {
	    enable = true,
	    open_win_config = open_win_config_func
	},
	cursorline = false
    },
    modified = {
	enable = true
    },
    renderer = {
	indent_width = 3,
	icons = {
	    show = {
		hidden = true
	    },
	    git_placement = "after",
	    bookmarks_placement = "after",
	    symlink_arrow = " -> ",
	    glyphs = {
		folder = {
		    arrow_closed = " ",
		    arrow_open = " ",
		    default = "",
		    open = "",
		    empty = "",
		    empty_open = "",
		    symlink = "",
		    symlink_open = ""
		},
		default = "󱓻",
		symlink = "󱓻",
		bookmark = "",
		modified = "",
		hidden = "󱙝",
		git = {
		    unstaged = "×",
		    staged = "",
		    unmerged = "󰧾",
		    untracked = "",
		    renamed = "",
		    deleted = "",
		    ignored = "∅"
		}
	    }
	}
    },
    filters = {
	git_ignored = false
    },
    hijack_cursor = true,
    sync_root_with_cwd = true
}
```

</details>

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/187a1e61-f572-463f-96b3-50aaf5887ba3" />

### [@kyazdani42](https://www.github.com/kyazdani42)

![alt text](https://user-images.githubusercontent.com/17254073/195207043-e1829a8b-7e73-4f7a-97b2-f65dc31387ce.png "kyazdani42 tree")

### [@alex-courtis](https://www.github.com/alex-courtis)

Source: [nvim-tree.lua](https://github.com/alex-courtis/arch/blob/b5f24e0e7b6554b338e40b3d60f1be437f273023/config/nvim/lua/amc/nvim-tree.lua)

<img src="https://user-images.githubusercontent.com/17254073/195207031-f06d1430-4778-4ab5-89e3-7e53a8bb73d2.png" alt="alex-courtis tree" width="139" height="513">

### akin909

![alt text](https://user-images.githubusercontent.com/17254073/195207056-46163330-a5b0-40ec-ab4a-16a9589076f9.png "akin909 tree")

### [@stsewd](https://www.github.com/stsewd)

![alt text](https://user-images.githubusercontent.com/17254073/195207071-b3bc5933-8b82-413b-8a27-02eab19ce01c.png "stsewd tree")

### [@reyhankaplan](https://www.github.com/reyhankaplan)

![alt text](https://user-images.githubusercontent.com/17254073/195207077-6bc4eddc-11b2-4d9d-9bdb-ea72f8307360.png "reyhankaplan tree")

### [@almo7aya](https://www.github.com/almo7aya)
> nvim-tree on floating mode

![alt text](https://user-images.githubusercontent.com/17254073/195207307-2dfdad07-0284-4380-b5b8-f2df36c16cec.png "almo7aya tree")

### [@ItsTerm1n4l](https://github.com/ItsTerm1n4l)
> Always WIP

![screenshot_2022-12-03_14-43-36_528599156](https://user-images.githubusercontent.com/118511626/205446629-8e170534-d964-49fb-882b-021f0c97f614.png)

### [@hinell](https://github.com/hinell)
> _See also a [video demo](https://user-images.githubusercontent.com/8136158/233742234-c4f4bb4b-1927-4ab4-b0cc-779c64a0e1b1.mov)_
![image](https://github.com/nvim-tree/nvim-tree.lua/assets/8136158/594e5fcf-1a58-4060-b5fa-618f3dee2bff)

### [@ZeddNyx](https://github.com/Zeddnyx/znvim)
Float and simply ui with gruvbox theme
![preview](https://imgur.com/6D6z71P.png)

### [@cpea2506](https://github.com/cpea2506)
A simple floating window on the right. Source: [nvimtree.lua](https://github.com/cpea2506/nvim/blob/main/lua/pea/plugins/nvimtree.lua)

<img width="1424" alt="Screenshot 2025-03-02 at 00 24 32" src="https://github.com/user-attachments/assets/82987963-2b83-42ba-86c6-11b879f45e05" />
