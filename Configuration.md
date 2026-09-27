# Configuration

camouflage.nvim is configured through the `setup()` function. Every option is optional, and the plugin works with zero configuration.

## Full Configuration Reference

```lua
require('camouflage').setup({
  -- General
  enabled = true,              -- Enable/disable the plugin
  debug = false,               -- Enable verbose debug logging
  auto_enable = true,          -- Automatically mask on file open
  debounce_ms = 150,           -- Delay before the full re-parse, edited rows are masked right away
  max_lines = 5000,            -- Skip files larger than this, false = no limit

  -- Appearance
  style = 'stars',             -- 'text' | 'dotted' | 'stars' | 'scramble'
  mask_char = '*',             -- Character for stars/dotted style
  mask_length = nil,           -- nil = actual length, number = fixed
  hidden_text = '************************',  -- For 'text' style
  highlight_group = 'Comment', -- Highlight group for masked text

  -- Custom colors (overrides highlight_group when set)
  colors = {
    foreground = '#808080',       -- Text color (six-digit hex or color name)
    background = 'transparent',   -- Background ('transparent', hex or color name)
    bold = false,
    italic = false,
  },

  -- Extra files for a parser. A list you set replaces this one, and every
  -- parser still brings its own file patterns, so builtin formats stay masked.
  patterns = {
    { file_pattern = { '.env*', '*.env', '.envrc' }, parser = 'env' },
    { file_pattern = { '*.sh' }, parser = 'env' },
    { file_pattern = { '*.json', '*.jsonc' }, parser = 'json' },
    { file_pattern = { '*.yaml', '*.yml' }, parser = 'yaml' },
    { file_pattern = { '*.toml' }, parser = 'toml' },
    { file_pattern = { '*.properties', '*.ini', '*.conf', 'credentials' }, parser = 'properties' },
    { file_pattern = { '.netrc', '_netrc' }, parser = 'netrc' },
    { file_pattern = { '*.xml' }, parser = 'xml' },
    { file_pattern = { '*.http' }, parser = 'http' },
    { file_pattern = { '*.tf', '*.tfvars', '*.hcl' }, parser = 'hcl' },
    { file_pattern = { 'Dockerfile', 'Dockerfile.*', '*.dockerfile',
                       'Containerfile', 'Containerfile.*' }, parser = 'dockerfile' },
  },

  -- Parser settings
  parsers = {
    include_commented = true,      -- Include commented lines (all parsers)
    env = {
      include_export = true,       -- Include export KEY=value
    },
    json = {
      max_depth = 10,              -- Maximum nesting depth
    },
    yaml = {
      max_depth = 10,              -- Maximum nesting depth
    },
    xml = {
      max_depth = 10,              -- Maximum nesting depth
    },
    hcl = {
      max_depth = 10,              -- Maximum block nesting depth
    },
  },

  -- Integrations
  integrations = {
    telescope = true,              -- Mask values in Telescope previews
    picker_results = true,         -- Mask matched lines in picker result rows
    quickfix = true,               -- Mask matched lines in quickfix/location lists
    diff = true,                   -- Mask values in diff and commit buffers
    fzf = true,                    -- Mask fzf-lua previews and result rows
    mini_pick = true,              -- Mask mini.pick previews, result rows and title
    cmp = {
      disable_in_masked = true,    -- Disable nvim-cmp in masked buffers
    },
    blink = {
      disable_in_masked = true,    -- Disable blink.cmp in masked buffers
    },
  },

  -- Terminal output (opt in)
  terminal = {
    enabled = false,               -- Mask KEY=value output in :terminal buffers
    keys = 'sensitive',            -- 'sensitive' | 'all'
    -- key_patterns = { 'password', 'token' },  -- replaces the sensitive list
  },

  shield = {
    on_focus_lost = false,         -- tmux needs `set -g focus-events on`
  },

  -- Reveal settings
  reveal = {
    highlight_group = 'CamouflageRevealed',  -- Highlight for revealed values
    notify = false,                           -- Show notifications
    follow_cursor = false,                    -- Auto-reveal current line
  },

  -- Yank settings
  yank = {
    default_register = '+',       -- System clipboard
    notify = true,                -- Show notification after copy
    auto_clear_seconds = 30,      -- Auto-clear the register, 0 keeps it
    confirm = true,               -- Require confirmation before copying
    confirm_message = 'Copy value of "%s" to clipboard?',
  },

  -- Have I Been Pwned integration (requires Neovim 0.10+)
  -- `pwned` is kept for compatibility and is mirrored into `checks.pwned`.
  pwned = {
    enabled = true,
    auto_check = false,           -- Network check on BufEnter (opt in)
    check_on_save = false,        -- Network check on BufWritePost (opt in)
    check_on_change = false,      -- Network check on TextChanged (opt in)
    show_sign = true,             -- Show sign column indicator
    show_virtual_text = true,     -- Show virtual text with breach count
    show_line_highlight = true,   -- Highlight the line
    sign_text = '!',
    sign_hl = 'DiagnosticWarn',
    virtual_text_format = 'PWNED (%s)',
    virtual_text_hl = 'DiagnosticWarn',
    line_hl = 'CamouflagePwned',
  },

  -- Per-value checks (shared badges renderer)
  checks = {
    badges = {
      position = 'right_align',   -- 'right_align' | 'eol' | 'inline'
      separator = ' ',
      separator_hl = 'Comment',
    },
    expiry = {
      enabled = true,
      show_threshold_seconds = 86400,   -- show badge when < 24h left
      warn_threshold_seconds = 3600,    -- warning color when < 1h left
      show_provider = true,             -- include name from iss claim
      refresh = { auto_interval = 60 }, -- background timer seconds, 0 disables
    },
    weak_secret = {
      enabled = true,
      min_length = 8,
      min_sensitive_length = 12,
      entropy_threshold = 3.0,
      sensitive_key_patterns = {
        'password',
        'passwd',
        'passphrase',
        'secret',
        'token',
        'api[_%-]*key',
        'access[_%-]*key',
        'private[_%-]*key',
        'client[_%-]*secret',
        'auth[_%-]*token',
        'credential',
      },
      ignored_key_patterns = {},
      ignored_value_patterns = {},
      common_values = {
        'password',
        'password1',
        'password123',
        'secret',
        'secret123',
        'changeme',
        'changeit',
        'admin',
        'default',
        'test',
        'testing',
        'demo',
        'dummy',
        'qwerty',
        'letmein',
        'welcome',
        'hunter2',
      },
      show_sign = false,
      sign_text = '!',
      sign_hl = 'DiagnosticWarn',
      show_virtual_text = true,
      virtual_text_format = '[weak: %s]',
      virtual_text_hl = 'DiagnosticWarn',
      line_hl = nil,
    },
    -- Legacy `pwned = { ... }` above is mirrored into checks.pwned automatically.
    -- Registered public checks also read data-only options from checks.<name>.
  },

  -- Workspace audit
  audit = {
    ignore_patterns = { '.git', '.git/**', 'node_modules', 'node_modules/**' },
    max_files_per_chunk = 50,
    destination = 'quickfix',     -- 'quickfix' | 'loclist'
    open = true,
    notify = true,
  },

  -- Data-only masking policy
  policy = {
    enabled = true,
    default_action = 'mask',      -- 'mask' | 'ignore'
    terminal_path_ignores = {},
    rules = {
      -- {
      --   id = 'ignore-debug-flags',
      --   action = 'ignore',
      --   key = { '^DEBUG$', '^PORT$' },
      --   parser = { 'env', 'json', 'yaml' },
      -- },
    },
  },

  -- Project config
  project_config = {
    enabled = true,
    filename = '.camouflage.yaml',
    notify = true,
    secure = false,               -- Gate project config behind vim.secure/:trust
    watch_enabled = true,
    watch_backend = 'auto',       -- 'auto' | 'autocmd' | 'fs' | 'both'
    watch_debounce_ms = 200,
    max_watched_roots = 10,
    notify_on_reload = false,
  },

  -- Custom file patterns
  custom_patterns = {},

  -- Event hooks
  hooks = {
    on_before_decorate = function(bufnr, filename) end,
    on_variable_detected = function(bufnr, var) end,
    on_after_decorate = function(bufnr, variables) end,
  },
})
```

## General Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | `boolean` | `true` | Enable or disable the plugin globally |
| `debug` | `boolean` | `false` | Enable verbose debug logging (view with `:messages`) |
| `auto_enable` | `boolean` | `true` | Automatically mask values when opening supported files |
| `debounce_ms` | `number` | `150` | Delay (ms) before the buffer is re-parsed after a change. Edited rows do not wait for it, see below |
| `max_lines` | `number \| false` | `5000` | Skip masking for files larger than this many lines (performance guard). `false` turns the check off, `nil` can't, since it doesn't override the default |

### What `debounce_ms` does

An edit is masked twice. The changed rows are covered while the change is
applied, before Neovim redraws, from a line-level match. Then the full re-parse
runs, `debounce_ms` after you stop typing, and replaces those provisional masks
with the exact ones.

So the delay is not how long a value stays readable, it is how long the exact
result takes. It still matters for three things:

- a value your [[Rule Based Policy]] or hooks exclude stays covered until the re-parse
- a new line in the middle of a multi-line value, or a `.netrc` line of bare
  tokens, has no separator to match, so it waits for the re-parse
- badges ([[Weak Secret Check]], [[JWT Expiry Hints]]) appear with the re-parse

`0` re-parses on the next event loop tick, which costs more on large files and
no longer buys you anything in terms of exposure.

## Appearance Options

### Masking Styles

| Style | Description | Example |
|-------|-------------|---------|
| `stars` | Replace with mask character | `my_secret` → `*********` |
| `dotted` | Replace with bullet character | `my_secret` → `•••••••••` |
| `text` | Replace with fixed text | `my_secret` → `************************` |
| `scramble` | Deterministic character shuffle | `my_secret` → `m_ryecest` |

The `scramble` style keeps the first and last characters and shuffles the rest with a Fisher-Yates shuffle seeded by the content, so the same value always gives the same output.

`scramble` is cosmetic, not protective: it leaks the value length and character set. Use `stars`, `dotted`, or `text` when you want lower on-screen exposure.

### Mask Character

```lua
mask_char = '*'    -- Used by the 'stars' style (default). 'dotted' always uses •
mask_char = '#'    -- Use hash instead
mask_char = 'X'    -- Use X instead
```

### Fixed Mask Length

```lua
mask_length = nil  -- Use actual value length (default)
mask_length = 8    -- Always show 8 mask characters regardless of value length
```

### Custom Colors

When `colors` is set, it creates a custom `CamouflageMask` highlight group that overrides `highlight_group`:

```lua
colors = {
  foreground = '#808080',      -- Six-digit hex color or Vim color name
  background = 'transparent',  -- 'transparent', hex color or color name
  bold = false,
  italic = false,
}
```

Hex colors take six digits. A color Neovim doesn't know (`'#fff'`, a misspelled name) is left out with a warning, and the rest of `colors` still applies.

## Highlight Groups

camouflage.nvim defines the following highlight groups:

| Group | Default | Purpose |
|-------|---------|---------|
| `CamouflageMask` | Built from `colors` | Masked values when `colors` is set, otherwise `highlight_group` is used |
| `CamouflageRevealed` | `fg=#1a1b26 bg=#e0af68 bold` | Revealed values (yellow background) |
| `CamouflagePwned` | `bg=#3d1f1f` | Pwned password lines |
| `CamouflagePwnedSign` | `fg=#ff6b6b bold` | Pwned sign column |
| `CamouflagePwnedVirtualText` | `fg=#ff6b6b italic` | Pwned virtual text |
| `CamouflageShield1` to `CamouflageShield4` | woodland greens and brown | [[Screen Shield]] pattern |
| `CamouflageShieldCard` | Links to `NormalFloat` | Screen shield card |
| `CamouflageShieldBorder` | Links to `FloatBorder` | Screen shield card border |
| `CamouflageShieldTitle` | Links to `Title` | Screen shield card title |
| `CamouflageShieldText` | Links to `Comment` | Screen shield card text |
| `CamouflageShieldInput` | Links to `Normal` | Screen shield password dots |
| `CamouflageShieldError` | Links to `ErrorMsg` | Screen shield `wrong password` |

You can override these in your colorscheme:

```lua
vim.api.nvim_set_hl(0, 'CamouflageRevealed', { fg = '#000000', bg = '#ffcc00', bold = true })
```

## File Patterns

`patterns` maps more file globs to a parser. It is a list, so setting it in
`setup()` replaces the default list instead of adding to it, but the builtin
formats stay masked either way: every registered parser brings its own file
patterns. Use this list to map more files to a parser, and
`require('camouflage').unregister_parser(name)` to stop masking a builtin format.

To handle a format no parser covers, use `custom_patterns` ([[Custom Patterns]])
or register a parser ([[Custom Parsers]]).

| Field | Type | Description |
|-------|------|-------------|
| `file_pattern` | `string \| string[]` | Basename globs, matched against the file name |
| `parser` | `string` | Name of a registered parser |

See [[Supported File Formats]] for the full built-in list.

## Integration Options

`integrations` decides where masking applies beyond the file buffer itself.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `telescope` | `boolean` | `true` | Mask Telescope preview buffers |
| `picker_results` | `boolean` | `true` | Mask the matched line in picker result rows (Telescope, Snacks, fzf-lua, mini.pick) |
| `quickfix` | `boolean` | `true` | Mask the matched line in quickfix and location list rows |
| `diff` | `boolean` | `true` | Mask values in diff, gitcommit and git buffers |
| `fzf` | `boolean` | `true` | Mask fzf-lua previews and result rows |
| `mini_pick` | `boolean` | `true` | Mask mini.pick previews, result rows and the preview title |
| `cmp.disable_in_masked` | `boolean` | `true` | Turn nvim-cmp off in masked buffers |
| `blink.disable_in_masked` | `boolean` | `true` | Turn blink.cmp off in masked buffers |

Snacks.nvim previews are masked whenever Snacks is installed and need no option.
oil.nvim needs none either: its preview opens a normal buffer, which the usual
path masks. See [[Integrations]].

## Terminal Options

`terminal` masks values printed by commands inside `:terminal` buffers. It is
off by default, because terminal output has no file behind it, so there is no
parser and no key structure, only the shape of a line.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | `boolean` | `false` | Mask values in terminal buffers |
| `keys` | `'sensitive' \| 'all'` | `'sensitive'` | Which keys count: the weak-check's sensitive list, or every `KEY=value` |
| `key_patterns` | `string[]` | `nil` | Lua patterns that replace the sensitive list entirely |

`vim.b.camouflage_terminal = false` turns it off for a single terminal. See
[[Terminal Masking]].

## Shield Options

`shield` configures `:CamouflageShield`, which covers the whole editor until a
key is pressed.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `on_focus_lost` | `boolean` | `false` | Cover the editor when Neovim loses focus |
| `password_hash` | `string` | `nil` | Overrides the password saved by `:CamouflageShieldPassword` |
| `text` | `string` | depends on whether a password is set | Text on the card, `\n` for a new line |

Shield options can only be set in `setup()`, a project config that sets them is
refused.

`on_focus_lost` depends on the terminal reporting focus changes. Inside tmux
that is off by default: add `set -g focus-events on` to `~/.tmux.conf`, or the
shield never comes down on its own. See [[Screen Shield]].

## Configuration Layers

camouflage.nvim supports multiple configuration layers with the following merge precedence (later overrides earlier):

1. Defaults, the built-in values
2. `setup()` options, your `require('camouflage').setup({...})` call
3. Project config, `.camouflage.yaml` in the project root
4. Buffer-local overrides, `vim.b.camouflage_*` variables

See [[Project Config]] and [[Buffer Local Config]] for details on layers 3 and 4.

## Hot Reload

Configuration changes via `config.set()` are applied immediately, and the plugin refreshes all visible buffers when settings change.

## Workspace Audit Options

`audit` configures `:CamouflageAudit`, which scans supported files into quickfix or location-list without returning plaintext values.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `ignore_patterns` | `string[]` | `{'.git', '.git/**', 'node_modules', 'node_modules/**'}` | Root-relative or basename globs skipped by audit |
| `max_files_per_chunk` | `integer` | `50` | Number of files processed per scheduled async chunk |
| `destination` | `'quickfix' \| 'loclist'` | `'quickfix'` | Default result list target |
| `open` | `boolean` | `true` | Open the list after findings are written |
| `notify` | `boolean` | `true` | Show audit completion notifications |

See [[Workspace Audit]] for command and API details.

## Rule-Based Policy Options

`policy` decides whether already-detected variables should be masked or ignored. It is data-only and works in both `setup()` and `.camouflage.yaml`.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | `boolean` | `true` | Enable policy evaluation |
| `default_action` | `'mask' \| 'ignore'` | `'mask'` | Fallback action when no rule matches |
| `terminal_path_ignores` | `string[]` | `{}` | Root-relative path globs ignored before ordered rules |
| `rules` | `table[]` | `{}` | Ordered rules using path, parser, key, metadata, and safe value predicates |

See [[Rule Based Policy]] for precedence, predicates, and examples.

## Checks Namespace

`checks` is the canonical namespace for per-value checks and the shared badge renderer.

| Section | Purpose |
|---------|---------|
| `checks.badges` | Shared badge position, separator, and separator highlight |
| `checks.pwned` | Same table as legacy top-level `pwned` |
| `checks.expiry` | JWT expiry hint settings |
| `checks.weak_secret` | Offline weak-secret quality hints |
| `checks.<custom>` | Data-only config for checks registered with `register_check()` |

See [[Weak Secret Check]], [[JWT Expiry Hints]], [[Have I Been Pwned]], and [[Custom Check API]].

## See Also

- [[Project Config]]: Repo-level configuration
- [[Buffer Local Config]]: Per-buffer overrides
- [[Custom Patterns]]: Define patterns for unsupported file types
- [[Workspace Audit]]: Redacted workspace scanning
- [[Rule Based Policy]]: Declarative masking policy
