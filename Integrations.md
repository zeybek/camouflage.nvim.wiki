# Integrations

camouflage.nvim integrates with several popular Neovim plugins to provide masking in different contexts.

## Telescope

When Telescope integration is enabled, sensitive values are masked in Telescope preview buffers. This prevents accidental exposure when searching/browsing files with `:Telescope find_files`, `:Telescope live_grep`, etc.

### Configuration

```lua
require('camouflage').setup({
  integrations = {
    telescope = true,  -- Enabled by default
  },
})
```

### How It Works

1. Listens for `User TelescopePreviewerLoaded` events
2. When a preview buffer loads a supported file, masking is automatically applied
3. Masking is applied using the same parsers and styles as regular buffers

### Requirements

- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) must be installed and loaded

## Snacks.nvim (Picker)

camouflage.nvim automatically masks values in [Snacks.nvim](https://github.com/folke/snacks.nvim) picker preview buffers. This integration is **always enabled** when Snacks.nvim is detected — no configuration needed.

### How It Works

1. Detects Snacks picker preview windows via the `snacks_picker_preview` window variable
2. Attaches to preview buffers to detect content changes
3. Uses multiple methods to resolve the filename: Snacks picker item, buffer name, window title
4. Applies masking with debouncing (10ms) to avoid redundant decoration

### Supported Events

The integration starts tracking when Snacks picker input/list buffers appear (`FileType` events for `snacks_picker_input` and `snacks_picker_list`). While at least one picker session is open, `BufWinEnter`, `WinEnter`, and `CursorMoved` schedule lightweight preview scans. Outside active picker sessions there is no steady-state cursor-move work.

## Picker result rows

A preview is one thing, the result list is another. A grep hit carries the
matched line as text, and the picker draws that itself, so the value used to sit
in the list even though the preview below it was masked.

Rows whose file a parser handles are now masked before they reach the list:

```text
 󰈔 .env:1 API_KEY=*******************************
 󰈔 .env:2:3 DB_PASSWORD=***********
```

- Snacks: the file formatter every source draws rows with
- Telescope: the vimgrep entry maker

The item keeps the real line, so opening the hit, yanking it or sending it to
the quickfix list still work on the real text.

```lua
require('camouflage').setup({
  integrations = {
    picker_results = true,  -- default
  },
})
```

Because a row is one line without the file's structure around it, the value is
found from the line alone (`KEY=value`, `key: value`, an XML element and so on).
A row can therefore be masked that the full pass would have left visible.

## Quickfix and location lists

Rows of a quickfix or location list carry the matched line of the file they
point at, so `:grep API .` used to leave the values in a window next to the
code. Rows from a supported file are masked now:

```text
/tmp/demo/.env|1 col 1| API_KEY=*******************************
/tmp/demo/config.lua|1 col 9| local api_key = "in-source-code"
```

The list itself keeps the real text, which `:cnext`, `:cdo` and copying a row
need. Masks are produced while the window is drawn, so a list that is replaced
under you (`:cnewer`, a new grep, another plugin calling `setqflist`) is covered
without any event to hook, and only the rows on screen are looked at.

```lua
require('camouflage').setup({
  integrations = {
    quickfix = true,  -- default
  },
})
```

`:CamouflageAudit` never puts a value in the list in the first place, see
[[Workspace Audit]].

## Diffs and commit buffers

A diff shows the old and the new value of every changed line, and `git commit -v`
puts that diff under the message. Hunks of a file a parser handles are masked:

```text
diff --git a/.env b/.env
--- a/.env
+++ b/.env
@@ -1,2 +1,3 @@
-API_KEY=**************
+API_KEY=******************
 DEBUG=****
diff --git a/app.lua b/app.lua
-local retries = 1
+local retries = 2
```

Which file a row belongs to comes from the hunk header above it, so a diff of a
source file stays readable and the commit message itself is never touched. This
covers `filetype=diff`, `gitcommit`, `git` and `fugitive` buffers.

```lua
require('camouflage').setup({
  integrations = {
    diff = true,  -- default
  },
})
```

## fzf-lua

Previews are masked through `previewer.buffer_or_file:preview_buf_post`, the one
method every file preview goes through.

```lua
require('camouflage').setup({
  integrations = {
    fzf = true,  -- default
  },
})
```

## mini.pick

Previews are masked through `MiniPick.default_preview`, which handles a path or
an item table.

```lua
require('camouflage').setup({
  integrations = {
    mini_pick = true,  -- default
  },
})
```

## oil.nvim

Nothing to configure. oil's preview opens the file in a normal buffer, which the
usual path masks.

## nvim-cmp

When enabled, camouflage disables [nvim-cmp](https://github.com/hrsh7th/nvim-cmp) completion in buffers that have masked values. This prevents accidental secret exposure through the completion menu.

### Configuration

```lua
require('camouflage').setup({
  integrations = {
    cmp = {
      disable_in_masked = true,  -- Enabled by default
    },
  },
})
```

### How It Works

On `BufEnter`, if the buffer has masked values, `cmp.setup.buffer({ enabled = false })` is called to disable completion for that buffer only.

## blink.cmp

blink.cmp reads `vim.b.completion` before it runs, so camouflage turns it off in
masked buffers the same way it turns nvim-cmp off, and puts the buffer back the
way it was when masking stops.

```lua
require('camouflage').setup({
  integrations = {
    blink = {
      disable_in_masked = true,  -- default
    },
  },
})
```

If you had set `vim.b.completion` yourself, that value is given back rather than
cleared.

## Terminal buffers

Values printed by commands inside `:terminal` can be masked too. It is off by
default and has its own page: [[Terminal Masking]].

## Lualine

camouflage.nvim provides a built-in [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) component that shows the masking status in your statusline.

### Basic Setup

```lua
require('lualine').setup({
  sections = {
    lualine_x = { 'camouflage' },
  },
})
```

### Custom Options

```lua
require('lualine').setup({
  sections = {
    lualine_x = {
      {
        'camouflage',
        icon_enabled = '',          -- Icon when enabled (default)
        icon_disabled = '',         -- Icon when disabled
        show_disabled = false,       -- Show component when disabled
        show_count = true,           -- Show masked values count
        show_follow_indicator = true,-- Show [F] when follow mode active
        follow_indicator = '[F]',    -- Custom follow mode indicator
        show_present_indicator = true,-- Show [P] in presentation mode
        present_indicator = '[P]',   -- Custom presentation mode indicator
      },
    },
  },
})
```

### Component Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `icon_enabled` | `string` | `''` | Icon shown when camouflage is enabled |
| `icon_disabled` | `string` | `''` | Icon shown when camouflage is disabled |
| `show_disabled` | `boolean` | `false` | Whether to show the component when disabled |
| `show_count` | `boolean` | `false` | Show the number of masked variables |
| `show_follow_indicator` | `boolean` | `true` | Show indicator when follow mode is active |
| `follow_indicator` | `string` | `[F]` | Text for the follow mode indicator |
| `show_present_indicator` | `boolean` | `true` | Show indicator while [[Presentation Mode]] is on |
| `present_indicator` | `string` | `[P]` | Text for the presentation mode indicator |

### Example Output

| State | Output |
|-------|--------|
| Enabled, 5 masked | ` 5` |
| Enabled, follow mode, 5 masked | ` 5 [F]` |
| Enabled, presentation mode | ` [P]` |
| Disabled | (hidden, unless `show_disabled = true`) |
| Disabled with `show_disabled` | `` |

### Visibility

The component is only visible when the current buffer is a supported file type. For non-supported files, it returns an empty string and lualine hides it.

## See Also

- [[Configuration]] — Integration configuration options
- [[Terminal Masking]] — masking values printed in `:terminal`
- [[Presentation Mode]] — one command that turns the lot on
- [[Getting Started]] — Basic setup including integrations
