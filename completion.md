`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

+ [Introduction](#introduction)
+ [Add a circle to the current torus](#add-a-circle-to-the-current-torus)
+ [Add a location to the current circle](#add-a-location-to-the-current-circle)
+ [Rename](#rename)
+ [Switch element in the wheel](#switch-element-in-the-wheel)
+ [Switch layer stack](#switch-layer-stack)
+ [Switch dedicated buffer](#switch-dedicated-buffer)

<!-- vim-markdown-toc -->

# Introduction

When a wheel function needs to prompt the user for input, it offers completion
wherever possible, depending on the nature of the asked entry.

Hitting *'wildchar'* (most likely `<tab>`), will trigger the completion.

# Add a circle to the current torus

When you add a circle, you are prompted for a name. The completion is
based on the current file directory. Different flavours are available :

- simple : just the directory of the current file
- relative path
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

| Function        | Completion list              |
| --------------- | ---------------------------- |
| switch location | locations of current circle  |
| switch circle   | circles of the current torus |
| switch torus    | toruses in the wheel         |

# Switch layer stack

See [layer stack](dedicated-buffers#layer-stack).

You can complete by dedicated buffer types, wich will lead you to
the layer you want.

# Switch dedicated buffer

See [buffer stack](dedicated-buffers#buffer-stack).

You can complete by dedicated buffer pseudo-filename, wich will lead
you to the buffer you want.

