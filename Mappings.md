
<!-- vim-markdown-toc GFM -->

* [VM Leader](#vm-leader)
* [Help inside VM](#help-inside-vm)
* [Permanent mappings](#permanent-mappings)
* [Mouse mappings](#mouse-mappings)
* [Buffer mappings](#buffer-mappings)
* [Customization](#customization)
* [Undo and Redo](#undo-and-redo)
* [Full mappings list](#full-mappings-list)

<!-- vim-markdown-toc -->


**Important**: some mappings you can read in this wiki (especially in pages other
than this one) may be outdated. This is even more true for pictures, so don't
trust pictures for mappings.


## VM Leader

Since there are many mappings, most of them are applied as `<buffer>` mappings when VM is
started, and removed on exit. VM won't replace buffer mappings that have already been
defined, but it will warn you if it can't map a key because of this. 

To minimize chances for conflicts, a leader that is specific to VM is defined. The
default is <kbd>\\\\</kbd> (two backslashes), but you can change it by setting:

	let g:VM_leader = {your VM leader}

All mappings that you see in this wiki that use `leader-` will use this leader instead.

VM insert mode *buffer* mappings don't use any leader, and will automatically overwrite
existing mappings: in this case you'll be warned if some mapping has been replaced. 
This is so, because wrong insert mode mappings can break your text, rather than leaving
you without some functionalities.

----------------------------------------

## Help inside VM

You can press <kbd>leader-F1</kbd> after VM has started, this will show you tables
with all your currently active keybindings (also your custom ones).

----------------------------------------

## Permanent mappings

__*Permanent mappings*__ are the ones that are always active. By default the following are created:

|                                           |                                                                            |
|-------------------------------------------|----------------------------------------------------------------------------|
| <kbd>C-n</kbd>                            | adds a word under cursor, keep pressing to find next occurrence            |
| <kbd>C-Down</kbd> / <kbd>C-Up</kbd>       | start adding cursors downwards/upwards, skipping empty lines               |
| <kbd>leader-A</kbd>                       | select all words in the file                                               |
| <kbd>leader-/</kbd>                       | start regex search                                                         |
| <kbd>leader-\\</kbd>                      | add cursor at position                                                     |

Some other permanent mappings work from visual mode:

|                                           |                                                                            |
|-------------------------------------------|----------------------------------------------------------------------------|
| <kbd>C-n</kbd>                            | add the visually selected region (as a new pattern)                        |
| <kbd>leader-a</kbd>                       | add the visually selected region (without adding a pattern)                |
| <kbd>leader-f</kbd>                       | find all current search patterns (from the `/` register)                   |
| <kbd>leader-c</kbd>                       | create a column of cursors                                                 |

You can disable them by setting:

    let g:VM_default_mappings = 0

At that point you're left with a single permanent mapping (<kbd>C-n</kbd> for selecting words).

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

## Buffer mappings

After VM has started, buffer mappings become available, and will be unmapped on exit.

These mappings include movement controls (motions, region cyclyng or removal), or
commands.

Main controls:

|                             |                                                                       | 
|-----------------------------|-----------------------------------------------------------------------| 
| <kbd>Tab</kbd>              | switch between *cursor* and *extend* mode.                            |
| <kbd>motions</kbd>          | move cursors (cursor mode) or extend selection (extend mode)          |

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
| <kbd>m</kbd>         | find operator                   |
| <kbd>s</kbd>         | select operator (from regions)  |
| <kbd>leader-gs</kbd> | select operator (new region)    |

Special commands:

|                      |                                 |
|----------------------|---------------------------------|
| <kbd>R</kbd>         | Replace pattern in regions      |
| <kbd>S</kbd>         | Surround (requires plugin)      |
| <kbd>C-a</kbd>       | Increase numbers                |
| <kbd>C-x</kbd>       | Decrease numbers                |
| <kbd>M-S ⇐ ⇒</kbd>   | Text move left and right        |

Commands that use `leader`:

|                          |                                    |
|--------------------------|------------------------------------|
| <kbd>leader-c</kbd>      | Change case setting                |
| <kbd>leader-w</kbd>      | Toggle whole word search           |
| <kbd>leader-t</kbd>      | Transpose                          |
| <kbd>leader-a</kbd>      | Align cursors                      |
| <kbd>leader-s</kbd>      | Split regions with pattern         |
| <kbd>leader-f</kbd>      | Filter regions with pattern        |
| <kbd>leader-e</kbd>      | Transform regions with expression  |
| <kbd>leader-r</kbd>      | Rewrite last pattern               |
| <kbd>leader-m</kbd>      | Merge regions                      |
| <kbd>leader-d</kbd>      | Duplicate regions                  |
| <kbd>leader-"</kbd>      | Show VM registers                  |
| <kbd>leader-\`</kbd>     | Tools menu                         |
| <kbd>leader-C</kbd>      | Case conversion menu               |
| <kbd>leader-S</kbd>      | Search menu                        |
| <kbd>leader-M</kbd>      | Toggle Multiline                   |
| <kbd>leader-F1</kbd>     | Help                               |
| <kbd>leader-Space</kbd>  | toggle VM mappings                 |
| <kbd>leader-Enter</kbd>  | toggle 'Only' mode                 |

More commands that use `leader`:

|                      |                                   |
|----------------------|-----------------------------------|
| <kbd>leader-z</kbd>  | Run Normal                        |
| <kbd>leader-v</kbd>  | Run Visual	                       |
| <kbd>leader-x</kbd>  | Run Ex	                           |
| <kbd>leader-Z</kbd>  | Run Last Normal                   |
| <kbd>leader-V</kbd>  | Run Last Visual                   |
| <kbd>leader-X</kbd>  | Run Last Ex                       |
| <kbd>leader-@</kbd>  | Run Macro	                       |
| <kbd>leader--</kbd>  | Shrink regions by 1               |
| <kbd>leader-+</kbd>  | Enlarge regions by 1              |
| <kbd>leader-<</kbd>  | Align by Char                     |
| <kbd>leader-></kbd>  | Align with Regex                  |
| <kbd>leader-n</kbd>  | Numbers (insert)                  |
| <kbd>leader-N</kbd>  | Numbers (append)                  |
| <kbd>leader-0n</kbd> | Numbers (insert) (start from 0)   |
| <kbd>leader-0N</kbd> | Numbers (append) (start from 0)   |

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

    let g:VM_maps['Find Under'] = ''                    " disable find under

Note that if you use `,` as `VM_leader`, you should remap the `,` VM key, because
otherwise you'll have a delay when using `,`. For example:

```vim
let g:VM_leader = ','
let g:VM_maps['Motion ,'] = ',,'
```

----------------------------------------

## Undo and Redo

This feature is not yet enabled by default: with it you can undo/redo changes made in VM,
and the regions will be restored as well. You have to map the commands to make it work.

```
let g:VM_maps["Undo"] = 'u'
let g:VM_maps["Redo"] = '<C-r>'
```

----------------------------------------

## Full mappings list

Mappings with `\\` are meant prefixed by the `VM_leader`. These permanent mappings are
enabled by default:

```vim
let g:VM_maps['Find Under']                  = '<C-n>'
let g:VM_maps['Find Subword Under']          = '<C-n>'
let g:VM_maps["Select All"]                  = '\\A' 
let g:VM_maps["Start Regex Search"]          = '\\/'
let g:VM_maps["Add Cursor Down"]             = '<C-Down>'
let g:VM_maps["Add Cursor Up"]               = '<C-Up>'
let g:VM_maps["Add Cursor At Pos"]           = '\\\'

let g:VM_maps["Visual Regex"]                = '\\/'
let g:VM_maps["Visual All"]                  = '\\A' 
let g:VM_maps["Visual Add"]                  = '\\a'
let g:VM_maps["Visual Find"]                 = '\\f'
let g:VM_maps["Visual Cursors"]              = '\\c'
```

You can disable them by setting:

    let g:VM_default_mappings = 0

These permanent mappings are not enabled by default. The mapping provided is an example:

```vim
let g:VM_maps["Select l"]                    = '<S-Right>'
let g:VM_maps["Select h"]                    = '<S-Left>'
let g:VM_maps["Select Cursor Down"]          = '<M-C-Down>'
let g:VM_maps["Select Cursor Up"]            = '<M-C-Up>'

let g:VM_maps["Erase Regions"]               = '\\gr'

let g:VM_maps["Mouse Cursor"]                = '<C-LeftMouse>'
let g:VM_maps["Mouse Word"]                  = '<C-RightMouse>'
let g:VM_maps["Mouse Column"]                = '<M-C-RightMouse>'

```


These buffer mappings are enabled by default:

```vim
let g:VM_maps["Switch Mode"]                 = '<Tab>'

let g:VM_maps["Find Next"]                   = ']'
let g:VM_maps["Find Prev"]                   = '['
let g:VM_maps["Goto Next"]                   = '}'
let g:VM_maps["Goto Prev"]                   = '{'
let g:VM_maps["Seek Next"]                   = '<C-f>'
let g:VM_maps["Seek Prev"]                   = '<C-b>'
let g:VM_maps["Skip Region"]                 = '<C-s>'
let g:VM_maps["Alt Skip"]                    = 'q'
let g:VM_maps["Remove Region"]               = 'Q'
let g:VM_maps["Invert Direction"]            = 'o'
let g:VM_maps["Find Operator"]               = "m"
let g:VM_maps["Surround"]                    = 'S'

let g:VM_maps["Tools Menu"]                  = '\\`'
let g:VM_maps["Show Registers"]              = '\\"'
let g:VM_maps["Case Setting"]                = '\\c'
let g:VM_maps["Toggle Whole Word"]           = '\\w'
let g:VM_maps["Transpose"]                   = '\\t'
let g:VM_maps["Align"]                       = '\\a'
let g:VM_maps["Duplicate"]                   = '\\d'
let g:VM_maps["Rewrite Last Search"]         = '\\r'
let g:VM_maps["Merge Regions"]               = '\\m'
let g:VM_maps["Split Regions"]               = '\\s'
let g:VM_maps["Remove Last Region"]          = '\\q'
let g:VM_maps["Case Conversion Menu"]        = '\\C'
let g:VM_maps["Search Menu"]                 = '\\S'

let g:VM_maps["Run Normal"]                  = '\\z'
let g:VM_maps["Run Last Normal"]             = '\\Z'
let g:VM_maps["Run Visual"]                  = '\\v'
let g:VM_maps["Run Last Visual"]             = '\\V'
let g:VM_maps["Run Ex"]                      = '\\x'
let g:VM_maps["Run Last Ex"]                 = '\\X'
let g:VM_maps["Run Macro"]                   = '\\@'
let g:VM_maps["Align Char"]                  = '\\<'
let g:VM_maps["Align Regex"]                 = '\\>'
let g:VM_maps["Numbers"]                     = '\\n'
let g:VM_maps["Numbers Append"]              = '\\N'
let g:VM_maps["Zero Numbers"]                = '\\0n'
let g:VM_maps["Zero Numbers Append"]         = '\\0N'
let g:VM_maps["Shrink"]                      = "\\-"
let g:VM_maps["Enlarge"]                     = "\\+"

let g:VM_maps["Toggle Block"]                = '\\<BS>'
let g:VM_maps["Toggle Only This Region"]     = '\\<CR>'
let g:VM_maps["Show Help"]                   = '\\<F1>'
let g:VM_maps["Toggle Multiline"]            = '\\M'
let g:VM_maps["Visual Subtract"]             = '\\s'

```

Other mappings:

```vim
let g:VM_maps["D"]                           = 'D'
let g:VM_maps["Y"]                           = 'Y'
let g:VM_maps["x"]                           = 'x'
let g:VM_maps["X"]                           = 'X'
let g:VM_maps["J"]                           = 'J'
let g:VM_maps["~"]                           = '~'
let g:VM_maps["Del"]                         = '<del>'
let g:VM_maps["Dot"]                         = '.'
let g:VM_maps["Increase"]                    = '<C-a>'
let g:VM_maps["Decrease"]                    = '<C-x>'
let g:VM_maps["a"]                           = 'a'
let g:VM_maps["A"]                           = 'A'
let g:VM_maps["i"]                           = 'i'
let g:VM_maps["I"]                           = 'I'
let g:VM_maps["o"]                           = '\\o'
let g:VM_maps["O"]                           = '\\O'
let g:VM_maps["c"]                           = 'c'
let g:VM_maps["C"]                           = 'C'
let g:VM_maps["Yank"]                        = 'y'
let g:VM_maps["Delete"]                      = 'd'
let g:VM_maps["Replace"]                     = 'r'
let g:VM_maps["Replace Pattern"]             = 'R'
let g:VM_maps["p Paste Regions"]             = 'p'
let g:VM_maps["P Paste Regions"]             = 'P'
let g:VM_maps["p Paste Vimreg"]              = '\\p'
let g:VM_maps["P Paste Vimreg"]              = '\\P'
```

These buffer mappings are not enabled by default. The mapping provided is an example:

```vim
let g:VM_maps["Undo"]                        = 'u'              "undo last and reselect
let g:VM_maps["Redo"]                        = '<C-r>'          "redo last and reselect
let g:VM_maps["Erase Regions"]               = '\\gr'
let g:VM_maps["Alt Prev"]                    = '<F2>' 	        "same as Goto Next
let g:VM_maps["Alt Next"]                    = '<F3>' 	        "same as Goto Prev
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
