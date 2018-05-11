![Imgur](https://i.imgur.com/nvXaV3O.gif)
![Imgur](https://i.imgur.com/0hXfULF.gif)

<!-- vim-markdown-toc GFM -->

* [Mappings](#mappings)
* [Normal commands](#normal-commands)
* [Visual commands](#visual-commands)
* [Ex commands](#ex-commands)
* [Macros](#macros)
* [Other commands](#other-commands)

<!-- vim-markdown-toc -->

----------------------------------------

As you've already seen, you can run vim-surround commands at cursors. But you can run any commands:

* normal commands: recursive or not, in cursor mode
* visual commands: mostly recursively, in extend mode
* ex-commands: in cursor mode
* macros: in cursor mode

Visual commands can only be run in extend mode. Other commands can be run in extend mode, but selections are collapsed to cursors before the commands are run.

----------------------------------------

#### Mappings

Most commands that you can run at regions start with <kbd>z</kbd>.  Mappings:

|                |                  |
|----------------|------------------|
| <kbd>zz</kbd>  |  Run Normal      |
| <kbd>zv</kbd>  |  Run Visual      |
| <kbd>zq</kbd>  |  Run Ex          |
| <kbd>z@</kbd>  |  Run Macro       |
| <kbd>z.</kbd>  |  Run Dot         |
| <kbd>Z</kbd>   |  Run Last Normal |
| <kbd>zV</kbd>  |  Run Last Visual |
| <kbd>C-z</kbd> |  Run Last Ex     |


----------------------------------------

#### Normal commands

Pressing <kbd>zz</kbd> you will be asked for a normal command to run. It can be any mapping you have defined, also from plugins. Mappings that include special key should be entered with <kbd>C-v</kbd> or <kbd>C-k</kbd> followed by the keypress. Pressing <kbd>Z</kbd> will repeat the last entered command.

----------------------------------------

#### Visual commands

Pressing <kbd>zv</kbd> you will be asked for a visual command to run. Same remarks made for nomal commands apply. Press <kbd>zV</kbd> to repeat the last entered command.

----------------------------------------

#### Ex commands

Pressing <kbd>zq</kbd> you will be asked for an ex command to run. Press <kbd>C-z</kbd> to repeat the last entered command.

You can define [custom aliases](https://github.com/mg979/vim-visual-multi/wiki/X.-Customization#command-aliases)/[custom commands](https://github.com/mg979/vim-visual-multi/wiki/X.-Customization#command-commands) that can be used in this command line.

----------------------------------------

#### Macros

Press <kbd>z@</kbd> followed by a register, to run that macro. It's advised that you don't run macros that are too complex, that include line changes, non-standard keys (such arrow keys). Double check the results to be sure...

See [Customization](https://github.com/mg979/vim-visual-multi/wiki/X.-Customization#functions-that-run-before-macroscommands) for functions that you can call before macro/commands execution.

----------------------------------------

#### Other commands

These commands also use the <kbd>z</kbd> key:

|               |                     		     |
|---------------|------------------------------------|
| <kbd>z-</kbd>  |  Shrink regions by 1               |
| <kbd>z+</kbd>  |  Enlarge regions by 1              |
| <kbd>z<</kbd>  |  Align by Char                     |
| <kbd>z></kbd>  |  Align with Regex                  |
| <kbd>zn</kbd>  |  Numbers (insert)                  |
| <kbd>zN</kbd>  |  Numbers (append)                  |
| <kbd>z0n</kbd> |  Numbers (insert) (start from 0)   |
| <kbd>z0N</kbd> |  Numbers (append) (start from 0)   |

Shrink/enlarge: decrease/increase the width by 1 from both sides.
Other commands will be discussed later.

