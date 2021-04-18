<!-- vim: set filetype=markdown: -->

Special buffers allow you to perform Wheel operations intuitively, using
full power of your editor : search, yank, paste, completion, and so on.

The available actions depend on the buffer type :

- Menu buffers allow you to launch a wheel function
- Navigation buffers allow you to switch to a :
  + location, circle or torus
  + MRU file, locate file
  + grep result
  + and so on
- Reordering buffers allow you to reorder locations, circles or toruses
- Reorganize buffer allows you fine grain operations
  + Move, copy or delete locations, circles and toruses, using folds
  + Change locations settings like name, line, col
  + Be sure you know what you’re doing
- Reorganize tabs and windows

# Wrapping up things

In normal mode, the keys `j`/`k` and `<up>`/`<down>` wrap the buffer :

- If on the first line, `k` or `<up>` will go to the last line
- If on the last line, `j` or `<down>` will go to the first line

# Filtering

In most special buffers, the first line is left empty : it is used as
an input line to filter the buffer. You can go to insert mode and filter
the elements with each word you enter on the input (first) line. Typing
`<space>`, `<esc>` or `<enter>` will update the candidates. Note that `<C-c>`
is not mapped, in case you need to go to normal mode without triggering
the filter function.

A space between two words is a logical and. So, `one two` will
display lines containing both `one` and `two`.

A pipe "|" in the middle of a word is a logical or. So, `one|two` will
display lines containing `one` or `two`.

A bang "!" beginning a filtering word is a logical not : all lines matching
this word will be removed from the buffer.

# Input history

An input history is available in insert mode. You can insert the
previous/next input with `<Up>`/`<Down>` or `<M-p>`/`<M-n>`.

The keys `<PageUp>`/`PageDown` or `<M-r>`/`<M-s>` will insert the
previous/next input matching the beginning of the inserted line, until
the cursor.

# Action

The main keys are :

- `<enter>` : trigger the default action, close the special buffer
- `g<enter>` : trigger the default action, leave the special buffer opened

# Select entries

Some special buffers will act on selected entries. You can hit :

- `<space>` to toggle the selection of a line
- `&` to invert the selection of all visible lines
- `*` to select all visible lines
- `|` to clear the selection of all visible lines

# Reload

Press `r` and the special buffer will reload its content.

Available on most special buffers.

# Layer stack

Each time you launch a wheel function involving a special buffer, a new
associated layer is added to a stack local to the buffer. You can :

- go back to the previous layer (and associated wheel function) by pressing `H`
- go forward to the next layer by pressing `L`
- destroy current layer and go back to the previous one by pressing `<backspace>`

# Special buffers stack

Wheel manages a special buffers stack. You can :

- Save your current special buffer with `<M-w><Tab>`
- Cycle the special buffers with `<M-w>@` (left) or `<M-w><M-@>` (right)
- Remove the current special buffer with `<M-w><Backspace>`

This way, you can save a special buffer in case you need it later.
