<!-- vim-markdown-toc GFM -->

* [Arrow keys](#arrow-keys)
* [Special keys](#special-keys)

<!-- vim-markdown-toc -->

You can use <kbd>C-r</kbd>, but it won't use VM special registries right now, while
<kbd>C-v</kbd> will use the VM yanked content, if present.

Autocomplete should work without problems. Snippets are a different matter, and they
don't seem to work (tried with Ultisnips).

Please consider that the plugin is not perfect (especially empty lines can occasionally
cause some trouble).

### Arrow keys

_*Arrow keys*_ can be used to move, but only in the same line. If you need to move up or
down, exit insert mode and use <kbd>j</kbd>/<kbd>k</kbd>.

|                      |                            |
|----------------------|----------------------------|
| <kbd>Left</kbd>      |  one char left             |
| <kbd>Right</kbd>     |  one char right            |
| <kbd>Up</kbd>        |  one line up               |
| <kbd>Down</kbd>      |  one line down             |
| <kbd>C-Right</kbd>   |  same as normal `w`        |
| <kbd>C-Left</kbd>    |  same as normal `b`        |
| <kbd>C-S-Right</kbd> |  same as normal `W`        |
| <kbd>C-S-Left</kbd>  |  same as normal `B`        |
| <kbd>C-Down</kbd>    |  same as normal `e`        |
| <kbd>C-Up</kbd>      |  same as normal `ge`       |
| <kbd>C-S-Down</kbd>  |  same as normal `E`        |
| <kbd>C-S-Up</kbd>    |  same as normal `gE`       |

----------------------------------------

### Special keys

In insert mode you can use the following special keys:

|                      |                            |
|----------------------|----------------------------|
| <kbd>BS</kbd>        |  backspace                 |
| <kbd>C-d</kbd>       |  same as <kbd>Del</kbd>    |
| <kbd>C-a</kbd>       |  go to indent level (`^`)  |
| <kbd>C-e</kbd>       |  go to end of line (`$`)   |
| <kbd>C-w</kbd>       |  works for all cursors     |
| <kbd>C-v</kbd>       |  paste VM registry content |

----------------------------------------

