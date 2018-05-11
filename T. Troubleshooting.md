<!-- vim-markdown-toc GFM -->

* [Command line height](#command-line-height)
* [Using tabs](#using-tabs)

<!-- vim-markdown-toc -->

------------

#### Command line height

VM prints the infoline in the command line, and this can trigger bothersome `Press ENTER to continue` messages, if your `cmdheight` is set to 1 and your horizontal resolution isn't large enough.

By default, `cmdheight` is set to 2 while VM is active. You can set it to a higher/lower value by setting:

    let g:VM_cmdheight = 3

------------

#### Using tabs

If you use tabs in your file (`set noexpandtab`), some commands may not work as expected (especially alignment). Adding cursors vertically is handled automatically and shouldn't be a problem.

If you want to use alignment with tabs, you should set this option before starting VM:

    let g:VM_always_expand_tabs = 1

Be aware that this uses the `:retab` command, and will convert tabs to spaces (and back to tabs) in the whole file.
