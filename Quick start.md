<!-- vim-markdown-toc GFM -->

* [Adding cursors vertically](#adding-cursors-vertically)
* [C-n selects word under cursor](#c-n-selects-word-under-cursor)
* [Find operator](#find-operator)
* [Using the mouse](#using-the-mouse)
* [Working with visual selections](#working-with-visual-selections)

<!-- vim-markdown-toc -->

### Adding cursors vertically

![Imgur](https://i.imgur.com/dknsjfb.gif)

You can use keys <kbd>C-Down</kbd> / <kbd>C-Up</kbd> to add cursors vertically,
then use motions to move cursors. Pressing `tab` will switch to extend mode.
Adding cursors vertically will skip shorter lines.  Note that you can add
cursors on empty lines when starting at column 1, but the highlight won't be
showed in this case (it's a vim limitation as far as I know). You can use arrow
keys in insert mode to move all cursors.

To make things easier, since `hjkl` move all cursors, you can still use arrows
and ctrl-arrows to move around, without moving the cursors as well.

----------------------------------------

![Imgur](https://i.imgur.com/0GlJKji.gif)

Here I'm adding cursors, then use `x` to delete a character, `k` to move up all
cursors, `J` to join lines. If you started from the beginning of the line, you
would have typed f\ to reposition cursors on the backslash.

----------------------------------------

### C-n selects word under cursor

![Imgur](https://i.imgur.com/RUxlgYo.gif)

Here I use S-Right to select part of a word, then C-n to find next occurrences
of that pattern, C-s to skip them, `Q` to remove a region. You can also use `]`
and `q`, instead of C-n/C-s.

*Warning*: `Shift-Arrows` mappings are not enabled by default.

C-n will select a word with word boundaries, unless pressed on an existing
selection as in the case shown in the picture. Also note that if you move to a
different word with arrow keys and press C-n again, a new pattern will be
added, and all of them will be selected.

C-n can also be used in cursor mode, and it will expand all words under all
cursors (as by using the
[select operator](https://github.com/mg979/vim-visual-multi/wiki/5.-Operators#select-operator)
by typing `siw`).

After you selected something, you can press:

* `C-w`: toggles whole word search
* `C-c`: cycle case setting (case sensitive -> ignorecase -> smartcase)

Starting case setting is your default one.

You can also use these mappings, after VM has started:

|                      |Action                |Equivalent           |
|----------------------|----------------------|---------------------|
| <kbd>]</kbd>         | find next            |`C-n`                |
| <kbd>[</kbd>	       | find previous	      |			    |
| <kbd>}</kbd>	       | goto next	      |			    |
| <kbd>{</kbd>	       | goto previous	      |			    |
| <kbd>q</kbd>	       | skip and go to next  |`C-s` 		    |
| <kbd>Q</kbd>	       | remove region	      |             	    |
| <kbd>\<C-f></kbd>    | fast forward	      |			    |
| <kbd>\<C-b></kbd>    | fast backward	      |			    |

----------------------------------------

### [Find operator](https://github.com/mg979/vim-visual-multi/wiki/Operators#find-operator)

![Imgur](https://i.imgur.com/DN6xP9x.gif)

Here I use `C-n` to select a word, then `8mj` to select all occurrences in the
8 lines below. VM must be started, `m` is the operator.  It works with
motions/text objects, for example `mip`, selects all occurrences inside a
paragraph, `mas` around a sentence, etc.

----------------------------------------

### Using the mouse

You can enable some basic mouse mappings by setting:

    let g:VM_mouse_mappings = 1

Or by adding them directly:

    nmap   <C-LeftMouse>         <LeftMouse>g<Space>
    nmap   <C-RightMouse>        <LeftMouse><C-n>
    nmap   <M-C-RightMouse>      <Plug>(VM-Mouse-Column)

The first one will create a cursor at the clicked position.  The second one
will select the clicked word.  
The last one will create a column of cursors, keeping the initial vertical
column, until the clicked line.

![Imgur](https://i.imgur.com/jMnidfc.gif)

Even for mouse-haters, using the mouse can be useful in certain cases (eg.
quick
[transpositions](https://github.com/mg979/vim-visual-multi/wiki/Special-commands#text-transposition)).

----------------------------------------

### [Working with visual selections](https://github.com/mg979/vim-visual-multi/wiki/Visual)

