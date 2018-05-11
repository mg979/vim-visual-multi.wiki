In insert mode ypu can use the following special keys:

|                      |                            |
|----------------------|----------------------------|
| <kbd>arrows</kbd>    |  move cursors              |
| <kbd>C-hjkl</kbd>    |  ,, ,,                     |
| <kbd>BS</kbd>        |  backspace                 |
| <kbd>C-d</kbd>       |  same as <kbd>Del</kbd>    |
| <kbd>C-a</kbd>       |  go to indent level        |
| <kbd>C-e</kbd>       |  go to end of line         |
| <kbd>C-w</kbd>       |  delete a word             |
| <kbd>C-v</kbd>       |  paste VM registry content |

----------------------------------------

You can use <kbd>C-r</kbd>, but it won't use VM special registries right now, while <kbd>C-v</kbd> will use the VM yanked content, if present.

Commands that simply insert some text (snippets and the like) should work, as does autocomplete. Please consider that the plugin is not perfect (especially backspace/empty lines can occasionally cause some trouble).
