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

Here is an example of loading the ruby collection, which ships with Viper:

```
# Load the ruby snippet collection
load ruby ruby
```

By convention, the collection is named the same as the file. The above command would look for
viper/config/ruby.json and load it to the collection :ruby for use anytime later.

