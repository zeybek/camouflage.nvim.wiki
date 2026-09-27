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
2. The preview is a scratch buffer with no name, so the file's path is taken from the event (`data.bufname`)
3. Telescope reads the file after the event fires, so the buffer is decorated again as its lines arrive
4. Masking uses the same parsers and styles as regular buffers

### Requirements

- [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) must be installed and loaded

## Snacks.nvim (Picker)

camouflage.nvim automatically masks values in [Snacks.nvim](https://github.com/folke/snacks.nvim) picker preview buffers. This integration is **always enabled** when Snacks.nvim is detected, with nothing to configure.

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

Rows whose file a parser handles are masked:

```text
 󰈔 .env:1 API_KEY=*******************************
 󰈔 .env:2:3 DB_PASSWORD=***********
```

- Snacks: the file formatter every source draws rows with
- Telescope: the vimgrep entry maker
- fzf-lua: its list is drawn by `fzf` in a terminal, so the rows (`path:line:col:text`) are covered on screen while that terminal is drawn. `integrations.fzf = false` turns this off with the previews
- mini.pick: rows are covered right after the picker draws them, and so is the preview window title, which mini.pick builds from the same row. `integrations.mini_pick = false` turns this off with the previews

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

The picker doesn't have to be loaded before camouflage. A picker that isn't
there when `setup()` runs is hooked as soon as it shows up (lazy.nvim's
`User LazyLoad`, `:packadd`, or its first window), and setup never loads a picker
itself. The same goes for the previews of Snacks, Telescope, fzf-lua and
mini.pick.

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

The message Neovim prints when it jumps to an entry is not covered. After
`:vimgrep`, `:cfirst`, `:cnext`, `:lexpr` and the like, the command line shows
`(1 of 3): API_KEY=...` with the real line. It isn't a buffer, so there is
nothing to draw a mask over. To keep it off the screen:

```vim
:vimgrep /API_KEY/j **/*.env   " fill the list without jumping
:silent cfirst                  " jump without the message
:silent cnext
```

`:grep` runs an external command, and its output is printed while it runs.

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
method every file preview goes through. Result rows are covered as described in
[Picker result rows](#picker-result-rows).

```lua
require('camouflage').setup({
  integrations = {
    fzf = true,  -- default
  },
})
```

## mini.pick

Previews are masked through `MiniPick.default_preview`, which handles a path, a
grep item (`path\0line\0col\0text`) or an item table. A picker copies its
preview function when it starts, so on `User MiniPickStart` camouflage also wraps
the one the running picker uses, including a `source.preview` of your own. That
also covers a picker opened before camouflage hooked mini.pick. Result rows and
the preview title are covered as described in
[Picker result rows](#picker-result-rows).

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

With `show_count = true`:

| State | Output |
|-------|--------|
| Enabled, 5 masked | ` 5` |
| Enabled, follow mode, 5 masked | ` 5 [F]` |
| Enabled, presentation mode | ` [P]` |
| Disabled | (hidden, unless `show_disabled = true`) |
| Disabled with `show_disabled` | `` |

### Visibility

The component is only visible when the current buffer is a supported file type. For non-supported files, it returns an empty string and lualine hides it. "Disabled" means disabled for the current buffer, so `vim.b.camouflage_enabled = false` or the buffer's project config turning masking off count too.

## See Also

- [[Configuration]]: Integration configuration options
- [[Terminal Masking]]: masking values printed in `:terminal`
- [[Presentation Mode]]: one command that turns the lot on
- [[Getting Started]]: Basic setup including integrations
