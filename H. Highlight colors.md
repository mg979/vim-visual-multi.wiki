
#### Link highlight to existing groups

If you always use the same color scheme, and the current highlight doesn't look good, you can change it by setting in your vimrc:

    let g:VM_Selection_hl     = 'Visual'
    let g:VM_Mono_Cursor_hl   = 'DiffChange'
    let g:VM_Ins_Mode_hl      = 'Pmenu'
    let g:VM_Normal_Cursor_hl = 'DiffAdd'

Change the linked groups to colors you like (run `:hi` and find good highlight groups for the different types)

----------------------------------------

#### Define new highlight groups

If you alternate between color schemes, chances are that the same highlight groups will not look good well on all of them. You can set a constant highlight that will be the same in all schemes (change colors if you don't like them):

    hi VM_Mono   guibg=#DF8C8C guifg=#333233
    hi VM_Cursor guifg=#2d2d2d guibg=#658595 ctermbg=245 ctermfg=250
    hi VM_Extend guibg=#3A7CB2 guifg=#333233
    hi link VM_Insert Visual
    let g:VM_Selection_hl     = 'VM_Extend'
    let g:VM_Mono_Cursor_hl   = 'VM_Mono'
    let g:VM_Ins_Mode_hl      = 'VM_Insert'
    let g:VM_Normal_Cursor_hl = 'VM_Cursor'

Here are some presets for some color schemes:

* nova

    ![Imgur](https://i.imgur.com/BzXuzHa.gif)

        hi link VM_Mono   DiffChange
        hi link VM_Cursor DiffAdd
        hi link VM_Extend Visual
        hi link VM_Insert Pmenu

* seoul256

    ![Imgur](https://i.imgur.com/nwYv4F4.gif)

        hi link VM_Mono WildMenu
        hi link VM_Cursor Visual
        hi VM_Extend guibg=#6A7D89 guifg=#333233
        hi link VM_Insert Visual

* neodark

    ![Imgur](https://i.imgur.com/6wMlKKh.gif)

        hi VM_Mono   guibg=#DF8C8C guifg=#333233
        hi VM_Cursor guifg=#2d2d2d guibg=#658595 ctermbg=245 ctermfg=250
        hi VM_Extend guibg=#3A7CB2 guifg=#333233
        hi link VM_Insert Visual

* onedark

    ![Imgur](https://i.imgur.com/Iwej3WA.gif)

        hi link VM_Mono   DiffDelete
        hi VM_Cursor guibg=#3A7CB2 guifg=#333233
        hi link VM_Extend PMenuSel
        hi link VM_Insert Pmenu

* [visual_studio_dark](https://github.com/mg979/vim-visual-studio-dark)

    ![Imgur](https://i.imgur.com/BGPMrEe.gif)

        hi link VM_Mono   DiffChange
        hi VM_Cursor guibg=#3A7CB2 guifg=#333233
        hi link VM_Extend Visual
        hi link VM_Insert Pmenu

* zenburn

    ![Imgur](https://i.imgur.com/cFJxyx7.gif)

        hi VM_Mono   guibg=#DF8C8C guifg=#333233
        hi link VM_Cursor PMenuThumb
        hi VM_Extend guibg=#6A7D89 guifg=#333233
        hi link VM_Insert Visual

Remember to assign the new highlight groups:

    let g:VM_Selection_hl     = 'VM_Extend'
    let g:VM_Mono_Cursor_hl   = 'VM_Mono'
    let g:VM_Ins_Mode_hl      = 'VM_Insert'
    let g:VM_Normal_Cursor_hl = 'VM_Cursor'

----------------------------------------

#### Change the color schemes

Edit the schemes files and add the VM_* highlight groups, so that each scheme will have its highlight

----------------------------------------

#### Use an external plughin

I use [this plugin](https://github.com/mg979/vim-colortweaks) to change the highlight groups when I switch schemes. I then add this to the vimrc:

```vim
fun! ColorTweaks_all()
    hi clear VM_Mono
    hi clear VM_Cursor
    hi clear VM_Extend
    hi clear VM_Insert
    let g:VM_Selection_hl     = 'Visual'
    let g:VM_Mono_Cursor_hl   = 'DiffChange'
    let g:VM_Ins_Mode_hl      = 'Pmenu'
    let g:VM_Normal_Cursor_hl = 'DiffAdd'
endfun

fun! s:VM_hi()
    let g:VM_Selection_hl     = 'VM_Extend'
    let g:VM_Mono_Cursor_hl   = 'VM_Mono'
    let g:VM_Ins_Mode_hl      = 'VM_Insert'
    let g:VM_Normal_Cursor_hl = 'VM_Cursor'
endfun

fun! ColorTweaks_nova()
    hi link VM_Mono   DiffChange
    hi link VM_Cursor DiffAdd
    hi link VM_Extend Visual
    hi link VM_Insert Pmenu
    call s:VM_hi()
endfun

fun! ColorTweaks_zenburn()
    hi VM_Mono   guibg=#DF8C8C guifg=#333233
    hi link VM_Cursor PMenuThumb
    hi VM_Extend guibg=#6A7D89 guifg=#333233
    hi link VM_Insert Visual
    call s:VM_hi()
endfun

fun! ColorTweaks_seoul256()
    hi link VM_Mono WildMenu
    hi link VM_Cursor Visual
    hi VM_Extend guibg=#6A7D89 guifg=#333233
    hi link VM_Insert Visual
    call s:VM_hi()
endfun

fun! ColorTweaks_visual_studio_dark()
    hi link VM_Mono   DiffChange
    hi VM_Cursor guibg=#3A7CB2 guifg=#333233
    hi link VM_Extend Visual
    hi link VM_Insert Pmenu
    call s:VM_hi()
endfun

fun! ColorTweaks_onedark()
    hi link VM_Mono   DiffDelete
    hi VM_Cursor guibg=#3A7CB2 guifg=#333233
    hi link VM_Extend PMenuSel
    hi link VM_Insert Pmenu
    call s:VM_hi()
endfun

fun! ColorTweaks_neodark()
    hi clear Search
    hi link Search StatusLine
    hi VM_Mono   guibg=#DF8C8C guifg=#333233
    hi VM_Cursor guifg=#2d2d2d guibg=#658595 ctermbg=245 ctermfg=250
    hi VM_Extend guibg=#3A7CB2 guifg=#333233
    hi link VM_Insert Visual
    call s:VM_hi()
endfun
```
