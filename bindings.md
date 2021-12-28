`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

+ [Levels](#levels)
+ [Prefix](#prefix)
+ [Mnemonic](#mnemonic)
+ [Level 0](#level-0)
	* [Menus](#menus)
	* [Add](#add)
	* [Next / previous](#next--previous)
	* [Read / Write file](#read--write-file)
+ [Level 1](#level-1)
	* [Rename](#rename)
	* [Delete](#delete)
	* [Switch](#switch)
	* [History](#history)
	* [Dedicated buffers](#dedicated-buffers)
+ [Level 2](#level-2)
	* [Search for files](#search-for-files)
	* [Tabs & windows](#tabs--windows)
	* [Search inside files](#search-inside-files)
	* [Yank wheel](#yank-wheel)
	* [Command output buffer](#command-output-buffer)
	* [Reorganizing buffer](#reorganizing-buffer)
	* [Miscellaneous](#miscellaneous)
	* [Managing dedicated buffers](#managing-dedicated-buffers)
	* [Layouts](#layouts)
+ [Level 1](#level-1-1)
	* [Rename](#rename-1)
	* [Delete](#delete-1)
	* [Switch](#switch-1)
	* [History](#history-1)
	* [Dedicated buffers](#dedicated-buffers-1)
+ [Level 2](#level-2-1)
	* [Search for files](#search-for-files-1)
	* [Tabs & windows](#tabs--windows-1)
	* [Search inside files](#search-inside-files-1)
	* [Yank wheel](#yank-wheel-1)
	* [Command output buffer](#command-output-buffer-1)
	* [Reorganizing buffers](#reorganizing-buffers)
	* [Miscellaneous](#miscellaneous-1)
	* [Managing dedicated buffers](#managing-dedicated-buffers-1)
	* [Layouts](#layouts-1)
+ [Level 10](#level-10)
+ [Level 20](#level-20)
+ [Exhaustive list](#exhaustive-list)
	* [File](#file)
	* [Mapped keys](#mapped-keys)
	* [Plugs](#plugs)
		- [Straightforward](#straightforward)
		- [Prompt](#prompt)
		- [Dedicated buffers](#dedicated-buffers-2)
		- [Layouts](#layouts-2)
		- [Miscellaneous](#miscellaneous-2)
+ [Other ideas](#other-ideas)

<!-- vim-markdown-toc -->
# Levels

The mappings are organized in levels :

- level 0  : basic
- level 1  : common
- level 2  : advanced
- level 10 : non-prefix mappings

If you set the option `g:wheel_config.mappings` to an integer `N`, all
mappings of level less or equal to `N` will be bound to keys. So, the
higher this option, the more mappings available.

E.g., if you set it to 2 :

~~~vim
let g:wheel_config.prefix = 2
~~~

mappings levels 0, 1 and 2 will be available.

Level 1 or 2 is fine for most usages. Level 10 is interesting if you are
looking for ideas of non-prefix mappings. See the [level 0](#level-0)
and subsequent for more information.

# Prefix

Prefix for mappings of level 0, 1, 2 :

~~~vim
 let g:wheel_config.prefix = '<M-w>'
~~~

It's `<M-w>` by default.

In the following discussion, I assume that you have kept the default
prefix.

# Mnemonic

Most mappings respect the following convention :

- prefix + `letter`     : location operation
- prefix + `<C-letter>` : circle operation
- prefix + `<S-letter>` : torus operation
- prefix + `<M-letter>` : alternative operation

# Level 0
## Menus

The most important mapping is `<M-w>`m` : it launches a menu
in a dedicated buffer, and from there you can trigger all
sort of actions on the Wheel. See the
[dedicated buffers menus](dedicated-buffers#menu-buffers)
for more information.

| Prefix + | With default prefix | Action                  |
| -------- | ------------------- | ----------------------- |
| `m`      | `<M-w>m`            | Main menu               |
| `=`      | `<M-w>=`            | Meta menu               |

## Add

| Prefix +   | With default prefix   | Action                             |
| ---------- | --------------------- | ---------------------------------- |
| `a`        | `<M-w>a`              | Add location to the current circle |
| `<C-a>`    | `<M-w><C-a>`          | Add circle to the current torus    |
| `A`        | `<M-w>A`              | Add torus to the wheel             |
| `f`        | `<M-w>+f`             | Add file                           |
| `b`        | `<M-w>+b`             | Add buffer                         |
| `*`        | `<M-w>*`              | Add files matching glob            |

## Next / previous

| Prefix +    | With default prefix   | Action                  |
| ----------  | --------------------- | ------------------------|
| `<left>`    | `<M-w><left>`         | Go to previous location |
| `<right>`   | `<M-w><right>`        | Go to next location     |
| `<C-left>`  | `<M-w><C-left>`       | Go to previous circle   |
| `<C-right>` | `<M-w><C-right>`      | Go to next circle       |
| `<S-left>`  | `<M-w><S-left>`       | Go to previous torus    |
| `<S-right>` | `<M-w><S-right>`      | Go to next torus        |

## Read / Write file

| Prefix + | With default prefix | Action             |
| -------- | ------------------- | -------------------|
| `r`      | `<M-w>r`            | Load wheel file    |
| `w`      | `<M-w>w`            | Save wheel in file |

# Level 1
## Rename

| Prefix + | With default prefix | Action                  |
| -------- | ------------------- | ----------------------- |
| `n`      | `<M-w>n`            | Rename current location |
| `<C-n>`  | `<M-w><C-n>`        | Rename current circle   |
| `N`      | `<M-w>N`            | Rename current torus    |

## Delete

| Prefix + | With default prefix | Action                  |
| -------- | ------------------- | ----------------------- |
| `d`      | `<M-w>d`            | Delete current location |
| `<C-d>`  | `<M-w><C-d>`        | Delete current circle   |
| `D`      | `<M-w>D`            | Delete current torus    |

## Switch

| Prefix +  | With default prefix | Action                             |
| --------- | ------------------- | ---------------------------------- |
| `<Enter>` | `<M-w><Enter>`      | Switch to location with completion |
| `<C-CR>`  | `<M-w><C-Enter>`    | Switch to circle with completion   |
| `<S-CR>`  | `<M-w><S-Enter>`    | Switch to torus with completion    |

## History

| Prefix +    | With default prefix | Action                                        |
| ----------- | ------------------- | --------------------------------------------- |
| `<Up>`      | `<M-w><PageUp>`     | Go to newer location in history               |
| `<Down>`    | `<M-w><PageDown>`   | Go to older location in history               |
| `^`         | `<M-w>`^            | Alternate menu                                |
| `<C-^>`     | `<M-w><C-^>`        | Alternate anywhere                            |
| `<M-^>`     | `<M-w><M-^>`        | Alternate in the same circle                  |
| `<M-C-^>`   | `<M-w><M-C-^>`      | Alternate in another circle of the same torus |

## Dedicated buffers

| Prefix +    | With default prefix   | Action                                 |
| ----------  | --------------------- | -------------------------------------- |
| `<Space>`   | `<M-w><Space>`        | Go to location                         |
| `<C-Space>` | `<M-w><C-Space>`      | Go to circle                           |
| `<S-Space>` | `<M-w><S-Space>`      | Go to torus                            |
| `x`         | `<M-w>x`              | Index of toruses > circles > locations |
| `<C-x>`     | `<M-w><C-x>`          | Index of toruses > circles             |
| `<M-x>`     | `<M-w><M-x>`          | Treeish index with folds               |
| `h`         | `<M-w>h`              | History index                          |
| `o`         | `<M-w>o`              | Reorder locations in current circle    |
| `<C-o>`     | `<M-w><C-o>`          | Reorder circles in current torus       |
| `O`         | `<M-w>O`              | Reorder toruses in wheel               |

# Level 2
## Search for files

| Prefix + | With default prefix | Action                                           |
| -------- | ------------------- | ------------------------------------------------ |
| `l`      | `<M-w>l`            | Search files with locate                         |
| `f`      | `<M-w>f`            | Find files in current directory using glob       |
| `<M-f>`  | `<M-w><M-f>`        | Search files with find in async mode             |
| `u`      | `<M-w>u`            | Most recently used files not found in wheel      |
| `b`      | `<M-w>b`            | Buffers (opened files)                           |

## Tabs & windows

| Prefix + | With default prefix | Action                                           |
| -------- | ------------------- | ------------------------------------------------ |
| `v`      | `<M-w>v`            | Visible buffers displayed in tabs & windows      |
| `<M-v>`  | `<M-w><M-v>`        | Tree view of buffers displayed in tabs & windows |

## Search inside files

| Prefix + | With default prefix | Action                               |
| -------- | ------------------- | ------------------------------------ |
| `s`      | `<M-w>s`            | Search lines in current file         |
| `g`      | `<M-w>g`            | Search in circle files with grep     |
| `<M-o>`  | `<M-w><M-o>`        | Outline : folds, markdown, org mode  |
| `t`      | `<M-w><M-t>`        | Tags                                 |
| `j`      | `<M-w>j`            | Jumps                                |
| `c`      | `<M-w>c`            | Changes                              |

## Yank wheel

| Prefix + | With default prefix | Action                    |
| -------- | ------------------- | ------------------------- |
| `y`      | `<M-w>y`            | Yank wheel in list mode   |
| `p`      | `<M-w>p`            | Yank wheel in plain mode  |

## Command output buffer

| Prefix + | With default prefix | Action                      |
| -------- | ------------------- | ----------------------------|
| `:`      | `<M-w>:`            | Display ex or !shell output |
| `&`      | `<M-w>&`            | Async sheel command         |

## Reorganizing buffer

| Prefix + | With default prefix | Action                    |
| -------- | ------------------- | ------------------------- |
| `<M-r>`  | `<M-w><M-r>`        | Reorganize wheel elements |
| `<C-r>`  | `<M-w><C-r>`        | Reorganize tabs & windows |
| `<M-g>`  | `<M-w><M-g>`        | Grep edit mode            |

## Miscellaneous

| Prefix + | With default prefix | Action     |
| -------- | ------------------- | ---------- |
| `<M-u>`  | `<M-w><M-u>`        | Undo list  |

## Managing dedicated buffers

| Prefix +      | With default prefix | Action                             |
| --------      | ------------------- | ---------------------------------- |
| `<Tab>`       | `<M-w><Tab>`        | Save (push) dedicated buffer       |
| `<Backspace>` | `<M-w><Backspace>`  | Remove (pop) dedicated buffer      |
| `<M-Home>`    | `<M-w><M-Home>`     | Cycle dedicated buffers, leftward  |
| `<End>`       | `<M-w><End>`        | Cycle dedicated buffers, rightward |
| `<M-Space>`   | `<M-w><M-Space>`    | Switch to another dedicated buffer |

## Layouts

You can display all locations of the current circle, one location per
tab or window. Same idea with circles and toruses.

Available layouts are : horizontal or vertical split, main top, main
left, grid.

You can also display one circle per tab, and one location per window, or
one torus per tab and one circle per window.

Note that all layout mappings use the subprefix `z`, so all layout maps begin
with `<M-w>z`.

| Prefix +  | With default prefix | Action                                |
| --------  | ------------------- | ------------------------------------- |
| `zz`      | `<M-w>zz`           | Zoom : one tab, one window            |
| `zt`      | `<M-w>zt`           | One location per tab                  |
| `z<C-t>`  | `<M-w>z<C-t>`       | One circle per tab                    |
| `zT`      | `<M-w>zT`           | One torus per tab                     |
| `zs`      | `<M-w>zs`           | Locations in horizontal splits        |
| `z<C-s>`  | `<M-w>z<C-s>`       | Circles in horizontal splits          |
| `zS`      | `<M-w>zS`           | Toruses in horizontal splits          |
| `zv`      | `<M-w>zv`           | Location in vertical splits           |
| `z<C-v>`  | `<M-w>z<C-v>`       | Circles in vertical splits            |
| `zV`      | `<M-w>zV`           | Toruses in vertical splits            |
| `zm`      | `<M-w>zm`           | Locations in main top layout          |
| `z<C-m>`  | `<M-w>z<C-m>`       | Circles in main top layout            |
| `zM`      | `<M-w>zM`           | Toruses in main top layout            |
| `zl`      | `<M-w>zl`           | Locations in main left layout         |
| `z<C-l>`  | `<M-w>z<C-l>`       | Circles in main left layout           |
| `zL`      | `<M-w>zL`           | Toruses in main left layout           |
| `zg`      | `<M-w>zg`           | Locations in grid layout              |
| `z<C-g>`  | `<M-w>z<C-g>        | Circles in grid layout                |
| `zG`      | `<M-w>zG`           | Toruses in grid layout                |
| `z&`      | `<M-w>z&`           | Circles in tabs, locations in windows |
| `z<M-&>`  | `<M-w>z<M-&>`       | Toruses in tabs, circles in windows   |
| `z<up>`   | `<M-w>z<up>`        | Rotate windows counter-clockwise      |
| `z<down>` | `<M-w>z<down>`      | Rotate windows clockwise              |

# Level 1
## Rename

| Prefix + | With default prefix | Action                  |
| -------- | ------------------- | ----------------------- |
| n        | <M-w>n              | Rename current location |
| <C-n>    | <M-w><C-n>          | Rename current circle   |
| N        | <M-w>N              | Rename current torus    |

## Delete

| Prefix + | With default prefix | Action                  |
| -------- | ------------------- | ----------------------- |
| d        | <M-w>d              | Delete current location |
| <C-d>    | <M-w><C-d>          | Delete current circle   |
| D        | <M-w>D              | Delete current torus    |

## Switch

| Prefix +  | With default prefix | Action                                   |
| --------- | ------------------- | ---------------------------------------- |
| <Enter>   | <M-w><Enter>        | Switch to location with completion       |
| <C-CR>    | <M-w><C-Enter>      | Switch to circle with completion         |
| <S-CR>    | <M-w><S-Enter>      | Switch to torus with completion          |
| <M-CR>    | <M-w><M-Enter>      | Switch to torus, circle & location       |
| x         | <M-w>x              | Switch location in index with completion |

## History

| Prefix +    | With default prefix | Action                                        |
| ----------- | ------------------- | --------------------------------------------- |
| <Up>        | <M-w><PageUp>       | Go to newer location in history               |
| <Down>      | <M-w><PageDown>     | Go to older location in history               |
| ^           | <M-w>^              | Alternate menu                                |
| <C-^>       | <M-w><C-^>          | Alternate anywhere                            |
| <M-^>       | <M-w><M-^>          | Alternate in the same circle                  |
| <M-C-^>     | <M-w><M-C-^>        | Alternate in another circle of the same torus |

## Dedicated buffers

| Prefix +   | With default prefix   | Action                                 |
| ---------- | --------------------- | -------------------------------------- |
| <Space>    | <M-w><Space>          | Go to location                         |
| <C-Space>  | <M-w><C-Space>        | Go to circle                           |
| <S-Space>  | <M-w><S-Space>        | Go to torus                            |
| X          | <M-w>X                | Index of toruses > circles > locations |
| <C-x>      | <M-w><C-x>            | Index of toruses > circles             |
| <M-x>      | <M-w><M-x>            | Treeish index with folds               |
| h          | <M-w>h                | History index                          |
| o          | <M-w>o                | Reorder locations in current circle    |
| <C-o>      | <M-w><C-o>            | Reorder circles in current torus       |
| O          | <M-w>O                | Reorder toruses in wheel               |

# Level 2
## Search for files

| Prefix + | With default prefix | Action                                      |
| -------- | ------------------- | ------------------------------------------- |
| l        | <M-w>l              | Search files with locate                    |
| f        | <M-w>f              | Find files in current directory using glob  |
| <M-f>    | <M-w><M-f>          | Search files with find in async mode        |
| u        | <M-w>u              | Most recently used files not found in wheel |
| b        | <M-w>b              | Buffers (opened files)                      |

## Tabs & windows

Visible buffers displayed in tabs & windows.

| Prefix + | With default prefix | Action                                            |
| -------- | ------------------- | ------------------------------------------------  |
| v        | <M-w>v              | Switch to visible buffer with completion          |
| V        | <M-w>V              | Visible buffers in a dedicated buffer             |
| <M-v>    | <M-w><M-v>          | Tree view of tabs & windows in a dedicated buffer |

## Search inside files

| Prefix + | With default prefix | Action                               |
| -------- | ------------------- | ------------------------------------ |
| s        | <M-w>s              | Search lines in current file         |
| g        | <M-w>g              | Search in circle files with grep     |
| <M-o>    | <M-w><M-o>          | Outline : folds, markdown, org mode  |
| t        | <M-w>t              | Tags                                 |
| j        | <M-w>j              | Jumps                                |
| c        | <M-w>c              | Changes                              |

## Yank wheel

| Prefix + | With default prefix | Action                    |
| -------- | ------------------- | ------------------------- |
| y        | <M-w>y              | Yank wheel in list mode   |
| p        | <M-w>p              | Yank wheel in plain mode  |

## Command output buffer

| Prefix + | With default prefix | Action                      |
| -------- | ------------------- | ----------------------------|
| :        | <M-w>:              | Display ex or !shell output |
| &        | <M-w>&              | Async sheel command         |

## Reorganizing buffers

| Prefix + | With default prefix | Action                    |
| -------- | ------------------- | ------------------------- |
| <M-r>    | <M-w><M-r>          | Reorganize wheel elements |
| <C-r>    | <M-w><C-r>          | Reorganize tabs & windows |
| <M-g>    | <M-w><M-g>          | Grep edit mode            |

## Miscellaneous

| Prefix + | With default prefix | Action     |
| -------- | ------------------- | ---------- |
| <M-u>    | <M-w><M-u>          | Undo list  |

## Managing dedicated buffers

| Prefix +    | With default prefix | Action                             |
| --------    | ------------------- | ---------------------------------  |
| <Tab>       | <M-w><Tab>          | Save (push) dedicated buffer       |
| <Backspace> | <M-w><Backspace>    | Remove (pop) dedicated buffer      |
| <M-Space>   | <M-w><M-Space>      | Switch to another dedicated buffer |
| <M-Home>    | <M-w><M-Home>       | Cycle dedicated buffers, leftward  |
| <End>       | <M-w><End>          | Cycle dedicated buffers, rightward |

## Layouts

You can display all locations of the current circle, one location per
tab or window. Same idea with circles and toruses.

Available layouts are : horizontal or vertical split, main top, main
left, grid.

You can also display one circle per tab, and one location per window, or
one torus per tab and one circle per window.

Note that all layout mappings use the subprefix `z`, so all layout maps begin
with `<M-w>z`.

| Prefix +   | With default prefix   | Action                                |
| --------   | -------------------   | --------------------                  |
| zz         | <M-w>zz               | Zoom : one tab, one window            |
| zt         | <M-w>zt               | One location per tab                  |
| z<C-t>     | <M-w>z<C-t>           | One circle per tab                    |
| zT         | <M-w>zT               | One torus per tab                     |
| zs         | <M-w>zs               | Locations in horizontal splits        |
| z<C-s>     | <M-w>z<C-s>           | Circles in horizontal splits          |
| zS         | <M-w>zS               | Toruses in horizontal splits          |
| zv         | <M-w>zv               | Location in vertical splits           |
| z<C-v>     | <M-w>z<C-v>           | Circles in vertical splits            |
| zV         | <M-w>zV               | Toruses in vertical splits            |
| zm         | <M-w>zm               | Locations in main top layout          |
| z<C-m>     | <M-w>z<C-m>           | Circles in main top layout            |
| zM         | <M-w>zM               | Toruses in main top layout            |
| zl         | <M-w>zl               | Locations in main left layout         |
| z<C-l>     | <M-w>z<C-l>           | Circles in main left layout           |
| zL         | <M-w>zL               | Toruses in main left layout           |
| zg         | <M-w>zg               | Locations in grid layout              |
| z<C-g>     | <M-w>z<C-g>           | Circles in grid layout                |
| zG         | <M-w>zG               | Toruses in grid layout                |
| z&         | <M-w>z&               | Circles in tabs, locations in windows |
| z<M-&>     | <M-w>z<M-&>           | Toruses in tabs, circles in windows   |
| z<up>      | <M-w>z<up>            | Rotate windows counter-clockwise      |
| z<down>    | <M-w>z<down>          | Rotate windows clockwise              |

# Level 10

The level 10 offers mappings without prefix for the most used wheel
functions. You can set the mapping level to 10 to activate them, or
adapt them to your taste and add them to your init file.

| Mapping         | Action                                        |
| --------------  | --------------------------------------------- |
| `<M-=>`         | Meta menu                                     |
| `<M-m>`         | Main menu                                     |
| `<M-Insert>`    | Add location to the current circle            |
| `<M-Del>`       | Delete current location                       |
| `<C-PageUp>`    | Go to previous location                       |
| `<C-PageDown>`  | Go to next location                           |
| `<C-Home>`      | Go to previous circle                         |
| `<C-End>`       | Go to next circle                             |
| `<S-Home>`      | Go to previous torus                          |
| `<S-End>`       | Go to next torus                              |
| `<S-PageUp>`    | Go to newer location in history               |
| `<S-PageDown>`  | Go to older location in history               |
| `<C-^>`         | Alternate last two locations                  |
| `<M-^>`         | Alternate in the same circle                  |
| `<M-C-^>`       | Alternate in another circle of the same torus |
| `<M-Enter>`     | Prompt for a location to switch to            |
| `<C-Enter>`     | Prompt for a circle to switch to              |
| `<S-Enter>`     | Prompt for a torus to switch to               |
| `<M-C-Enter>`   | Prompt for an index entry to switch to        |
| `<Space>`       | Choose location in dedicated buffer           |
| `<C-Space>`     | Choose circle in dedicated buffer             |
| `<S-Space>`     | Choose torus in dedicated buffer              |
| `<M-x>`         | Choose element in wheel folding tree          |
| `<M-C-x>`       | Index of toruses > circles > locations        |
| `<M-h>`         | History index                                 |
| `<M-l>`         | Locate                                        |
| `<M-f>`         | Find                                          |
| `<M-C-f>`       | Async find                                    |
| `<M-u>`         | Most Recently Used files not found in wheel   |
| `<M-b>`         | Buffers (opened files)                        |
| `<M-v>`         | Go to tabs & windows, prompt mode             |
| `<M-C-v>`       | Tabs & windows in tree mode : visible buffers |
| `<M-s>`         | Occur in current file                         |
| `<M-g>`         | Grep in current circle files                  |
| `<M-o>`         | Outline in current circle files               |
| `<M-t>`         | Tags                                          |
| `<M-j>`         | Jumps                                         |
| `<M-c>`         | Changes                                       |
| `<M-y>`         | Paste yank wheel element in list mode         |
| `<M-p>`         | Paste yank wheel element in plain mode        |
| `<M-r>`         | Reorganize wheel elements                     |
| `<M-C-r>`       | Reorganize tabs and windows                   |
| `<M-C-g>`       | Grep in edit mode                             |
| `<M-C-u>`       | Undo list                                     |
| `<M-!>`         | Buffer with output of ex or shell command     |
| `<M-&>`         | Async shell command in dedicated buffer       |
| `<M-Tab>`       | Save (push) dedicated buffer                  |
| `<M-Backspace>` | Remove (pop) dedicated buffer                 |
| `<M-Home>`      | Cycle dedicated buffers, leftward             |
| `<M-End>`       | Cycle dedicated buffers, rightward            |
| `<M-Space>`     | Switch dedicated buffer                       |
| `<M-z>`         | Zoom : one tab, one window                    |
| `<M-PageUp>`    | Rotate windows counter clockwise              |
| `<M-PageDown>`  | Rotate windows clockwise                      |

Below is the default level 10. To customize it, first set your
mapping level to less than 10, then copy and adapt the following lines :

~~~vim
let nmap = 'nmap <silent>'
" Menus
exe nmap '<m-m>          <plug>(wheel-menu-main)'
exe nmap '<m-=>          <plug>(wheel-menu-meta)'
" Add, Delete
exe nmap '<m-insert>     <plug>(wheel-add-here)'
exe nmap '<m-del>        <plug>(wheel-delete-location)'
" Next / Previous
exe nmap '<c-pageup>     <plug>(wheel-previous-location)'
exe nmap '<c-pagedown>   <plug>(wheel-next-location)'
exe nmap '<c-home>       <plug>(wheel-previous-circle)'
exe nmap '<c-end>        <plug>(wheel-next-circle)'
exe nmap '<s-home>       <plug>(wheel-previous-torus)'
exe nmap '<s-end>        <plug>(wheel-next-torus)'
" History
exe nmap '<s-pageup>     <plug>(wheel-history-newer)'
exe nmap '<s-pagedown>   <plug>(wheel-history-older)'
" Alternate
exe nmap '<c-^>          <plug>(wheel-alternate-anywhere)'
exe nmap '<m-^>          <plug>(wheel-alternate-same-circle)'
exe nmap '<m-c-^>        <plug>(wheel-alternate-same-torus-other-circle)'
" Switch prompt
exe nmap '<m-cr>        <plug>(wheel-switch-location)'
exe nmap '<c-cr>        <plug>(wheel-switch-circle)'
exe nmap '<s-cr>        <plug>(wheel-switch-torus)'
exe nmap '<m-c-cr>      <plug>(wheel-switch-in-index)'
" Navigation buffers
exe nmap '<space>        <plug>(wheel-navigation-location)'
exe nmap '<c-space>      <plug>(wheel-navigation-circle)'
exe nmap '<s-space>      <plug>(wheel-navigation-torus)'
exe nmap '<m-x>          <plug>(wheel-tree)'
exe nmap '<m-c-x>        <plug>(wheel-index-locations)'
exe nmap '<m-h>          <plug>(wheel-history)'
" Search for files
exe nmap '<m-l>          <plug>(wheel-locate)'
exe nmap '<m-f>          <plug>(wheel-find)'
exe nmap '<m-c-f>        <plug>(wheel-async-find)'
exe nmap '<m-u>          <plug>(wheel-mru)'
" Buffers
exe nmap '<m-b>          <plug>(wheel-buffers)'
" Tabs & windows : visible buffers
exe nmap '<m-v>          <plug>(wheel-switch-tabwin)'
exe nmap '<m-c-v>        <plug>(wheel-tabwins-tree)'
" Search inside files
exe nmap '<m-s>          <plug>(wheel-occur)'
exe nmap '<m-g>          <plug>(wheel-grep)'
exe nmap '<m-o>          <plug>(wheel-outline)'
exe nmap '<m-t>          <plug>(wheel-tags)'
exe nmap '<m-j>          <plug>(wheel-jumps)'
exe nmap '<m-c>          <plug>(wheel-changes)'
" Yank
exe nmap '<m-y>          <plug>(wheel-yank-list)'
exe nmap '<m-p>          <plug>(wheel-yank-plain)'
" Reshaping buffers
" wheel
exe nmap '<m-r>          <plug>(wheel-reorganize)'
" tabs & windows : visible buffers
exe nmap '<m-c-r>        <plug>(wheel-reorg-tabwins)'
" grep edit
exe nmap '<m-c-g>        <plug>(wheel-grep-edit)'
" Undo list
exe nmap '<m-c-u>        <plug>(wheel-undo-list)'
" Command
exe nmap '<m-!>          <plug>(wheel-command)'
exe nmap '<m-&>          <plug>(wheel-async)'
" Save (push) mandala buffer
exe nmap '<m-Tab>        <plug>(wheel-mandala-push)'
" Remove (pop) mandala buffer
exe nmap '<m-Backspace>  <plug>(wheel-mandala-pop)'
" Cycle mandala buffers
exe nmap '<m-@>          <plug>(wheel-mandala-forward)'
" Switch mandala buffers
exe nmap '<m-space>      <plug>(wheel-mandala-switch)'
" Layouts
exe nmap '<m-z>          <plug>(wheel-zoom)'
exe nmap '<m-pageup>     <plug>(wheel-rotate-counter-clockwise)'
exe nmap '<m-pagedown>   <plug>(wheel-rotate-clockwise)'
~~~

# Level 20

For debug only.

| Prefix +  | With default prefix | Action                               |
| --------- | ------------------- | ------------------------------------ |
| `Z`       | `<M-w>Z`            | Reset wheel variables to empty wheel |

# Exhaustive list
## File

You can find all default plugs and maps in the file
`autoload/wheel/centre.vim`.

## Mapped keys

To display the list of mapped keys, press `<M-w>:` (prefix, then colon),
and answer :

~~~vim
map <M-w>
~~~

to the prompt. You can then browse the plugs in a dedicated wheel
buffer. It's only a command output collector though, you can't
launch any map from there.

You will see that all keys are linked to `<plug>` maps.

## Plugs

Example of key binding using a plug map :

~~~vim
nmap <M-m> <Plug>(wheel-menu-main)
~~~

Do not use `:nnoremap`, it would not work.

All of these plugs are listed below.

### Straightforward

| Plug maps                                         | Description                               |
| -----------------------------------------------   | ----------------------------------------- |
| `<plug>(wheel-menu-main)`                         | main menu                                 |
| `<plug>(wheel-menu-meta)`                         | meta menu                                 |
| `<plug>(wheel-read-all)`                          | read wheel from file                      |
| `<plug>(wheel-write-all)`                         | save wheel to file                        |
| `<plug>(wheel-previous-location)`                 | go to previous location                   |
| `<plug>(wheel-next-location)`                     | go to next location                       |
| `<plug>(wheel-previous-circle)`                   | go to previous circle                     |
| `<plug>(wheel-next-circle)`                       | go to next circle                         |
| `<plug>(wheel-previous-torus)`                    | go to previous torus                      |
| `<plug>(wheel-next-torus)`                        | go to next torus                          |
| `<plug>(wheel-history-newer)`                     | go to previous location in history        |
| `<plug>(wheel-history-older)`                     | go to next location in history            |
| `<plug>(wheel-alternate-anywhere)`                | alternate with last location              |
| `<plug>(wheel-alternate-same-circle)`             | alternate locations in same circle        |
| `<plug>(wheel-alternate-same-torus)`              | alternate locations in same torus         |
| `<plug>(wheel-alternate-other-circle)`            | alternate locations in other circle       |
| `<plug>(wheel-alternate-other-torus)`             | alternate locations in other torus        |
| `<plug>(wheel-alternate-same-torus-other-circle)` | alternate in same torus, but other circle |

### Prompt

| Plug maps                           | Description                               |
| ----------------------------------- | ----------------------------------------- |
| `<plug>(wheel-add-here)`            | add current file in the current circle    |
| `<plug>(wheel-add-circle)`          | add a new circle                          |
| `<plug>(wheel-add-torus)`           | add a new torus                           |
| `<plug>(wheel-add-file)`            | add a file in the current circle          |
| `<plug>(wheel-add-buffer)`          | add a buffer in the current circle        |
| `<plug>(wheel-add-glob)`            | add files matching glob in circle         |
| `<plug>(wheel-rename-location)`     | rename current location (not the file)    |
| `<plug>(wheel-rename-circle)`       | rename current circle                     |
| `<plug>(wheel-rename-torus)`        | rename current torus                      |
| `<plug>(wheel-rename-file)`         | rename current file & location            |
| `<plug>(wheel-delete-location)`     | delete current location                   |
| `<plug>(wheel-delete-circle)`       | delete current circle                     |
| `<plug>(wheel-delete-torus)`        | delete current torus                      |
| `<plug>(wheel-switch-location)`     | switch location (completion available)    |
| `<plug>(wheel-switch-circle)`       | switch circle (completion available)      |
| `<plug>(wheel-switch-torus)`        | switch torus (completion available)       |
| `<plug>(wheel-multi-switch)`        | switch torus, circle & location           |
| `<plug>(wheel-switch-in-index)`     | switch location in index                  |
| `<plug>(wheel-switch-tabwin)`       | visible buffers in tabs & windows         |
| `<plug>(wheel-alternate-menu)`      | menu to alternate                         |
| `<plug>(wheel-switch-tag)`          | switch to tag                             |

### Dedicated buffers

| Plug maps                                       | Description                            |
| ----------------------------------------------- | -------------------------------------- |
| `<plug>(wheel-navigation-location)`             | switch location                        |
| `<plug>(wheel-navigation-circle)`               | switch circle                          |
| `<plug>(wheel-navigation-torus)`                | switch torus                           |
| `<plug>(wheel-index-locations)`                 | index of locations                     |
| `<plug>(wheel-index-circles)`                   | index of circles                       |
| `<plug>(wheel-tree)`                            | index of locations in tree fold format |
| `<plug>(wheel-history)`                         | index of locations history             |
| `<plug>(wheel-locate)`                          | search file with locate                |
| `<plug>(wheel-find)`                            | find file in current dir               |
| `<plug>(wheel-async-find)`                      | search file with !find in async mode   |
| `<plug>(wheel-mru)`                             | most recently used files               |
| `<plug>(wheel-buffers)`                         | buffers                                |
| `<plug>(wheel-tabwins)`                         | visible buffers in tabs & windows      |
| `<plug>(wheel-tabwins-tree)`                    | tabs & windows in tree fold format     |
| `<plug>(wheel-occur)`                           | occurences of pattern in current file  |
| `<plug>(wheel-grep)`                            | grep pattern in all circle files       |
| `<plug>(wheel-outline)`                         | headers in all circle files            |
| `<plug>(wheel-tags)`                            | tags                                   |
| `<plug>(wheel-jumps)`                           | vim jumps                              |
| `<plug>(wheel-changes)`                         | vim changes                            |
| `<plug>(wheel-yank-list)`                       | yank wheel in list format              |
| `<plug>(wheel-yank-plain)`                      | yank wheel in plain format             |
| `<plug>(wheel-command)`                         | output of ex or shell command          |
| `<plug>(wheel-async)`                           | output of shell command in async mode  |
| `<plug>(wheel-reorder-location)`                | reorder locations                      |
| `<plug>(wheel-reorder-circle)`                  | reorder circles                        |
| `<plug>(wheel-reorder-torus)`                   | reorder toruses                        |
| `<plug>(wheel-reorganize)`                      | reorganize wheel treeish structure     |
| `<plug>(wheel-reorg-tabwins)`                   | reorganize tabs & windows              |
| `<plug>(wheel-grep-edit)`                       | grep circle files in edit mode         |
| `<plug>(wheel-undo-list)`                       | go to undo state, compare with diff    |
| `<plug>(wheel-mandala-push)`                    | push a new dedicated buffer            |
| `<plug>(wheel-mandala-pop)`                     | pop current dedicated buffer           |
| `<plug>(wheel-mandala-forward)`                 | go to next dedicated buffer            |
| `<plug>(wheel-mandala-backward)`                | go to previous dedicated buffer        |
| `<plug>(wheel-mandala-switch)`                  | switch to another dedicated buffer     |

### Layouts

| Plug maps                                       | Description                            |
| ----------------------------------------------- | -------------------------------------- |
| `<plug>(wheel-zoom)`                            | one tab, one window                    |
| `<plug>(wheel-tabs-locations)`                  | one location of current circle per tab |
| `<plug>(wheel-tabs-circles)`                    | one circle of current torus per tab    |
| `<plug>(wheel-tabs-toruses)`                    | one torus per tab                      |
| `<plug>(wheel-split-locations)`                 | one location per split                 |
| `<plug>(wheel-split-circles)`                   | one circle per split                   |
| `<plug>(wheel-split-toruses)`                   | one torus per split                    |
| `<plug>(wheel-vsplit-locations)`                | one location per vertical split        |
| `<plug>(wheel-vsplit-circles)`                  | one circle per vertical split          |
| `<plug>(wheel-vsplit-toruses)`                  | one torus per vertical split           |
| `<plug>(wheel-main-top-locations)`              | locations in main top layout           |
| `<plug>(wheel-main-top-circles)`                | circles in main top layout             |
| `<plug>(wheel-main-top-toruses)`                | toruses in main top layout             |
| `<plug>(wheel-main-left-locations)`             | locations in main top layout           |
| `<plug>(wheel-main-left-circles)`               | circles in main top layout             |
| `<plug>(wheel-main-left-toruses)`               | toruses in main top layout             |
| `<plug>(wheel-grid-locations)`                  | locations in grid layout               |
| `<plug>(wheel-grid-circles)`                    | circles in grid layout                 |
| `<plug>(wheel-grid-toruses)`                    | toruses in grid layout                 |
| `<plug>(wheel-tab-win-torus)`                   | torus in tabs, circles in windows      |
| `<plug>(wheel-tab-win-circle)`                  | circles in tabs, locations in windows  |
| `<plug>(wheel-rotate-counter-clockwise)`        | rotate windows counter clockwise       |
| `<plug>(wheel-rotate-clockwise)`                | rotate windows clockwise               |

### Miscellaneous

| Plug maps                                       | Description                               |
| ----------------------------------------------- | ----------------------------------------- |
| `<plug>(wheel-spiral-cursor)`                   | put the cursor in a golden ratio position |
| `<plug>(wheel-debug-fresh-wheel)`               | empty the wheel for debugging purpose     |

# Other ideas

Some bindings that you may find useful :

~~~vim
" alternate
nmap <silent> <d-^> <plug>(wheel-alternate-other-torus)

" index of locations in torus > circle > location format
nmap <silent> <d-x> <plug>(wheel-index-locations)

" reorganize tabs & windows
nmap <silent> <d-v> <plug>(wheel-reorg-tabwins)

" undo list
nmap <silent> <d-u> <plug>(wheel-undo-list)

" k on the beginning of the buffer -> end
nmap <silent> k :call wheel#mandala#wrap_up()<cr>
" j on the end of the buffer -> beginning
nmap <silent> j :call wheel#mandala#wrap_down()<cr>

" clear search highlight and center the cursor with Fibonacci ratio
nmap <silent> <c-l> :nohl<cr><plug>(wheel-spiral-cursor)
" same in insert mode
imap <silent> <c-l> <esc>:nohl<cr><plug>(wheel-spiral-cursor)a
~~~

