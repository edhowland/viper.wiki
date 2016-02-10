# Snippets

A snippet is a simple code templatethat be invoked via the tab key. This works like command completion
in bash. When you type an abbreviation like 'def' and press TAB, Viper looks up this string in the currently loadedsnippet collection.
If found, the snippet template is expanded in the current buffer. 

You can load snippet collections at anytime, including in a .viperrc file. You can also create a new snippet collection and assign snippets in it.
Finally, you can dump this collection into a configuration file for use in future editing sessions.

## Snippet Collection files

Snippets are stored (for now) in viper/config/*.json. Each key of this JSON file is the name of the snippet
and the same string as that invokeed by pressing the TAB key. The value of each entry is the string that gets expanded when the snippet is applied to the current buffer.
A snippet collection can be loaded via the load command which takes the form 'load collection file'. The collection is the
name of the snippet collection referenced by Viper elsewhere. E.g. the 'ruby' collection referes to snippets
in the :ruby collection. The file is the name of the snippets file in 'viper/config'. The .json extension is assumed.
By convention, snippet collections and the filenames are the same in the 'load' and 'dump' commands. Again, the '.json' extensionis assumed.

Here is an example of loading the ruby collection, which ships with Viper:

```
# Load the ruby snippet collection
load ruby ruby
```

By convention, the collection is named the same as the file. The above command would look for
viper/config/ruby.json and load it to the collection :ruby for use anytime later.

## Viper commands for Snippets

Viper has a number of commands for dealing with snippets. We have already seen the 'load'
command above. This section lists some more for creating, applying and editing snippets.

### snip

The 'snip' command assigns the contents of a buffer to a label in a particular snippet collection. 
To start, you should have the text to be expanded as the content of some buffer. The best place to start is with a new
scratch bufffer. Once you are satisfied with text to be expanded, use the 'snip' command to assign it a label in a defined collection..

Let's look at a simple walkthrough:

```
# Create a new scratch buffer:
new

# Enter the text of the snippet, in this case h6 in the markdown collection

###### ^.

# Now save this in the markdown collection with the label 'h6'
snip h6 markdown
```

At this point it is live, so we should be able to use it:

```
# Open a markdown file:
o file.md
# Now invoke the snippet:
h6Tab
# You should see this:
###### _
```
The snippet has been expanded in the file buffer: 'file.md'.  The cursor is positioned at the first tab point (caret period: ^.).


### Tab Points

Whenever a snippet is expanded into a buffer, any tab points are where the cursor is going to land.
You can set these points by placing the sequence caret period (^.)  in the text to be expanded. anytime the user presses
Tab key after the snippet has been expanded, it will advance the cursor to next tab point.

Here is a longer example in the 'ruby' collection:

```
if ^.
  ^.
else
  ^.
end

```

This snippet could be labeled 'ife' for if/else expansion. The first tab point is consummed after the snippet has been expanded.
The second one is consummed after the user enters the first expression, and presses Tab.

## dump

The 'dump' command is used to save the entire current snippet collection to disk. It is saved in JSON format. The '.json' extension is assumed, as with the 'load' command.


Here is an example interaction. Note we first use the snip command to save some snippet into the collection for an example.

```
# First save some snippet text into the collection, for example, the above if/else text
snip ife ruby
# Now save it to disk:
dump ruby ruby
```

Note: the snippet file is named the same as the collection. In this case, ''ruby', and 'ruby'.
This is by convention, and matches the 'load' command above.

## sedit

The 'sedit' grabs the text from a an existing snippet into a buffer for editing.

Here is an example of a complete edit session:

```
# first get a new empty scratch buffer
new
# Now load the above if/else snippet. (Note: we are going to make a new snippet: if/elsif/else: ifelif
sedit ife ruby
# Now add an additional clause:
if ^.
  ^.
elsif ^.
  ^.
else
  ^.
end
# Now save it to the 'ruby' collection:
snip ifelif ruby
# Now save the 'ruby' collection:
dump ruby ruby
```

You can see the load, edit, test, save cycle with the above example.

## list

The 'list' command lists the the available snippets for a snippet collection.

```
list markdown
nd list markdown
Available snippets for markdown
para
code
h1
h2
h3
bullet
link
h4
h5
h6

```

## slist

The 'slist' commands, list all loaded snippet collections:

```
slist
 Snippet Collections are:
default
ruby
spec
markdown
rubocop

```

## File Associations

Snippet collections can be associatedwith a file name pattern. E.g. files named with the '.rb' extension can be associated with the 'ruby' collection.
If you are editing a file with such a file association in effect, those snippets are available to the Tab expansion without having to name them otherwise. For example, if editing 'file.rb',
pressing Tab after 'sef' will expand the snippet labeled 'def' from the 'ruby' collection because it is 
associated via the '.rb' extension.

For more on file associations, see: [File Associations](FileAssociations)

## apply

The 'apply' command performs a snippet expansion from a given snippet collection.
This allows to use and test out snippets from collections, not currently in the current file association.

For example, assume we are editing a MiniSpec file, and we are in the 'spec' file association, but we want to expand a 'ife' snippet from the 'ruby' collection:

```
apply ife ruby
```

The above commandwill expand the 'ife' snippet from the 'ruby' collection in the current buffer
at the cursor, despite that we are editing a file associated with the 'spec' collection.

^.