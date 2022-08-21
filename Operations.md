# Operations

This page describes basic operations of the Viper source code editor.

## Editor Process

### Exiting the editor

You can exit the editor at any time with Control+q. You can exit and save the current buffer, or exit without saving. There are many other ways to exit the editor:

Control+q: Quit and be asked to save the current buffer if dirty.  
Command: q!  
Command: wq - Write the current buffer and exit.  
Escape ZZ - Write the current buffer and exit.  
Control+s, Control+q - Save the current buffer and exit.

## Writing and saving the buffer


Control+s - Save the current buffer.  
Command: w [filename] - Writes the current buffer, possibly to a new filename.  



For a complete list see [[SpecialKeys]]
## Cursor movement

This section lists ways to move around the buffer or file:

Shift+Page Up - Move to the top of the buffer.  
Shift+Page Down - Moves to the bottom of the buffer/file.  
Shift+Home - Moves to front of the line.  
Shift+End - Moves to end of the line.  


### Arrow Keys

Left  - Moves one character to the left or beginning of the buffer.  
Right  - Moves one character to the right towards to end of the buffer.  
Up  - Moves up one line. (Destination column will be lesser of previous column and line length.
Down  - Moves down one line. Destination column will  be lesser of current column and destination length.

## Insertion and Deletion

The editor is always in insert mode. Just type any printable character and it will be inserted in the buffer 
to the left of the cursor. The cursor will advance by one character. (Note: Viper does not yet have an overwrite mode.)

### Line Insertion

Tab - Inserts 2 spaces into the buffer at the current cursor position, advancing the cursor by 2 positions.

### Special Case for Tab

The Tab key behaves differently if there is a recognized snippet label to the left of the cursor position.
If that snippet can be found, the contents of the snippet are insertedinstead of 2 spaces. 
#### Tab Points

If the character sequence  Caret Period exists anywhere to the right of the cursor, the cursor is advanced to that tab point when the Tab key is pressed. The Tab Point is first erased so text can be inserted at that point.


Return - The Return key or Enter insrts a new line into the buffer at the current cursor position. The current line is now at column 0 on a new line line number.  
Control+o - Opens a new line below the current line. The cursor is advanced to column 0 on this new line.



### Deletion

Characters, lines, parts of lines, parts of buffers or entire buffers can be deleted.

#### Characters

Backspace - Deletes one character to the left of the cursor. Cursor moves one character left.  
Del - Deletes one character to the right of the cursor. Cursor does not change position.  


#### Lines

Meta+d d - Deletes the current line.  
Meta+d Shift+Home - Deletes to the beginning of the current line.  
Meta+d Shift+End - Deletes to end of the current line.  

#### Buffer

Meta+d Shift+Page Up - Deletes to top of the buffer. From the current cursor position.  
Meta+d Shift+Page Down - Deletes to bottom of the current buffer from the current cursor position.  
Control+a Backspace - Selects the entire buffer and deletes it. The contents are retained in the clipboard.  



## Selecting for Cut, Copy and Deletion

Function Key 4 - Sets or unsets the mark point. The current cursor position is saved. Further cursor movements select text.  
Shift+Right - Sets the mark and selects one character to the right, moving the cursor.  
Shift+Left - Sets the mark and selects one character to the left of the cursor, moving the cursor left one position.  
Control+y - Copies one line into the clipboard.  
Control+a - Selects the entire buffer.

### Cut, Copy and Paste

Control+x - Cuts the selected text, deleting it from the buffer, and placing it into the clipboard. The mark is unset after this operation.  
Control+c - Copies the selected text and places it in the clipboard. Leaves the buffer unchanged. Unsets the mark pointer.  
Control+v - Inserts the contents of the clipboard into the buffer at the current cursor.


## Searching

Control+f - Enters search mode. enter text to be searched forward. Press Return when done. Cursor will move to the left of the found text, if found.  
Control+r - Enters search mode for searching backward in the buffer. Press Return when done.  
Control+g - Repeats the last search in the current search direction.  

### The search buffer

When in the search mode, you are in a search buffer. You can move around with the arrow keys. Also, cut, copy and pastework here as well. The advantage of this is that you can move up
to previously searched for pattern to repeat the search again.


## Undo and Redo

Control+z - Undo the last buffer action. This includes cursor movements as well.  
Control+u - Redoes the last undone action. 

### The Undo/Redo stack

Each editor action (insertion, deletion, cursor movements) are stored in a push down stack. When you press Undo (Control+z), the last action is popped of the undo stack and 
pushed into the Redo stack. Also, the effect of the last action is reversed in the buffer. Every insertion is converted into an equivilent
opposite action and performed on the current buffer on the current cursor position. Every right arrow key is changed to a left arrow etc.


## Reporting keys

Control+j - Reports the character to the right of the cursor.  
Control+k Reports the current cursor position on the current line. Zero-based.  
Control+l - Speaks the contents of the current line.  
Function Key 2 - Reports the name, position, line and current association of the current buffer.


## Buffer keys

Control+t - Rotates the current to the back of the buffer ring, making the next buffer in the ring the current buffer.    
Command n - Rotates the buffer ring forward. Performs the same action as the Control+t operation.  
Command p - Rotates the buffer ring backward. Effectivelyreversing the Control+t operation.  
Control+s - Saves the current buffer to disk, if a File Buffer.
Control+a - Selects the eintire contents of the current buffer.  
Control+p - Speaks up to the next 10 lines in the current buffer


## Help keys

Control+h - Switches to the Help Buffer. Press Control+t to return to the previous buffer.  
Function Key 1 - Performs the same action as the Control+h key, opens the Help Buffer.  
Command help - Performs the same action. I.e. Opens the Help Buffer.  
Command keys Starts the keyboard help session. Press keys to hear their editor actions. Press Control+q to return to the previous buffer.

