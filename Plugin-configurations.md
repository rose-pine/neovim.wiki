## bufferline.nvim

```lua
{
  'akinsho/bufferline.nvim',
  event = 'ColorScheme',
  config = function()
    local highlights = require('rose-pine.plugins.bufferline')
    require('bufferline').setup({ highlights = highlights })
  end
}
```

## lualine.nvim

```lua
{
  'nvim-lualine/lualine.nvim',
  event = 'ColorScheme',
  config = function()
    require('lualine').setup({
      options = {
        --- @usage 'rose-pine' | 'rose-pine-alt'
        theme = 'rose-pine'
      }
    })
  end
}
```

## packer.nvim

```lua
use({
    'rose-pine/neovim', 
    as = 'rose-pine',
    config = function()
        vim..cmd('colorscheme rose-pine')
    end
})
```

## Pckr.nvim

```lua
{
    'rose-pine/neovim',
    as = 'rose-pine',
    config = function()
        vim.cmd('colorscheme rose-pine')
    end
};
```

## toggleterm.nvim

```lua
{
  'akinsho/toggleterm.nvim',
  event = 'ColorScheme',
  config = function()
    local highlights = require('rose-pine.plugins.toggleterm')
    require('toggleterm').setup({ highlights = highlights })
  end
}
```