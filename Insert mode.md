<!-- vim-markdown-toc GFM -->

* [Arrow keys](#arrow-keys)
* [Special keys](#special-keys)

<!-- vim-markdown-toc -->

You can use <kbd>C-r</kbd>, but it will use regular vim registers, while
<kbd>C-v</kbd> will use the VM yanked content, if present.

Autocomplete and abbreviations should work without problems, snippets will not.


### Arrow keys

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
| <kbd>C-d</kbd>       |  same as <kbd>Del</kbd>    |
| <kbd>C-a</kbd>       |  go to indent level (`^`)  |
| <kbd>C-e</kbd>       |  go to end of line (`$`)   |
| <kbd>C-w</kbd>       |  works for all cursors     |
| <kbd>C-v</kbd>       |  paste VM registry content |

Of special note:

* `Tab` will insert a literal tab character if `noexpandtab` is set, but won't
    convert previous space characters in the same line, as vim does.

* `C-v` will paste the unnamed VM register, if not empty: this means that you
    can yank a set of regions, then paste them in insert mode with `C-v`.

* `C-q` is not remapped so you can use it to insert special characters

* `C-r` will paste regurlar vim registers, not VM registers.

* `C-w` will stop (by default) at the beginning of the same line. To allow it
    to keep deleting in previous lines, set:

        let g:VM_icw_keeps_line = 0

----------------------------------------

