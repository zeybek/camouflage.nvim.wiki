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
max_lines: 5000               # false = no limit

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
# auto_check, check_on_save and check_on_change are ignored here unless the
# file is trusted (project_config.secure = true), since they send requests
pwned:
  enabled: true
  show_sign: true
  show_virtual_text: true
  show_line_highlight: true

# Integrations
integrations:
  telescope: true
  picker_results: true
  quickfix: true
  diff: true
  fzf: true
  mini_pick: true
  cmp:
    disable_in_masked: true
  blink:
    disable_in_masked: true

# Masking in :terminal buffers
terminal:
  enabled: false
  keys: sensitive               # sensitive | all

# Workspace audit
audit:
  ignore_patterns: ['.git', '.git/**', 'node_modules', 'node_modules/**']
  max_files_per_chunk: 50
  destination: quickfix        # quickfix | loclist
  open: true
  notify: true

# Rule-based masking policy
policy:
  enabled: true
  default_action: mask         # mask | ignore
  terminal_path_ignores:
    - .git/**
    - node_modules/**
  rules:
    - id: ignore-debug-flags
      action: ignore
      key: ['^DEBUG$', '^PORT$']
      parser: [env, json, yaml]
    - id: force-client-secrets
      action: mask
      allow_force: true
      ignore_case: true
      key:
        - client[_%.%-]?secret
        - private[_%.%-]?key

# Shared check configuration
checks:
  badges:
    position: right_align      # right_align | eol | inline
    separator: ' '
    separator_hl: Comment
  expiry:
    enabled: true
    show_threshold_seconds: 86400
    warn_threshold_seconds: 3600
    show_provider: true
    refresh:
      auto_interval: 60
  weak_secret:
    enabled: true
    min_length: 8
    min_sensitive_length: 12
    entropy_threshold: 3.0
    ignored_key_patterns: []
    ignored_value_patterns: []

# Custom registered checks can also read data-only options here.
# This does not register executable Lua code.
# checks:
#   local_policy:
#     enabled: false
#     label: team
```

> **Note:** The `project_config` section itself cannot be set in the project config (to avoid self-referencing loops), and neither can `shield`, so a cloned repository can't lock your editor. Runtime Lua functions also cannot be loaded from project config, and custom check entries under `checks.<name>` are data only.

### YAML details

Neovim has no YAML decoder of its own, so camouflage reads the file with a small parser of its own. It covers what a config file needs:

- `key: value`, nested blocks by indentation, `- item` lists and `[a, b]` inline lists
- strings with or without quotes, numbers, `true` / `false`
- `null`, `Null`, `NULL` and `~` mean the option isn't set, so its default applies
- a `#` after a space starts a comment (`style: dotted # for demos`), while a `#` inside quotes or right after a character (`color: "#fff"`, `url: a#b`) stays part of the value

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

This means project config overrides your personal `setup()` settings. That's on purpose, so project maintainers can set things for the team.

Values changed while Neovim runs are kept when the project config reloads: `:CamouflageToggle`, `:CamouflagePresent`, `:CamouflageExpiryToggle`, `:CamouflageWeakSecretToggle` and `require('camouflage.config').set()`.

## File Discovery

The global config comes from the nearest `.camouflage.yaml` in the working directory or above it.

Each buffer is also checked against its own repository: the nearest `.camouflage.yaml` above the file's directory. A file in another repository gets that repository's config, and a file with no project config above it doesn't inherit the one from the working directory.

## Validation

The project config is validated against `config.defaults`:
- Unknown top-level keys are rejected with a warning
- A value whose type doesn't match its default is dropped with a warning, at the top level and below it (`yank.auto_clear_seconds: soon`, `integrations.cmp: false`). The rest of the table is kept
- The `version: 1` field is required, and a file without it isn't applied at all
- A project file that turns masking off (`enabled: false`), or can leave values unmasked another way (`auto_enable: false`, a `max_lines` below the default, `policy.enabled: false`, `policy.default_action: ignore`, a policy rule or terminal path ignore that matches every value), gets a warning with its path

Validation errors are shown as notifications when `project_config.notify = true` (default).

## Security Mode

Project config files are data-only and sanitized by default. If you open untrusted repositories and want Neovim's trust gate, enable secure loading in your personal setup:

```lua
require('camouflage').setup({
  project_config = {
    secure = true,
  },
})
```

With `secure = true`, camouflage reads the project file through `vim.secure.read`. A never-trusted project config is not applied until you view it and run `:trust`.

## File Watcher

camouflage.nvim can watch for changes to `.camouflage.yaml` and reload automatically.

### Watcher Configuration

```lua
require('camouflage').setup({
  project_config = {
    enabled = true,              -- Enable repo config loading
    filename = '.camouflage.yaml',
    notify = true,               -- Show warnings for parse/validation issues
    secure = false,               -- Gate project config behind vim.secure/:trust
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
| `autocmd` | Uses `BufWritePost`, `BufDelete` and `BufNewFile` on the file |
| `both` | Uses both backends simultaneously |

### Status Commands

```vim
:CamouflageProjectConfigStatus       " Show current config status
:CamouflageProjectConfigWatchStatus  " Show watcher status
```

## JSON Schema

A JSON Schema is provided for editor validation. It describes every option a project file can set, and the template `:CamouflageInit` writes passes it:

```
https://raw.githubusercontent.com/zeybek/camouflage.nvim/main/schemas/camouflage-project-config.schema.json
```

Add this comment at the top of your `.camouflage.yaml` for IDE support:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/zeybek/camouflage.nvim/main/schemas/camouflage-project-config.schema.json
```

## See Also

- [[Configuration]]: Full configuration reference
- [[Buffer Local Config]]: Per-buffer overrides (layer 4)
- [[Workspace Audit]]: `audit` configuration
- [[Rule Based Policy]]: `policy` configuration
- [[Weak Secret Check]]: `checks.weak_secret` configuration
