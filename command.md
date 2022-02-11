`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

+ [Meta command](#meta-command)
+ [Wheel status](#wheel-status)
+ [Read and write](#read-and-write)
+ [Prompt](#prompt)
+ [Dedicated buffers](#dedicated-buffers)
+ [Batch](#batch)
+ [Autogroup](#autogroup)
+ [Dics operation](#dics-operation)
+ [Wheel tree in disc](#wheel-tree-in-disc)

<!-- vim-markdown-toc -->

# Meta command

The main command is :

```vim
:Wheel {subcommand}						*:Wheel*
    Meta command that accepts a serie of sub-commands, described in
    the following sections. Completion of sub-commands and subsequent
    is available.
```

There is a slight difference with the usual completion however : if you
want to filter with multi-patterns, separate them with a comma instead
of a space, e.g. :

```vim
:Wheel pr,t<tab> -> :Wheel prompt
:Wheel c,y<tab> -> :Wheel copy
```

Hitting tab after a space yield all the candidates.

Some subcommands demand a third word :

```vim
:Wheel subcommand {action or file ...}
```

# Wheel status

```vim
:Wheel info						*:Wheel-info*
	Print information of the current wheel status in the format
	`torus > circle > location`.

:Wheel jump						*:Wheel-jump*
	Jump to current wheel location

:Wheel follow						*:Wheel-follow*
	Find closest location in wheel matching current file & cursor
```

# Read and write

```vim
:Wheel read						*:Wheel-read*
	Load wheel from file

:Wheel write						*:Wheel-write*
	Save wheel in file

:Wheel read-session					*:Wheel-read-session*
	Load session from file

:Wheel write-session					*:Wheel-write-session*
	Save session in file
```

# Prompt

```vim
:Wheel prompt {action}						*:Wheel-prompt*
    Launch prompting function given by action.
```

Examples :

```vim
:Wheel prompt location
:Wheel prompt history
```

# Dedicated buffers

```vim
:Wheel dedibuf {action}						*:Wheel-dedibuf*
    Launch dedicated buffer function given by action.
```

Examples :

```vim
:Wheel dedibuf index-location
:Wheel dedibuf frecency
```

# Batch

```vim
:Wheel batch {my_command}			      *:Wheel-batch*
	Use the argument list to execute {my_command} on each location of the
	current circle. The command can be a vim `:command` or an external shell
	`!command`. The ouput is displayed in a dedicated buffer.
```

Examples :

- :Wheel batch !wc %

Uses `:argdo` under the hood.

# Autogroup

```vim
:Wheel-autogroup				       *:Wheel-autogroup*
	Autogroup locations of current torus using filename extensions or directories.
	Creates a new torus where each group will occupy a circle.
```

# Dics operation

```vim
:WheelMkdir {dirname}
	Create recursively a directory if non existent

:WheelRename {source} {dest}
	Rename a file

:WheelCopy {source} {dest}
	Copy a file

:WheelDelete {filename}
	Delete a file
```

# Wheel tree in disc

```vim
:WheelTreeScript				*:WheelTreeScript*
	Write a shell script that generates a tree of links or copies
	following the wheel hierarchy : torus/circle/location.
	Unix systems only.
	The generated script is a lot faster than
	|:WheelSymlinkTree| or |:WheelCopiedTree|.


:WheelSymlinkTree				*:WheelSymlinkTree*
	Generate a tree of symlinks following the wheel hierarchy :
	torus/circle/link-to-location-file.
	Unix systems only.


:WheelCopiedTree				*:WheelCopiedTree*
	Generate a tree of copies following the wheel hierarchy :
	torus/circle/link-to-location-file.
	Unix systems only.
	Useful to make a backup of the wheel files.
```
