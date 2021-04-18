<!-- vim: set filetype=markdown: -->

Each menu has its own dedicated special buffer. You can filter the menu
lines by entering words in insert mode.

# Action

In menu buffers, `<tab>` is a synonym for `<enter>` : trigger action.

Since there is no need to select multiple elements, `<space>` is a
shortcut for `g<enter>` : launch action and leave the menu opened.

# Main menu

The main menu is triggered with `<M-w>m` by default. From there, you
can launch the action you want by pressing `<enter>` on its line. Same
thing for `g<enter>`, but it will leave the special buffer opened.

The available actions are grouped by themes and folded. Just open a fold to
access its content.

# Meta menu

Press `<M-w>=` to open the meta menu : each line in this buffer will
launch a sub-menu. Each sub-menu holds the actions of the same category :

- Add a new element to the wheel
- Rename an element
- Delete an element
- Alternate last two elements
- Display elements in tabs
- Display elements in windows
- Display elements in tabs & windows
- Reorganize elements
- Navigation
- Search in files
- Run a command and collect its output
- Paste from yank wheel

In these sub-menus, you can use the keys :

- `<enter>`             : launch the action on the cursor line
- `g<enter>`, `<space>`   : launch action and leave the menu opened
- `<backspace>`         : leads you back to the meta menu

# Context menus

Some special buffers have context menu support. In that case, pressing
`<tab>` will open a menu where you can choose the action you want to
apply to the selected or cursor line(s).

If you change your mind and wish to come back, just press `<backspace>`.
