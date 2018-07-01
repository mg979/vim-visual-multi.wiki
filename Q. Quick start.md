<!-- vim-markdown-toc GFM -->

* [Adding cursors vertically](#adding-cursors-vertically)
* [C-n (or C-d) selects word under cursor](#c-n-or-c-d-selects-word-under-cursor)
* [Find operator](#find-operator)
* [Using the mouse](#using-the-mouse)
* [Working with visual selections](#working-with-visual-selections)

<!-- vim-markdown-toc -->

### Adding cursors vertically

![Imgur](https://i.imgur.com/dknsjfb.gif)

You can use keys <kbd>M-j</kbd> / <kbd>M-k</kbd> (for cursor mode) or <kbd>M-C-Down</kbd> / <kbd>M-C-Up</kbd> (extend mode), then use motions to move cursors / extend selections. Adding cursors vertically will skip shorter lines. Note that you can add cursors on empty lines when starting at column 1, but the highlight won't be showed in this case (it's a vim limitation as far as I know). You can use arrow keys in insert mode to move all cursors.

----------------------------------------

![Imgur](https://i.imgur.com/0GlJKji.gif)

Here I'm adding cursors, then use `x` to delete a character, `k` to move up all cursors, `J` to join lines. If you started from the beginning of the line, you would have typed f\ to reposition cursors on the backslash.

----------------------------------------

### C-n (or C-d) selects word under cursor

![Imgur](https://i.imgur.com/RUxlgYo.gif)

`C-n` is the default mapping, `C-d` is used if `g:VM_sublime_mappings` is true.

Here I use S-Right to select part of a word, then C-d to find next occurrences of that pattern, C-s to skip them, `Q` to remove a region. You can also use `]` and `q`, instead of C-d/C-s.

C-d is not the only way to select a word under cursor, there are [others](https://github.com/mg979/vim-visual-multi/wiki/3.-Regions-and-patterns). C-d will select a word with word boundaries, unless pressed on an existing selection as in the case shown in the picture.

C-d can also be used in cursor mode, and it will expand all words under all cursors (as by using the [select operator](https://github.com/mg979/vim-visual-multi/wiki/6.-Find,-Select-Operators#select-operator) by typing `siw`).

After you selected something, you can press:

* `C-w`: toggles whole word search
* `C-c`: cycle case setting (case sensitive -> ignorecase -> smartcase)

Starting case setting is your default one.

You can also use these mappings, after VM has started:

|                      |Action                |Equivalent           |
|----------------------|----------------------|---------------------|
| <kbd>]</kbd>         | find next            |`C-d`                |
| <kbd>[</kbd>	       | find previous	      |			    |
| <kbd>}</kbd>	       | goto next	      |			    |
| <kbd>{</kbd>	       | goto previous	      |			    |
| <kbd>\<C-f></kbd>    | seek next	      |			    |
| <kbd>\<C-b></kbd>    | seek previous	      |			    |
| <kbd>q</kbd>	       | skip and go to next  |`C-s` 		    |
| <kbd>Q</kbd>	       | remove region	      |             	    |

----------------------------------------

### [Find operator](https://github.com/mg979/vim-visual-multi/wiki/6.-Find,-Select-Operators#find-operator)

![Imgur](https://i.imgur.com/DN6xP9x.gif)

Here I use `C-d` to select a word, then `8mj` to select all occurrences in the 8 lines below. VM must be started, `m` is the operator.  
It works with motions/text objects, for example `mip`, selects all occurrences inside a paragraph, `mas` around a sentence, etc.

----------------------------------------

### Using the mouse

You can enable some basic mouse mappings by setting:

    let g:VM_mouse_mappings = 1

Or by adding them directly:

    nmap   <C-LeftMouse>         <LeftMouse>g<Space>
    nmap   <C-RightMouse>        <LeftMouse><C-d>
    nmap   <M-C-RightMouse>      <Plug>(VM-Mouse-Column)

The first one will create a cursor at the clicked position.  
The second one will select the clicked word.  
The last one will create a column of cursors, keeping the initial vertical column, until the clicked line.

![Imgur](https://i.imgur.com/jMnidfc.gif)

Even for mouse-haters, using the mouse can be useful in certain cases (eg. quick [transpositions](https://github.com/mg979/vim-visual-multi/wiki/C.-Special-commands#text-transposition)).

----------------------------------------

### Working with visual selections

You can create regions from visual selections, and subtract visual selections from current regions (clearing them).

You can also create a cursor column from a visual selection.

|                       |                         |
|-----------------------|-------------------------|
| <kbd>M-a</kbd>	| add visual selection    |
| <kbd>M-s</kbd>	| remove visual selection |
| <kbd>C-c</kbd>	| create cursors column   |

When adding regions, depending on the type of visual selection, different types of regions are created:

|                       |                         |
|-----------------------|-------------------------|
| <kbd>v</kbd>		| single region, can be multiline    |
| <kbd>V</kbd>		| one region x line, not multiline |
| <kbd>C-v</kbd>	| one region x line, starts [block mode](https://github.com/mg979/vim-visual-multi/wiki/8.-Block-Mode) |

![Imgur](https://i.imgur.com/Ub5lLeW.gif)

![Imgur](https://i.imgur.com/XgN93Aw.gif)

