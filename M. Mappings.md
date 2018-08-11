
* [Options and customization](#options-and-customization)
	* [Help inside VM](#help-inside-vm)
	* [Options](#options)
	* [Meta keys](#meta-keys)
	* [Leader](#leader)
	* [Customization](#customization)
* [Some commonly used mappings](#some-commonly-used-mappings)
* [Full mappings list](#full-mappings-list)

## Options and customization

----------------------------------------

#### Help inside VM

*Important*: some mappings you can read in this wiki (especially in pages other than this one) may be outdated. This is even more true for pictures, so don't trust pictures for mappings.

You can press <kbd>F1</kbd> after VM has started, this will show you tables with all your currently active keybindings (also your custom ones).

----------------------------------------

#### Options

| Option           | Description    | Default        | 
|------------------|----------------|----------------| 
| `g:VM_no_meta_mappings`      |  Alternative mappings that don't use meta keys | 0 (gvim/nvim), 1 (vim) |
| `g:VM_default_mappings`      |  you should have them enabled                       | 1 |
| `g:VM_sublime_mappings`      |  mappings will mimic (more or less) Sublime Text's keybindings | 0 |
| `g:VM_extended_mappings`     |  extra [mappings](https://github.com/mg979/vim-visual-multi/wiki/X.-Customization#extended-mappings) (`gw`, `gW`)                      | 0 |

----------------------------------------

#### Meta keys

If `g:VM_no_meta_mappings` is enabled, mappings that use Alt key will be replaced.  
This setting is disabled by default in Neovim/GVim/MacVim, enabled otherwise.

Examples:

* Add cursors up/down: `C-Up`/`C-Down`
* Select all: `<leader>A`

----------------------------------------

#### Leader

If you use Spacebar as leader, all VM mappings that usually use \<leader> will use \\ instead. This happens because `Space` is used to toggle VM mappings inside VM itself, and it can't be remapped.

If you prefer another leader (not `Space`), set the option:

	let g:VM_leader = {new VM leader}

----------------------------------------

#### Customization

You can customize a lot of the default mappings. See the complete list at the end of this page.

Initialize mappings dictionary, in your `.vimrc`:

```vim
let g:VM_maps = {}
```

If you don't want all Sublime mappings, but just a few, add for example:

```vim
let g:VM_maps["Select l"]           = '<S-Right>'
let g:VM_maps["Select h"]           = '<S-Left>'
let g:VM_maps["Select Cursor Down"] = '<M-C-Down>'
let g:VM_maps["Select Cursor Up"]   = '<M-C-Up>'
```

If on the contrary you want to enable a whole group, but disable a specific mapping, set it to an empty string:

```vim
let g:VM_maps["Erase Regions"]         = ''
```

In this example, assuming `g:VM_sublime_mappings` is enabled, `C-n` will be used instead of `C-d`, restoring the default mapping.

```vim
let g:VM_maps['Find Under']         = '<C-n>'
let g:VM_maps['Find Subword Under'] = '<C-n>'
```

These mappings are not active by default, you'll have to map them yourself:

```vim
let g:VM_maps["Erase Regions"]      = 'gr'
let g:VM_maps["Add Cursor At Word"] = 'g<cr>'
```

----------------------------------------

## Some commonly used mappings

Where a column is empty, mappings from the previous columns are still valid.

To start VM:

|  meta                            |  no meta                         |      sublime                     |                                                                       | 
|----------------------------------|----------------------------------|----------------------------------|-----------------------------------------------------------------------| 
| <kbd>C-n</kbd>                   |                                  | <kbd>C-d</kbd>                   | adds a word under cursor, keep pressing to find next occurrence       | 
| <kbd>M-j</kbd> / <kbd>M-k</kbd>  | <kbd>C</kbd> <kbd>⇑⇓</kbd>       |                                  | start adding cursors downwards/upwards, skipping empty lines          | 
|                                  |                                  | <kbd>M-C</kbd> <kbd>⇑⇓</kbd>     | similar to M-j/M-k, but it starts in extend mode                      | 
|                                  |                                  | <kbd>S</kbd> <kbd>⇐ ⇒</kbd>      | start selecting left or right, one char at a time                     | 
| <kbd>g/</kbd>     	           |                                  |                                  | start regex search                                                    |
| <kbd>g\<Space></kbd>    	   |                                  |                                  | add cursor at position                                                |
| <kbd>M-S-A</kbd>    	           | <kbd>\<leader>A</kbd>            |                                  | select all                                                |

----------------------------------------

After VM has started, these are also available:

|                      |                   |                            |
|----------------------|-------------------|----------------------------|
| <kbd>]</kbd>         | <kbd>F3</kbd>     | find next                  |
| <kbd>[</kbd>         | <kbd>F2</kbd>     | find previous              |
| <kbd>}</kbd>         |                   | goto next                  |
| <kbd>{</kbd>         |                   | goto previous              |
| <kbd>\<C-f></kbd>    |          	   | seek next	  		|
| <kbd>\<C-b></kbd>    |              	   | seek previous	  	|
| <kbd>q</kbd>         | <kbd>C-s</kbd>    | skip and go to next        |
| <kbd>Q</kbd>         |                   | remove region under cursor |
| <kbd>s</kbd>         |                   | select operator            |

----------------------------------------

Other controls:

|                      |                                                                       | 
|----------------------|-----------------------------------------------------------------------| 
| <kbd>motions</kbd>   | move cursors (cursor mode) or extend selection (extend mode)          |
| <kbd>Tab</kbd>       | switch between *cursor*/*extend* mode.                                |
| <kbd>Spacebar</kbd>  | disable/enable all mappings while staying in VM                       |
| <kbd>Enter</kbd>     | toggle 'Only' mode (motions will work with the current region only)   |
| <kbd>C-c</kbd>       | change case setting                                                   |
| <kbd>C-w</kbd>       | toggle whole word search                                              |

----------------------------------------

Special commands:

|                                     |                                  | 
|-------------------------------------|----------------------------------| 
| <kbd>\<leader>t</kbd>               |  Transpose                       |
| <kbd>M-S</kbd> <kbd>⇐ ⇒</kbd>       |  Text shift                      |
| <kbd>\<leader>a</kbd>               |  Align cursors                   |
| <kbd>zz</kbd> / <kbd>Z</kbd>        |  Run (Last) Normal               |
| <kbd>zv</kbd> / <kbd>zV</kbd>       |  Run (Last) Visual               |
| <kbd>zx</kbd> / <kbd>C-z</kbd>      |  Run (Last) Ex                   |
| <kbd>z@</kbd>                       |  Run Macro                       |
| <kbd>z<</kbd>                       |  Align at cursors by character   |
| <kbd>z></kbd>                       |  Align at cursors with regex     |

----------------------------------------

## Full mappings list

With their defaults.  Some are missing because you can't change them (they're
used by the plugin).

```vim
let g:VM_maps["Erase Regions"]               = ''
let g:VM_maps["Add Cursor At Pos"]           = 'g<space>'
let g:VM_maps["Add Cursor At Word"]          = ''
let g:VM_maps["Start Regex Search"]          = 'g/'
let g:VM_maps["Select All"]                  = '<M-A>' 
let g:VM_maps["Add Cursor Down"]             = '<M-j>'
let g:VM_maps["Add Cursor Up"]               = '<M-k>'

let g:VM_maps["Visual Regex"]                = 'g/'
let g:VM_maps["Visual All"]                  = '<M-A>'
let g:VM_maps["Visual Add"]                  = '<M-a>'
let g:VM_maps["Visual Find"]                 = '<C-f>'
let g:VM_maps["Visual Cursors"]              = '<C-c>'
let g:VM_maps["Visual Star"]                 = '*'
let g:VM_maps["Visual Hash"]                 = '#'
let g:VM_maps["Visual Subtract"]             = '<M-s>'

let g:VM_maps["Select Cursor Down"]          = '<M-C-Down>'
let g:VM_maps["Select Cursor Up"]            = '<M-C-Up>'
let g:VM_maps["Select j"]                    = '<S-Down>'
let g:VM_maps["Select k"]                    = '<S-Up>'
let g:VM_maps["Select l"]                    = '<S-Right>'
let g:VM_maps["Select h"]                    = '<S-Left>'
let g:VM_maps["Select w"]                    = '<C-S-Right>'
let g:VM_maps["Select b"]                    = '<C-S-Left>'
let g:VM_maps["Select Line Down"]            = '<C-S-Down>'
let g:VM_maps["Select Line Up"]              = '<C-S-Up>'
let g:VM_maps["Select E"]                    = '<M-C-Right>'
let g:VM_maps["Select BBW"]                  = '<M-C-Left>'
let g:VM_maps["Find Under"]                  = '<C-d>'
let g:VM_maps["Find Subword Under"]          = '<C-d>'
let g:VM_maps["Skip Region"]                 = '<C-s>'

let g:VM_maps["Mouse Cursor"]                = '<C-LeftMouse>'
let g:VM_maps["Mouse Word"]                  = '<C-RightMouse>'
let g:VM_maps["Mouse Column"]                = '<M-C-RightMouse>'

let g:VM_maps["Find I Word"]                 = 's]'
let g:VM_maps["Find A Word"]                 = 's['
let g:VM_maps["Find I Whole Word"]           = 's}'
let g:VM_maps["Find A Subword"]              = 's]'
let g:VM_maps["Find A Whole Subword"]        = 's['

let g:VM_maps["Switch Mode"]                 = '<Tab>'
let g:VM_maps["Toggle Block"]                = '<BS>'
let g:VM_maps["Toggle Only This Region"]     = '<CR>'

let g:VM_maps["Find Next"]                   = ']'
let g:VM_maps["Find Prev"]                   = '['
let g:VM_maps["Goto Next"]                   = '}'
let g:VM_maps["Goto Prev"]                   = '{'
let g:VM_maps["F2 Prev"]                     = '<F2>' 			"same as Goto Next
let g:VM_maps["F3 Next"]                     = '<F3>' 			"same as Goto Prev
let g:VM_maps["Seek Next"]                   = '<C-f>'
let g:VM_maps["Seek Prev"]                   = '<C-b>'
let g:VM_maps["Invert Direction"]            = 'o'
let g:VM_maps["q Skip"]                      = 'q'			"same as Skip Region
let g:VM_maps["Remove Region"]               = 'Q'
let g:VM_maps["Remove Last Region"]          = '<M-q>'
let g:VM_maps["Star"]                        = '*'
let g:VM_maps["Hash"]                        = '#'
let g:VM_maps["Merge To Eol"]                = '<S-End>'
let g:VM_maps["Merge To Bol"]                = '<S-Home>'
let g:VM_maps["Find Operator"]               = "m"
let g:VM_maps["This Motion h"]               = '<C-h>'
let g:VM_maps["This Motion l"]               = '<C-l>'
let g:VM_maps["Add Cursor Down"]             = '<M-j>'
let g:VM_maps["Add Cursor Up"]               = '<M-k>'

let g:VM_maps["Tools Menu"]                  = '<leader>x'
let g:VM_maps["Show Help"]                   = '<F1>'
let g:VM_maps["Show Registers"]              = '<leader>"'
let g:VM_maps["Toggle Debug"]                = '<C-x><F12>'
let g:VM_maps["Case Setting"]                = '<c-c>'
let g:VM_maps["Toggle Whole Word"]           = '<c-w>'
let g:VM_maps["Case Conversion Menu"]        = '<leader>c'
let g:VM_maps["Search Menu"]                 = '<leader>S'
let g:VM_maps["Rewrite Last Search"]         = '<leader>r'
let g:VM_maps["Toggle Multiline"]            = 'M'

let g:VM_maps["Surround"]                    = 'S'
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

let g:VM_maps["Select Cursor Down"]          = '<M-C-Down>'
let g:VM_maps["Select Cursor Up"]            = '<M-C-Up>'
let g:VM_maps["Select Line Down"]            = '<C-S-Down>'
let g:VM_maps["Select Line Up"]              = '<C-S-Up>'
let g:VM_maps["Select j"]                    = '<S-Down>'
let g:VM_maps["Select k"]                    = '<S-Up>'
let g:VM_maps["Select l"]                    = '<S-Right>'
let g:VM_maps["Select h"]                    = '<S-Left>'
let g:VM_maps["This Select l"]               = '<M-Right>'
let g:VM_maps["This Select h"]               = '<M-Left>'
let g:VM_maps["Select e"]                    = '<C-Right>'
let g:VM_maps["Select ge"]                   = '<C-Left>'
let g:VM_maps["Select w"]                    = '<C-S-Right>'
let g:VM_maps["Select b"]                    = '<C-S-Left>'
let g:VM_maps["Select E"]                    = '<M-C-Right>'
let g:VM_maps["Select BBW"]                  = '<M-C-Left>'
let g:VM_maps["Shift Right"]                 = '<M-S-Right>'
let g:VM_maps["Shift Left"]                  = '<M-S-Left>'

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
