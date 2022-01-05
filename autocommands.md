<!-- vim: set filetype=markdown: -->

<!-- vim-markdown-toc GFM -->

+ [Auto group](#auto-group)
+ [Auto read](#auto-read)
+ [Auto write](#auto-write)
+ [After jump](#after-jump)
+ [Auto follow](#auto-follow)
	* [Launch it manually](#launch-it-manually)
	* [Edit & add](#edit--add)
	* [Other events](#other-events)
+ [Auto update](#auto-update)
+ [MRU files](#mru-files)
+ [Yank wheel](#yank-wheel)
+ [Example](#example)

<!-- vim-markdown-toc -->

# Auto group

It's a good idea to group all your wheel autocommands, e.g. :

~~~vim
augroup wheel
	autocmd ...
	autocmd ...
	...
augroup END
~~~

Be aware that the autogroup `wheel-mandala` is used for dedicated buffers
local autocommands, so you can't use this name.

# Auto read

To enable autoread, you need to add an autocommand on vim enter :

```vim
autocmd VimEnter * call wheel#void#init()
```

# Auto write

To enable autowrite, you need to add an autocommand on vim leave :

```vim
autocmd VimLeave * call wheel#void#exit()
```

# After jump

The user autocommands `WheelAfterJump` are executed at the end of each
navigation operation in the Wheel ; basically, each time you jump to
another file using wheel group functions.

This example fold everything except the cursor line :

```vim
autocmd User WheelAfterJump norm zMzx
```

# Auto follow

If you wish the wheel to auto-follow the (neo)vim windows you enter,
you can add this autocommand :

```vim
autocmd BufEnter * call wheel#projection#follow()
```

This means that each time you enter a tab or a window by using a native
command (like `gt`, `:tabnext`, `CTRL-W_CTRL-W` and so on), the plugin
will check if the current file name is in the wheel. If true, it will
adjust its state to match the file.

Be aware that it will update the wheel cursor position of your previous
window, which makes sense.

Also note that if the file is not in the wheel, the auto-follow routine
will do nothing.

## Launch it manually

You can launch the follow routine manually with `<M-w><M-f>` by default.

## Edit & add

If you want to edit a file and add it to the current group (circle),
you can use `<plug>(wheel-add-file)`. It is bound to `<M-w>+f` by default.

To edit and add a buffer, you can use `<plug>(wheel-add-buffer)`, bound to
`<M-w>+b` by default.

## Other events

I find these events less useful but they are worth mentioning, just in
case you need them in your workflow.

If you want to trigger the auto-follow process when you edit a file with a
native vim command (like `:edit`), just add it to the `BufRead` event :

```vim
autocmd BufRead * call wheel#projection#follow()
```

Same thing when you enter a buffer with a native vim command (like
`:buffer`), just add it to the `BufEnter` event :

```vim
autocmd BufEnter * call wheel#projection#follow()
```

# Auto update

If you want to update your cursor position each time you leave a buffer :

```vim
autocmd BufLeave * call wheel#vortex#update()
```

# MRU files

If you want to record a list of the files you edited without adding them
to the wheel :

```vim
autocmd BufRead * call wheel#attic#record()
```

# Yank wheel

If you want to record your yanks/delete, you can add this autommand to
your init file :

```vim
autocmd TextYankPost * call wheel#codex#add()
```

# Example

Here is an example of a complete autocommands configuration :

```vim
augroup wheel
	" Clear the group
	autocmd!
	" On vim enter, for autoreading
	autocmd VimEnter * call wheel#void#init()
	" On vim leave, for autowriting
	autocmd VimLeave * call wheel#void#exit()
	" Executed after jumping to a location
	autocmd User WheelAfterJump norm zMzx
	" For current wheel location to auto follow window changes
	autocmd WinEnter * call wheel#projection#follow()
	" For current wheel location to follow on editing, buffer loading
	autocmd BufRead * call wheel#projection#follow()
	" For current wheel location to follow on entering buffer
	autocmd BufEnter * call wheel#projection#follow()
	" Update location line & col before leaving a window
	autocmd BufLeave * call wheel#vortex#update()
	" Add current non-wheel file to MRU files
	autocmd BufRead * call wheel#attic#record()
	" To record your yanks in the yank wheel
	autocmd TextYankPost * call wheel#codex#add()
augroup END
```
