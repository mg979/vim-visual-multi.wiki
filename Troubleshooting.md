<!-- vim-markdown-toc GFM -->

* [Performance](#performance)
* [Disappearing highlight matches](#disappearing-highlight-matches)
* [Plugins compatibility/issues](#plugins-compatibilityissues)
    * [Autocompletion plugins](#autocompletion-plugins)
    * [Snippet plugins](#snippet-plugins)
* [Command line height](#command-line-height)
    * [Functions that run before macros/commands](#functions-that-run-before-macroscommands)

<!-- vim-markdown-toc -->

------------

### Performance

Editing in insert mode can become slow with lots of cursors, but this is only
evident if the currently selected cursor has an high index, that is, the
farther from the first cursor, the slower it can become. This seems to depend
on the syntax highlighting, because there are no slowdowns with syntax turned
off.

Currently, by default, if the selected cursor has index > 20, when entering
insert mode the `synmaxcol` option is changed, and syntax highlighting will
stop at a certain column (depending on the index), to reduce slowdowns.

You can change this threshold by setting:

    let g:VM_dynamic_synmaxcol = {new threshold}

------------

### Disappearing highlight matches

VM normally clears all buffer highlight matches, for better performance. This
isn't usually a problem but it can be in some case, for example with plugins
that apply permanent highlight, concealed elements or similar.

To avoid this, VM should remove each match one by one when necessary, and this can
cause slowdowns with large number of cursors, especially in insert mode, when
all cursors have to be redrawn.

You can enforce this behaviour by setting:

    let g:VM_clear_buffer_hl = 0

Just consider that there can be a certain performance hit if you enable this
option (about 20% slower).

------------

### Plugins compatibility/issues

The simplest way to handle conflicts is to disable/reenable a plugin when VM starts/ends.
This is done by adding these two functions:

```vim
fun! VM_Start()
  HighlightedyankOff
endfun

fun! VM_Exit()
  HighlightedyankOn
endfun
```

`CtrlSF`, `deoplete`, `indentLine` and `YouCompleteMe` have built-in support and you
shouldn't need to make adjustments.

#### Autocompletion plugins

If you use YouCompleteMe, when entering insert mode, cursor selection is forced to the
first one in the current line. If you encounter issues with other autocompletion plugins,
you can try to set:

    let g:VM_use_first_cursor_in_line = 1

#### Snippet plugins

Abbreviations and insert mode remappings that directly change the buffer, without leaving
insert mode, these work inside VM. Snippets from plugins such as Ultisnip will not.

------------

### Command line height

If the infoline is not set to manual (`g:VM_manual_infoline`), VM always prints the
infoline in the command line, and this can trigger bothersome `Press ENTER to continue`
messages, if your `cmdheight` is set to 1 and your horizontal resolution isn't large
enough.

In this case, by default, `cmdheight` is set to 2 while VM is active. You can set it to
a higher/lower value by setting:

    let g:VM_cmdheight = 3

----------------------------------------

#### Functions that run before macros/commands

If you want something to happen before normal/visual/ex commands are run,
create two functions called `VM_before_auto()` and `VM_after_auto()`, that are
run before and after commad execution.

If you want something to happen before macros are run, create two functions
called `VM_before_macro()` and `VM_after_macro()`, that are run before and
after macro executions.  The previous functions are also run in the case of
macros.

For example, since in terminal vim macros don't play well with mappings that
use the Alt key, I disable them before creating/running macros:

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

I also use these to disable vim-sneak during commands execution (it makes them
slower and can break commands because it searches beyond current line):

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
    endfunction!

    function! MacroAfter(...)
    map f <Plug>Sneak_f
    map F <Plug>Sneak_F
    map t <Plug>Sneak_t
    map T <Plug>Sneak_T
    map , <Plug>Sneak_,
    map ; <Plug>Sneak_;
    endfunction!
```

