
<!-- vim-markdown-toc GFM -->

* [Help inside VM](#help-inside-vm)
* [VM Leader](#vm-leader)
* [Permanent mappings](#permanent-mappings)
* [Buffer mappings](#buffer-mappings)
* [Mouse mappings](#mouse-mappings)
* [Customization](#customization)
* [Full mappings list](#full-mappings-list)

<!-- vim-markdown-toc -->


## Help inside VM

*Important*: some mappings you can read in this wiki (especially in pages other
than this one) may be outdated. This is even more true for pictures, so don't
trust pictures for mappings.

You can press <kbd>F1</kbd> after VM has started, this will show you tables
with all your currently active keybindings (also your custom ones).

----------------------------------------

## VM Leader

Since there are many mappings, most of them are applied as `<buffer>` mappings when VM is
started, and removed on exit. There is still the chance of conflicts, and these can be
especially bad if they involve buffer mappings, because _they will be replaced, but not
restored_, therefore some buffer mapping can stop working after exiting VM.

In this case it can be useful to define a leader that is specific to VM. You can do so by
setting:

	let g:VM_leader = {your VM leader}

All mappings that you see in this wiki that use `<leader>` will use this leader instead.

Note that if you use Spacebar as leader, `VM_leader` will default to \\. This happens
because `Space` is used to toggle VM mappings inside VM itself, and it can't be remapped.

Otherwise `VM_leader` will default to your standard leader, unless you specify it in your
vimrc.

----------------------------------------

## Permanent mappings

__*Permanent mappings*__ are the ones that are always active. By default the following are created:

|                                           |                                                                            |
|-------------------------------------------|----------------------------------------------------------------------------|
| <kbd>C-n</kbd>                            | adds a word under cursor, keep pressing to find next occurrence            |
| <kbd>C-Down</kbd> / <kbd>C-Up</kbd>       | start adding cursors downwards/upwards, skipping empty lines               |
| <kbd>leader-A</kbd>                       | select all words in the file                                               |
| <kbd>g/</kbd>                             | start regex search                                                         |
| <kbd>g Space</kbd>                        | add cursor at position                                                     |
| <kbd>gs</kbd>                             | select operator: eg. gs$ will select until end of line                     |

Some other permanent mappings work from visual mode:

|                                           |                                                                            |
|-------------------------------------------|----------------------------------------------------------------------------|
| <kbd>C-n</kbd>                            | add the visually selected pattern                                          |
| <kbd>C-a</kbd>                            | add the visually selected region                                           |
| <kbd>C-f</kbd>                            | find all current search patterns (from the `/` register)                   |
| <kbd>C-c</kbd>                            | create a column of cursors                                                 |

You can disable them by setting:

    let g:VM_default_mappings = 0

At that point you're left with a single permanent mapping (`<C-n>` for selecting words).

----------------------------------------

## Buffer mappings

After VM has started, buffer mappings become available, and will be unmapped on exit.

These mappings include movement controls (motions, region cyclyng or removal), or
commands.

Main controls:

|                      |                                                                       | 
|----------------------|-----------------------------------------------------------------------| 
| <kbd>Tab</kbd>       | switch between *cursor* and *extend* mode.                            |
| <kbd>Spacebar</kbd>  | disable/enable all mappings while staying in VM                       |
| <kbd>Enter</kbd>     | toggle 'Only' mode (motions will work with the current region only)   |
| <kbd>motions</kbd>   | move cursors (cursor mode) or extend selection (extend mode)          |
| <kbd>C-c</kbd>       | change case setting                                                   |
| <kbd>C-w</kbd>       | toggle whole word search                                              |

Region cycling and removal:

|                      |                                 |
|----------------------|---------------------------------|
| <kbd>]</kbd>         | find next                       |
| <kbd>[</kbd>         | find previous                   |
| <kbd>}</kbd>         | goto next                       |
| <kbd>{</kbd>         | goto previous                   |
| <kbd>C-f</kbd>       | fast goto next	  		         |
| <kbd>C-b</kbd>       | fast goto previous	  	         |
| <kbd>q</kbd>         | skip and go to next             |
| <kbd>Q</kbd>         | remove region under cursor      |

Operators:

|                      |                                 |
|----------------------|---------------------------------|
| <kbd>y/d/c</kbd>     | operators at cursors            |
| <kbd>s</kbd>         | select operator                 |
| <kbd>m</kbd>         | find operator                   |

Commands that use `leader`:

|                      |                                   |
|----------------------|-----------------------------------|
| <kbd>leader-t</kbd>  | Transpose                         |
| <kbd>leader-a</kbd>  | Align cursors                     |
| <kbd>leader-s</kbd>  | Split regions with pattern        |
| <kbd>leader-e</kbd>  | Transform regions with expression |
| <kbd>leader-r</kbd>  | Rewrite last pattern              |
| <kbd>leader-m</kbd>  | Merge regions                     |
| <kbd>leader-d</kbd>  | Duplicate regions                 |
| <kbd>leader-"</kbd>  | Show VM registers                 |
| <kbd>leader-c</kbd>  | Case conversion menu              |
| <kbd>leader-x</kbd>  | Tools menu                        |
| <kbd>leader-S</kbd>  | Search menu                       |

Special commands:

|                      |                                 |
|----------------------|---------------------------------|
| <kbd>R</kbd>         | Replace pattern in regions      |
| <kbd>S</kbd>         | Surround (requires plugin)      |
| <kbd>M</kbd>         | Toggle Multiline                |
| <kbd>+/-</kbd>       | Increase/Decrease numbers       |
| <kbd>M-S ⇐ ⇒</kbd>   | Text shift left and right       |
| <kbd>F1</kbd>        | Help                            |

Commands that use `z`:

|                      |                                   |
|----------------------|-----------------------------------|
| <kbd>zz</kbd>	       | Run Normal                        |
| <kbd>zv</kbd>        | Run Visual	                       |
| <kbd>zx</kbd>        | Run Ex	                           |
| <kbd>z@</kbd>        | Run Macro	                       |
| <kbd>z.</kbd>        | Run Dot	                       |
| <kbd>Z</kbd>	       | Run Last Normal                   |
| <kbd>zV</kbd>        | Run Last Visual                   |
| <kbd>C-z</kbd>       | Run Last Ex                       |
| <kbd>z-</kbd>        | Shrink regions by 1               |
| <kbd>z+</kbd>        | Enlarge regions by 1              |
| <kbd>z<</kbd>        | Align by Char                     |
| <kbd>z></kbd>        | Align with Regex                  |
| <kbd>zn</kbd>        | Numbers (insert)                  |
| <kbd>zN</kbd>        | Numbers (append)                  |
| <kbd>z0n</kbd>       | Numbers (insert) (start from 0)   |
| <kbd>z0N</kbd>       | Numbers (append) (start from 0)   |

----------------------------------------

## Mouse mappings

Mouse mappings aren't enabled by default, you can do so by setting:

    let g:VM_mouse_mappings = 1

They are:

|                            |                                 |
|----------------------------|---------------------------------|
| <kbd>C-LeftMouse</kbd>     | add cursor at clicked position  |
| <kbd>C-RightMouse</kbd>    | select clicked word             |
| <kbd>M-C-RightMouse</kbd>  | create column of cursors        |

----------------------------------------

## Customization

You can customize a lot of the default mappings.

If you want to add/change a mapping in your vimrc, first initialize the dictionary:

	let g:VM_maps = {}

Many mappings are not enabled by default, but you could add them to your vimrc. For example:

```vim
let g:VM_maps = {}
let g:VM_maps['Find Under']         = '<C-d>'           " replace C-n
let g:VM_maps['Find Subword Under'] = '<C-d>'           " replace visual C-n
let g:VM_maps["Select l"]           = '<S-Right>'       " start selecting left
let g:VM_maps["Select h"]           = '<S-Left>'        " start selecting right
let g:VM_maps["Select Cursor Down"] = '<M-C-Down>'      " start selecting down
let g:VM_maps["Select Cursor Up"]   = '<M-C-Up>'        " start selecting up
```

If you instead want to disable a specific mapping, set it to an empty string:

    let g:VM_maps['Find Under']         = ''            " disable find under

----------------------------------------

## Full mappings list

These permanent mappings are enabled by default:

```vim
let g:VM_maps['Find Under']                  = '<C-n>'
let g:VM_maps['Find Subword Under']          = '<C-n>'
let g:VM_maps["Select All"]                  = '<leader>A' 
let g:VM_maps["Start Regex Search"]          = 'g/'
let g:VM_maps["Add Cursor Down"]             = '<C-Down>'
let g:VM_maps["Add Cursor Up"]               = '<C-Up>'
let g:VM_maps["Add Cursor At Pos"]           = 'g<space>'

let g:VM_maps["Visual Regex"]                = 'g/'
let g:VM_maps["Visual All"]                  = '<leader>A' 
let g:VM_maps["Visual Add"]                  = '<C-a>'
let g:VM_maps["Visual Find"]                 = '<C-f>'
let g:VM_maps["Visual Cursors"]              = '<C-c>'
```

You can disable them by setting:

    let g:VM_default_mappings = 0

These permanent mappings are not enabled by default. The mapping provided is an example:

```vim
let g:VM_maps["Select l"]                    = '<S-Right>'
let g:VM_maps["Select h"]                    = '<S-Left>'
let g:VM_maps["Select Cursor Down"]          = '<M-C-Down>'
let g:VM_maps["Select Cursor Up"]            = '<M-C-Up>'

let g:VM_maps["Erase Regions"]               = 'gr'
let g:VM_maps["Add Cursor At Word"]          = 'g<cr>'

let g:VM_maps["Star"]                        = '*'
let g:VM_maps["Hash"]                        = '#'
let g:VM_maps["Visual Star"]                 = '*'
let g:VM_maps["Visual Hash"]                 = '#'

let g:VM_maps["Find I Word"]                 = 's]'
let g:VM_maps["Find A Word"]                 = 's['
let g:VM_maps["Find I Whole Word"]           = 's}'
let g:VM_maps["Find A Subword"]              = 's]'
let g:VM_maps["Find A Whole Subword"]        = 's['

let g:VM_maps["Mouse Cursor"]                = '<C-LeftMouse>'
let g:VM_maps["Mouse Word"]                  = '<C-RightMouse>'
let g:VM_maps["Mouse Column"]                = '<M-C-RightMouse>'

```


These buffer mappings are enabled by default:

```vim
let g:VM_maps["Skip Region"]                 = '<C-s>'
let g:VM_maps["Visual Subtract"]             = '<C-s>'
let g:VM_maps["Case Setting"]                = '<c-c>'
let g:VM_maps["Toggle Whole Word"]           = '<c-w>'

let g:VM_maps["Switch Mode"]                 = '<Tab>'
let g:VM_maps["Toggle Block"]                = '<BS>'
let g:VM_maps["Toggle Only This Region"]     = '<CR>'

let g:VM_maps["Find Next"]                   = ']'
let g:VM_maps["Find Prev"]                   = '['
let g:VM_maps["Goto Next"]                   = '}'
let g:VM_maps["Goto Prev"]                   = '{'
let g:VM_maps["Seek Next"]                   = '<C-f>'
let g:VM_maps["Seek Prev"]                   = '<C-b>'
let g:VM_maps["Invert Direction"]            = 'o'
let g:VM_maps["Find Operator"]               = "m"
let g:VM_maps["Remove Region"]               = 'Q'
let g:VM_maps["Toggle Multiline"]            = 'M'
let g:VM_maps["Surround"]                    = 'S'
let g:VM_maps["Remove Last Region"]          = '<C-q>'
let g:VM_maps["Show Help"]                   = '<F1>'

let g:VM_maps["Tools Menu"]                  = '<leader>x'
let g:VM_maps["Show Registers"]              = '<leader>"'
let g:VM_maps["Case Conversion Menu"]        = '<leader>c'
let g:VM_maps["Search Menu"]                 = '<leader>S'
let g:VM_maps["Rewrite Last Search"]         = '<leader>r'
let g:VM_maps["Merge Regions"]               = '<leader>m'
let g:VM_maps["Transpose"]                   = '<leader>t'
let g:VM_maps["Duplicate"]                   = '<leader>d'
let g:VM_maps["Align"]                       = '<leader>a'
let g:VM_maps["Split Regions"]               = '<leader>s'

let g:VM_maps["Run Normal"]                  = 'zz'
let g:VM_maps["Run Last Normal"]             = 'Z'
let g:VM_maps["Run Visual"]                  = 'zv'
let g:VM_maps["Run Last Visual"]             = '<M-z>'
let g:VM_maps["Run Ex"]                      = 'zx'
let g:VM_maps["Run Last Ex"]                 = '<C-z>'
let g:VM_maps["Run Macro"]                   = 'z@'
let g:VM_maps["Align Char"]                  = 'z<'
let g:VM_maps["Align Regex"]                 = 'z>'
let g:VM_maps["Numbers"]                     = 'zn'
let g:VM_maps["Numbers Append"]              = 'zN'
let g:VM_maps["Zero Numbers"]                = 'z0n'
let g:VM_maps["Zero Numbers Append"]         = 'z0N'
let g:VM_maps["Shrink"]                      = "z-"
let g:VM_maps["Enlarge"]                     = "z+"
```

These buffer mappings are not enabled by default. The mapping provided is an example:

```vim
let g:VM_maps["Erase Regions"]               = 'gr'
let g:VM_maps["Add Cursor At Word"]          = 'g<cr>'
let g:VM_maps["Star"]                        = '*'
let g:VM_maps["Hash"]                        = '#'
let g:VM_maps["Visual Star"]                 = '*'
let g:VM_maps["Visual Hash"]                 = '#'
let g:VM_maps["F2 Prev"]                     = '<F2>' 	        "same as Goto Next
let g:VM_maps["F3 Next"]                     = '<F3>' 	        "same as Goto Prev
let g:VM_maps["q Skip"]                      = 'q'		        "same as Skip Region
let g:VM_maps["Merge To Eol"]                = '<S-End>'
let g:VM_maps["Merge To Bol"]                = '<S-Home>'
let g:VM_maps["Move Right"]                  = '<M-S-Right>'
let g:VM_maps["Move Left"]                   = '<M-S-Left>'

let g:VM_maps["Select Cursor Down"]          = '<M-C-Down>'
let g:VM_maps["Select Cursor Up"]            = '<M-C-Up>'
let g:VM_maps["Select Line Down"]            = '<C-S-Down>'
let g:VM_maps["Select Line Up"]              = '<C-S-Up>'
let g:VM_maps["Select j"]                    = '<S-Down>'
let g:VM_maps["Select k"]                    = '<S-Up>'
let g:VM_maps["Select l"]                    = '<S-Right>'
let g:VM_maps["Select h"]                    = '<S-Left>'
let g:VM_maps["Select e"]                    = '<C-Right>'
let g:VM_maps["Select ge"]                   = '<C-Left>'
let g:VM_maps["Select w"]                    = '<C-S-Right>'
let g:VM_maps["Select b"]                    = '<C-S-Left>'
let g:VM_maps["Select E"]                    = '<M-C-Right>'
let g:VM_maps["Select BBW"]                  = '<M-C-Left>'

let g:VM_maps["This Motion h"]               = '<C-h>'
let g:VM_maps["This Motion l"]               = '<C-l>'
let g:VM_maps["This Select l"]               = '<M-Right>'
let g:VM_maps["This Select h"]               = '<M-Left>'
```

Other cursor mode mappings:

```vim
let g:VM_maps["D"]                           = 'D'
let g:VM_maps["Y"]                           = 'Y'
let g:VM_maps["x"]                           = 'x'
let g:VM_maps["X"]                           = 'X'
let g:VM_maps["J"]                           = 'J'
let g:VM_maps["~"]                           = '~'
let g:VM_maps["Del"]                         = '<del>'
let g:VM_maps["Dot"]                         = '.'
let g:VM_maps["Increase"]                    = '+'
let g:VM_maps["Decrease"]                    = '-'
let g:VM_maps["a"]                           = 'a'
let g:VM_maps["A"]                           = 'A'
let g:VM_maps["i"]                           = 'i'
let g:VM_maps["I"]                           = 'I'
let g:VM_maps["o"]                           = '<leader>o'
let g:VM_maps["O"]                           = '<leader>O'
let g:VM_maps["c"]                           = 'c'
let g:VM_maps["C"]                           = 'C'
let g:VM_maps["Yank"]                        = 'y'
let g:VM_maps["Delete"]                      = 'd'
let g:VM_maps["Replace"]                     = 'r'
let g:VM_maps["Replace Pattern"]             = 'R'
let g:VM_maps["p Paste Regions"]             = 'p'
let g:VM_maps["P Paste Regions"]             = 'P'
let g:VM_maps["p Paste Normal"]              = '<leader>p'
let g:VM_maps["P Paste Normal"]              = '<leader>P'
```

Insert mode mappings:

```vim
let g:VM_maps["I Arrow w"]                   = '<C-Right>'
let g:VM_maps["I Arrow b"]                   = '<C-Left>'
let g:VM_maps["I Arrow W"]                   = '<C-S-Right>'
let g:VM_maps["I Arrow B"]                   = '<C-S-Left>'
let g:VM_maps["I Arrow ge"]                  = '<C-Up>'
let g:VM_maps["I Arrow e"]                   = '<C-Down>'
let g:VM_maps["I Arrow gE"]                  = '<C-S-Up>'
let g:VM_maps["I Arrow E"]                   = '<C-S-Down>'
let g:VM_maps["I Left Arrow"]                = '<Left>'
let g:VM_maps["I Right Arrow"]               = '<Right>'
let g:VM_maps["I Up Arrow"]                  = '<Up>'
let g:VM_maps["I Down Arrow"]                = '<Down>'
let g:VM_maps["I Return"]                    = '<CR>'
let g:VM_maps["I BS"]                        = '<BS>'
let g:VM_maps["I Paste"]                     = '<C-v>'
let g:VM_maps["I CtrlW"]                     = '<C-w>'
let g:VM_maps["I CtrlD"]                     = '<C-d>'
let g:VM_maps["I Del"]                       = '<Del>'
let g:VM_maps["I CtrlA"]                     = '<C-a>'
let g:VM_maps["I CtrlE"]                     = '<C-e>'
let g:VM_maps["I CtrlB"]                     = '<C-b>'
let g:VM_maps["I CtrlF"]                     = '<C-f>'
```
