`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

* [Meta command](#meta-command)
* [Wheel status](#wheel-status)
* [Straight navigation](#straight-navigation)
  * [History](#history)
  * [Alternate](#alternate)
* [Prompt](#prompt)
* [Read and write](#read-and-write)
  * [Load wheel from file](#load-wheel-from-file)
  * [Save wheel in file](#save-wheel-in-file)
  * [Load session from file](#load-session-from-file)
  * [Save session in file](#save-session-in-file)
* [Dedicated buffers](#dedicated-buffers)
* [Batch](#batch)
* [Autogroup](#autogroup)
* [Dics operation](#dics-operation)
* [Wheel tree in disc](#wheel-tree-in-disc)

<!-- vim-markdown-toc -->

# Meta command

The main command is :

```vim
:Wheel {subcommand}
```

This is a meta command that accepts a serie of sub-commands, described
in the following sections. Completion of sub-commands and subsequent
is available.

There is a slight difference with the usual completion however : if you
want to filter with multi-patterns, separate them with a comma instead
of a space, e.g. :

```vim
:Wheel pr,t<tab> -> :Wheel prompt
:Wheel c,y<tab> -> :Wheel copy
```

Hitting tab after a space yields all the candidates.

Some subcommands demand a third word :

```vim
:Wheel subcommand {action or file ...}
```

In the help submenu of the main or meta menu, you have access to the
list of available subcommands and actions for `:Wheel`.

# Wheel status

```vim
:Wheel info
```

Print information of the current wheel status in the format :

```vim
torus > circle > location : file:line:col
```

```vim
:Wheel jump
```

Jump to current wheel location

```vim
:Wheel follow
```

Find closest location in wheel matching current file & cursor

# Straight navigation

```vim
:Wheel next-location
	Go to next location

:Wheel previous-location
	Go to previous location

:Wheel next-circle
	Go to next circle

:Wheel previous-circle
	Go to previous circle

:Wheel next-torus
	Go to next torus

:Wheel previous-torus
	Go to previous torus
```

## History

```vim
:Wheel newer
	Go to newer location in history

:Wheel older
	Go to older location in history

:Wheel newer-in-circle
	Go to newer location in same circle

:Wheel older-in-circle
	Go to older location in same circle

:Wheel newer-in-torus
	Go to newer location in same torus

:Wheel older-in-torus
	Go to older location in same torus
```

## Alternate

```vim
:Wheel alternate-anywhere
	Alternate two last locations in history

:Wheel alternate-same-torus
	Alternate two last locations in the same torus

:Wheel alternate-same-circle
	Alternate two last locations in the same circle

:Wheel alternate-other-torus
	Alternate two last locations in distinct torus

:Wheel alternate-other-circle
	Alternate two last locations in distinct circle

:Wheel alternate-same-torus-other-circle
	Alternate two last locations in the same torus, but not in the same
	circle

:Wheel alternate-window
	Alternate two last windows in any tab
````

# Prompt

```vim
:Wheel prompt {action}
```

Launch prompting function given by action. Examples :

```vim
:Wheel prompt location
:Wheel prompt history
```

# Read and write

## Load wheel from file

```vim
:Wheel prompt read-wheel
```

The plugin will ask you the file name.

- File completion in `g:wheel_config.storage.wheel.folder` is available.
- Leaving empty choose the [file] under brackets.
- Inserting the special value `=` choose `g:wheel_config.storage.wheel.name`.

## Save wheel in file

```vim
:Wheel prompt write-wheel
```

The plugin will ask you the file name.

- File completion in `g:wheel_config.storage.wheel.folder` is available.
- Leaving empty choose the [file] under brackets.
- Inserting the special value `=` choose `g:wheel_config.storage.wheel.name`.

## Load session from file

```vim
:Wheel prompt read-session
```

The plugin will ask you the file name.

- File completion in `g:wheel_config.storage.wheel.folder` is available.
- Leaving empty choose the [file] under brackets.
- Inserting the special value `=` choose `g:wheel_config.storage.session.name`.

## Save session in file

```vim
:Wheel prompt write-session
```

The plugin will ask you the file name.

- File completion in `g:wheel_config.storage.wheel.folder` is available.
- Leaving empty choose the [file] under brackets.
- Inserting the special value `=` choose `g:wheel_config.storage.session.name`.

# Dedicated buffers

```vim
:Wheel dedibuf {action}
```

Launch dedicated buffer function given by action. Examples :

```vim
:Wheel dedibuf index-location
:Wheel dedibuf frecency
```

# Batch

```vim
:Wheel batch {my_command}
```

Use the argument list to execute {my_command} on each location of the
current circle. The command can be a vim `:command` or an external shell
`!command`. The ouput is displayed in a dedicated buffer. Examples :

```vim
:Wheel batch !wc %
```

Uses `:argdo` under the hood.

# Autogroup

```vim
:Wheel autogroup
```

Autogroup locations of current torus using filename extensions or
directories.  Creates a new torus where each group will occupy a circle.

# Dics operation

```vim
:Wheel mkdir {dirname}
```

Create recursively a directory if non existent

```vim
:Wheel rename {source} {dest}
```

Rename a file

```vim
:Wheel copy {source} {dest}
```

Copy a file

``` vim
:Wheel delete {filename}
```

Delete a file

# Wheel tree in disc

```vim
:Wheel tree-script
```

Write a shell script that generates a tree of links or copies following
the wheel hierarchy : torus/circle/location.  Unix systems only.
The generated script is a lot faster than `:WheelSymlinkTree` or
`:WheelCopiedTree`.


```vim
:Wheel symlink-tree
```

Generate a tree of symlinks following the wheel hierarchy :
torus/circle/link-to-location-file.  Unix systems only.

```vim
:Wheel copied-tree
```

Generate a tree of copies following the wheel hierarchy :
torus/circle/link-to-location-file.  Unix systems only.  Useful to make
a backup of the wheel files.
