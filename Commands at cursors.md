<!-- vim-markdown-toc GFM -->

* [Mappings](#mappings)
* [Dot command](#dot-command)
* [Normal commands](#normal-commands)
* [Visual commands](#visual-commands)
* [Ex commands](#ex-commands)
* [Macros](#macros)
* [Other commands](#other-commands)

<!-- vim-markdown-toc -->

----------------------------------------

As you've already seen, you can run vim-surround commands at cursors. But you
can run any command:

* normal commands: recursive or not, in cursor mode
* visual commands: mostly recursively, in extend mode
* ex-commands: in cursor mode
* macros: in cursor mode

Visual commands can only be run in extend mode. Other commands can be run in
extend mode, but selections are collapsed to cursors before the commands are
run.  Note that mappings mentioned in pictures/descriptions may be
different (they have changed since the pictures were made).

----------------------------------------

#### Mappings

Most commands that you can run at regions start with `g:VM_leader`.  Mappings:

|||
|-----------------------|-------------------|
| <kbd>.</kbd>          |  Run Dot	        |
| <kbd>leader-@</kbd>   |  Run Macro	    |
| <kbd>leader-z</kbd>   |  Run Normal       |
| <kbd>leader-v</kbd>   |  Run Visual	    |
| <kbd>leader-x</kbd>   |  Run Ex	        |
| <kbd>leader-Z/kbd>    |  Run Last Normal  |
| <kbd>leader-V</kbd>   |  Run Last Visual  |
| <kbd>leader-X</kbd>   |  Run Last Ex      |


----------------------------------------

#### Dot command

![Imgur](https://i.imgur.com/wt9DTE3.gif)

The *dot* command works under certain conditions. If you edit something outside
of VM, then enter VM and press `.`, the last edit is repeated. This works as in
vim, because you're essentially running a macro.

What doesn't work, is to repeat a change that you did *inside* VM, because most
VM commands are split into multiple edits and as such are not repeatable.  One
exception is the `delete` command run at cursors (`dw` etc), that is
repeatable. The way it should be used is anyway the first one: make a change
outside VM, then you can repeat it at cursors with `dot (.)`.

----------------------------------------

#### Normal commands

![Imgur](https://i.imgur.com/F1Mzybd.gif)

Pressing <kbd>leader-z</kbd> you will be asked for a normal command to run. It can be
any mapping you have defined, also from plugins. Mappings that include special
key should be entered with <kbd>C-v</kbd> or <kbd>C-k</kbd> followed by the
keypress. Pressing <kbd>leader-Z</kbd> will repeat the last entered command.

In the example I'm using `cr_` from
[vim-abolish](https://github.com/tpope/vim-abolish), after having selected a
pattern with `S-left`, created a visual selection and pressed `ctrl-f` to find
occurrences inside of it, then press `leader-z` to run command on current
regions/cursors. Instead of creating a visual selection + `ctrl-f`, I could
have pressed `mip` (find operator: 'match in paragraph') to achieve the same
effect.

Note that if run from extend mode, regions are collapsed first, so the command
will run as if executed at the start of the region (or at the end if you
pressed `o` to invert facing). Pressing `be` to select the word, as it's show
in the example, isn't necessary, but it would have been if you wanted to run a
visual command instead (see below).

----------------------------------------

#### Visual commands

![Imgur](https://i.imgur.com/b6xldXH.gif)

Pressing <kbd>leader-v</kbd> you will be asked for a visual command to run. Press
<kbd>leader-V</kbd> to repeat the last entered command.

Here I'm using `alt-ctrl-down` to create cursors, `}` to navigate to second
cursor, `Q` to remove it, `e` to select until end of the word, finally `leader-v` and
the vim-surround visual command to be run.

----------------------------------------

#### Ex commands

Pressing <kbd>leader-x</kbd> you will be asked for an ex command to run. Press
<kbd>leader-z</kbd> to repeat the last entered command. *[count]* is accepted.

You can define [custom aliases](https://github.com/mg979/vim-visual-multi/wiki/Customization#command-aliases)/
[custom commands](https://github.com/mg979/vim-visual-multi/wiki/Customization#command-commands) that can be used in this command line.

----------------------------------------

#### Macros

Press <kbd>leader-@</kbd> followed by a register, to run that macro. It's advised
that you don't run macros that are too complex, that include line changes,
non-standard keys (such as arrow keys). Double check the results to be sure...
But that's often the case with macros, in my own experience.

See
[Customization](https://github.com/mg979/vim-visual-multi/wiki/Customization#functions-that-run-before-macroscommands)
for functions that you can call before macro/commands execution.

----------------------------------------

#### Other commands

These commands also use the `g:VM_leader` key:

|                      |                                    |
|----------------------|------------------------------------|
| <kbd>leader--</kbd>  |  Shrink regions by 1               |
| <kbd>leader-+</kbd>  |  Enlarge regions by 1              |
| <kbd>leader-<</kbd>  |  Align by Char                     |
| <kbd>leader-></kbd>  |  Align with Regex                  |
| <kbd>leader-n</kbd>  |  Numbers (insert)                  |
| <kbd>leader-N</kbd>  |  Numbers (append)                  |
| <kbd>leader-0n</kbd> |  Numbers (insert) (start from 0)   |
| <kbd>leader-0N</kbd> |  Numbers (append) (start from 0)   |

Shrink/enlarge: decrease/increase the width by 1 from both sides.
Other commands will be discussed later.

