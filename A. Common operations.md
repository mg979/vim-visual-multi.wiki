
Deleting and yanking work in cursor/extend mode as they would in normal/visual mode, that is, expecting a motion or not.

Besides that, when deleting/yanking text, you are filling not only the unnamed register (you can use an explicit register as well), but also a special register that is stored in the *g:VM.registers* global variable. This variable holds a dictionary, where each key is a register, and the values are lists of text, one for each yanked region. *VM registers persist after VM has been exited, except the default register*.

If yanking/deleting more regions, text is converted to a specific type before being saved to a vim register:

| | |
|-|-|
|single region| `v` |
|multiline| `V` |
|multiple regions | `block`|

-----------------------------------

#### Pasting

Pasting follows some special rules:

* if no regions have been yanked in VM, and there's no set VM register, all regions are replaced by the contents of the default/chosen vim register.

* if multiple regions have been yanked in VM, VM will paste as many regions it can:

  - if the current number of regions/cursors is higher than the yanked regions, some regions will be left unaltered

  - if it's lower, some yanked text won't be pasted

-----------------------------------

#### Find all

![Imgur](https://i.imgur.com/mCqWttW.gif)
![Imgur](https://i.imgur.com/QeWOPv6.gif)

You can select all occurrences of a given text by pressing <kbd>M-A</kbd>

* if pressed in normal mode with no region under the cursor, it will select all occurrences of the word under it, and only whole word matches will be accepted. 

* if pressed in visual mode, it will select the escaped pattern of the visually selected text.
 
* if pressed while a selection is under the cursor, it will re-use the pattern of the selection: if this pattern is a regex (because the region has been selected through a regex search), all occurrences of that pattern will be selected.
