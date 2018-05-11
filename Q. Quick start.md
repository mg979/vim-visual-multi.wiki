#### Adding cursors vertically

![Imgur](https://i.imgur.com/dknsjfb.gif)

You can use keys <kbd>M-j</kbd> / <kbd>M-k</kbd> or <kbd>M-C-Down</kbd> / <kbd>M-C-Up</kbd>, then use motions to move cursors / extend selections. Adding cursors vertically will skip shorter lines. Note that you can add cursors on empty lines when starting at column 1, but the highlight won't be showed in this case (it's a vim limitation as far as I know). You can use arrow keys in insert mode to move all cursors.

----------------------------------------

![Imgur](https://i.imgur.com/0GlJKji.gif)

Here I'm adding cursors, then use `x` to delete a character, `k` to move up all cursors, `J` to join lines. If you started from the beginning of the line, you would have typed f\ to reposition cursors on the backslash.

----------------------------------------

#### C-d selects word under cursor

![Imgur](https://i.imgur.com/RUxlgYo.gif)

Here I use S-Right to select part of a word, then C-d to find next occurrences of that pattern, C-s to skip them, `Q` to remove a region. You can also use `]` and `q`, instead of C-d/C-s.

C-d is not the only way to select a word under cursor, there are [others](https://github.com/mg979/vim-visual-multi/wiki/3.-Regions-and-patterns). C-d will select a word with word boundaries, unless pressed on an existing selection as in the case shown in the picture.

After you selected something, you can press:

* `C-w`: toggles whole word search
* `C-c`: cycle case setting (case sensitive -> ignorecase -> smartcase)

Starting case setting is your default one.
