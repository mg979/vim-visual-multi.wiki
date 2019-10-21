
### Add, subtract regions

You can create regions from visual selections, and subtract visual selections from current
regions (clearing them).

As usual, <kbd>leader-</kbd> is your `g:VM_leader` (default `\\`).

|                       |                         |
|-----------------------|-------------------------|
| <kbd>leader-a</kbd>	| add visual selection    |
| <kbd>leader-s</kbd>	| subtract visual selection |
| <kbd>leader-r</kbd>	| reduce to visual selection |
| <kbd>leader-c</kbd>	| create cursors column   |

When adding regions, depending on the type of visual selection, different types
of regions are created:

|                   |                         |
|-------------------|-------------------------|
| <kbd>v</kbd>		| single region, can be multiline    |
| <kbd>V</kbd>		| one region x line, not multiline |
| <kbd>C-v</kbd>	| one region x line, starts [block mode](https://github.com/mg979/vim-visual-multi/wiki/4.-Motions-and-Modes#block-mode) |

![Imgur](https://i.imgur.com/Ub5lLeW.gif)

----------------------------------------

### Create cursors

You can create a cursor column from a visual selection, with <kbd>leader-c</kbd>

If visual mode is `v`, starting column will be conserved. If it's `V`, cursors will be
created at column 1.

![Imgur](https://i.imgur.com/XgN93Aw.gif)

----------------------------------------

### Find operator, find by regex

You can press <kbd>leader-f</kbd> to find the current patterns/last search in the
visual selection.

With <kbd>leader-/</kbd>, you can start a regex search that will select all matches
inside the visual selection.

In both cases, if using `visual-block`, only the matches inside the block will
be accepted:

![Imgur](https://i.imgur.com/W4IukxI.gif)

