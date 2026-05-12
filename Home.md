# camouflage.nvim

**Mask sensitive values in config files during screen sharing.**

camouflage.nvim is a Neovim plugin that visually masks secrets in `.env`, `.json`, `.yaml`, `.toml`, `.properties`, `.netrc`, `.xml`, `.http`, **Terraform/HCL**, and **Dockerfile** files using extmarks — **without modifying the actual file content**.

[![Version](https://img.shields.io/github/v/release/zeybek/camouflage.nvim?style=flat&color=yellow)](https://github.com/zeybek/camouflage.nvim/releases)
[![CI](https://github.com/zeybek/camouflage.nvim/actions/workflows/ci.yml/badge.svg)](https://github.com/zeybek/camouflage.nvim/actions/workflows/ci.yml)
[![Neovim](https://img.shields.io/badge/Neovim-0.9%2B-green?logo=neovim)](https://neovim.io)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/zeybek/camouflage.nvim/blob/main/LICENSE)

## Key Features

- **17+ file formats** supported out of the box
- **TreeSitter-powered** parsing for structured files (JSON, YAML, TOML, XML, HTTP, HCL, Dockerfile)
- **4 masking styles**: `stars`, `dotted`, `text`, `scramble`
- **Reveal & Yank**: Temporarily reveal or copy masked values
- **Follow Cursor Mode**: Auto-reveal the current line as you navigate
- **Have I Been Pwned**: Check passwords against the breach database
- **JWT Expiry Hints**: Decode `exp` claim and show `[expires in 2h]` badges
- **Telescope & Snacks.nvim**: Mask values in preview buffers
- **Lualine component**: Show masking status in your statusline
- **Project config**: Enforce repo-level defaults via `.camouflage.yaml`
- **Event system**: Hooks for extending functionality
- **Zero file modification**: All masking is purely visual using Neovim extmarks

## Quick Start

```lua
-- lazy.nvim
{
  'zeybek/camouflage.nvim',
  event = 'VeryLazy',
  opts = {},
  keys = {
    { '<leader>ct', '<cmd>CamouflageToggle<cr>', desc = 'Toggle Camouflage' },
    { '<leader>cr', '<cmd>CamouflageReveal<cr>', desc = 'Reveal Line' },
    { '<leader>cy', '<cmd>CamouflageYank<cr>', desc = 'Yank Value' },
    { '<leader>cf', '<cmd>CamouflageFollowCursor<cr>', desc = 'Follow Cursor' },
  },
}
```

## Wiki Pages

### Getting Started
- [[Getting Started]] — Installation, basic setup, and first steps

### Usage
- [[Commands and Keymaps]] — All commands and suggested keybindings
- [[Supported File Formats]] — Complete list of supported file types
- [[Custom Patterns]] — Define patterns for unsupported file types
- [[Custom Parsers]] — Register your own parsers via the public API

### Configuration
- [[Configuration]] — Full configuration reference
- [[Project Config]] — Repo-level `.camouflage.yaml` configuration
- [[Buffer Local Config]] — Per-buffer overrides

### Features
- [[Have I Been Pwned]] — Password breach checking integration
- [[JWT Expiry Hints]] — Decode JWT `exp` claim and show inline expiry badges
- [[Integrations]] — Telescope, Snacks.nvim, nvim-cmp, Lualine
- [[TreeSitter]] — TreeSitter queries and customization

### Developer
- [[API]] — Lua API reference
- [[Events and Hooks]] — Event system for extending functionality
- [[Architecture]] — Internal architecture and code flow

### Help
- [[Troubleshooting]] — Common issues and solutions
