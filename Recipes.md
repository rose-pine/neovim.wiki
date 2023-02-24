## Lovely statusline

> Feel free to change "love" to your favourite Rosé Pine accent colour

<img width="705" alt="Screenshot 2023-02-23 at 14 31 40" src="https://user-images.githubusercontent.com/1474821/221023421-2f57284e-5b40-4cec-967d-9d5a18ce7128.png">


```lua
vim.opt.laststatus = 2 -- Or 3 for global statusline
vim.opt.statusline = " %f %m %= %l:%c ♥ "

require("rose-pine").setup({
	highlight_groups = {
		StatusLine = { fg = "love", bg = "love", blend = 10 },
		StatusLineNC = { fg = "subtle", bg = "surface" },
	},
})
```

## Transparent telescope.nvim

> This example uses "base" instead of "none" in some cases to match our [kitty theme](https://github.com/rose-pine/kitty) and kitty's [background opacity](https://sw.kovidgoyal.net/kitty/conf/#opt-kitty.background_opacity) feature

Remove selected background and use foreground + bright caret to distinguish current selection.

<img width="1440" alt="Screenshot 2023-02-23 at 14 02 47" src="https://user-images.githubusercontent.com/1474821/221020548-c621dbcd-e593-4c4e-b825-b0bcf3907f79.png">

```lua
require("rose-pine").setup({
	highlight_groups = {
		TelescopeBorder = { fg = "highlight_high", bg = "none" },
		TelescopeNormal = { bg = "none" },
		TelescopePromptNormal = { bg = "base" },
		TelescopeResultsNormal = { fg = "subtle", bg = "none" },
		TelescopeSelection = { fg = "text", bg = "base" },
		TelescopeSelectionCaret = { fg = "rose", bg = "rose" },
	},
})
```
