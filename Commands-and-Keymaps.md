# Commands and Keymaps

## Commands

### Core Commands

| Command | Description |
|---------|-------------|
| `:CamouflageToggle` | Toggle camouflage on/off globally |
| `:CamouflageRefresh` | Force refresh decorations on all visible buffers |
| `:CamouflageStatus` | Show status info: enabled state, masked count, parser, policy state, ignored count |
| `:CamouflageParsers` | List all registered parsers (priority, source, filetypes, patterns) |
| `:CamouflageInit` | Create a `.camouflage.yaml` template in the project root |
| `:CamouflageInit!` | Overwrite existing `.camouflage.yaml` |

### Reveal Commands

| Command | Description |
|---------|-------------|
| `:CamouflageReveal` | Reveal masked values on the current line. Values auto-hide when you move away |
| `:CamouflageReveal!` | Force hide any currently revealed values |
| `:CamouflageFollowCursor` | Toggle follow cursor mode — auto-reveal the line under the cursor |
| `:CamouflageFollowCursor!` | Force disable follow cursor mode |

### Yank Commands

| Command | Description |
|---------|-------------|
| `:CamouflageYank` | Copy the unmasked value at cursor position to clipboard |
| `:CamouflageYank!` | Show a picker to select which value to copy |
| `:CamouflageYank a` | Copy value to register `a` instead of default clipboard |

The yank command behavior:
1. First tries to find a variable at the exact cursor position
2. If not found, falls back to any variable on the current line
3. If multiple variables exist on the line, shows a picker
4. With `confirm = true` (default), asks for confirmation before copying
5. With `auto_clear_seconds` set, automatically clears the clipboard after the timeout

### Have I Been Pwned Commands

| Command | Description |
|---------|-------------|
| `:CamouflagePwnedCheck` | Check if the password under cursor has been exposed in data breaches |
| `:CamouflagePwnedCheckLine` | Check all values on the current line |
| `:CamouflagePwnedCheckBuffer` | Check all values in the entire buffer |
| `:CamouflagePwnedClear` | Clear pwned indicators from the buffer |
| `:CamouflagePwnedClearCache` | Clear the in-memory pwned check cache |

### JWT Expiry Commands

| Command | Description |
|---------|-------------|
| `:CamouflageExpiryToggle` | Toggle the JWT expiry check on/off at runtime |

The expiry check runs automatically on every decoration cycle (via the `variable_detected` hook) and refreshes badge text periodically via a background timer — no manual check/refresh command is needed.

### Weak Secret Commands

| Command | Description |
|---------|-------------|
| `:CamouflageWeakSecretToggle` | Toggle offline weak-secret badges on/off at runtime |

The weak-secret check runs locally during masking and writes badges through the shared checks renderer.

### Workspace Audit Commands

| Command | Description |
|---------|-------------|
| `:CamouflageAudit` | Scan the current project root and populate quickfix by default |
| `:CamouflageAudit {path}` | Scan a specific file or directory |
| `:CamouflageAudit!` | Scan the current project root into the current window's location-list |
| `:CamouflageAudit! {path}` | Scan a specific path into the current window's location-list |

Audit output includes file, line, column, parser, key, value length, and policy metadata, but never plaintext values.

### Project Config Commands

| Command | Description |
|---------|-------------|
| `:CamouflageProjectConfigStatus` | Show current project config load status |
| `:CamouflageProjectConfigWatchStatus` | Show the project config file watcher status |

## Keymaps

camouflage.nvim does **not** set any keymaps by default. Here are the suggested bindings:

### Basic Setup

```lua
vim.keymap.set('n', '<leader>ct', '<cmd>CamouflageToggle<cr>', { desc = 'Toggle Camouflage' })
vim.keymap.set('n', '<leader>cr', '<cmd>CamouflageReveal<cr>', { desc = 'Reveal Line' })
vim.keymap.set('n', '<leader>cy', '<cmd>CamouflageYank<cr>', { desc = 'Yank Value' })
vim.keymap.set('n', '<leader>cf', '<cmd>CamouflageFollowCursor<cr>', { desc = 'Follow Cursor' })
```

### Extended Setup (with HIBP)

```lua
-- Core
vim.keymap.set('n', '<leader>ct', '<cmd>CamouflageToggle<cr>', { desc = 'Toggle Camouflage' })
vim.keymap.set('n', '<leader>cr', '<cmd>CamouflageReveal<cr>', { desc = 'Reveal Line' })
vim.keymap.set('n', '<leader>cy', '<cmd>CamouflageYank<cr>', { desc = 'Yank Value' })
vim.keymap.set('n', '<leader>cY', '<cmd>CamouflageYank!<cr>', { desc = 'Yank Value (Picker)' })
vim.keymap.set('n', '<leader>cf', '<cmd>CamouflageFollowCursor<cr>', { desc = 'Follow Cursor' })
vim.keymap.set('n', '<leader>cs', '<cmd>CamouflageStatus<cr>', { desc = 'Camouflage Status' })
vim.keymap.set('n', '<leader>ca', '<cmd>CamouflageAudit<cr>', { desc = 'Audit Workspace' })
vim.keymap.set('n', '<leader>cw', '<cmd>CamouflageWeakSecretToggle<cr>', { desc = 'Toggle Weak Secret Check' })

-- Have I Been Pwned
vim.keymap.set('n', '<leader>cp', '<cmd>CamouflagePwnedCheck<cr>', { desc = 'Check Pwned' })
vim.keymap.set('n', '<leader>cP', '<cmd>CamouflagePwnedCheckBuffer<cr>', { desc = 'Check All Pwned' })
vim.keymap.set('n', '<leader>cx', '<cmd>CamouflagePwnedClear<cr>', { desc = 'Clear Pwned' })
```

### lazy.nvim Keys

If using lazy.nvim, you can define keys in the plugin spec for lazy-loading:

```lua
{
  'zeybek/camouflage.nvim',
  event = 'VeryLazy',
  opts = {},
  keys = {
    { '<leader>ct', '<cmd>CamouflageToggle<cr>', desc = 'Toggle Camouflage' },
    { '<leader>cr', '<cmd>CamouflageReveal<cr>', desc = 'Reveal Line' },
    { '<leader>cy', '<cmd>CamouflageYank<cr>', desc = 'Yank Value' },
    { '<leader>cY', '<cmd>CamouflageYank!<cr>', desc = 'Yank Value (Picker)' },
    { '<leader>cf', '<cmd>CamouflageFollowCursor<cr>', desc = 'Follow Cursor' },
    { '<leader>cp', '<cmd>CamouflagePwnedCheck<cr>', desc = 'Check Pwned' },
  },
}
```

### which-key Integration

If you use [which-key.nvim](https://github.com/folke/which-key.nvim), you can group the keys:

```lua
local wk = require('which-key')
wk.add({
  { '<leader>c', group = 'Camouflage' },
})
```

## See Also

- [[Workspace Audit]] — Audit command behavior and Lua API
- [[Weak Secret Check]] — Offline weak-secret badges
