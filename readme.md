# 🚀 Ergonomic Neovim (0.13+) config

## Plugin/package manager
- Lazy (`lazy-boostrap.lua` bootstraps lazy.nvim if not installed)

## Integrated plugins
- [x] [blink.cmp](https://github.com/Saghen/blink.cmp) (fastest completion engine)
- [x] [codediff.nvim](https://github.com/esmuellert/codediff.nvim) (1-to-1 ~vscrap~ vscode diff matching based on Myers algorithm)
- [x] [fidget.nvim](https://github.com/j-hui/fidget.nvim) (unobtrusive lsp indexing indicator and more)
- [x] [gitsigns](https://github.com/lewis6991/gitsigns.nvim) (git inside)
- [x] [inc-rename](https://github.com/smjonas/inc-rename.nvim) (maybe obsolete with 0.13 multicursors)
- [x] [indent-blankline-nvim](https://github.com/lukas-reineke/indent-blankline.nvim) (indentline guides)
- [x] [marks](https://github.com/chentoast/marks.nvim) (marks reimagined)
- [x] [mini-statusline](https://github.com/nvim-mini/mini.statusline) (status line)
- [x] [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) (lsp configs)
- [x] [nvim-surround](https://github.com/kylechui/nvim-surround) (surround and friends w/o vim-golf)
- [x] [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) (syntax and parsing, sitting in a tree...)
- [x] [telescope](https://github.com/nvim-telescope/telescope.nvim) (80% of neovim's ui experience)
- [x] [ultimate-autopair](https://github.com/altermo/ultimate-autopair.nvim) (autopairs)
- [x] [vimade](https://github.com/TaDaa/vimade) (fades and more)
- [x] [which-key](https://github.com/folke/which-key.nvim) (hello emacs)
- [x] [yazi-nvim](https://github.com/mikavilpas/yazi.nvim) ([yazi](https://github.com/sxyazi/yazi) inside nvim)


## WIP
- [ ] Structural (not yet plugin-level material): follows Helix's model of next/prev selection across Treesitter nodes
- [ ] DAP

## Keymaps
-  Heavily optimized for (a slightly customized) [Graphite](https://github.com/rdavison/graphite-layout) layout
    mapped to [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) split keyboard

## News
- `nvim-treesitter` is now on `main` branch
    (dropped incremental selection and some other functionality)
- `telescope` is on v0.2
- 0.13 adds native multicursors
- native plugin manager (`vim.pack`)

## Plugins to consider
- [conform.nvim](https://github.com/stevearc/conform.nvim)
- [possession](https://github.com/gennaro-tedesco/nvim-possession)
- [auto-session](https://github.com/rmagatti/auto-session)

## Lower priority
- [mason.nvim](https://github.com/mason-org/mason.nvim)
- [mason-tool-installer](https://github.com/WhoIsSethDaniel/mason-tool-installer.nvim) (might be useful for DAP)

## Future releases and associated points of interest (v0.12+)
