This minimal config will install all plugins in `/tmp/nvim-config/`.

Keep in mind `nvim-lsp-installer` downloads the servers in `vim.stdpath('data')`. If you wish to remove all servers use `LspUninstallAll`.

```lua
vim.opt.runtimepath:remove(vim.fn.expand('~/.config/nvim'))
vim.opt.packpath:remove(vim.fn.expand('~/.local/share/nvim/site'))

vim.opt.runtimepath:append(vim.fn.expand('/tmp/nvim-config'))
vim.opt.packpath:append(vim.fn.expand('/tmp/nvim-config'))

-- Install minpac
local install_path = '/tmp/nvim-config/pack/minpac/opt/minpac'
local install_plugins = false

if vim.fn.empty(vim.fn.glob(install_path)) > 0 then
  vim.cmd('!git clone https://github.com/k-takata/minpac ' .. install_path)
  install_plugins = true
end

function PackInit()
  vim.cmd('packadd minpac')

  vim.call('minpac#init', {dir = '/tmp/nvim-config'})
  local Plug = vim.fn['minpac#add']

  -- Plugin manager
  Plug('k-takata/minpac', {type = 'opt'})

  -- Colorscheme
  Plug 'mjlbach/onedark.nvim'

  -- LSP Support
  Plug 'neovim/nvim-lspconfig'
  Plug 'williamboman/nvim-lsp-installer'

  -- Autocompletion
  Plug 'hrsh7th/nvim-cmp'
  Plug 'hrsh7th/cmp-buffer'
  Plug 'hrsh7th/cmp-path'
  Plug 'saadparwaiz1/cmp_luasnip'
  Plug 'hrsh7th/cmp-nvim-lsp'
  Plug 'hrsh7th/cmp-nvim-lua'

  -- Snippets
  Plug 'L3MON4D3/LuaSnip'
  Plug 'rafamadriz/friendly-snippets'

  -- lsp stuff
  Plug 'VonHeikemen/lsp-zero.nvim'
end


pcall(vim.cmd, 'colorscheme onedark')

vim.cmd [[
  command! PackUpdate lua PackInit(); vim.call('minpac#update')
  command! PackClean  lua PackInit(); vim.call('minpac#clean')
  command! PackStatus lua PackInit(); vim.call('minpac#status')
]]

if install_plugins then
  vim.cmd('PackUpdate')
end

local ok, lsp = pcall(require, 'lsp-zero')

if ok then
  lsp.preset('recommended')
  lsp.setup()
end
```