# Commands

Viper is an audible only editor, not  GUI. It is meant to work in a Unix shell environment, and thus, it does not have a menu system. Instead, it uses a Command system
similar to that used in Vim.

This page lists most of the Viper commands available with the Command key chord.

### The Command Chord

The Command entry area is invoked with the following key chord:

Meta+semicolon

# On this page

- [Editor Commands](#Editor_Commands)
- [Buffer Commands](#Buffer_Commands)



## Editor Commands

Command q -  Exits the editor. You will be asked to save any unsaved changes to your buffer, if a File Buffer.  
Command q exclaim - Quits the editor without asking to save any unchanged buffers.  
Command n - Rotates the Buffer Ring.  
Command p - Rotates the Buffer Ring backwards.  

## Buffer Commands

Command w - Writes the current File Bufferto its filename.  
Command w filename - Writes the current buffer to a new file name.  
Command rew exclaim - (rew!) Restores the current buffer from the original file.  
Command o filename - Opens a new File Buffer with this filename, reading it if it exists. 
Command r filename - Reads the contents of the current filename and inserts it into the current buffer at the cursor.  
Command k exclaim - (k!) Deletes the current buffer from the Buffer Ring. The next Buffer is now the current Buffer.  
Command new - Opens a new Scratch Buffer and makes it the current buffer. Press Control+t to return to the previous buffer.


## Cursor Movement Commands

Command g line number - (g line) Goto the beginning of the line number if it exists.  
Command goto position - Gotos the exact cursor position in the buffer if it exists.


## Copy Commands

Command yank - Yanks the contents of the current into the clipboard.



## Snippet Commands

The Snippet commands are listed in full on this page: [Snipptes](Snippets)


## File Association Commands 

Commands for associating File Buffers are listed here: [File Associations](FileAssociations)


## Misc. Commands

These commands are in not particular category or any special order.

Command report - Reports the name of the current buffer and several of its current attributes. Can also be invoked via the Function Key 2.  

## System Commands

Command check - Performs a Ruby syntax check on the current buffer.  
Command lint - Invokes the Little Linter on the contents of the current buffer. Opens a new Scratch Buffer with its repor if any errors, warnings are found.  
Command pipe - Pipes the contents of the current buffer to a system program. The stdout of this program and stderr are reported.  
Command pipe exclaim - (pipe!) The contents of the current buffer are piped to a system program and the stdout of that program are replaced in the current buffer. This can be useful to indent a source file.  
Command r! program - Invokes the program and inserts its stdout into the current buffer at the cursor.



## SimpleCov Commands

Viper can be used with the SimpleCov Ruby code coverage tool. This section lists commands that are used in association with a SimpleCov report in JSON format.


Command cov_report

Command load_cov pathane - Loads a SimpleCov report in JSON format. The '.json' extension is assumed.  
Command cov_report - Creates a new Scratch Buffer and formats the loaded SimpleCov JSON report. Press Control+t to return to the previous buffer.  
Command cov - Creates a new Scratch Buffer and loads it with the SimpleCov report for the file in the current buffer, if any exists.  