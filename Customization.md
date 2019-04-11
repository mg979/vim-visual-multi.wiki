
<!-- vim-markdown-toc GFM -->

* [Case setting](#case-setting)
* [Region reselection](#region-reselection)
* [Highlight groups](#highlight-groups)
* [Custom commands](#custom-commands)
* [Command aliases](#command-aliases)
* [Automatic reindentation](#automatic-reindentation)

<!-- vim-markdown-toc -->

----------------------------------------

### Case setting

You can set the variable `g:VM_case_setting` to start VM with the preferred
one. Your normal setting will be restored when VM exits.

Possible values are `smart`, `ignore`, `sensitive`. By default, VM uses your
current setting.

You can cycle case setting after VM has started (<kbd>leader-c</kbd>).

----------------------------------------

### Region reselection

Normally the last selected region is reselected after exiting insert mode, or
performing an operation. If you prefer the first region to be reselected:

    let g:VM_reselect_first_always = 1      "always, for all commands
    let g:VM_reselect_first_insert = 1      "only after insert mode

Remember that you can navigate cursors/regions with keys `{`, `}`.

----------------------------------------

### [Highlight groups](https://github.com/mg979/vim-visual-multi/wiki/Highlight-colors)

If highlight doesn't work well on your current scheme, you can change  the
groups used for highlighting.

----------------------------------------

### Custom commands

You can also define __*custom commands*__ that will define their own \<Plug\>
and \<buffer\> mapping. Syntax is:

`let g:VM_custom_commands = { 'lhs': 'rhs', ... }`

That will create:
```vim
nnoremap <Plug(VM-lhs)
nmap <buffer><nowait><silent> lhs rhs
```

Example:

```vim
let g:VM_custom_commands = { '+': ":call b:VM_Selection.Edit.run_normal('<C-a>')\<cr>" }
```

The advantage is that buffer mappings for your custom commands will be created on VM
start, and removed on VM exit.

----------------------------------------

### Command aliases

You can define __*custom aliases*__ that can be used in the
[run ex-command](https://github.com/mg979/vim-visual-multi/wiki/Commands-at-cursors#ex-commands)
command line. Example:

    let g:VM_commands_aliases = {'+': "normal! \<C-a>", '-': "normal! \<C-x>"}

Then pressing `zx` and `+` or `-` in the command line will run the whole command at
cursors. A *[count]* can be given, but:

    3zx -> Ex command? -> +                 (this will work, running "normal! 3\<C-a>" at cursors)
    zx  -> Ex command? -> normal! 3\<C-a>   (this will work, running "normal! 3\<C-a>" at cursors)
    zx  -> Ex command? -> 3+                (this won't work, because alias "3+" isn't recognized)

------------

### Automatic reindentation

Stopping reindentation is necessary because vim does it by itself and will
break the cursors, if you type something that matches `indentkeys`.

Autoindentation is temporarily disabled in insert mode, but edited lines can be
automatically reindented when exiting insert mode. This should be avoided for
specific filetypes or special buffers, though. By default, autoreindentation is
disabled, and you must reindent the lines by yourself. You can enable it
globally or for single filetypes, or configure exclusions:

|Setting|Default|Notes|
|----------------------|----------------------|----------------------|
|g:VM_reindent_all_filetypes|0|always reindent, except filetypes in g:VM_no_reindent_filetype|
|g:VM_reindent_filetype     |[]|always reindent these filetypes, even if setting above is 0|
|g:VM_no_reindent_filetype  |['text', 'markdown']|never reindent these filetypes|

