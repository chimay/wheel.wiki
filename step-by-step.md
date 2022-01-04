`<!-- vim: set filetype=markdown: -->`

<!-- vim-markdown-toc GFM -->

+ [Prefix](#prefix)
+ [One map to ring them all](#one-map-to-ring-them-all)
+ [First circles](#first-circles)
	* [Adding quicker](#adding-quicker)
+ [Moving around](#moving-around)
	* [Cycling](#cycling)
	* [Switching](#switching)
	* [Switching using a dedicated buffer](#switching-using-a-dedicated-buffer)
+ [Square the circle](#square-the-circle)

<!-- vim-markdown-toc -->

# Prefix

In the following discussion, I assume that you have kept the default
mapping prefix :

```vim
let g:wheel_config.prefix = '<M-w>'
```

# One map to ring them all

To get an overview of the Wheel, I suggest you take a look at the main
menu. Press `<M-w>m` and a new buffer will appear, listing the actions
you can perform. Insert mode is used to filter the lines. Press enter
in normal mode to trigger an action (if you know what you’re doing),
or `q` to quit the menu.

If you prefer the meta menu leading you to thematic sub-menus, you can
launch it with `<M-w>=`.

To learn more about menus, see the
[dedicated buffers menus](dedicated-buffers#menu-buffers).

# First circles

Let’s say we have the files `Juice`, `Tea`, `Coffee` and we want to
group them. So, we go to `Juice` and type `<M-w>a` to add a location to
the wheel. If no category (no torus) is present in the wheel, it will
create it and ask for a name. Let’s say we name it `Food`. If no group
(no circle) is found in the torus, it will be created and prompt for a
name. Let’s say we choose `Drinks`. Finally, our file `Juice` is added
to the group. Its name is the filename without extension by default.

Then, we go to `Tea` and type `<M-w>a` again. This time, it will just
ask us if we want to keep the default location name. Press enter, and
`Tea` is added to the `Drinks` group.

Same process with `Coffee`. We now have a circle `Drink` containing
three files.

Now, suppose that in the `Juice` file, you have a Pineapple
and a Mango sections, and you want to compare them. Just go to
the Pineapple section, and use `<M-w>a`. It will add the location
`Juice:pineapple-line:pineapple-col` to the current circle. Then, go to
the Mango section, and do the same. The `Juice:mango-line:mango-col`
will also be added to the circle. You can then easily alternate both,
or display them in split windows.

If you want to create another group (circle), let’s say `Fruits`,
simply launch `<M-w><C-a>`, and answer `Fruits` to the prompt. You can
then add the files `Apple`, `Pear` and `Orange` to it. You can even also
add `Juice`: a file can be added to more than one circle.

If you want to create another category (torus), let’s say `Books`,
simply launch `<M-w><S-a>`, and answer `Books` to the prompt.

## Adding quicker

If you want to edit a file and add it at the same time, you can use
`<M-w>+f` ; a file completion is available at the prompt.

If you want to add a buffer, you can use `<M-w>+b` ; a buffer completion
is available.

What happens if you have a lot of files ? Let's say the `novels`
folder, located in the current directory, contains dozen of novels
in plain text format. You can add all of them at once with the
`add_glob` function. Press `<M-w>*` and wheel will ask you to enter a
glob pattern. You can answer `novels/*` to add all files in there. If
there are more levels of subdirs and you want to include all of them,
you can enter `novels/**/*` instead. Then, it will ask if you want to
add the files in a new circle. You can answer yes and call this circle
`Novels`. And voilà, your new `Novels` group contain all the files in
the `novels` folder.

# Moving around

## Cycling

You can cycle the files of a circle with `<M-w><Left>` and
`<M-w><Right>`. These are often used bindings, so I suggest you map them
to more convenient keys, like `<C-PageUp>` and `<C-PageDown>`. See
the [level 10 mappings](bindings#level-10).

To cycle the circles, use `<M-w><C-Left>` and `<M-w><C-Right>`. You can
also map them to more convenient keys, like `<C-Home>` and `<C-End>`.

To cycle the toruses, use `<M-w><S-Left>` and `<M-w><S-Right>` or
map them to `<S-Home>` and `<S-End>`.

## Switching

You can switch :

- location with `<M-w><Enter>`
- circle with `<M-w><C-Enter>`
- torus with `<M-w><S-Enter>`
- to any location in the wheel index with `<M-w>x`

A completion is available, see [completion](completion).

Let's say you have these entries in the wheel :

| torus  | circle  | location    |
|--------|---------|-------------|
| config | browser | w3m         |
| config | browser | elinks      |
| config | browser | qutebrowser |
| config | edit    | vim         |
| config | edit    | neovim      |
| config | edit    | emacs       |
| script | shell   | autostart   |
| script | shell   | autostop    |

If you launch the "switch in index" action with `<M-w>x`, and pre-fill
the prompt with "ed vi" before hitting `<tab>`, the plugin will give
you this completion candidates :

- config > edit > vim
- config > edit > neovim

If you pre-fill the prompt with "ed vi neo" before hitting `<tab>`,
the plugin will only give you "config > edit > neovim".

As usual, hit enter to validate you choice.

## Switching using a dedicated buffer

You can also switch location, circle or torus by chosing it in a wheel
navigation buffer. See the
[navigation buffers](dedicated-buffers#navigation-buffers).

# Square the circle

Over time, the number of circles will grow. Completion is great,
but if you just want to alternate the two last locations in history,
you’ll probably prefer `<M-w>^`. A  menu will appear and offer you
these alternate variants :

- alternate anywhere
- alternate in the same circle
- alternate in the same torus
- alternate in another circle
- alternate in another torus
- alternate in same torus but another circle

You can also use the meta or main menu.

I strongly suggest you map a convenient key, like `<C-^>`, to
`<plug>(wheel-alternate-anywhere)`, it’s one of the most often binding
you will use. See the [level 10 mappings](bindings#level-10) for more
informations.

A common case is to alternate two files in the same circle, and two
circles in the same torus. So, you have the square :

 Alternate    | File 1	        | File 2
--------------|-----------------|-----------------
Circle Drinks | Juice           | Tea
Circle Fruits | Apple           | Pear

at your fingertips.
