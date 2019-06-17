
<!-- vim-markdown-toc GFM -->

* [VM defaults](#vm-defaults)
* [Matches highlight](#matches-highlight)
* [Selecting a theme](#selecting-a-theme)
* [Link highlight to existing groups](#link-highlight-to-existing-groups)
* [Define new highlight groups](#define-new-highlight-groups)

<!-- vim-markdown-toc -->

### VM defaults

By default, VM uses the following highlight groups:

    VM_Selection_hl       Visual
    VM_Mono_Cursor_hl     DiffChange
    VM_Ins_Mode_hl        Pmenu
    VM_Normal_Cursor_hl   ToolbarLine

You can either leave it like that, or:

* select a theme
* link existing highlight groups
* define your own highlight groups

You can load a theme by default by defining:

    let g:VM_theme = 'your_chosen_theme'

If you want to change theme, run:

    :VMTheme

And use the wildmenu to select one. Running the command with no argument resets
the theme to the default. Not your defined default, the one defined by the
variables at the top of this page.

----------------------------------------

### Matches highlight

![Imgur](https://i.imgur.com/WAPzlbG.png)

VM uses the search register (`/`) to find matches. While VM is active,
`hlsearch` is turned on, and it shows the current VM patterns, but the
highlight of these not-yet selected patterns is the regular `Search` highlight.

To have a fancier highlight system, set:

    let g:VM_highlight_matches = 'value'

Where 'value' is either:
* `underline`
* `red`
* a full highlight command (read `help :hi`), e.g.:
    ```
    let g:VM_highlight_matches = 'hi Search ctermfg=228 cterm=underline'
    let g:VM_highlight_matches = 'hi! link Search PmenuSel'
    ```
* an empty string if you want the normal `Search` highlight

Default is `underline`

----------------------------------------

### Selecting a theme

There are some themes ready for use, these are samples:

* codedark
    * ![Imgur](https://i.imgur.com/soFkePz.gif)
* iceblue
    * ![Imgur](https://i.imgur.com/Bgvs8eh.gif)
* pray (purple-gray, with seoul)
    * ![Imgur](https://i.imgur.com/Es8AeAJ.gif) 
* pray (with space-vim-dark)
    * ![Imgur](https://i.imgur.com/dqnShZ2.gif)
* spacegray
    * ![Imgur](https://i.imgur.com/aZYiQTZ.gif) 
* ocean
    * ![Imgur](https://i.imgur.com/TNpH7RI.gif)
* nord
    * ![Imgur](https://i.imgur.com/fDVDdce.gif) 
* neon
    * ![Imgur](https://i.imgur.com/kJ0bjGI.gif) 

There are also some for light color schemes, but they could be better.

----------------------------------------

### Link highlight to existing groups

If you always use the same color scheme, and the current highlight doesn't look
good, you can change it by setting in your vimrc:

    let g:VM_Selection_hl     = 'Visual'
    let g:VM_Mono_Cursor_hl   = 'DiffChange'
    let g:VM_Ins_Mode_hl      = 'Pmenu'
    let g:VM_Normal_Cursor_hl = 'ToolbarLine'

Change the linked groups to colors you like (run `:hi` and find good highlight
groups for the different types)

----------------------------------------

### Define new highlight groups

Create some new highlight groups and assign them to the global variables that
control highlighting:

    hi VM_Mono   guibg=#DF8C8C guifg=#333233
    hi VM_Cursor guifg=#2d2d2d guibg=#658595 ctermbg=245 ctermfg=250
    hi VM_Extend guibg=#3A7CB2 guifg=#333233
    hi link VM_Insert Visual

Remember to assign the new highlight groups:

    let g:VM_Selection_hl     = 'VM_Extend'
    let g:VM_Mono_Cursor_hl   = 'VM_Mono'
    let g:VM_Ins_Mode_hl      = 'VM_Insert'
    let g:VM_Normal_Cursor_hl = 'VM_Cursor'

