<!-- vim-markdown-toc GFM -->

* [Performance](#performance)
* [Disappearing highlight matches](#disappearing-highlight-matches)
* [Command line height](#command-line-height)
* [Plugins compatibility/issues](#plugins-compatibilityissues)
    * [Autocompletion plugins](#autocompletion-plugins)
    * [Snippet plugins](#snippet-plugins)
    * [Disable a plugin while running VM](#disable-a-plugin-while-running-vm)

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

### Command line height

If the infoline is not set to manual (`g:VM_manual_infoline`), VM always prints the
infoline in the command line, and this can trigger bothersome `Press ENTER to continue`
messages, if your `cmdheight` is set to 1 and your horizontal resolution isn't large
enough.

In this case, by default, `cmdheight` is set to 2 while VM is active. You can set it to
a higher/lower value by setting:

    let g:VM_cmdheight = 3

------------

### Plugins compatibility/issues

#### Autocompletion plugins

If you use deoplete.vim, automatic completion popup is disabled. Manual completion is
required, therefore press Tab to show the autocompletion popup.

If you use YouCompleteMe, when entering insert mode, cursor selection is forced
to the first one in the current line. If you encounter issues with other
autocompletion plugins, you can try to set:

    let g:VM_use_first_cursor_in_line = 1

#### Snippet plugins

Currently snippet plugins doesn't play nice with this plugin. It would be maybe possible
to make it work with single-line snippets, with a single field, but probably not more than
that. On the other hand, abbreviations work inside VM.

#### Disable a plugin while running VM

If some plugin gives you trouble, you can post an issue about it, but you can
also add to your `vimrc` something like this:

```vim
fun! VM_Start()
  "This only works in devel branch, currently
  HighlightedyankOff
endfun

fun! VM_exit()
  HighlightedyankOn
endfun
```

Or something like this:
```vim
let g:VM_plugins_compatibilty = {
    \'AutoPairs': {
    \   'var': 'b:autopairs_enabled',
    \   'maps': 'call AutoPairsInit()',
    \   'enable': 'let b:autopairs_enabled = 1',
    \   'disable': 'let b:autopairs_enabled = 0'}
\}
```

This is just an example. Keys explained:

* `var`: the only necessary key, it's the variable that is checked to see if
  the plugin is loaded (eg. `g:loaded_plugin_name`)
* `disable`: the command run when VM starts and the plugin must be disabled
* `enable`: the command to reenable the plugin on VM exit
* `maps`: the command run when exiting VM, if plugin mappings must be reinitialized.
* `ft`: a list of filetypes, if you want the plugin disabled (and especially
  reenabled) only for those ones.
* `matches`: if the highlight matches should be restored after exiting VM

`AutoPairs`, `CtrlSF`, `deoplete`, `indentLine` and `YouCompleteMe` have
built-in support and you shouldn't need to make adjustments.

