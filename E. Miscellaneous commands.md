
### Manipulate search patterns

![Imgur](https://i.imgur.com/JqePJGv.gif)

If you start VM adding cursors, or with Shift-arrows, search patterns won't be added automatically. If you are in extend mode, simply pressing <kbd>[</kbd> or <kbd>]</kbd> (find next/previous) will add the selected text (even a single character) to the search patterns. This won't happen in cursor mode, and pressing <kbd>[</kbd> or <kbd>]</kbd> in this case will let you cycle through cursors (you can then press <kbd>q</kbd> or <kbd>Q</kbd> to remove them).

There is a set of mappings that starts with '\s', that let you manipulate patterns.

|     |              | |
|-----|--------------|-|
| <kbd>\sc</kbd> | *Change last*          | for example, you selected a word and it is added as search pattern. You then decide you don't want the full word, but rather a part of it, or you want to extend the pattern with some more text that comes after or before it. Extend the selection with S-arrows or a motion, then press <kbd>\sc</kbd> to change the last search pattern. If you press <kbd>\sc</kbd> and patterns don't match at all, a new pattern will be added. |
| <kbd>\sC</kbd> | *Change all*           | it will attempt to change all similar patterns, not only the last one. If a match isn't found, nothing is added. |
| <kbd>\sa</kbd> | *Add*                  | it will add the selected region's text as a pattern, even if similar patterns already exist. |
| <kbd>\sr</kbd> | *Remove*               | will ask for the index of the pattern to remove |
| <kbd>\sR</kbd> | *Remove also regions*  | as above, but will also remove all regions that are associated with that pattern |

Instead of <kbd>\sc</kbd> you can also use <kbd>M-s</kbd>.

-----------------------------------

### Utility commands

|                      |                            |
|----------------------|----------------------------|
| <kbd>C-x</kbd><kbd>t</kbd>    |  regions info (text, positions, ...)              |
| <kbd>C-x</kbd><kbd>"</kbd>    |  VM registers              |
