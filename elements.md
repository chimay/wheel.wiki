`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

+ [Add](#add)
+ [Delete](#delete)
+ [Rename](#rename)
+ [Copy](#copy)
+ [Move](#move)
+ [Navigation](#navigation)
	* [Next](#next)
	* [Previous](#previous)
	* [Switch](#switch)
+ [Info](#info)
+ [Sync](#sync)
	* [Sync down : wheel -> vim state](#sync-down--wheel---vim-state)
	* [Sync up : current file & position -> wheel](#sync-up--current-file--position---wheel)

<!-- vim-markdown-toc -->

# Add

- `<M-w>a`     : add location at current file & position
- `<M-w><C-a>` : add circle
- `<M-w>A`     : add torus
- `<M-w>+f`    : add file
- `<M-w>+b`    : add buffer
- `<M-w>*`     : add files matching glob

# Delete

- `<M-w>d`     : delete location
- `<M-w><C-d>` : delete circle
- `<M-w>D`     : delete torus

# Rename

- `<M-w>n`     : rename location
- `<M-w><C-n>` : rename circle
- `<M-w>N`     : rename torus
- `<M-w>n`     : rename location & file

# Copy

- `<M-w>c`     : copy location to another circle
- `<M-w><M-c>` : copy circle to another torus
- `<M-w>C`     : copy torus

# Move

- `<M-w>m`     : copy location to another circle
- `<M-w>M`   : copy circle to another torus

# Navigation
## Next

- location : `<M-w><Right>`
- circle : `<M-w><C-Right>`
- torus : `<M-w><S-Right>`
- older location in history : `<M-w><Down>`
- older location in same circle : `<M-w><C-Down>`
- older location in same torus : `<M-w><S-Down>`

## Previous

- location : `<M-w><Left>`
- circle : `<M-w><C-Left>`
- torus : `<M-w><S-Left>`
- newer location in history : `<M-w><Up>`
- newer location in same circle : `<M-w><C-Up>`
- newer location in same torus : `<M-w><S-Up>`

## Switch

- location : `<M-w><Space>`
- circle : `<M-w><C-Space>`
- torus : `<M-w><S-Space>`
- location in index : `<M-w>x`
- circle in index : `<M-w><C-x>`
- location in history : `<M-w>h`

# Info

Display a dashboard indicating the wheel state :

```vim
current torus > current circle > current location
```

Default mapping : `<M-w>i`

# Sync

## Sync down : wheel -> vim state

The `jump` function loads the current file & position of the wheel in
the current window. If the file is already displayed in another window,
jump to it instead.

This sync-down process is automatically run by every navigation map
that deals with elements in the wheel.

Sometimes however, you want to quickly edit a file that has nothing to
do with your usual groups. You can then go back by manually launching
the sync-down. The default binding is :

```vim
<M-w>$
```

## Sync up : current file & position -> wheel

The `follow` function try to find the closest location in the wheel that
matches the current file & position. If found, the wheel current location
is synced with the current file.

Let's say you edit a file, load a buffer or go to a tab or window
without using a wheel map. The wheel state will then be distinct from
your current file. You can ask the wheel to follow the current file by
manually launch the sync-up process. The default mapping is :

```vim
<M-w><M-$>
```

This process can be partly automated, see the [follow autocommand](autocommands#auto-follow).
