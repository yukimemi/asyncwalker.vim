# asyncwalker

Denops scan and walk files.

# Features

asyncwalker is a Vim plugin that walks files.

- Walks a directory in the background, so the editor stays responsive while it scans.
- Lists files only. Directories are never listed.
- Filters the list while you type, with a regular expression matched against the full path.
- Can be reopened without losing the list, with `:AsyncWalkResume`.
- No settings are required to start.

# Installation

Both [Deno](https://deno.land/) and [vim-denops/denops.vim](https://github.com/vim-denops/denops.vim) are required.
See [Requirements](#requirements).

If you use [folke/lazy.nvim](https://github.com/folke/lazy.nvim).

```lua
{
  "yukimemi/asyncwalker.vim",
  lazy = false,
  dependencies = {
    "vim-denops/denops.vim",
  },
}
```

If you use [junegunn/vim-plug](https://github.com/junegunn/vim-plug).

```vim
call plug#begin()
Plug 'vim-denops/denops.vim'
Plug 'yukimemi/asyncwalker.vim'
call plug#end()
```

If you use [Shougo/dein.vim](https://github.com/Shougo/dein.vim).

```vim
call dein#add('vim-denops/denops.vim')
call dein#add('yukimemi/asyncwalker.vim')
```

If you use [yukimemi/dvpm](https://github.com/yukimemi/dvpm).

```typescript
dvpm.add({ url: "yukimemi/asyncwalker.vim" });
```

# Requirements

- [Deno - A modern runtime for JavaScript and TypeScript](https://deno.land/)
- [vim-denops/denops.vim: 🐜 An ecosystem of Vim/Neovim which allows developers to write cross-platform plugins in Deno](https://github.com/vim-denops/denops.vim)

asyncwalker is a Denops plugin, so `deno` has to be executable on `$PATH`, and `denops.vim` has to be loaded before `:AsyncWalk` does anything.
Keep the plugin out of lazy loading (`lazy = false` above): Denops plugins are loaded asynchronously and do not survive being deferred.

The repository does not pin a Deno version; CI installs the latest stable one.

# Usage

No special settings are required.
`:AsyncWalk` and `:AsyncWalkBufferDir` command are available.

```vim
:AsyncWalk
```

Opens the walk window at the bottom of the screen and prompts `Search for pattern: `.
Type a pattern and press `<CR>` to start walking. Accepting an empty pattern matches every file.

```vim
:AsyncWalk \.ts$
```

Arguments that are not options are used as patterns. A pattern is a regular expression, matched case-insensitively against the file path, so `\.ts$` finds every TypeScript file.
Globs are not translated into regular expressions: `*.ts` is compiled as a regular expression too, where a leading `*` is a syntax error, so the walk lists nothing and reports nothing. See [the FAQ](#faq).

```vim
:AsyncWalk --path=~/src
```

`--path=<dir>` starts the walk from `<dir>` instead of the current directory. The value goes through Vim's `expand()`, so `~`, `$HOME` and `%:p:h` all work, and a relative path is resolved against the current directory.
`%` on its own is the current file name, not a directory; use `%:p:h` for the directory that holds it.
If no pattern is given, you are prompted for one, whether or not `--path` was passed.

## Filtering

While the walk is running the list fills in as files are found. Type on the filter line to narrow it down: the filter is a regular expression, matched case-insensitively against the full path, and the list is filtered as you type.
An empty filter matches everything. An invalid regular expression is ignored, and the list keeps the last valid filter's result.

The command line shows `[<matched> / <found>]` and, once the walk is over, `[<matched> / <found>] walk end !`.

## Opening a file

`<CR>` opens the entry under the cursor in the window you started the walk from, then closes both walk windows.
If the entry has gone away since the walk found it, `Not found: [<path>]` is reported first; the walk closes either way.

# Commands

`:AsyncWalk [--path=<dir>] [pattern ...]`
Walk files and display buffer.
You can filter files by typing.
If --path is not specified, current directory is used.
If no pattern is specified, you are prompted for one.

`:AsyncWalkBufferDir`
Same as `:AsyncWalk --path="%:p:h"`.
Takes no arguments, so it always prompts for a pattern.

`:AsyncWalkResume`
Resume walk buffer.
The entries that were already found are kept, the filter line is restored, and the walk starts again from the current directory, appending what is not in the list yet.
That start directory is the current one, not the directory of the interrupted walk.

# Config

No settings are required. However, the following settings can be made if necessary.

`g:asyncwalker_debug`
Enable debug messages. They are printed from the Denops worker with `console.log()`.
default is v:false

`g:asyncwalker_height`
Height of walk buffer.
default is 15

`g:asyncwalker_chunk`
Chunk size of walk buffer.
The list is refreshed every this many found entries while the walk is running, so a larger value means fewer redraws.
default is 500

`g:asyncwalker_ignore`
Ignore patterns.
Regular expressions, matched case-insensitively against the full path. Matching files are not listed, which is also how whole directories such as `.git` stay out.
The list replaces the default, so repeat the entries you still want:

```vim
let g:asyncwalker_ignore = ["\\.git", "\\.svn", "\\.hg", "\\.o$", "\\.obj$", "\\.a$",
      \ "\\.exe~?$", "tags$", "node_modules$"]
```

default is ["\\.git", "\\.svn", "\\.hg", "\\.o$", "\\.obj$", "\\.a$", "\\.exe~?$", "tags$"]

`g:asyncwalker_no_mapping`
Whether to disable default mappings.
Only the buffer-local defaults are disabled; the `<Plug>` mappings are always defined.
The value is read once, when the Denops plugin loads, so changing it later has no effect.
default is v:false

# Mappings

The default mappings are buffer-local and are installed when the buffer's `filetype` is set. All of them are disabled by `g:asyncwalker_no_mapping`.

## Walk buffer (`asyncwalker`)

| Mode | Default | Mapping | Description |
| ---- | ------- | ------- | ----------- |
| n, i | `<CR>` | `<Plug>(asyncwalker-enter)` | Open the entry under the cursor and close the walk. |
| n | `<ESC>` | `<Plug>(asyncwalker-quit)` | Stop walking and close the walk and filter buffers. |
| n | `i`, `a` | `<Plug>(asyncwalker-insert)` | Go to the filter line and start insert mode. |

## Filter buffer (`asyncwalker-filter`)

| Mode | Default | Mapping | Description |
| ---- | ------- | ------- | ----------- |
| n, i | `<CR>` | `<Plug>(asyncwalker-enter)` | Go to the walk buffer, open the entry under *its* cursor, and close the walk. |
| i | `<ESC>` | `<Plug>(asyncwalker-escape)` | Leave the filter line and go back to the walk buffer. |
| i | `<C-j>` | `<Plug>(asyncwalker-cursor-down)` | Move the cursor in the walk buffer to the next line. |
| i | `<C-k>` | `<Plug>(asyncwalker-cursor-up)` | Move the cursor in the walk buffer to the previous line. |

`<Plug>(asyncwalker-cursor-down)` and `<Plug>(asyncwalker-cursor-up)` are insert mode only, because they are meant to be used on the filter line without leaving insert mode. They move the cursor in the walk buffer, not in the filter buffer, and wrap around at the ends.

`<CR>` on the filter line does not read the filter line's own cursor: it moves to the walk buffer first and opens the entry under the cursor there, which is the line `<C-j>` and `<C-k>` move.

`<ESC>` therefore means two different things: in the walk buffer it quits, on the filter line it only goes back. The filter buffer has no quit mapping; quit from the walk buffer.

## `<Plug>` mappings

All `<Plug>` mappings are defined even if `g:asyncwalker_no_mapping` is set, so the defaults can be replaced:

```vim
augroup my_asyncwalker
  autocmd!
  autocmd FileType asyncwalker-filter inoremap <buffer> <C-n> <Plug>(asyncwalker-cursor-down)
  autocmd FileType asyncwalker-filter inoremap <buffer> <C-p> <Plug>(asyncwalker-cursor-up)
augroup END
```

`<Plug>(asyncwalker-cursor-down)`
Cursor move next line. (Default is <C-j>, filter buffer only)

`<Plug>(asyncwalker-cursor-up)`
Cursor move previous line. (Default is <C-k>, filter buffer only)

`<Plug>(asyncwalker-escape)`
Escape filter buffer and go to walk buffer. (Default is <ESC>, filter buffer only)

`<Plug>(asyncwalker-enter)`
Open cursor selected line. (Default is <CR>)

`<Plug>(asyncwalker-quit)`
Quit walk and filter buffer. (Default is <ESC>, walk buffer only)

`<Plug>(asyncwalker-insert)`
Go to filter buffer. (Default is i and a)

# Autocommands and filetypes

The walk is two scratch buffers:

| Buffer name | `filetype` | Contents |
| ----------- | ---------- | -------- |
| `asyncwalker` | `asyncwalker` | The list of found files. |
| `asyncwalker-filter` | `asyncwalker-filter` | One line: the filter pattern. |

Both are `buftype=nofile`, `bufhidden=hide` and unlisted, and are wiped when the walk is closed.

The plugin owns three autocommand groups: `asyncwalker` (refreshes the list on `CursorHold`), `asyncwalker-filter` (re-filters on `TextChanged`, `TextChangedI` and `TextChangedP`) and `asyncwalker-map` (installs the mappings above from `FileType`).
Your own `FileType asyncwalker` autocommands run alongside them, so this is the place for extra buffer-local settings:

```vim
augroup my_asyncwalker
  autocmd!
  autocmd FileType asyncwalker nnoremap <buffer><silent> q <Plug>(asyncwalker-quit)
augroup END
```

# FAQ

**`:AsyncWalk` is not an editor command.**
Denops did not load the plugin. Check that `denops.vim` is installed, that `deno` is on `$PATH`, and that neither plugin is lazy loaded.

**`:AsyncWalk` keeps asking `Search for pattern: `.**
It asks whenever no pattern argument is given, which includes `:AsyncWalk --path=...` and every `:AsyncWalkBufferDir`. Type a pattern, or press `<CR>` on the empty prompt to match every file.

**`:AsyncWalk` came back empty, although the directory has files.**
The filter may not match: it is a regular expression matched against the full path. Clear the filter line, or check that `g:asyncwalker_ignore` is not excluding them. Also check the counter: while the walk is running the list grows a chunk at a time.

**Typing `(` or `[` on the filter line does nothing.**
An unbalanced regular expression is an invalid pattern and is ignored, so the list keeps the previous result. Close the group, or use literal text.

**`<ESC>` closed the whole walk.**
In the walk buffer `<ESC>` is `<Plug>(asyncwalker-quit)`, which stops the walk and wipes both windows. On the filter line `<ESC>` only goes back to the walk buffer.

**`g:asyncwalker_no_mapping` had no effect.**
It is read once, when the Denops plugin loads. Set it in your vimrc, before the plugin loads.

**The list only shows files, no directories.**
Directories are not listed by design. Only files under the start directory are walked.

**`:AsyncWalkResume` walks a different directory than the walk I interrupted.**
It restarts from the current directory, so `:cd` back first if you want the same one.

**Patterns like `*.ts` list nothing and print no error.**
Patterns are compiled as regular expressions, not as globs, and `*.ts` is not a valid regular expression: `new RegExp("*.ts")` throws `SyntaxError: ... Nothing to repeat`. The walk window opens empty and the error never reaches you, so nothing is reported unless `g:asyncwalker_debug` is set. Use `\.ts$` instead.

# Development

```sh
deno task check   # type-check
deno task lint    # lint
deno task fmt     # format (deno fmt owns the formatting)
deno task test    # test
deno task ci      # check + lint + fmt --check + test, what CI runs
```

CI runs `deno task ci` on Ubuntu, macOS and Windows. The test suite is currently a smoke test in `denops/asyncwalker/main_test.ts`.

# Example

```vim
nnoremap <space>wa <cmd>AsyncWalk<cr>
nnoremap <space>ws <cmd>AsyncWalk --path=~/src<cr>
nnoremap <space>wD <cmd>AsyncWalk --path=~/.dotfiles<cr>
nnoremap <space>wc <cmd>AsyncWalk --path=~/.cache<cr>
nnoremap <space>wm <cmd>AsyncWalk --path=~/.memolist<cr>
nnoremap <space>wd <cmd>AsyncWalkBufferDir<cr>
nnoremap <space>wr <cmd>AsyncWalkResume<cr>
```

Pass a pattern to skip the prompt:

```vim
nnoremap <space>wt <cmd>AsyncWalk --path=~/src \.ts$<cr>
```

# License

Licensed under MIT License.

Copyright (c) 2023 yukimemi
