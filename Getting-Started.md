# Getting Started

## Requirements

- **Neovim 0.9+** (Have I Been Pwned needs 0.10+ and `curl`)
- Optional: TreeSitter parsers for enhanced detection (JSON, YAML, TOML, XML, HTTP, HCL, Dockerfile)

## Installation

### lazy.nvim (Recommended)

```lua
{
  'zeybek/camouflage.nvim',
  event = { 'BufReadPre', 'BufNewFile' },
  opts = {},
  keys = {
    { '<leader>mt', '<cmd>CamouflageToggle<cr>', desc = 'Toggle Camouflage' },
    { '<leader>mr', '<cmd>CamouflageReveal<cr>', desc = 'Reveal Line' },
    { '<leader>my', '<cmd>CamouflageYank<cr>', desc = 'Yank Value' },
    { '<leader>mf', '<cmd>CamouflageFollowCursor<cr>', desc = 'Follow Cursor' },
  },
}
```

`BufReadPre`/`BufNewFile` loads it as the first file opens, so no buffer is drawn before it's masked. `VeryLazy` works too, but a file opened at startup can show for a moment before the first pass. The keys sit under `<leader>m` because LazyVim and AstroNvim already use `<leader>c`.

### packer.nvim

```lua
use {
  'zeybek/camouflage.nvim',
  config = function()
    require('camouflage').setup()
  end
}
```

### vim-plug

```vim
Plug 'zeybek/camouflage.nvim'

" In your init.lua or after/plugin/camouflage.lua:
lua require('camouflage').setup()
```

### mini.deps

```lua
local add = MiniDeps.add
add({
  source = 'zeybek/camouflage.nvim',
})
require('camouflage').setup()
```

### rocks.nvim

camouflage.nvim is [on LuaRocks](https://luarocks.org/modules/zeybek/camouflage.nvim):

```vim
:Rocks install camouflage.nvim
```

Then call `require('camouflage').setup()` from your config.

### Manual Installation

```bash
git clone https://github.com/zeybek/camouflage.nvim.git \
  ~/.local/share/nvim/site/pack/plugins/start/camouflage.nvim
```

Then add to your `init.lua`:

```lua
require('camouflage').setup()
```

## First Steps

Once installed, camouflage.nvim works automatically. Open any supported file (`.env`, `.json`, `.yaml`, etc.) and sensitive values will be masked.

### 1. Check Status

```vim
:CamouflageStatus
```

This shows whether camouflage is enabled and how many values are currently masked.

### 2. Toggle Masking

```vim
:CamouflageToggle
```

Toggle masking on and off globally.

### 3. Reveal a Value

Place your cursor on a masked line and run:

```vim
:CamouflageReveal
```

The value will be temporarily visible until you move to another line.

### 4. Copy a Masked Value

Place your cursor on a masked value:

```vim
:CamouflageYank
```

The unmasked value is copied to your clipboard (with optional confirmation prompt).

### 5. Follow Cursor Mode

Enable auto-reveal as you navigate:

```vim
:CamouflageFollowCursor
```

The current line's values are revealed automatically, re-masking when you move away.

### 6. Before You Share Your Screen

```vim
:CamouflagePresent
```

Masking on everywhere, reveals dropped and refused, terminal masking on.
`:CamouflagePresent!` puts everything back. See [[Presentation Mode]].

### 7. If Something Is Not Masked

```vim
:checkhealth camouflage
```

The report says whether `setup()` ran, which parser handles the buffer you were
in, how many values it masks, which TreeSitter grammars are installed, and
whether a project config was found and trusted.

## Minimal Configuration

The plugin works with zero configuration, but here's a minimal setup with common options:

```lua
require('camouflage').setup({
  style = 'stars',         -- 'stars' | 'dotted' | 'text' | 'scramble'
                           -- 'partial' is per key, see [[Rule Based Policy]]
  auto_enable = true,      -- Automatically mask on file open
  reveal = {
    follow_cursor = false, -- Set true to auto-reveal current line
  },
  yank = {
    confirm = true,        -- Ask before copying to clipboard
  },
})
```

## Next Steps

- [[Configuration]]: Explore all available options
- [[Commands and Keymaps]]: Set up keybindings
- [[Security Model]]: Understand what visual masking does and does not protect
- [[Supported File Formats]]: See all supported file types
- [[Workspace Audit]]: Scan a repository without exposing plaintext values
- [[Rule Based Policy]]: Ignore noisy values or force-mask important keys
- [[Integrations]]: Pickers, quickfix, diffs, completion and Lualine
- [[Presentation Mode]]: One command for a demo
- [[Terminal Masking]]: Opt-in masking for command output
