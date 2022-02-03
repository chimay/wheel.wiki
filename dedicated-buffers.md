<!-- vim: set filetype=markdown: -->

<!-- vim-markdown-toc GFM -->

+ [Dummy](#dummy)
+ [Introduction](#introduction)
	* [Action](#action)
	* [Reload](#reload)
	* [Quit](#quit)
	* [Recall](#recall)
	* [Wrapping up things](#wrapping-up-things)
+ [Selection](#selection)
+ [Filtering](#filtering)
	* [Going to filter line](#going-to-filter-line)
	* [Update candidates](#update-candidates)
	* [Patterns](#patterns)
	* [Special keywords](#special-keywords)
+ [Input history](#input-history)
+ [Preview](#preview)
	* [Follow mode](#follow-mode)
+ [Buffer ring](#buffer-ring)
+ [Layer ring](#layer-ring)
+ [Menu](#menu)
	* [Action](#action-1)
	* [Main menu](#main-menu)
	* [Meta menu](#meta-menu)
+ [Context menus](#context-menus)
	* [Navigation](#navigation)
+ [Navigation](#navigation-1)
	* [Mappings](#mappings)
	* [Folding](#folding)
+ [Non writable](#non-writable)
+ [Writable](#writable)
	* [Filter](#filter)
	* [Range](#range)
	* [Pressed the wrong button ?](#pressed-the-wrong-button-)
+ [Within the wheel](#within-the-wheel)
+ [Locate](#locate)
+ [Find](#find)
+ [Async find](#async-find)
+ [MRU](#mru)
	* [Fields](#fields)
+ [Buffers](#buffers)
	* [Fields](#fields-1)
+ [Tabs and windows in tree mode](#tabs-and-windows-in-tree-mode)
+ [Tabs & windows](#tabs--windows)
	* [Fields](#fields-2)
+ [Occur](#occur)
	* [Fields](#fields-3)
+ [Grep](#grep)
	* [Context menu](#context-menu)
	* [Fields](#fields-4)
+ [Outline](#outline)
	* [Fields](#fields-5)
+ [Markers](#markers)
	* [Fields](#fields-6)
+ [Jumps](#jumps)
	* [Fields](#fields-7)
+ [Changes](#changes)
	* [Fields](#fields-8)
+ [Tags](#tags)
	* [Fields](#fields-9)
+ [Reorder](#reorder)
	* [Mappings](#mappings-1)
	* [Additional local maps](#additional-local-maps)
+ [Rename](#rename)
	* [Rename locations & files](#rename-locations--files)
	* [Mappings](#mappings-2)
+ [Delete](#delete)
	* [Mappings](#mappings-3)
+ [Copy & move](#copy--move)
	* [Mappings](#mappings-4)
+ [Reorganize the wheel](#reorganize-the-wheel)
	* [Mappings](#mappings-5)
+ [Reorganize tabs and windows](#reorganize-tabs-and-windows)
	* [Mappings](#mappings-6)
	* [From context menu](#from-context-menu)
+ [Grep edit mode](#grep-edit-mode)
	* [Fields](#fields-10)
+ [Narrow current file](#narrow-current-file)
	* [Fields](#fields-11)
	* [Substitution](#substitution)
+ [Narrow all circle files](#narrow-all-circle-files)
	* [Fields](#fields-12)
	* [Substitution](#substitution-1)
+ [Yank](#yank)
	* [List mode](#list-mode)
	* [Plain mode](#plain-mode)
+ [Undo list](#undo-list)
	* [Diff mode](#diff-mode)
	* [Fields](#fields-13)
+ [Command output](#command-output)
	* [Async mode](#async-mode)

<!-- vim-markdown-toc -->

# Dummy

Avoid losing data with auto toc.

# Introduction

Dedicated buffers allow you to perform Wheel operations intuitively, using
full power of your editor : search, yank, paste, completion, and so on.

The available actions depend on the buffer type :

- menu buffers allow you to launch a wheel function
- navigation buffers allow you to go to a :
  + location, circle or torus
  + MRU file, locate file
  + grep result
  + and so on
- reorganizing buffers allow you to
  + rename locations, circles or toruses
  + rename files
  + reorder locations, circles or toruses
  + move, copy or delete locations, circles and toruses
  + perform fine grain operation
      + change locations settings like name, line, col
  + reorganize tabs and windows
- edit buffers allow you to
  + edit grep results
  + edit narrow of current file
  + edit narrow of all circle files

## Action

The main keys are :

- `<enter>` : trigger the default action, close the dedicated buffer
- `g<enter>` : trigger the default action, leave the dedicated buffer opened

## Reload

Press `r` and the dedicated buffer will reload its content.

Available on most dedicated buffers.

## Quit

Press `q` to quit the dedicated buffer.

## Recall

When you quit a dedicated buffer, its window is closed but it's not
lost : it's still there, hidden. You can recall it in a new split with
`<M-w><left>` or `<M-w><Right>`. See [buffer ring](#buffer-ring) for
more information.

## Wrapping up things

In normal mode, the keys `j`/`k` and `<up>`/`<down>` wrap the buffer :

- if on the first line, `k` or `<up>` will go to the last line
- if on the last line, `j` or `<down>` will go to the first line

# Selection

Some dedicated buffers will act on selected entries. You can hit :

- `<space>` or `=` to toggle the selection of a line
- `#` to invert the selection of all visible lines
- `*` to select all visible lines
- `|` to clear the selection of all visible lines

If a line is selected, it will begin with a distinctive marker.

You can open all selected files in tabs, splits or vertical splits.

# Filtering

In most dedicated buffers, the first line is left almost empty, with
just a prompt : it is used as an input line to filter the buffer. You
can go to insert mode and filter the elements with each pattern you
enter on the input (first) line.

## Going to filter line

- pressing `i` or `a` moves the cursor to the first line
  and starts insert mode
  + same thing with `<M-i>` and `<Ins>`
- pressing `cc` moves the cursor to the first line,
  starts insert mode and clear the line content, except the prompt

## Update candidates

Typing :

- `<Space>`
- `<C-w>`
- `<C-u>`
- `<Esc>`
- `<Enter>`

updates the candidates. Note that `<C-w>` and `<C-u>` do not delete
the prompt.

The key `<C-c>` is not mapped, in case you need to go to normal mode
without triggering the filter function.

## Patterns

A space between two patterns is a logical and. So, `one two` will
display lines containing both `one` and `two`.

A pipe `|` between two patterns is a logical or. So, `one|two` will
display lines containing `one` or `two`.

A bang `!` beginning a filtering pattern is a logical not : all lines
matching this pattern will be removed from the buffer.

Here, `one` and `two` can be any vim regex. Most of the time, they are
simply part of the result you want.

For example, if you have the completion list `small flower`, `big flower`,
`small fruit` and `big fruit` :

- the pattern `sm` will narrow down to `small flower`, `small fruit`
- the patterns `sm fl` will narrow down to `small flower`
- the patterns `all !ower` will narrow down to `small fruit`
- the patterns `al|owe` will narrow down to `small flower`, `small fruit`, `big flower`

## Special keywords

Special filtering keywords are available :

- `=s` or `=selection`   : the filtered elements will belong to the current selection
- `!=s` or `!=selection` : the filtered elements will _not_ belong to the current selection

If `small flower` and `big fruit` are selected :

- the pattern `=s` will narrow down to `small flower`, `big fruit`
- the patterns `=s fl` will narrow down to `small flower`
- the patterns `=s bi` will narrow down to `big fruit`
- the patterns `!=s bi` will narrow down to `big flower`

# Input history

An input history is available in the filter line. You can insert the
previous/next input in insert mode with `<Up>`/`<Down>` or `<M-p>`/`<M-n>`.

The keys `<PageUp>`/`PageDown` or `<M-r>`/`<M-s>` will insert the
previous/next input matching the beginning of the inserted line, until
the cursor.

# Preview

In navigation buffers, you can preview the buffer/location matching the
cursor line with `p`. It is displayed in the previous window.

You can go back any time in the original buffer with `o`.

## Follow mode

The key `f` enable the follow mode : the preview will then follow the cursor
each time you press `j` or `k`.

It's a toggle key : press `f` again and the follow mode is disabled. You
should go back automatically to the original buffer.

# Non writable

Some dedicated buffers are not intended to be edited, except on the filter
line.

The `'readonly'` and `'nomodifiable'` are set, except when you use the
filter on the first line.

For example, navigation-only mandalas are non writable.

# Writable

Some dedicated buffers are writable, i.e. they have a `BufWriteCmd`
autocommand, triggered when you `:write` the buffer.

Saving such a buffer will reflect the changes on the objects represented by
the buffer lines.

For instance, saving a rename/location buffer will rename the involved
locations in the wheel.

## Prompt

To distinguish non-writable and writable dedicated buffers, the prompt are
different. You can customize them, see
[prompt configuration](configuration#filter-prompt-in-dedicated-buffers)

## Filter

On most writable buffers, a filter line is available. In that case,
some adjustement are made to the local maps, so that you can edit the
buffer with the usual vim keys.

Some keys are not mapped :

- `i` and `a` are not mapped in normal mode : press `<M-i>` or `<Ins>` instead

Some keys have a distinct meaning if the cursor is on the first line or in
another one.

On the first line :

- `<Enter>`, `<Esc>`, `<Space>`, `<C-w>` and `<C-u>` update the filter
- `<C-u>` does not delete the prompt

On the other lines :

- `<Enter>`, `<Esc>`, `<Space>` and `<C-w>` have their usual vim meaning
- `<C-u>` does nothing, to avoid erasing a complete line by accident

## Range

If you use an ex command to perform an operation on all the visible lines
of a buffer with filter functionality, don't forget to skip the first line.

E.g. :

- `2,$substiture/before/after/g`
- `2,$sort`

## Pressed the wrong button ?

If something goes wrong, you can quit the dedicated buffer and :

- re-read the wheel variables with `<M-w>r`, if your changes implied the wheel
- undo your changes in the buffers, or quit (neo)vim without saving your files
  with `:qa!` if your changes implied files content

Anyway, it's always a good thing to do a backup :

- of the wheel, with `<M-w>w`
- of your files, or even better, to work within a VCS repository, like git

# Buffer ring

Wheel manages a dedicated buffers ring. You can :

- add a new dedicated buffer as default one with `<M-w><Tab>`
- switch to another dedicated buffer with `<M-w><M-Space>`, completion is available
- cycle the dedicated buffers with `<M-w><home>` (left) or `<M-w><end>` (right)
    + reopens the current dedicated buffer in a new window if it is closed
- remove the current dedicated buffer with `<M-w><Backspace>`
  + it is removed from the stack and wiped from vim buffers

A wheel dedicated buffer is also called a mandala.

# Layer ring

Each dedicated buffer has its own layer ring.

Each time you launch a wheel function involving a dedicated buffer, a new
associated layer is added to a stack local to the buffer. You can see it
as a kind of dedicated buffer history. You can :

- go back to the previous layer (and associated wheel function) by pressing `H`
- go forward to the next layer by pressing `L`
- switch to another layer with `<M-l>`, completion is available
- destroy current layer and go back to the previous one by pressing `<backspace>`

The maximum size of the layer ring is determined by `g:wheel_config.maxim.layers`

So, there are two levels :

- a dedicated buffer ring
- a layer ring in each dedicated buffer

A layer in a dedicated buffer is also called a leaf.

# Menu

You can filter the menu lines by entering patterns in insert mode.

## Action

In menu buffers, `<Tab>` is a shortcut for `g<Enter>` : trigger action,
and leave the menu opened.

Since there is no need to select multiple elements, `<Space>` is also
a synonym of `g<Enter>`.

## Main menu

The main menu is triggered with `<M-w><M-m>` by default. From there,
you can launch an action by pressing `<Enter>` on its line.

The available actions are grouped by themes and folded :

- wheel help
- wheel status
- save & load wheel file, session file
- wheel navigation
- native navigation
- organize wheel
- organize native elements
- refactoring
- search file
- search inside file
- paste from yank ring
- undo list
- run a command and collect its output
- layouts
  + in tabs
  + in windows
  + in tabs & windows

Just open a fold to access its content.

## Meta menu

Press `<M-w>=` to open the meta menu.

Hitting `<Enter>` on a line launches a sub-menu. Each sub-menu holds
actions of the same category.

These categories are the same as in the main menu.

In these sub-menus, you can use the keys :

- `<Enter>`                      : launch the action on the cursor line
- `g<Enter>`, `<Tab>`, `<Space>` : launch action and leave the menu opened
- `H`                            : leads you back to the meta menu
- `<Backspace>`                  : back to the meta menu, delete submenu layer

# Context menus

Some dedicated buffers have context menu support. In that case, pressing
`<tab>` will open a menu where you can choose the action you want to
apply to the selected or cursor line(s).

If you change your mind and wish to come back, just press `H` or
`<Backspace>`.

## Navigation

Context menu of a navigation buffer :

- open selection
- open in tab(s)
- open in horizontal split(s)
- open in vertical split(s)
- open in horizontal golden split(s)
- open in vertical golden split(s)

# Navigation

The navigation buffers allow you to quickly switch to a Wheel location
by pressing `<enter>` on the matching line. The buffer will be opened
in previous used window. You can also use the keys :

- `t` : open buffer in a new tab
- `s` : open buffer in a new split
- `v` : open buffer in a new vsplit
- `S` : open buffer in a new split with golden ratio
- `V` : open buffer in a new vsplit with golden ratio

Same keys as above, but leave the navigation buffer opened :

- `g<enter>` : same as `<enter>`
- `gt` : same as `t`
- `gs` : same as `s`
- `gv` : same as `v`
- `gS` : same as `S`
- `gV` : same as `V`

The navigation buffers also have context menus support.
See the [context menus](#context-menus).

## Mappings

The default mappings launching navigation buffers are :

- `<M-w><Space>`   : go to location
- `<M-w><C-space>` : go to current location of the chosen circle
- `<M-w><S-space>` : go to current location of the chosen torus
- `<M-w><M-x>`     : index with folds (see below)
- `<M-w>X`         : index of toruses > circles > locations
- `<M-w><M-S-x>`   : index of toruses > circles
- `<M-w><M-h>`     : history
- `<M-w><M-e>`     : frecency
- `<M-w>l`         : search files with `locate`
- `<M-w>f`         : find files in current directory using `**/*pattern*` glob
- `<M-w>&f`        : search files with `find` in async mode
- `<M-w><M-u>`     : most recently used files not found in wheel (mru)
- `<M-w><M-b>`     : switch to buffer (opened file)
- `<M-w><C-b>`     : switch to buffer, included unlisted ones
- `<M-w><M-v>`     : switch to visible buffer in tab & window (tree fold mode)
- `<M-w><C-v>`     : switch to visible buffer in tab & window (plain mode)
- `<M-w><M-o>`     : occur in current file
- `<M-w>g`         : grep in circle files
- `<M-w><C-o>`     : outline headers in circle files
- `<M-w><M-'>`     : markers
- `<M-w><M-j>`     : jumps list
- `<M-w>;`         : changes list
- `<M-w><M-t>`     : tags

## Folding

The map `<M-w><M-x>` opens a dedicated buffer where folds are used to
reflect the tree structure of the Wheel : toruses, circles and locations.

Filtering in that buffer will keep surrounding folds ; only non mathing
empty folds will be removed.

# Non writable

Some dedicated buffers are not intended to be edited, except on the filter
line.

The `'readonly'` and `'nomodifiable'` are set, except when you use the
filter on the first line.

For example, navigation-only mandalas are non writable.

# Writable

Some dedicated buffers are writable, i.e. they have a `BufWriteCmd`
autocommand, triggered when you `:write` the buffer.

Saving such a buffer will reflect the changes on the objects represented by
the buffer lines.

For instance, saving a rename/location buffer will rename the involved
locations in the wheel.

## Filter

On most writable buffers, a filter line is available. In that case,
some adjustement are made to the local maps, so that you can edit the
buffer with the usual vim keys.

Some keys are not mapped :

- `i` and `a` are not mapped in normal mode : press `<M-i>` or `<Ins>` instead

Some keys have a distinct meaning if the cursor is on the first line or in
another one.

On the first line :

- `<Enter>`, `<Esc>`, `<Space>`, `<C-w>` and `<C-u>` update the filter
- `<C-u>` does not delete the prompt

On the other lines :

- `<Enter>`, `<Esc>`, `<Space>` and `<C-w>` have their usual vim meaning
- `<C-u>` does nothing, to avoid erasing a complete line by accident

## Range

If you use an ex command to perform an operation on all the visible lines
of a buffer with filter functionality, don't forget to skip the first line.

E.g. :

- `2,$substiture/before/after/g`
- `2,$sort`

## Pressed the wrong button ?

If something goes wrong, you can quit the dedicated buffer and :

- re-read the wheel variables with `<M-w>r`, if your changes implied the wheel
- undo your changes in the buffers, or quit (neo)vim without saving your files
  with `:qa!` if your changes implied files content

Anyway, it's always a good thing to do a backup :

- of the wheel, with `<M-w>w`
- of your files, or even better, to work within a VCS repository, like git

# Within the wheel

The dedicated buffers that allow us to navigate in the wheel are :

- `<M-w><Space>`   : location
- `<M-w><C-space>` : current location of the chosen circle
- `<M-w><S-space>` : current location of the chosen torus
- `<M-w><M-x>`     : index with folds (see below)
- `<M-w>X`         : index of toruses > circles > locations
- `<M-w><M-S-x>`   : index of toruses > circles
- `<M-w><M-h>`     : history
- `<M-w><M-e>`     : frecency

# Locate

Search files with locate.

The default mapping is `<M-w>l`.

# Find

Search files with `glob()`.

If you enter `pattern` at the prompt, the glob used to find files will be :

```
**/*pattern*
```

If you enter several words at the prompt, say `word-1 word-2` , the glob
used to find files will be : >

```
**/*word-1*word-2*
```

The default mapping is `<M-w>f`.

# Async find

Search files with find in async mode.

If you enter `pattern` at the prompt, the glob used to find files will be :

```
*pattern*
```

The `find` command is recursive by default, so you don’t need the
double asterisk prefix.

If you enter several words at the prompt, say `word-1 word-2` , the glob
used to find files will be :

```
*word-1*word-2*
```

The default mapping is `<M-w>&f`.

You can stop the process by using `<c-s>` in the dedicated buffer.

# MRU

Open file in Most Recently Used file list.

The default mapping is `<M-w><M-u>`.

## Fields

This buffer displays the following columns :

date & time of last edit | filename

# Buffers

Go to buffer.

The default mapping are :

- `<M-w><M-b>` for ordinary buffers
- `<M-w><C-b>` for all buffers, included unlisted ones

## Fields

This buffer displays the following columns :

buffer number | indicator | line number | filename

# Tabs and windows in tree mode

Switch to visible buffer, displayed in a tab or window. Folding mode
matching the tree of tabs and windows.

The default mapping is `<M-w><M-v>`.

# Tabs & windows

Switch to visible buffer, displayed in a tab or window.

The default mapping is `<M-w><C-v>`.

## Fields

This buffer displays the following columns :

tab number | window number | filename

# Occur

List of lines matching a pattern.

The default mapping is `<M-w><M-o>`.

## Fields

This buffer displays the following columns :

tab number | window number | filename

# Grep

The default mapping is `<M-w>g`.

The navigation mappings are the same as usual : activate a buffer line
will open the right file at the right place.

## Context menu

The context menu contains :

- the usual navigation functionalities
- an edit mode, see the [grep edit mode](#grep-edit-mode)
- a quickfix window opener

## Fields

This buffer displays the following columns :

error number | line number | column number | filename | line content

# Outline

The default mapping is `<M-w><C-o>`.

An outline buffer is a grep buffer where all your headers are displayed. You
can choose between the following header formats :

- vim folds
- markdown
- org mode
- vimwiki

## Fields

This buffer displays the following columns :

error number | line number | column number | filename | line content

# Markers

Go to selected marker.

The default mapping is `<M-w><M-'>`. It is inspired by the normal command `'a`.

## Fields

This buffer displays the following columns :

mark | line number | column number | filename | line content

# Jumps

Go to element in jump list.

The default mapping is `<M-w><M-j>`.

## Fields

This buffer displays the following columns :

buffer number | line number | column number | filename | line content

# Changes

Go to element in changes list.

The default mapping is `<M-w>;`. It is inspired by the normal commands `g;`.

## Fields

This buffer displays the following columns :

line number | column number | line content

# Tags

Go to selected tag.

The default mapping is `<M-w><M-t>`.

## Fields

This buffer displays the following columns :

tag type | tag iden | filename | search string

# Reorder

The reordering buffers allow you to quickly reorder Wheel elements by
reordering the buffer lines. You can use yank/delete/paste operations to
perform the reordering.

You can also sort them with |:sort|, but in that case, be sure not to
include the first line in the range.

Please yank/delete entire lines, or your data could loose their integrity.

To validate your change, simply |:write| the buffer.

The number of lines will be checked and, if there is missing or excedent
lines, Wheel will refuse to apply your change.

## Mappings

The default mappings launching reordering buffers are :

- `<M-w>@o`     : reorder locations
- `<M-w>@<C-o>` : reorder circles
- `<M-w>@O`     : reorder toruses

## Additional local maps

- `<M-s>` : sort the visible lines, except the filter : `2,$sort`
- `<M-r>` : reversed sort of the visible lines, except the filter : `2,$sort!`

# Rename

The renaming buffers allow you to batch rename Wheel elements by editing
the buffer lines. You can use powerful native tools, like visual block or
`:substitute` operations to perform the renaming.

To validate your change, simply `:write` the buffer.

The number of lines will be checked and, if there is missing or excedent
lines, Wheel will refuse to apply your change.

When dealing with locations, only the location names will be modified :
the file names on the file system remain unchanged.

## Rename locations & files

This function display two columns : the first one is for the locations, and the
second one for the filenames. You can edit both of them.

You can even use it to move your files to another directory ; any non-existent
folder will be created if needed.

## Mappings

The default mappings launching renaming buffers are :

- `<M-w>@n`     : rename locations
- `<M-w>@<C-n>` : rename circles
- `<M-w>@N`     : rename toruses
- `<M-w>@<M-n>` : rename locations & files

# Delete

The deleting buffers allow you to batch delete Wheel elements by selecting
the buffer lines.

When you're sure about it, just write the buffer.

## Mappings

The default mappings launching deleting buffers are :

- `<M-w>@d`     : delete locations
- `<M-w>@<C-d>` : delete circles
- `<M-w>@D`     : delete toruses

# Copy & move

The copy/move buffers allow you to batch copy or move Wheel elements by
selecting the buffer lines. To validate your selection, simply |:write|
the buffer. It will ask you if you want to copy or move the selection.

## Mappings

The default mappings launching renaming buffers are :

- `<M-w>@c`     : copy/move locations
- `<M-w>@<M-c>` : copy/move circles
- `<M-w>@C`     : copy/move toruses

# Reorganize the wheel

The reorganizing buffer allows you to quickly reorganize the Wheel
elements. All elements of the wheel are represented, and folds are used
to reflect the tree structure of the Wheel :

- torus names
- circle names
- locations (the dictionary lines)

You can :

- copy or move elements by copying or moving the buffer lines
  + copy or move a location to another circle
  + copy or move a circle to another torus
  + reordering elements (but without check)
- rename elements
- change line or column of a location

Please move or copy entire lines, or your data could loose their
integrity. Be aware that removing a line will remove the corresponding
element from the wheel.

To validate your change, simply |:write| the buffer.

## Mappings

The default mapping is `<M-w><M-r>`.

# Reorganize tabs and windows

In this buffer, you can :

- add new tabs
- add files in new windows
  + the split will be horizontal or vertical, depending
    on the aspect ratio of the preceding window
- move, copy or delete tabs
- move, copy or delete windows

To validate your change, simply |:write| the buffer.

## Mappings

The default mapping is `<M-w><C-r>`.

## From context menu

This buffer can also be launched from the context menu of a tabs & windows
navigation buffer.

# Grep edit mode

The edit mode will save your search and open a new buffer where you can
edit the grep lines. If you write this buffer, the plugin will propagate
your changes to the grepped file(s). There are some limitations, however :

- you cannot add or remove entire lines
- if you exchange or shuffle lines, they will be exchanged or shuffled in your
  files too, which can lead to an undesired mess.

Note that :

- the plugin will not write the grepped files for you.
  + if you are satisfied with the changes, just save all your modified
    buffers as usual with `:wa`.
- you can of course undo the changes you made if you are not happy with it

Default mapping : `<M-w><M-g>`

Anyway, it's always a good thing to do a backup of your files first,
or even better, to work within a VCS repository, like git.

## Fields

This buffer displays the following columns :

error number | line number | column number | filename | line content

# Narrow current file

This function narrow the current file lines. In the dedicated buffer, you can :

- filter the lines
- select lines
- navigate to current or selected line(s)
- edit visible lines

You can edit the existing lines contents as much as you want, but avoid
modifying the line number field. There is also a limited support to add
line with buffer local maps :

- `o` : add line below current one
- `O` : add line above current one
- `<M-y>` : duplicate line below current one
- `<M-z>` : duplicate line above current one

If you need to use the first-line filter, it's important to do it before
adding new lines, or the numbering could be incorrect.

Just `:write` the buffer to propagate your changes to the original file.

Be aware that only the visible lines will be reflected to the original
file : this is intended.

Default mappings :

- `<M-w>--` : depends on the mode :
  + in normal mode : waits for a movement or a `text-objects` to select
    the range used in the narrow buffer
  + in visual mode : open a narrow buffer with the visual range
- `<M-w>-%` : open a narrow buffer with the entire original file content

## Fields

This buffer displays the following columns :

line number | line content

## Substitution

The map `<M-s>` launch a `:substitute` wrapper. There are a few advantages
to use it instead of a plain `:s/.../.../g`.

First, only the line contents are modified, the other fields remain
intact. If you are curious about how it is done, check `/\@<=` in
vim help.

Second, if the replacing word is already present in the buffer, it will
ask you confirmation before running the substitution. So, you can avoid
confusion in variable names, for instance.

# Narrow all circle files

This function narrow the lines of all circle files. In the dedicated
buffer, you can :

- filter the lines
- select lines
- navigate to current or selected line(s)
- edit visible lines

You can see it as a combination of the grep and grep edit mode dedicated
buffers.

You can edit the lines content as much as you want, but avoid modifying
the other fields. Adding or removing lines is currently not supported.

Just `:write` the buffer to propagate your changes to the original file.

Be aware that only the visible lines will be reflected back to the
original files : this is intended.

It uses and fill the vim quickfix list under the hood.

Default mapping : `<M-w>-c`

## Fields

This buffer displays the following columns :

buffer number | line number | filename | line content

## Substitution

The map `<M-s>` launch a `:substitute` wrapper. There are a few advantages
to use it instead of a plain `:s/.../.../g`.

First, only the line contents are modified, the other fields remain
intact. If you are curious about how it is done, check `/\@<=` in
vim help.

Second, if the replacing word is already present in the buffer, it will
ask you confirmation before running the substitution. So, you can avoid
confusion in variable names, for instance.

# Yank

As usual, you can filter the elements in insert mode.
The available local maps are :

 - `<Enter>` : paste a yank after cursor
 - `g<Enter>` : paste a yank after cursor, leave yank ring opened
 - `p` : paste a yank linewise after cursor, leave yank ring opened
 - `P` : paste a yank linewise before cursor, leave yank ring opened
 - `gp` : paste a yank characterwise after cursor, leave yank ring opened
 - `gP` : paste a yank characterwise before cursor, leave yank ring opened

## List mode

The yank ring buffer in list mode is launched by `<M-w><M-y>`.

Each line of the dedicated buffer is one of your yanks, represented as a
list.

## Plain mode

The yank ring buffer in plain mode is launched by `<M-w><M-p>`.

Each line of the dedicated buffer is one of your yanks, represented as a
string.

Besides the usual yank maps, you can go to visual mode and paste your
selection with `p`. The paste is done characterwise.

# Undo list

In this buffer, you can navigate in the undo tree of the related buffer.

Actions available :

- `<enter>` : go to the undo position of the current line
- `-` : perform `:earlier` on the related buffer
- `+` : perform `:later` on the related buffer
- `u` : go back to the last undo state

Before playing with this, be sure you have a backup of your file (VCS
or so).

Default mapping : `<M-w><C-u>`

With `u`, you can go back to the last undo state.

## Diff mode

With `D`, you can visualize a diff split between :

- the current state of your file
- the chosen undo state

You can even make some modifications in this file with `do` and `dp`
(or `:diffget` and `:diffput`).

With `x`, you can close the diff split.

## Fields

This buffer displays the following columns :

iden | time | written

# Command output

You can execute an ex or shell command and display the output in a wheel
dedicated buffer. Shell commands must be prefixed by a `!`.

Default mapping : `<M-w>:`

Examples :

- `<M-w>:` then `nmap <silent> <plug>(wheel-`
- `<M-w>:` then `nmap <silent> <M-w>`
- `<M-w>:` then `!ls -l % #`

## Async mode

You can run a shell command in async mode and display the output in a
dedicated buffer.

Default mapping : `<M-w>&&`

You can stop the process by using `<c-s>` in the dedicated buffer.

