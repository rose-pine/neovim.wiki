## Supported plugins

> Information may be out of date—anyone is welcome to modify this list. If you experience a plugin that is unsupported or could be improved, please create a pull request.

- **[barbar.nvim](https://github.com/romgrk/barbar.nvim)**
- **[dashboard.nvim](https://github.com/glepnir/dashboard-nvim)**
- **[diagnostics](https://neovim.io/doc/user/lsp.html)**
- **[healthcheck](https://neovim.io/doc/user/pi_health.html#health-dev)**
- **[gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)**
- **[indent-blankline.nvim](https://github.com/lukas-reineke/indent-blankline.nvim)**
- **[leap.nvim](https://github.com/ggandor/leap.nvim)**
- **[lsp-highlight-codelens](https://neovim.io/doc/user/lsp.html#lsp-highlight-codelens)**
- **[lspsaga.nvim](https://github.com/tami5/lspsaga.nvim)**
- **[LSP Semantic Token Groups](https://neovim.io/doc/user/lsp.html#lsp-semantic-highlight)**
- **[lsp_signature.nvim](https://github.com/ray-x/lsp_signature.nvim)**
- **[mini.nvim](https://github.com/echasnovski/mini.nvim)**
- **[modes.nvim](https://github.com/mvllow/modes.nvim)**
- **[neogit](https://github.com/TimUntersberger/neogit)**
- **[neorg](https://github.com/nvim-neorg/neorg)**
- **[neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)**
- **[nvim-cmp](https://github.com/hrsh7th/nvim-cmp)**
- **[nvim-dap-ui](https://github.com/rcarriga/nvim-dap-ui)**
- **[nvim-navic](https://github.com/SmiteshP/nvim-navic)**
- **[nvim-notify](https://github.com/rcarriga/nvim-notify)**
- **[nvim-tree.lua](https://github.com/kyazdani42/nvim-tree.lua)**
- **[nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)**
- **[noice.nvim](https://github.com/folke/noice.nvim)**
- **[obsidian.nvim](https://github.com/epwalsh/obsidian.nvim)**
- **[pounce.nvim](https://github.com/rlane/pounce.nvim)**
- **[telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)**
- **[vim.lsp.buf.document_highlight()](https://neovim.io/doc/user/lsp.html#lsp-highlight)**
- **[vimwiki](https://github.com/vimwiki/vimwiki)**
- **[which-key.nvim](https://github.com/folke/which-key.nvim)**

### Plugin configurations

**[bufferline.nvim](https://github.com/akinsho/bufferline.nvim)**

```lua
{
	"akinsho/bufferline.nvim",
	event = "ColorScheme",
	config = function()
		require("bufferline").setup({
			highlights = require("rose-pine.plugins.bufferline")
		})
	end
}
```

**[galaxyline.nvim fork](https://github.com/NTBBloodbath/galaxyline.nvim)**

```lua
-- Access colors via galaxyline's recommended naming
-- @example `highlights.blue`, `highlights.yellow`
local highlights = require("rose-pine.plugins.galaxyline")
```

**[lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)**

```lua
{
	"nvim-lualine/lualine.nvim",
	event = "ColorScheme",
	config = function()
		require("lualine").setup({
			options = {
				--- @usage 'rose-pine' | 'rose-pine-alt'
				theme = "rose-pine"
			}
		})
	end
}
```

**[obsidian.nvim](https://github.com/epwalsh/obsidian.nvim)**

```lua
{
	"epwalsh/obsidian.nvim",
	config = function()
        require("obsidian").setup({
			ui = {
                           hl_groups = require("rose-pine.plugins.obsidian")
			}
		})
	end
}
```


**[toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)**

```lua
{
	"akinsho/toggleterm.nvim",
	event = "ColorScheme",
	config = function()
		require("toggleterm").setup({
			highlights = require("rose-pine.plugins.toggleterm")
		})
	end
}
```