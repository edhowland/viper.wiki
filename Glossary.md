# Glossary

This page lists some of the terms used elsewhere in this guide 

## Terms

- Association - A Buffer can be associated with a Snippet Collection. Use Function Key 2 to hear which association is in effect for the current buffer.
- Buffer - The internal contents of a a text editing area. Can be a File Buffer, Scratch Buffer or a Command Entry buffer.
- Buffer Ring - Viper has many Buffers in play at any time. These are stored in a ring collection.
- Command - An identifier for any named editor or Buffer action that is invoked via the Command Entry Buffer.
- Command Entry Buffer - Invoked with the Meta+semicolon chord, an area where commands can be entered. (Currently, only one command can be entered at a time.) Use the Up key to retrieve any previously entered commands.
- Current Buffer - The Buffer at the head of the Buffer Ring. Where all editor actions will be performed.
- Cursor - The virtual position between two adjacent characters in a buffer. There is one cursor for every buffer.
- File Buffer - A Buffer that contains the contents of a file. The file contents may be empty if a new File Buffer.
- JSON - Javascript Object Notation. A file format used to store Viper configuration and communicate with other tools.
- Litlle Linter - A simple linter tool. Do not rely on this, use Rubocop instead.
- Scratch Buffer - A Buffer that text can be inserted, deleted, copied and pasted, but is not associated with any file.
- Snippet - A chunk of text that be inserted in the current bufferwhen the Tab key is pressed and a recognized Snippet Name exists to the immediate left of the Cursor.
- Snippet Collection - A collection of Snippets that are associated with the current buffer.  Snippet Collections are named 'ruby', 'spec' and 'markdown'. If no collection is in effect, it is the 'default' collection.
- Snippet Name - The identifier of the current Snippet. E.g. 'def' refers to the Snippet 'def' in the 'ruby' collection.
- Tab Point - The character sequence Caret Period is a Tab Point. The cursor will be advancedto this point when a Snippet is expanded in the current buffer. Also, whenever the Tab key is pressed and further Tab Points exist ahead of the current cursor.

