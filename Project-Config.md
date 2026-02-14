# Project Config

camouflage.nvim supports repo-level configuration through a `.camouflage.yaml` file in your project root. This allows teams to enforce consistent masking settings across the repository.

## Creating a Project Config

### Using the Command

```vim
:CamouflageInit
```

This creates a `.camouflage.yaml` template in your project root with all available options documented as comments.

Use `:CamouflageInit!` to overwrite an existing config file.

### Manual Creation

Create `.camouflage.yaml` in your project root:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/zeybek/camouflage.nvim/main/schemas/camouflage-project-config.schema.json
version: 1
style: dotted
debug: true
```

The first line enables YAML editor validation and autocomplete using the project's JSON Schema.

## Configuration Options

The project config supports most options available in `setup()`:

```yaml
version: 1                    # Required. Must be 1

# General
enabled: true
debug: false
auto_enable: true
debounce_ms: 150
max_lines: 5000

# Appearance
style: stars                  # 'text' | 'dotted' | 'stars' | 'scramble'
mask_char: '*'
mask_length: null             # null = actual length, number = fixed
hidden_text: '************************'
highlight_group: Comment

# Colors
colors:
  foreground: '#808080'
  background: transparent
  bold: false
  italic: false

# Parser settings
parsers:
  include_commented: true
  env:
    include_export: true
  json:
    max_depth: 10
  yaml:
    max_depth: 10
  xml:
    max_depth: 10
  hcl:
    max_depth: 10

# Reveal
reveal:
  highlight_group: CamouflageRevealed
  notify: false
  follow_cursor: false

# Yank
yank:
  default_register: '+'
  notify: true
  auto_clear_seconds: 30
  confirm: true

# Have I Been Pwned
pwned:
  enabled: true
  auto_check: true
  check_on_save: true
  check_on_change: true
  show_sign: true
  show_virtual_text: true
  show_line_highlight: true

# Integrations
integrations:
  telescope: true
  cmp:
    disable_in_masked: true
```

> **Note:** The `project_config` section itself cannot be set in the project config (to avoid self-referencing loops).

## Merge Precedence

Configuration is merged in this order (later overrides earlier):

```
1. Defaults (built-in)
   ↓
2. setup() options (your init.lua)
   ↓
3. Project config (.camouflage.yaml)
   ↓
4. Buffer-local overrides (vim.b.camouflage_*)
```

This means project config overrides your personal `setup()` settings. This is intentional — it allows project maintainers to enforce settings for the team.

## File Discovery

camouflage.nvim searches for `.camouflage.yaml` upward from the current file using:

```lua
vim.fn.findfile('.camouflage.yaml', '.;')
```

This means it starts from the current directory and walks up to the filesystem root.

## Validation

The project config is validated against `config.defaults`:
- Unknown keys are rejected with a warning
- Type mismatches are reported
- The `version: 1` field is required

Validation errors are shown as notifications when `project_config.notify = true` (default).

## File Watcher

camouflage.nvim can watch for changes to `.camouflage.yaml` and reload automatically.

### Watcher Configuration

```lua
require('camouflage').setup({
  project_config = {
    enabled = true,              -- Enable repo config loading
    filename = '.camouflage.yaml',
    notify = true,               -- Show warnings for parse/validation issues
    watch_enabled = true,        -- Watch for runtime changes
    watch_backend = 'auto',      -- 'auto' | 'autocmd' | 'fs' | 'both'
    watch_debounce_ms = 200,     -- Debounce for change events
    max_watched_roots = 10,      -- Max roots to watch
    notify_on_reload = false,    -- Notify after successful reload
  },
})
```

### Watch Backends

| Backend | Description |
|---------|-------------|
| `auto` | Uses both `fs` and `autocmd` (recommended) |
| `fs` | Uses libuv `fs_event` for native filesystem watching |
| `autocmd` | Uses `BufWritePost` autocmd to detect saves |
| `both` | Uses both backends simultaneously |

### Status Commands

```vim
:CamouflageProjectConfigStatus       " Show current config status
:CamouflageProjectConfigWatchStatus  " Show watcher status
```

## JSON Schema

A JSON Schema is provided for editor validation:

```
https://raw.githubusercontent.com/zeybek/camouflage.nvim/main/schemas/camouflage-project-config.schema.json
```

Add this comment at the top of your `.camouflage.yaml` for IDE support:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/zeybek/camouflage.nvim/main/schemas/camouflage-project-config.schema.json
```

## See Also

- [[Configuration]] — Full configuration reference
- [[Buffer Local Config]] — Per-buffer overrides (layer 4)
