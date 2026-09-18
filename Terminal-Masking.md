# Terminal Masking

The file is masked, the terminal next to it is not. `env`, `printenv`, a failed curl echoing its headers, a test runner dumping its config: all of them put real values on the same screen.

camouflage can mask them, and it is **off by default**.

```lua
require('camouflage').setup({
  terminal = {
    enabled = true,       -- opt in
    keys = 'sensitive',   -- 'sensitive' | 'all'
  },
})
```

## Why it is off by default

There is no file behind terminal output, so there is no parser and no key structure to rely on, only the shape of a line. That is a guess, and a guess that stars half of a build log is worse than nothing.

With `keys = 'sensitive'` a line is covered when its key matches the sensitive key list of the [[Weak Secret Check]]:

```text
API_KEY=***********************
DB_PASSWORD=*******
HOME=/Users/demo
make: build=release
```

With `keys = 'all'`, every `KEY=value` line is covered, which hides more and is noisier:

```text
API_KEY=***********************
DB_PASSWORD=*******
HOME=***********
make: *************
```

Note the last line. `make: build=release` has the shape of an assignment, so the key filter is what keeps build output readable, not the shape.

## Choosing the keys yourself

`key_patterns` replaces the sensitive list entirely. They are Lua patterns, matched against the lower-cased key:

```lua
require('camouflage').setup({
  terminal = {
    enabled = true,
    key_patterns = { 'password', 'token', 'licence' },
  },
})
```

## Turning it off for one terminal

A TUI that repaints constantly (lazygit, k9s) has no assignments worth covering and plenty of text that looks like one:

```lua
vim.b.camouflage_terminal = false
```

Set it from an autocmd if a particular command always opens the same way:

```lua
vim.api.nvim_create_autocmd('TermOpen', {
  pattern = '*lazygit*',
  callback = function(args)
    vim.b[args.buf].camouflage_terminal = false
  end,
})
```

## What it costs

Masks are produced while the screen is drawn, for the rows on screen only, so scrollback and a command printing thousands of lines cost the same as a short one.

## Limits

- only lines that look like `KEY=value`, `key: value` or `ENV KEY value` are considered
- a value printed on its own line, or wrapped across lines, has nothing to match
- the terminal's own text is untouched: copying from it still copies the real output

## See Also

- [[Presentation Mode]] — turns this on for the duration of a demo
- [[Security Model]] — the full list of what is and is not covered
- [[Weak Secret Check]] — where the sensitive key list comes from
