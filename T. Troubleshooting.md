<!-- vim-markdown-toc GFM -->

* [Command line height](#command-line-height)

<!-- vim-markdown-toc -->

------------

#### Command line height

VM prints the infoline in the command line, and this can trigger bothersome `Press ENTER to continue` messages, if your `cmdheight` is set to 1 and your horizontal resolution isn't large enough.

By default, `cmdheight` is set to 2 while VM is active. You can set it to a higher/lower value by setting:

    let g:VM_cmdheight = 3

------------

