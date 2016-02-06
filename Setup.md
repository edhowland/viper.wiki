# Setup

This page lists some things you might want to do before using Viper in your daily workflow.

## Create a '.viperrc'

When Viper first starts, it looks for any files named '.viperrc' first in the user's
home directory: '~' and next in the current directory. 
Since Viper does not yet include any setup code, you should consider
creating at least the '~/.viperrc' file yourself. (Note: You can use Viper to create this file.)


Here is a listing of my ~/.viperrcfile to get you started:

```
load ruby ruby # Loads the Ruby snippet collection
assocx .rb ruby # Associates .rb files with Ruby snippet collection
load spec spec
assocf /.+_spec\.rb/ spec
load markdown markdown
assocx .md markdown
load rubocop rubocop
```

^.