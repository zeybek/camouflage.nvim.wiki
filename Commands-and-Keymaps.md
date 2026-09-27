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

### Presentation Mode

| Command | Description |
|---------|-------------|
| `:CamouflagePresent` | Mask everything for a demo: masking on everywhere, reveals dropped and refused, terminal masking on |
| `:CamouflagePresent!` | Leave presentation mode and put back what was there before |

See [[Presentation Mode]].

### Screen Shield

| Command | Description |
|---------|-------------|
| `:CamouflageShield` | Cover the whole editor with a camouflage pattern until a key is pressed, or the password is typed when one is set |
| `:CamouflageShieldPassword` | Set the shield password, in every project and session |
| `:CamouflageShieldPassword!` | Remove it |

It can also come down on its own when Neovim loses focus, inside tmux that needs `set -g focus-events on`. See [[Screen Shield]].

### Register Commands

| Command | Description |
|---------|-------------|
| `:CamouflageRegisters` | List registers the way `:registers` does, with masked values redacted |

`yy` on a masked line copies the real text, and `:registers` prints it. This
command prints the same table without those values. The registers themselves are
untouched.

### Reveal Commands

| Command | Description |
|---------|-------------|
| `:CamouflageReveal` | Reveal masked values on the current line. Values auto-hide when you move away |
| `:CamouflageReveal!` | Force hide any currently revealed values |
| `:CamouflageFollowCursor` | Toggle follow cursor mode, which reveals the line under the cursor |
| `:CamouflageFollowCursor!` | Force disable follow cursor mode |

### Yank Commands

| Command | Description |
|---------|-------------|
| `:CamouflageYank` | Copy the unmasked value at cursor position to clipboard |
| `:CamouflageYank!` | Show a picker to select which value to copy |
| `:CamouflageYank a` | Copy value to register `a` instead of default clipboard |

Which value gets copied:
1. the one under the cursor
2. if there's none, the one nearest the cursor on the same line
3. if the line has none, a picker lists every masked value in the buffer

With `confirm = true` (default) it asks before copying. After `auto_clear_seconds` (30 by default, `0` never) it clears the register again, or puts back what an uppercase register held before the value was appended. A clear still pending when Neovim exits runs before ShaDa is written.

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

The expiry check runs on every decoration pass (through the `variable_detected` hook), and a background timer keeps the badge text current, so there's no command to check or refresh it.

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
| `:CamouflageAudit --json={path}` | Write the findings as JSON instead of opening a list |
| `:CamouflageAudit --json` | Write the findings as JSON to stdout |
| `:CamouflageAudit --quit` | Leave Neovim afterwards: exit code 1 when there are findings, 0 when there are none |

Audit output includes file, line, column, parser, key, value length, and policy metadata, but never plaintext values. A list row reads `[env] API_KEY · 16 chars · mask`.

For a CI step:

```sh
nvim --headless -c 'CamouflageAudit --json=audit.json --quit .'
```

### Health Check

| Command | Description |
|---------|-------------|
| `:checkhealth camouflage` | Report why a file is or is not masked |

The report covers whether `setup()` ran, which parser handles the buffer you
were in and how many values it masks, which TreeSitter grammars are installed,
the project config that was found and whether it is trusted, which checks run,
and the integrations that were detected. No value is printed.

### Project Config Commands

| Command | Description |
|---------|-------------|
| `:CamouflageProjectConfigStatus` | Show current project config load status |
| `:CamouflageProjectConfigWatchStatus` | Show the project config file watcher status |

## Keymaps

camouflage.nvim does **not** set any keymaps by default. Here are the suggested bindings:

### Basic Setup

```lua
vim.keymap.set('n', '<leader>mt', '<cmd>CamouflageToggle<cr>', { desc = 'Toggle Camouflage' })
vim.keymap.set('n', '<leader>mr', '<cmd>CamouflageReveal<cr>', { desc = 'Reveal Line' })
vim.keymap.set('n', '<leader>my', '<cmd>CamouflageYank<cr>', { desc = 'Yank Value' })
vim.keymap.set('n', '<leader>mf', '<cmd>CamouflageFollowCursor<cr>', { desc = 'Follow Cursor' })
vim.keymap.set('n', '<leader>mp', '<cmd>CamouflagePresent<cr>', { desc = 'Presentation Mode' })
vim.keymap.set('n', '<leader>ms', '<cmd>CamouflageShield<cr>', { desc = 'Screen Shield' })
```

They sit under `<leader>m` because LazyVim and AstroNvim already use `<leader>c` (code actions, close buffer). `<leader>m` is free in AstroNvim, and LazyVim (Scala extra: `me`, `mc`, `mh`) and NvChad (`ma`) only use keys these don't take.

### Extended Setup (with HIBP)

```lua
-- Core
vim.keymap.set('n', '<leader>mt', '<cmd>CamouflageToggle<cr>', { desc = 'Toggle Camouflage' })
vim.keymap.set('n', '<leader>mr', '<cmd>CamouflageReveal<cr>', { desc = 'Reveal Line' })
vim.keymap.set('n', '<leader>my', '<cmd>CamouflageYank<cr>', { desc = 'Yank Value' })
vim.keymap.set('n', '<leader>mY', '<cmd>CamouflageYank!<cr>', { desc = 'Yank Value (Picker)' })
vim.keymap.set('n', '<leader>mf', '<cmd>CamouflageFollowCursor<cr>', { desc = 'Follow Cursor' })
vim.keymap.set('n', '<leader>mi', '<cmd>CamouflageStatus<cr>', { desc = 'Camouflage Status' })
vim.keymap.set('n', '<leader>mq', '<cmd>CamouflageAudit<cr>', { desc = 'Audit Workspace' })
vim.keymap.set('n', '<leader>mw', '<cmd>CamouflageWeakSecretToggle<cr>', { desc = 'Toggle Weak Secret Check' })

-- Have I Been Pwned
vim.keymap.set('n', '<leader>mb', '<cmd>CamouflagePwnedCheck<cr>', { desc = 'Check Pwned' })
vim.keymap.set('n', '<leader>mB', '<cmd>CamouflagePwnedCheckBuffer<cr>', { desc = 'Check All Pwned' })
vim.keymap.set('n', '<leader>mx', '<cmd>CamouflagePwnedClear<cr>', { desc = 'Clear Pwned' })
```

### lazy.nvim Keys

If using lazy.nvim, you can define keys in the plugin spec for lazy-loading:

```lua
{
  'zeybek/camouflage.nvim',
  event = { 'BufReadPre', 'BufNewFile' },
  opts = {},
  keys = {
    { '<leader>mt', '<cmd>CamouflageToggle<cr>', desc = 'Toggle Camouflage' },
    { '<leader>mr', '<cmd>CamouflageReveal<cr>', desc = 'Reveal Line' },
    { '<leader>my', '<cmd>CamouflageYank<cr>', desc = 'Yank Value' },
    { '<leader>mY', '<cmd>CamouflageYank!<cr>', desc = 'Yank Value (Picker)' },
    { '<leader>mf', '<cmd>CamouflageFollowCursor<cr>', desc = 'Follow Cursor' },
    { '<leader>mb', '<cmd>CamouflagePwnedCheck<cr>', desc = 'Check Pwned' },
  },
}
```

### which-key Integration

If you use [which-key.nvim](https://github.com/folke/which-key.nvim), you can group the keys:

```lua
local wk = require('which-key')
wk.add({
  { '<leader>m', group = 'Camouflage' },
})
```

## See Also

- [[Workspace Audit]]: Audit command behavior and Lua API
- [[Weak Secret Check]]: Offline weak-secret badges
