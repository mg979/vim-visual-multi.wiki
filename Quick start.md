<!-- vim-markdown-toc GFM -->

* [Adding cursors vertically](#adding-cursors-vertically)
* [Select word or subword under cursor](#select-word-or-subword-under-cursor)
* [Statusline](#statusline)
* [Cursor mode vs Extend mode](#cursor-mode-vs-extend-mode)
* [Find operator](#find-operator)
* [Undo/Redo](#undoredo)
* [Using the mouse](#using-the-mouse)
* [Working with visual selections](#working-with-visual-selections)

<!-- vim-markdown-toc -->

----------------------------------------

**Pay attention**: in this page as in others, <kbd>leader-</kbd> is your `g:VM_leader`
(default `\\`).

----------------------------------------

### Adding cursors vertically

![Imgur](https://i.imgur.com/dknsjfb.gif)

You can use keys <kbd>C-Down</kbd> / <kbd>C-Up</kbd> to add cursors vertically,
then use motions to move cursors. Pressing <kbd>Tab</kbd> will switch to extend mode.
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

### Select word or subword under cursor

The basic mapping is <kbd>C-n</kbd>, it works from normal mode (selecting a whole word)
or visual mode (selecting a subword, without word boundaries).

With <kbd>Shift-Arrows</kbd> you can start selecting left or right, without
adding a pattern, then use <kbd>]</kbd> or <kbd>C-n</kbd> to find next.

You cam replace <kbd>C-n</kbd> with <kbd>C-d</kbd>, if you feel more
confortable wtih it.

```vim
let g:VM_maps = {}
let g:VM_maps['Find Under']         = '<C-d>'           " replace C-n
let g:VM_maps['Find Subword Under'] = '<C-d>'           " replace visual C-n
```

![Imgur](https://i.imgur.com/RUxlgYo.gif)

Here I use <kbd>S-Right</kbd> to select part of a word, then <kbd>C-n</kbd> to
find next occurrences of that pattern, <kbd>C-s</kbd> to skip them,
<kbd>Q</kbd> to remove a region. You can also use <kbd>]</kbd> and
<kbd>q</kbd>, instead of <kbd>C-n</kbd>/<kbd>C-s</kbd>.

<kbd>C-n</kbd> will select a word with word boundaries, unless pressed on an
existing selection as in the case shown in the picture. Also note that if you
move to a different word with arrow keys and press <kbd>C-n</kbd> again, a new
pattern will be added, and all of them will be selected.

<kbd>C-n</kbd> can also be used in cursor mode, and it will expand all words
under all cursors (as by using the [select operator](https://github.com/mg979/vim-visual-multi/wiki/5.-Operators#select-operator) by typing `siw`).

After you selected something, you can press:

* <kbd>leader-w</kbd>: toggles whole word search
* <kbd>leader-c</kbd>: cycle case setting (case sensitive -> ignorecase -> smartcase)

Starting case setting is your default one.

You can also use these mappings, after VM has started:

|                   |Action                |Equivalent      |
|-------------------|----------------------|----------------|
| <kbd>]</kbd>      | find next            |<kbd>C-n</kbd>  |
| <kbd>[</kbd>      | find previous        |                |
| <kbd>}</kbd>      | goto next            |                |
| <kbd>{</kbd>      | goto previous        |                |
| <kbd>q</kbd>      | skip and go to next  |<kbd>C-s</kbd>  |
| <kbd>Q</kbd>      | remove region        |                |
| <kbd>C-f</kbd>    | fast forward         |                |
| <kbd>C-b</kbd>    | fast backward        |                |

----------------------------------------

### Statusline

The statusline shows the number of regions/selections, and the current index.
On the right corner, you see 4 letters with the following meaning:

* M+ / m- : mappings
* V+ / v- : multiline
* B+ / b- : block mode
* S+ / s- : single region mode

In between you can read the current patterns.

----------------------------------------

### [Cursor mode vs Extend mode](https://github.com/mg979/vim-visual-multi/wiki/1.-Cursor-mode-vs-Extend-mode)  

This page explains the difference between the two main modes in VM: cursors (as
when creating cursors vertically) and selections (as when selecting words with
<kbd>C-n</kbd>).

----------------------------------------

### [Find operator](https://github.com/mg979/vim-visual-multi/wiki/Operators#find-operator)

![Imgur](https://i.imgur.com/DN6xP9x.gif)

Here I use `C-n` to select a word, then `8mj` to select all occurrences in the
8 lines below. VM must be started, <kbd>m</kbd> is the operator.  It works with
motions/text objects, for example `mip`, selects all occurrences inside a
paragraph, `mas` around a sentence, etc.

----------------------------------------

### Undo/Redo

This feature is not yet enabled by default: with it you can undo/redo changes
made in VM, and the regions will be restored as well. You have to map the
commands to make it work. See [Mappings](https://github.com/mg979/vim-visual-multi/wiki/Mappings#undo-and-redo).

![Imgur](https://i.imgur.com/ZBWrTn4.gif)

----------------------------------------

### Using the mouse

You can enable some basic mouse mappings by setting:

    let g:VM_mouse_mappings = 1

Or by adding them directly:

    nmap   <C-LeftMouse>         <Plug>(VM-Mouse-Cursor)
    nmap   <C-RightMouse>        <Plug>(VM-Mouse-Word)  
    nmap   <M-C-RightMouse>      <Plug>(VM-Mouse-Column)

The first one will create a cursor at the clicked position.  
The second one will select the clicked word.  
The last one will create a column of cursors, keeping the initial vertical
column, up to the clicked line.

![Imgur](https://i.imgur.com/jMnidfc.gif)

Using the mouse can be useful in certain cases (eg. quick
[transpositions](https://github.com/mg979/vim-visual-multi/wiki/Special-commands#text-transposition)).

----------------------------------------

### [Working with visual selections](https://github.com/mg979/vim-visual-multi/wiki/Visual)

This page explains how to create cursors or selections from visual mode.
