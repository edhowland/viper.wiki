# File Associations

File types can be associated with editor actions like code snippets, etc.
For example, files with extensions like '.rb' or '.js' can be associated with Ruby and Javascript.
In addition, you can match associations with regular expressions matching on the directory, the file or extension part of the pathname.

## Extension matching

Use the command 'assocx' to associatee a extension with a snippet collection. 
Check out this example:
```
# Associate files ending '.rb' with the 'ruby' collection:
assocx .rb ruby
```

### Literals vs. Regular Expressions

File association commandsaccept either a literal string or a regular expression. Regular expressions must be contained within a pair of forward slashes: '/regex/'

```
# Associate a pattern for either .erb or .rb extensions.
assocx /\.e*rb/ ruby
```



## Filename associations

File name patterns can be matched with the 'assocf' command. As before with the 'assocx' command, these patterns can either be literal strings
or regular expressions. 
This is an example for the 'spec' collection, which relys on the filename pattern: xxxx_spec.rb, where 'xxx' can be any preceding filename.

```
# Associate MiniSpec files with the pattern mytest_spec.rb with 'spec'
assocf /.+_spec\.rb/ spec
```

If we have both the 'ruby' and 'spec' collections loaded, the more specific pattern 
wins out in a competetion between patterns. If the current file is named 'my_spec.rb', it will be
associated with the 'spec' collection, not the 'ruby' collection. You can always use snippets
from the 'ruby' collection with the 'apply' command. See the [Snippets](Snippets) page.
However, any other file named 'my_file.rb' will still be associated with the 'ruby' collection.



## Directory associations

The command 'assocd' can be used to associate a directory or pattern with a snippet collection. The use case for this might be a case where 
you have all your markdown files in a 'docs' directory. Maybe some of your files are using the extension '.md', and others are using 'textile' or 'markdown', etc.
You can place a '.viperrc' file in your top level or docs/ directory with the following command:

```
# Associate any files with the pattern docs/ to the 'markdown' collection
assocd %r{*/docs/} markdown
```

Note: You must use the '%r{regex}' style to use a regular expression with the 'assocd' command to disambiguate any forward slashes from the normal regular expression syntax.

In the case of a directory match, it is more specific than any file part match or extension match. The order of prioritymatches are as follows:

1. assocd - Directory match
2. assocf - File part match
3. assocx - Extension match.
