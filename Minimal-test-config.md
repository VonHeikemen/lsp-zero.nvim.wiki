This minimal config will install all plugins in `/tmp/nvim-config/`.

Neovim will allow you to use an alternate config file using the `-u` flag. So you can test the config with this command.

```sh
nvim -u /path/to/test-config.lua
```

Keep in mind `mason.nvim` downloads the servers in `vim.fn.stdpath('data')`. If you wish to remove all servers use `MasonUninstallAll`.

```lua
-- exclude default paths/config
vim.opt.runtimepath:remove(vim.fn.expand('~/.config/nvim'))
vim.opt.packpath:remove(vim.fn.expand('~/.local/share/nvim/site'))

-- add new path
local config_dir = '/tmp/nvim-config'

vim.opt.runtimepath:append(config_dir)
vim.opt.packpath:append(config_dir)

-- Install minpac
local install_path = config_dir .. '/pack/minpac/opt/minpac'
local install_plugins = false

if vim.fn.empty(vim.fn.glob(install_path)) > 0 then
  vim.cmd('!git clone https://github.com/k-takata/minpac ' .. install_path)
  install_plugins = true
end

local pack_init = function()
  vim.cmd('packadd minpac')

  vim.call('minpac#init', {dir = config_dir})
  local Plug = vim.fn['minpac#add']

  -- Plugin manager
  Plug('k-takata/minpac', {type = 'opt'})

  -- Colorscheme
  Plug 'joshdick/onedark.vim'

  -- LSP Support
  Plug 'neovim/nvim-lspconfig'
  Plug 'williamboman/mason.nvim'
  Plug 'williamboman/mason-lspconfig.nvim'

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

-- Create commands to manage plugins
local command = vim.api.nvim_create_user_command
local pack_cmd = function(action)
  return function() pack_init(); vim.call(action) end
end

command('PackUpdate', pack_cmd('minpac#update'), {desc = 'Update plugins'})
command('PackClean', pack_cmd('minpac#clean'), {desc = 'Remove unlisted plugins'})
command('PackStatus', pack_cmd('minpac#status'), {desc = "Open minpac's progress window"})

if install_plugins then
  vim.cmd('PackUpdate')
  return
end

-- Learn the keybindings, see :help lsp-zero-keybindings
-- Learn to configure LSP servers, see :help lsp-zero-api-showcase

local lsp = require('lsp-zero')
lsp.preset('recommended')

-- See :help lsp-zero-preferences
lsp.set_preferences({
  call_servers = 'local', -- set to 'global' to opt-out of using mason.nvim
  set_lsp_keymaps = true, -- set to false if you want to configure your own keybindings
  manage_nvim_cmp = true, -- set to false if you want to configure nvim-cmp on your own
})

lsp.setup()

```