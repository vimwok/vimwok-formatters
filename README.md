# vimwok-formatters

Format the current buffer with tools from its project or an attached language server.

```lua
require("nvim_formatters").setup()
```

Requires vimwok-editor-core. Formatter executables are discovered locally. Use `:Format` or the `format(opts)` API. Formatter preference callbacks can be passed as `python` and `web`.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

| Key | Mode | Action |
| --- | --- | --- |
| `<leader>df` | n | Format document |
| `<leader>di` | n | Sort Python imports |
| `<leader>db` | n | Format Python with Black |
| `<leader>ds` | n | Toggle format on save |
| `<leader>dx` | n | Trim trailing whitespace |
| `<leader>xp` | n | Python tools status |
<!-- /package-keys -->
