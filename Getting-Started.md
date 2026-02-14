# Getting Started

## Installation

### Using lazy.nvim

```lua
{
  "zeybek/camouflage.nvim",
  opts = {},
  keys = {
    { "<leader>cm", "<cmd>CamouflageToggle<cr>", desc = "Toggle Camouflage" },
  },
}
```

## Usage

- `:CamouflageToggle` — Toggle masking on/off
- `:CamouflageEnable` — Enable masking
- `:CamouflageDisable` — Disable masking

## How It Works

camouflage.nvim uses Neovim's extmark API to overlay mask characters (`*`) on top of sensitive values. Your actual file content is **never modified** — the masking is purely visual.
