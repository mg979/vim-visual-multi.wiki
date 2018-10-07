### Search patterns

![Imgur](https://i.imgur.com/JqePJGv.gif)

If you start VM adding cursors, or with Shift-arrows, search patterns won't be
added automatically. If you are in extend mode, simply pressing <kbd>[</kbd> or
<kbd>]</kbd> (find next/previous) will add the selected text (even a single
character) to the search patterns. This won't happen in cursor mode, and
pressing <kbd>[</kbd> or <kbd>]</kbd> in this case will let you cycle through
cursors (you can then press <kbd>q</kbd> or <kbd>Q</kbd> to remove them).

Pressing <kbd>\<leader>s</kbd> will call a menu, with commands that let you
manipulate patterns. You can also use <kbd>\<leader>r</kbd> for *Rewrite Last
Search*.

![Imgur](https://i.imgur.com/qfibFPz.png)

|              | |
|--------------|-|
| *Rewrite Last Search*          | for example, you selected a word and it is added as search pattern. You then decide you don't want the full word, but rather a part of it, or you want to extend the pattern with some more text that comes after or before it. Extend the selection with S-arrows or a motion, then press <kbd>\<leader>r</kbd> to change the last search pattern. If you press <kbd>\<leader>r</kbd> and patterns don't match at all, a new pattern will be added. |
| *Rewrite All Search*		  | it will attempt to change all similar patterns, not only the last one. If a match isn't found, nothing is added. |
| *Read From Search*		  | it will the current slash register to the search patterns. Best used if performing a normal search while VM is active.|
| *Add To Search*		  | it will add the selected region's text as a pattern, even if similar patterns already exist. |
| *Remove Search*		  | will ask for the index of the pattern to remove |
| *Remove Search Regions*  | as above, but will also remove all regions that are associated with that pattern |


