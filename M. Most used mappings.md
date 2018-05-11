
To start VM:

|                                              |                                                                       | 
|----------------------------------------------|-----------------------------------------------------------------------| 
| <kbd>C-d</kbd>                               | adds a word under cursor, keep pressing to find next occurrence       | 
| <kbd>M-j</kbd> / <kbd>M-k</kbd>              | start adding cursors downwards/upwards, skipping empty lines          | 
| <kbd>M-C-Down</kbd> / <kbd>M-C-Up</kbd>      | similar to M-j/M-k, but it starts in extend mode                      | 
| <kbd>S-Left</kbd> / <kbd>S-Right</kbd>       | start selecting left or right, one char at a time                     | 
| <kbd>g/</kbd>     	                       | start regex search                                                         |
| <kbd>g ␠</kbd>    	                       | add cursor at position                                                     |

----------------------------------------

After VM has started:

|                                              |                                                                       | 
|----------------------------------------------|-----------------------------------------------------------------------| 
| <kbd>]</kbd>         | find next            | 								
| <kbd>[</kbd>         | find previous            | 								
| <kbd>}</kbd>         | goto next            | 								
| <kbd>{</kbd>         | goto previous        | 								
| <kbd>q</kbd>         | skip and go to next  | 								
| <kbd>Q</kbd>         | remove region under cursor       | 								
| <kbd>s</kbd>         | select operator | 								

----------------------------------------

Other controls:

|                                              |                                                                       | 
|----------------------------------------------|-----------------------------------------------------------------------| 
| <kbd>motions</kbd>   | move cursors (cursor mode) or extend selection (extend mode)            | 								
| <kbd>Tab</kbd>       | switch between *cursor*/*extend* mode.            | 								
| <kbd>Spacebar</kbd>  | disable/enable all mappings while staying in VM            | 								
| <kbd>Enter</kbd>     | toggle 'Only' mode (motions will work with the current region only)        | 								
| <kbd>C-c</kbd>  | change case setting | 								
| <kbd>C-w</kbd>     | toggle whole word search | 								

----------------------------------------

Special commands:

|                                              |                                                                       | 
|----------------------------------------------|-----------------------------------------------------------------------| 
| <kbd>C-t</kbd> |  Transpose     |
| <kbd>M-S-⇦</kbd> / <kbd>M-S-⇨</kbd> |  Text shift     |
| <kbd>M-a</kbd> |  Align cursors     |
| <kbd>zz</kbd> / <kbd>Z</kbd>   |  Run (Last) Normal      |
| <kbd>zv</kbd> / <kbd>zV</kbd>  |  Run (Last) Visual      |
| <kbd>zq</kbd> / <kbd>C-z</kbd> |  Run (Last) Ex          |
| <kbd>z@</kbd>  |  Run Macro       |
| <kbd>z<</kbd> |  Align at cursors by character     |
| <kbd>z></kbd> |  Align at cursors with regex     |
