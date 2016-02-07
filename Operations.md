# Operations

This page describes basic operations of the Viper source code editor.

## Editor Process

### Exiting the editor

You can exit the editor at any time with Ctrl-Q. You can exit and save the current buffer, or exit without saving. There are many other ways to exit the editor:

Ctrl-Q: Quit and be asked to save the current buffer if dirty.  
Command: q!  
Command: wq - Write the current buffer and exit.  
Esc+ZZ - Write the current buffer and exit.  
Ctrl-S, Ctrl-Q - Save the current buffer and exit.

## Writing and saving the buffer


Ctrl-S - Save the current buffer.  
Command: w [filename] - Writes the current buffer, possibly to a new filename.  
## Cursor movement

This section lists ways to move around the buffer or file:

Shift+PgUp - Move to the top of the buffer.  
Shift+PgDn - Moves to the bottom of the buffer/file.  
Shift+Home - Moves to front of the line.  
Shift+End - Moves to end of the line.  


### Arrow Keys

Left Arrow - Moves one character to the left or beginning of the buffer.  
Right Arrow - Moves one character to the right towards to end of the buffer.  
Up Arrow - Moves up one line. (Destination column will be lesser of previous column and line length.
Down Arrow - Moves down one line. Destination column will  be lesser of current column and destination length.

## Insertion and Deletion

The editor is always in insert mode. Just type any printable character and it will be inserted in the buffer 
to the left of the cursor. The cursor will advance by one character. (Note: Viper does not yet have an overwrite mode.)

### Deletion

Characters, lines, parts of lines, parts of buffers or entire buffers can be deleted.

#### Characters

