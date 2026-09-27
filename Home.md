# camouflage.nvim

**Mask sensitive values in config files during screen sharing.**

camouflage.nvim is a Neovim plugin that draws a mask over secrets in `.env`, JSON, YAML, TOML, `.properties`/INI, `.netrc`, XML, `.http`, Terraform/HCL and Dockerfile files. The file itself is never changed.

[![Version](https://img.shields.io/github/v/release/zeybek/camouflage.nvim?style=flat&color=yellow)](https://github.com/zeybek/camouflage.nvim/releases)
[![CI](https://github.com/zeybek/camouflage.nvim/actions/workflows/ci.yml/badge.svg)](https://github.com/zeybek/camouflage.nvim/actions/workflows/ci.yml)
[![Neovim](https://img.shields.io/badge/Neovim-0.9%2B-green?logo=neovim)](https://neovim.io)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/zeybek/camouflage.nvim/blob/main/LICENSE)

## Key Features

- **10 formats** out of the box, from `.env` and JSON to Terraform and Dockerfiles, see [[Supported File Formats]]
- **TreeSitter-powered** parsing for structured files (JSON, YAML, TOML, XML, HTTP, HCL, Dockerfile)
- **5 masking styles**: `stars`, `dotted`, `text`, `scramble`, and `partial` per key through policy rules
- **Masked while you edit**: typed, put and pasted values are covered before the frame that would show them
- **Reveal & Yank**: Temporarily reveal or copy masked values
- **Follow Cursor Mode**: Auto-reveal the current line as you navigate
- **Workspace Audit**: Scan supported files into quickfix or location-list without exposing plaintext
- **Rule-Based Policy**: Data-only ignore and force-mask rules for paths, parsers, keys, metadata, and safe value shapes
- **Weak Secret Check**: Offline badges for defaults, placeholders, short values, repeated values, and low-entropy tokens
- **Custom Check API**: Register trusted Lua checks that render through the shared badge pipeline
- **Have I Been Pwned**: Check passwords against the breach database
- **JWT Expiry Hints**: Decode the `exp` claim and show `[valid 5h]`, `[expires in 30m]` or `[expired 3d ago]` badges
- **Masked beyond the file**: picker result rows, quickfix and location lists, diffs and `git commit -v`
- **Presentation mode**: One command that masks everything and refuses reveals while you share your screen
- **Terminal masking**: Opt-in masking for values printed by commands in `:terminal`
- **Screen shield**: Cover the whole editor with a camouflage pattern until a key is pressed, by hand or when Neovim loses focus
- **Picker integrations**: Previews and result rows in Telescope, Snacks.nvim, fzf-lua and mini.pick
- **Completion**: nvim-cmp and blink.cmp turned off in masked buffers
- **Health check**: `:checkhealth camouflage` says why a file is or is not masked
- **Audit for CI**: JSON report and an exit code from a headless run
- **Lualine component**: Show masking status in your statusline
- **Project config**: Enforce repo-level defaults via `.camouflage.yaml`
- **Event system**: Hooks for extending functionality
- **Zero file modification**: All masking is purely visual using Neovim extmarks

## Quick Start

```lua
-- lazy.nvim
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

## Wiki Pages

### Getting Started
- [[Getting Started]]: Installation, basic setup, and first steps

### Usage
- [[Commands and Keymaps]]: All commands and suggested keybindings
- [[Supported File Formats]]: Complete list of supported file types
- [[Security Model]]: What visual masking does and does not protect
- [[Presentation Mode]]: One command for "I am about to share my screen"
- [[Screen Shield]]: Cover the whole editor until a key is pressed
- [[Workspace Audit]]: Redacted workspace scanning into quickfix or location-list
- [[Custom Patterns]]: Opt-in patterns for unsupported file types such as `*.myconfig`
- [[Custom Parsers]]: Register your own parsers via the public API

### Configuration
- [[Configuration]]: Full configuration reference
- [[Project Config]]: Repo-level `.camouflage.yaml` configuration
- [[Rule Based Policy]]: Data-only masking policy for ignore and force-mask rules
- [[Buffer Local Config]]: Per-buffer overrides

### Features
- [[Weak Secret Check]]: Offline quality hints for weak or placeholder secrets
- [[Have I Been Pwned]]: Password breach checking integration
- [[JWT Expiry Hints]]: Decode JWT `exp` claim and show inline expiry badges
- [[Integrations]]: Pickers, quickfix, diffs, completion and Lualine
- [[Terminal Masking]]: Opt-in masking for command output
- [[TreeSitter]]: TreeSitter queries and customization

### Developer
- [[API]]: Lua API reference
- [[Custom Check API]]: Trusted sync and async Lua checks
- [[Events and Hooks]]: Event system for extending functionality
- [[Architecture]]: Internal architecture and code flow

### Help
- [[Troubleshooting]]: Common issues and solutions
