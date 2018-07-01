<!-- vim-markdown-toc GFM -->

* [Command line height](#command-line-height)
* [Performance](#performance)
* [Plugins compatibility/issues](#plugins-compatibilityissues)
    * [YouCompleteMe](#youcompleteme)
    * [Ultisnips](#ultisnips)
    * [Disable a plugin while running VM](#disable-a-plugin-while-running-vm)

<!-- vim-markdown-toc -->

------------

### Command line height

VM prints the infoline in the command line, and this can trigger bothersome `Press ENTER to continue` messages, if your `cmdheight` is set to 1 and your horizontal resolution isn't large enough.

By default, `cmdheight` is set to 2 while VM is active. You can set it to a higher/lower value by setting:

    let g:VM_cmdheight = 3

------------

### Performance

Editing in insert mode can become slow with lots of cursors, but this is only evident if the currently selected cursor has an high index, that is, the farther from the first cursor, the slower it can become. This seems to depend on the syntax highlighting, because there are no slowdowns with syntax turned off.

Currently, by default, if the selected cursor has index > 20, when entering insert mode the `synmaxcol` option is changed, and syntax highlighting will stop at a certain column (depending on the index), to reduce slowdowns.

You can change this threshold by setting:

    let g:VM_dynamic_synmaxcol = {new threshold}

------------

### Plugins compatibility/issues

#### YouCompleteMe

If you use YouCompleteMe, when entering insert mode, cursor selection is forced to the first one in the current line.

#### Ultisnips

Currently Ultisnips doesn't play nice with this plugin. It would be probably possible to make it work with single-line snippets, with a single field, but probably not more than that.

#### Disable a plugin while running VM

If some plugin gives you trouble, you can post an issue about it, but you can also add to your `vimrc` something like this:

```vim
let g:VM_plugins_compatibilty = {
                \'AutoPairs': {
                                \'var': 'b:autopairs_enabled',
                                \'maps': 'call AutoPairsInit()',
                                \'enable': 'let b:autopairs_enabled = 1',
                                \'disable': 'let b:autopairs_enabled = 0'}
\}
```

This is just an example. Keys explained:

* `var`: the only necessary key, it's the variable that is checked to see if the plugin is loaded (eg. `g:loaded_plugin_name`)
* `disable`: the command run when VM starts and the plugin must be disabled
* `enable`: the command to reenable the plugin on VM exit
* `maps`: the command run when exiting VM, if plugin mappings must be reinitialized.
* `ft`: a list of filetypes, if you want the plugin disabled (and especially reenabled) only for those ones.
* `matches`: if the highlight matches should be restored after exiting VM

`AutoPairs`, `CtrlSF`, `deoplete` and `YouCompleteMe` have built-in support and you shouldn't need to make adjustments.
