I realize some people would want to know what the "recommended" preset does under the hood when you write this.

```lua
local lsp = require('lsp-zero')

lsp.preset('recommended')
lsp.setup()
```

I took some time to write a self contained configuration that bundles all the features in `lsp.preset('recommended')`.

```lua
-- Install minpac
local install_path = vim.fn.stdpath('config') .. '/pack/minpac/opt/minpac'
local install_plugins = false

if vim.fn.empty(vim.fn.glob(install_path)) > 0 then
  vim.cmd('!git clone https://github.com/k-takata/minpac ' .. install_path)
  install_plugins = true
end

local command = vim.api.nvim_create_user_command
local autocmd = vim.api.nvim_create_autocmd
local user_cmds = vim.api.nvim_create_augroup('user_cmds', {clear = true})

-- Local variables for functions
local util = {}

local pack_init = function()
  vim.cmd('packadd minpac')

  vim.call('minpac#init', {dir = vim.fn.stdpath('config')})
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
end

local pack_cmd = function(action)
  return function() pack_init(); vim.call(action) end
end

-- Create commands to manage plugins
command('PackUpdate', pack_cmd('minpac#update'), {desc = 'Update plugins'})
command('PackClean', pack_cmd('minpac#clean'), {desc = 'Remove unlisted plugins'})
command('PackStatus', pack_cmd('minpac#status'), {desc = "Open minpac's progress window"})

if install_plugins then
  vim.cmd('PackUpdate')
  vim.notify('Restart neovim after plugins are downloaded', vim.log.levels.INFO)
  return
end

---
-- Pretty colors
---

vim.opt.termguicolors = true
pcall(vim.cmd, 'colorscheme onedark')

---
-- LSP Support
---

local lspconfig = require('lspconfig')

local lsp_keymaps = function(bufnr)
  local map = function(m, lhs, rhs)
    local opts = {remap = false, silent = true, buffer = bufnr}
    vim.keymap.set(m, lhs, rhs, opts)
  end

  -- LSP actions
  map('n', 'K', '<cmd>lua vim.lsp.buf.hover()<cr>')
  map('n', 'gd', '<cmd>lua vim.lsp.buf.definition()<cr>')
  map('n', 'gD', '<cmd>lua vim.lsp.buf.declaration()<cr>')
  map('n', 'gi', '<cmd>lua vim.lsp.buf.implementation()<cr>')
  map('n', 'go', '<cmd>lua vim.lsp.buf.type_definition()<cr>')
  map('n', 'gr', '<cmd>lua vim.lsp.buf.references()<cr>')
  map('n', '<C-k>', '<cmd>lua vim.lsp.buf.signature_help()<cr>')
  map('n', '<F2>', '<cmd>lua vim.lsp.buf.rename()<cr>')
  map('n', '<F4>', '<cmd>lua vim.lsp.buf.code_action()<cr>')
  map('x', '<F4>', '<cmd>lua vim.lsp.buf.range_code_action()<cr>')

  -- Diagnostics
  map('n', 'gl', '<cmd>lua vim.diagnostic.open_float()<cr>')
  map('n', '[d', '<cmd>lua vim.diagnostic.goto_prev()<cr>')
  map('n', ']d', '<cmd>lua vim.diagnostic.goto_next()<cr>')
end

local lsp_diagnostic = function()
  local sign = function(opts)
    vim.fn.sign_define(opts.name, {
      texthl = opts.name,
      text = opts.text,
      numhl = ''
    })
  end

  sign({name = 'DiagnosticSignError', text = '✘'})
  sign({name = 'DiagnosticSignWarn', text = '▲'})
  sign({name = 'DiagnosticSignHint', text = '⚑'})
  sign({name = 'DiagnosticSignInfo', text = ''})

  vim.diagnostic.config({
    virtual_text = false,
    signs = true,
    update_in_insert = false,
    underline = true,
    severity_sort = true,
    float = {
      focusable = false,
      style = 'minimal',
      border = 'rounded',
      source = 'always',
      header = '',
      prefix = '',
    },
  })
end

local lsp_capabilities = require('cmp_nvim_lsp').update_capabilities(
  vim.lsp.protocol.make_client_capabilities()
)

local lsp_setup = function(server, opts)
  opts.capabilities = lsp_capabilities

  opts.on_attach = function(client, bufnr)
    lsp_keymaps(bufnr)
    local buf_command = vim.api.nvim_buf_create_user_command

    buf_command(bufnr, 'LspFormat', function()
      vim.lsp.buf.formatting()
    end, {desc = 'Format buffer with language server'})

    buf_command(bufnr, 'LspWorkspaceRemove', function()
      vim.lsp.buf.remove_workspace_folder()
    end, {desc = 'Remove folder from workspace'})
  end

  lspconfig[server].setup(opts)
end

lsp_diagnostic()

vim.lsp.handlers['textDocument/hover'] = vim.lsp.with(
  vim.lsp.handlers.hover,
  {
    border = 'rounded',
  }
)

vim.lsp.handlers['textDocument/signatureHelp'] = vim.lsp.with(
  vim.lsp.handlers.signature_help,
  {
    border = 'rounded',
  }
)

command('LspWorkspaceAdd', function() 
  vim.lsp.buf.add_workspace_folder()
end, {desc = 'Add folder to workspace'})

command('LspWorkspaceList', function()
  vim.notify(vim.inspect(vim.lsp.buf.list_workspace_folders()))
end, {desc = 'List workspace folders'})


require('mason').setup({})
require('mason-lspconfig').setup({})

local init_servers = function(server)
  util.update_state(server)
  lsp_setup(server, {})
end

require('mason-lspconfig').setup_handlers({init_servers})


---
-- Snippet engine setup
---

local luasnip = require('luasnip')

luasnip.config.set_config({
  region_check_events = 'InsertEnter',
  delete_check_events = 'InsertLeave'
})

require('luasnip.loaders.from_vscode').load()

---
-- Autocompletion
---

local cmp = require('cmp')

vim.opt.completeopt = {'menu', 'menuone', 'noselect'}

local cmp_select_opts = {behavior = cmp.SelectBehavior.Select}

local cmp_config = {
  completion = {
    completeopt = 'menu,menuone,noinsert'
  },
  snippet = {
    expand = function(args)
      luasnip.lsp_expand(args.body)
    end,
  }, 
  sources = {
    {name = 'path'},
    {name = 'nvim_lsp', keyword_length = 3},
    {name = 'buffer', keyword_length = 3},
    {name = 'luasnip', keyword_length = 2},
  },
  window = {
    documentation = vim.tbl_deep_extend(
      'force',
      cmp.config.window.bordered(),
      {
        max_height = 15,
        max_width = 60,
      }
    )
  },
  formatting = {
    fields = {'abbr', 'menu', 'kind'},
    format = function(entry, item)
      local short_name = {
        nvim_lsp = 'LSP',
        nvim_lua = 'nvim'
      }

      local menu_name = short_name[entry.source.name] or entry.source.name

      item.menu = string.format('[%s]', menu_name)
      return item
    end,
  },
  mapping = {
    -- confirm selection
    ['<CR>'] = cmp.mapping.confirm({select = true}),

    -- navigate items on the list
    ['<Up>'] = cmp.mapping.select_prev_item(cmp_select_opts),
    ['<Down>'] = cmp.mapping.select_next_item(cmp_select_opts),

    -- scroll up and down in the completion documentation
    ['<C-f>'] = cmp.mapping.scroll_docs(5),
    ['<C-u>'] = cmp.mapping.scroll_docs(-5),

    -- toggle completion
    ['<C-e>'] = cmp.mapping(function(fallback)
      if cmp.visible() then
        cmp.close()
        fallback()
      else
        cmp.complete()
      end
    end),

    -- go to next placeholder in the snippet
    ['<C-d>'] = cmp.mapping(function(fallback)
      if luasnip.jumpable(1) then
        luasnip.jump(1)
      else
        fallback()
      end
    end, {'i', 's'}),

    -- go to previous placeholder in the snippet
    ['<C-b>'] = cmp.mapping(function(fallback)
      if luasnip.jumpable(-1) then
        luasnip.jump(-1)
      else
        fallback()
      end
    end, {'i', 's'}),

    -- when menu is visible, navigate to next item
    -- when line is empty, insert a tab character
    -- else, activate completion
    ['<Tab>'] = cmp.mapping(function(fallback)
      if cmp.visible() then
        cmp.select_next_item(cmp_select_opts)
      elseif util.check_back_space() then
        fallback()
      else
        cmp.complete()
      end
    end, {'i', 's'}),

    -- when menu is visible, navigate to previous item on list
    -- else, revert to default behavior
    ['<S-Tab>'] = cmp.mapping(function(fallback)
      if cmp.visible() then
        cmp.select_prev_item(cmp_select_opts)
      else
        fallback()
      end
    end, {'i', 's'}),
  }
}

cmp.setup(cmp_config)

---
-- Suggest servers
---

local suggest_state_file = vim.fn.stdpath('data') .. '/lsp-suggest.info.json'
local suggest_state = {ok = false}

local suggest_server = function()
  local path = suggest_state_file
  local ft = vim.bo.filetype

  if vim.bo.buftype == 'prompt' or ft == '' or ft == nil then
    return
  end

  local state = nil

  if vim.fn.filereadable(path) == 0 then
    suggest_state = util.create_state()
    state = suggest_state
  else
    state = suggest_state.ok and suggest_state 
      or vim.json.decode(util.read_file(path))
  end

  if state.filetypes[ft] then
    return
  end

  state.filetypes[ft] = true
  util.write_file(path, vim.json.encode(state))

  vim.cmd('LspInstall')
end

util.create_state = function()
  local path = suggest_state_file
  local defaults = {
    ok = true,
    servers = {},
    filetypes = {
      qf = true
    },
  }

  util.write_file(path, vim.json.encode(defaults))
  return defaults
end

util.update_state = function(server)
  local path = suggest_state_file
  local state = nil

  if vim.fn.filereadable(path) == 0 then
    state = util.create_state()
  else
    state = suggest_state.ok and suggest_state 
      or vim.json.decode(util.read_file(path))
  end

  if state.servers[server] then
    return
  end

  state.servers[server] = true

  local fts = util.server_filetypes(server)

  for _, ft in ipairs(fts) do
    state.filetypes[ft] = true
  end

  util.write_file(path, vim.json.encode(state))
end

autocmd('FileType', {
  pattern = '*',
  group = user_cmds,
  desc = 'Suggest language server',
  callback = function()
    vim.defer_fn(suggest_server, 5)
  end
})

---
-- Utility functions
---

local uv = vim.loop

util.check_back_space = function()
  local col = vim.fn.col('.') - 1
  if col == 0 or vim.fn.getline('.'):sub(col, col):match('%s') then
    return true
  else
    return false
  end
end

util.write_file = function(path, contents)
  local fd = assert(uv.fs_open(path, 'w', 438))
  uv.fs_write(fd, contents, -1)
  assert(uv.fs_close(fd))
end

util.read_file = function(path)
  local fd = assert(uv.fs_open(path, 'r', 438))
  local fstat = assert(uv.fs_fstat(fd))
  local contents = assert(uv.fs_read(fd, fstat.size, 0))
  assert(uv.fs_close(fd))
  return contents
end

util.server_filetypes = function(name)
  local exceptions = {
    awk_ls = {'awk'},
    vdmj = {'vdmsl', 'vdmpp', 'vdmrt'},
  }

  if exceptions[name] then
    return exceptions[name]
  end

  local mod = 'lspconfig.server_configurations.%s'
  local server = require(mod:format(name))

  return server.default_config.filetypes or {}
end
```