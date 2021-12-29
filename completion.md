`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

+ [Introduction](#introduction)
+ [Add a circle to the current torus](#add-a-circle-to-the-current-torus)
+ [Add a location to the current circle](#add-a-location-to-the-current-circle)
+ [Rename](#rename)
+ [Switch element in the wheel](#switch-element-in-the-wheel)
+ [Switch visible buffer](#switch-visible-buffer)
+ [Switch layer stack](#switch-layer-stack)
+ [Switch dedicated buffer](#switch-dedicated-buffer)

<!-- vim-markdown-toc -->

# Introduction

When a wheel function needs to prompt the user for input, it offers completion
wherever possible, depending on the nature of the asked entry.

Hitting `'wildchar'` (most likely `<tab>`), will trigger the completion.

You can enter one or more patterns before hitting `'wildchar'` to narrow
the completion list :

- a space between two patterns is a logical and. So, `one two` will
  display candidates containing both `one` and `two`
- a pipe `|` between two patterns is a logical or. So, `one|two` will
  display candidates containing `one` or `two`
- a bang `!` beginning a filtering pattern is a logical not : all candidates
  matching this pattern will be removed from the list

Here, `one` and `two` can be any vim regex. Most of the time, they are
simply litteral parts of the wanted result.

For example, if you have the completion list `small flower`, `big flower`,
`small fruit` and `big fruit` :

- the pattern `sm` will narrow down to `small flower`, `small fruit`
- the patterns `sm fl` will narrow down to `small flower`
- the patterns `all !ower` will narrow down to `small fruit`
- the patterns `al|owe` will narrow down to `small flower`, `small fruit`, `big flower`

# Add a circle to the current torus

When you add a circle, you are prompted for a name. The completion is
based on the current file directory. Different flavours are available :

- simple : just the directory of the current file
- path relative to the current local directory
- absolute path

You can of course adapt the completed name before confirming with
`<enter>`. In fact, the name you choose can be anything you want, as
long as it is not already in the current torus.

# Add a location to the current circle

When you add a location, you are prompted for a name. The completion is
based on the current file name. Different flavours are available :

- file name without extension
- file name with extension
- file name with relative path
- file name with absolute path

You can of course adapt the completed name before confirming with
`<enter>`. In fact, the name you choose can be anything you want, as
long as it is not already in the current circle.

# Rename

The completion is the same as for adding a circle or a location.

# Switch element in the wheel

| Function        | Completion list              | Default binding  |
| --------------- | ---------------------------- | ---------------- |
| switch location | locations of current circle  | `<M-w><Enter>`   |
| switch circle   | circles of the current torus | `<M-w><C-Enter>` |
| switch torus    | toruses in the wheel         | `<M-w><S-Enter>` |
| switch in index | index entries                | `<M-w>x`         |

# Switch visible buffer

| Function         | Completion list                   | Default binding |
| ---------------- | --------------------------------- | --------------- |
| switch tabwins   | visible buffers in tabs & windows | `<M-w>v`        |

# Switch layer stack

See [layer stack](dedicated-buffers#layer-stack).

You can complete by layer types, wich will lead you to
the layer you want.

Example of layer type :

- history
- tree
- buffers
- yank/plain
- ...

# Switch dedicated buffer

See [buffer stack](dedicated-buffers#buffer-stack).

You can complete by dedicated buffer pseudo-filename, wich will lead
you to the buffer you want.

Example of pseudo-filenames :

- /wheel/0/tree
- /wheel/1/history
- ...

