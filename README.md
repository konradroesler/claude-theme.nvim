# claude-theme.nvim

A dark Neovim colorscheme that looks like the code blocks in Claude's output.

![claude-theme in Neovim](assets/screenshot.png)

I realize that making a good colorscheme is actually pretty hard.

## Installation

Requires Neovim 0.8+ with `termguicolors` enabled.

**[lazy.nvim](https://github.com/folke/lazy.nvim)**

```lua
{
  "konradroesler/claude-theme.nvim",
  lazy = false,
  priority = 1000,
  config = function()
    vim.o.termguicolors = true
    vim.cmd.colorscheme("claude-theme")
  end,
}
```

**vim.pack (Neovim 0.12+)**

```lua
vim.pack.add({ "https://github.com/konradroesler/claude-theme.nvim" })
vim.o.termguicolors = true
vim.cmd.colorscheme("claude-theme")
```

## Palette

| Role       | Color     |
| ---------- | --------- |
| Background | `#1a1a1a` |
| Foreground | `#EAECF0` |
| Comment    | `#818898` |
| Keyword    | `#CC7BF4` |
| String     | `#9be963` |
| Number     | `#5EEDED` |
| Function   | `#70B8FF` |
| Type       | `#FBAD60` |

The colors live in [`lua/claude-theme/palette.lua`](lua/claude-theme/palette.lua) and the highlight groups in [`lua/claude-theme/groups.lua`](lua/claude-theme/groups.lua). Both the classic Vim syntax groups and the Treesitter `@` captures are covered.

## License

[MIT](LICENSE)
