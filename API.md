# API Reference

camouflage.nvim exposes a Lua API through `require('camouflage')`.

## Core API

### `setup(opts?)`

Initialize the plugin with optional configuration.

```lua
require('camouflage').setup({
  style = 'stars',
  auto_enable = true,
})
```

### `enable()`

Enable camouflage globally and apply masking to all visible buffers.

```lua
require('camouflage').enable()
```

### `disable()`

Disable camouflage globally and clear all decorations.

```lua
require('camouflage').disable()
```

### `toggle()`

Toggle camouflage on/off.

```lua
require('camouflage').toggle()
```

### `is_enabled()`

Check if camouflage is currently enabled.

```lua
local enabled = require('camouflage').is_enabled()
-- Returns: boolean
```

### `refresh()`

Force refresh decorations on all visible buffers.

```lua
require('camouflage').refresh()
```

### `version`

The current plugin version string.

```lua
print(require('camouflage').version)
-- "0.7.0"
```

## Reveal API

### `reveal.reveal_line()`

Reveal masked values on the current line. Values auto-hide when the cursor moves to another line.

```lua
require('camouflage').reveal.reveal_line()
```

### `reveal.hide()`

Force hide any currently revealed values.

```lua
require('camouflage').reveal.hide()
```

### `reveal.toggle()`

Toggle reveal on the current line.

```lua
require('camouflage').reveal.toggle()
```

### `reveal.is_revealed()`

Check if any line is currently revealed.

```lua
local revealed = require('camouflage').reveal.is_revealed()
-- Returns: boolean
```

## Follow Cursor API

### `start_follow_cursor()`

Enable follow cursor mode. The current line's masked values are automatically revealed as you navigate.

```lua
require('camouflage').start_follow_cursor()
```

### `stop_follow_cursor()`

Disable follow cursor mode.

```lua
require('camouflage').stop_follow_cursor()
```

### `toggle_follow_cursor(opts?)`

Toggle follow cursor mode. When `opts.force_off = true`, forces the mode off.

```lua
require('camouflage').toggle_follow_cursor()
require('camouflage').toggle_follow_cursor({ force_off = true })
```

### `is_follow_cursor_enabled()`

Check if follow cursor mode is active.

```lua
local active = require('camouflage').is_follow_cursor_enabled()
-- Returns: boolean
```

## Yank API

### `yank.yank()`

Copy the unmasked value at the cursor position to the clipboard.

```lua
require('camouflage').yank.yank()
```

### `yank.yank_with_picker()`

Show a picker (`vim.ui.select`) to choose which value to copy.

```lua
require('camouflage').yank.yank_with_picker()
```

## Have I Been Pwned API

> Requires Neovim 0.10+, `curl`, and `sha1sum` or `openssl`.

### `pwned_check()`

Check if the value under the cursor has been exposed in data breaches.

```lua
require('camouflage').pwned_check()
```

### `pwned_check_line()`

Check all masked values on the current line.

```lua
require('camouflage').pwned_check_line()
```

### `pwned_check_buffer()`

Check all masked values in the entire buffer.

```lua
require('camouflage').pwned_check_buffer()
```

### `pwned_clear()`

Clear all pwned indicators (signs, virtual text, highlights) from the buffer.

```lua
require('camouflage').pwned_clear()
```

### `pwned_is_available()`

Check if the HIBP feature is available (Neovim 0.10+, required tools installed).

```lua
local available = require('camouflage').pwned_is_available()
-- Returns: boolean
```

## Event API

### `on(event, callback) -> id`

Register a listener for an event. Returns a listener ID for later removal.

```lua
local id = require('camouflage').on('variable_detected', function(bufnr, var)
  -- Return false to skip masking this variable
  if var.key == 'PUBLIC_KEY' then
    return false
  end
  return true
end)
```

### `once(event, callback) -> id`

Register a one-time listener that is automatically removed after firing once.

```lua
require('camouflage').once('after_decorate', function(bufnr, variables)
  print('First decoration complete: ' .. #variables .. ' variables')
end)
```

### `off(event, id) -> boolean`

Remove a previously registered listener by its ID.

```lua
local id = require('camouflage').on('after_decorate', my_callback)
-- Later...
require('camouflage').off('after_decorate', id)
```

See [[Events and Hooks]] for the full list of available events.

## Project Config API

### `project_config_status()`

Get the current project config load status. Shows the loaded file path, parsed settings, and any errors.

```lua
require('camouflage').project_config_status()
```

### `project_config_refresh()`

Force reload the project config from `.camouflage.yaml`.

```lua
require('camouflage').project_config_refresh()
```

### `project_config_watch_status()`

Get the status of the config file watcher (which backends are active, watched roots, etc.).

```lua
require('camouflage').project_config_watch_status()
```

### `init_project_config(opts?)`

Create a `.camouflage.yaml` template in the project root.

```lua
require('camouflage').init_project_config()
require('camouflage').init_project_config({ force = true })  -- Overwrite existing
```

## State Inspection

For debugging, you can inspect the internal state directly:

### View parsed variables for current buffer

```lua
:lua print(vim.inspect(require('camouflage.state').get_variables(0)))
```

### View buffer state

```lua
:lua print(vim.inspect(require('camouflage.state').get_buffer(0)))
```

### View effective config

```lua
:lua print(vim.inspect(require('camouflage.config').get()))
```

## ParsedVariable Type

Variables detected by parsers have this structure:

```lua
---@class ParsedVariable
---@field key string           -- Variable name/path (e.g., "database.password")
---@field value string         -- Actual value to mask
---@field start_index number   -- Byte offset where value starts
---@field end_index number     -- Byte offset where value ends
---@field line_number number   -- 0-indexed line number
---@field is_nested boolean    -- Whether key is a nested path
---@field is_commented boolean -- Whether from a commented line
---@field is_multiline boolean|nil -- Whether value spans multiple lines
```

## See Also

- [[Events and Hooks]] — Full event reference
- [[Configuration]] — Configuration options
- [[Architecture]] — Internal code flow
