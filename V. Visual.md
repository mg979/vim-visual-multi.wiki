
### Add, subtract regions
You can create regions from visual selections, and subtract visual selections from current regions (clearing them).

|                       |  no meta              |                         |
|-----------------------|-----------------------|-------------------------|
| <kbd>M-a</kbd>	| <kbd>C-a</kbd>	| add visual selection    |
| <kbd>M-s</kbd>	| <kbd>C-s</kbd>	| remove visual selection |

When adding regions, depending on the type of visual selection, different types of regions are created:

|                       |                         |
|-----------------------|-------------------------|
| <kbd>v</kbd>		| single region, can be multiline    |
| <kbd>V</kbd>		| one region x line, not multiline |
| <kbd>C-v</kbd>	| one region x line, starts [block mode](https://github.com/mg979/vim-visual-multi/wiki/8.-Block-Mode) |

![Imgur](https://i.imgur.com/Ub5lLeW.gif)

----------------------------------------

### Create cursors

You can create a cursor column from a visual selection, with <kbd>C-c</kbd>

![Imgur](https://i.imgur.com/XgN93Aw.gif)

----------------------------------------

### Find operator, find by regex

You can press <kbd>C-f</kbd> to find the current patterns/last search in the visual selection.

With <kbd>g/</kbd>, you can start a regex search that will select all matches inside the visual selection.

In both cases, if using `visual-block`, only the matches inside the block will be accepted:

![Imgur](https://i.imgur.com/W4IukxI.gif)

