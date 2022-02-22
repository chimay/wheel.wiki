`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

* [Interfaces](#interfaces)
* [Mappings](#mappings)
	* [Define your own maps](#define-your-own-maps)
* [Auto read & write](#auto-read--write)

<!-- vim-markdown-toc -->

# Interfaces

Wheel has four main interfaces :

- [straightforward functions](straightforward) : for action that
  does not require any user input
- [prompting functions](prompting-functions) : require user input at prompt
    + advanced completion is available
- [dedicated buffers](dedicated-buffers) : for more advanced operations
    + full power of (neo)vim buffer
    + filter
    + selection
    + context menus
    + edit mode
- [meta-command](command) : with subcommands, actions and advanced completion

# Mappings

To avoid conflict with your personal bindings, wheel mappings until level
2 included are all using a generic prefix. The first step is to choose
a prefix you are comfortable with. Here are some ideas you could use :

```vim
" default
let g:wheel_config.prefix = '<M-w>'

" works on nvim-qt, not on gvim or in terminal
let g:wheel_config.prefix = '<D-w>'

" great if you don't use space as map leader
let g:wheel_config.prefix = '<Space>'

 " if you don't use backslash as map leader
 let g:wheel_config.prefix = '\'
```

This is fine, but can quickly become tedious for often used functions. In
that case, prefix-less shortcuts are welcome.

A whole set of these shortcuts is defined in level 10. There is a lot
of them, so they would most likely interfere with your config. However,
they can be used to choose functions you're interested in, or as a source
of inspiration.

So, two solutions :

- you're happy with all of them : you can set `g:wheel_config.mappings` to 10
- you set `g:wheel_config.mappings` to 2 or less, and cherrypick in level 10

## Define your own maps

Two possibilities here, either you use the plugs, like this :

```vim
nmap <silent> <M-m> <Plug>(wheel-menu-main)
```

or the meta-command :

```vim
nnoremap <silent> <M-m> :Wheel dedibuf menu-main<cr>
```

See also [define your own maps](bindings#define-your-own-maps).

If you're looking for a specific Wheel function, see the
[plugs exhaustive list](bindings#exhaustive-list).

# Auto read & write

You probably want to make your files groups persistent. For that, you
need to enable auto read & write :

```vim
let g:wheel_config.autoread = 1
let g:wheel_config.autowrite = 1
augroup wheel
	autocmd!
	autocmd VimEnter * call wheel#void#init()
	autocmd VimLeave * call wheel#void#exit()
augroup END
```

Don't worry about the size : I have 450+ files in my groups, and it is
still fluid, thanks to on-demand file loading.

Generally speaking, this plugin is designed to let the user control the flow.
If you want to automate more, take a look at the
[wheel autocommands](autocommands).
