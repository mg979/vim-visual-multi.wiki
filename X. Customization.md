
<!-- vim-markdown-toc GFM -->

* [Case setting](#case-setting)
* [Region reselection](#region-reselection)
* [Automatic reindentation](#automatic-reindentation)
* [Highlight groups](#highlight-groups)
* ['s' mappings](#s-mappings)
* [Command aliases](#command-aliases)
* [Command commands](#command-commands)
* [Functions that run before macros/commands](#functions-that-run-before-macroscommands)

<!-- vim-markdown-toc -->

----------------------------------------

#### Case setting

You can set the variable `g:VM_case_setting` to start VM with the preferred one. Your normal setting will be restored when VM exits.

Possible values are `smart`, `ignore`, `sensitive`. By default, VM uses your current setting.

----------------------------------------

#### Region reselection

Normally the last selected region is reselected after exiting insert mode, or performing an operation. If you prefer the first region to be reselected:

    let g:VM_reselect_first_always = 1 		"always, for all commands
    let g:VM_reselect_first_insert = 1 		"only after insert mode

Remember that you can navigate cursors/regions with keys `{`, `}`.

------------

#### Automatic reindentation

Stopping reindentation is necessary because vim does it by itself and will break the cursors, if you type something that matches `indentkeys`.

Autoindentation is temporarily disabled in insert mode, but edited lines can be automatically reindented when exiting insert mode. This should be avoided for specific filetypes or special buffers, though. By default, autoreindentation is disabled, and you must reindent the lines by yourself. You can enable it globally or for single filetypes, or configure exclusions:

|Setting|Default|Notes|
|----------------------|----------------------|----------------------|
|g:VM_reindent_all_filetypes|0|always reindent, except filetypes in g:VM_no_reindent_filetype|
|g:VM_reindent_filetype     |[]|always reindent these filetypes, even if setting above is 0|
|g:VM_no_reindent_filetype  |['text', 'markdown']|never reindent these filetypes|

----------------------------------------

#### [Highlight groups](https://github.com/mg979/vim-visual-multi/wiki/H.-Highlight-colors)

If highlight doesn't work well on your current scheme, you can change  the groups used for highlighting.

----------------------------------------

#### 's' mappings

    let g:VM_s_mappings = 1

By setting this, you can enable mappings that start with `s`, to start VM with:

    (iw = inside word, aw = around word, ww = whole word)

|     |Normal        |Visual  		     |
|-----|--------------|-----------------------|
| <kbd>s]</kbd>  | iw, not ww   | subword, not ww       |
| <kbd>s[</kbd>  | aw, not ww   | subword, ww           |
| <kbd>s}</kbd>  | iw, ww       |                       |
| <kbd>s{</kbd>  | aw, ww       |                       |

----------------------------------------

#### Command aliases

You can define __*custom aliases*__ that can be used in the [run ex-command](https://github.com/mg979/vim-visual-multi/wiki/B.-Run-commands-on-cursors#ex-commands) command line. Example:

```vim
let g:VM_commands_aliases = {'+': "normal! \<C-a>", '-': "normal! \<C-x>"}
```

Then pressing `zx` and `+` or `-` in the command line will run the whole command at cursors. A *[count]* can be given, but:

```
    3zx	-> Ex command? -> +			(this will work, running "normal! 3\<C-a>" at cursors)
    zx	-> Ex command? -> normal! 3\<C-a>	(this will work, running "normal! 3\<C-a>" at cursors)
    zx	-> Ex command? -> 3+			(this won't work, because alias "3+" isn't recognized)
```

----------------------------------------

#### Command commands

You can also define __*custom commands*__ that will define their own \<Plug\> and \<buffer\> mapping. Example:

```vim
let g:VM_custom_commands = {'Add': ['+', ":call b:VM_Selection.Edit.run_normal('<C-a>', 0, 1, 0)<cr>"])
```

'Add' is the name of the new \<Plug\>, '+' is the normal mapping, the rest is the command that is called. 
A complete API will be added later in this Wiki.

----------------------------------------

#### Functions that run before macros/commands

If you want something to happen before normal/visual/ex commands are run, create two functions called `VM_before_auto()` and `VM_after_auto()`, that are run before and after commad execution.

If you want something to happen before macros are run, create two functions called `VM_before_macro()` and `VM_after_macro()`, that are run before and after macro executions.  
The previous functions are also run in the case of macros.

For example, since in terminal vim macros don't play well with mappings that use the Alt key, I disable them before creating/running macros:

```vim
    fun! VM_before_macro()
	if !has('nvim') && !g:alt_keys_disabled
	    source ~/.vim/my_plugins/vim-alt-mappings/extra/disable.vim
	endif
    endfun

    fun! VM_after_macro()
	if !has('nvim') && g:alt_keys_disabled
	    source ~/.vim/my_plugins/vim-alt-mappings/extra/enable.vim
	endif
    endfun
```

I also use these to disable vim-sneak during commands execution (it makes macros slower and can break commands because it looks beyond current line):

```vim
    fun! VM_before_auto()
	call MacroBefore()
    endfun

    fun! VM_after_auto()
	call MacroAfter()
    endfun

    function! MacroBefore(...)
	unmap f
	unmap F
	unmap t
	unmap T
	unmap ,
	unmap ;
	let b:deoplete_disable_auto_complete = 1
    endfunction!

    function! MacroAfter(...)
	map f <Plug>Sneak_f
	map F <Plug>Sneak_F
	map t <Plug>Sneak_t
	map T <Plug>Sneak_T
	map , <Plug>Sneak_;
	map ; <Plug>Sneak_,
	let b:deoplete_disable_auto_complete = 0
    endfunction!
```

