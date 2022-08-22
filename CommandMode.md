## Command Mode

Command mode is a mode of the Viper editor that can be invoked with meta + semicolon (Alt + ';').
This is similar to invoking command mode in Vi or Vim with Shift + ":", (colon).
Once in Command mode, a single line of Vish syntax can be entered and once Enter key
is pressed, the line will be evaluated in Vish command language and immediately executed.
After this has happened, you will be return to Viper editing mode.


See [[Vish]] for more information on Vish syntax.
See [[Modes]] for a fuller list of available modes in Viper

Note: They are many aliases already present in the standard Viper distribution
and many of them act like those in Vim.



## Multi statements in Command mode.

Since Vish is similar to most POSIX-like shell languages like Bash, you can easily
execute more than one statement on a single invocation of Command mode.
Each individual statement must be delimited by a ';' (semicolon), or other Vish
delimiter. See [[Vish]] for a list of these.

### Example of a multi-statement command sequence.

```
save ; exit
```

The above sequence will cause the current buffer to be saved to its filename,
and then exit Viper.

Note this can be aliased to a Vim-like command:

```
alias wq="save ; exit"
```

Then to invoke it with:

```
wq
```


Indeed, many Vim-like commands are just these simple aliases.



## Commands

See the page [[Commands]] for a fuller list.

Vish commands or commands that can be invoked in Command mode are grouped into
3 categories.

1. Viper manipulation commands like 'o': open file, save and exit
2. Filesystem commands like ls, cat, touch and .etc'
3. Buffer manipulation commands like ins: insert, beg: move to the beginning and fin: move to end of the buffer

Many of these commands take at least one argument. E.g. buffer commands must take
the current buffer as the first argument.

### Interacting with the current buffer

```
echo hello world | ins :_buf
```

The above will insert the strring "hello world" into the current buffer at the cursor.

## Filesystem commands

```
ls
echo hello world >foo.txt
touch foo.txt
rm foo.txt
pwd
```

Note the above interacts with objects in the current directory of your computer's
filesystem.  You can also interact with Viper's [[VirtualFileSystem]]

### Command substitution

Like Bash and other star nix shells, commands can be executed and their output
be replaced in place of some argument to another command.

For an example, let's say we want to get the help_key  text for some key, but we do not
know the canonical name of the key.

```
help_key :(raw - | xfkey)
```


To learn more about raw keys and the xfkey (Transform key into canonical name) command 
see the page [[RawKeyBindings]]



## Command history

Once Command mode has been invoked, the up and down arrows can be used to
navigate to other previously executed commands. This works much like command
history in Unix shells like Bash.

I often use this feature to repeat a previous command.
E.g.  When calling the 'check' command to check the syntax of some source code
in the current buffer, I just  invoke Command mode and press up arrow and then press enter.


### Editing commands in the history

You can use many of the Viper mode commands to edit the single line of Vish
syntax once you have brought into scope with the up arrow.

Consider the following use case:

You want to edit files file1.txt, file2.txt .... thru file10.txt
And you have not previously entered these on the command line when Viper was invoked.

You can do the following sequence:

- Invoke Command mode
- Enter 'o file1.txt'
- Enter/edit content of file1.txt
- Enter Command mode
- Use the up arrow to bring 'o file1.txt' back into scope.
- The cursor will be at the end of the line
- Use the left arrow 4 times to bring the letter '1' under the cursor.
- Use the del key and then insert '2'
- Finally press Enter

After this sequence you will be editing file2.txt. Repeat the sequence and replace '2'
with '3' and continue.

### Combining these techniques into an useful alias like Vim's 'wn'


```
alias wn="save; next"
```

Then invoke it with:

```
wn
```





But we can do even better than the above. Note, that the editor gives us
no audible feedback as to which buffer is being edited.

```
alias wn="save; next; buffer_name"
```

## Vish variables

It should be noted that Viper uses a lot of builtin variables.
You can use these in your onw Command mode invocations and
even create your user-defined variables.

### Assigning and dereferencing variables

This works like in most programming languages but 
Vish, it is more like Bash or other star nix shells.

#### Assigning a variable

```
foo=bar
```

#### Dereferencing a variable

```
echo :foo
```


'bar' is spoken. 

Note: To dereference a variable, use the ':' (colon)  sigil.
This sigil differs from Bash's '$' (dollar) sigil so you can see
that you are writing Vish code and not Bash code. The '$' (dollar) sigil
is restricted to future Vish syntax where you reference the operating system environment variables.

### Special Viper variables

Viper uses the convention of prefixing its internal variables with the '_'  character.

Here are some useful Viper variables

- _buf   : The current buffer
- _mode    : The current mode See [[Modes]]
- vroot : The pathname of the  of the root of the mounted virtual file system. See [[VirtualFileSystem]]
 - vhome  : The location of the Viper distribution in the local star nix file system

### Setting variables to a value temporarily

Vish allows you to set a variable that only has an effect during the current invocation of a command.
This works much like Bash. The variable is restored to its previous state
like it was never set or modified.

##### Let's see this in action

Assume you want to know a key is bound to in some other mode than the current mode ( _mode )

```
_mode=search help_key :(raw - | xfkey)
```

The above will tell you the help text for some key that you press in 'search' mode.


## Aliases

You can get a list of already previously created aliases with just the
'alias command itself.

```
alias
```

Or see the page: [[Aliases]]


Note: aliases can also reference other aliases or functions.
We will see how to combine and cross reference aliases and functions with each other in the upcoming section on functions.


## Functions

In addition to aliases, we can also define functions and call them
with parameters. As an example, say we want to run some command in the star nix shell,
and pass it some parameter.

```
function date(flags){ sh "date +:{flags}" }
```

Then to run it:

```
date "%Y-%m-%d"
```

See the page [[VishFunctions]] to explore the syntax of defining functions
in Vish and invoking them.


### Combining both functions and aliases.

For a further example, say we want to run the above type of function and insert its output
into the current buffer. There is already an existing function: 'rbang' that works like
Vim's 'r! or r exclamation point <shell-command>'.

```
alias grabdate='rbang "date +%Y-%m-%d"'
```

Then to invoke:

```
grabdate
```

The current date date will now be inserted into the current buffer at the cursor.

You might be interested as to how rbang does its work.

This function is defined in <viper home>/scripts/016_functions.vsh:

```
function rbang(cmd) { sh :cmd | ins :_buf }
```

## Binding a function or sequence of commands, functions or aliases to a hot key

First we have to mention that keys cannot be bound to simple functions or aliases
or even builtin commands. Any key bound in a mode, must be linked to a code block.

### Code blocks

A code block is any Vish code  inside curly braces. these code blocks
can be saved in a variable and then executed with the 'exec' command.

E.g. This piece of Vish syntax is totally redundant, but illustrates
how to run a code block.

```
exec { echo -n hello; echo " world" }
```

Expanding on this:

```
hw={ echo -n hello; echo " world" }
```

Then:

```
exec :hw
```

### Binding a hot key to a code block

Remember that key bindings are specific to one of Viper's modes.
Let's check if the key we want to bind is already bound.
There are 3 approaches to this:

- Function key 3 : Prompts   you to press a key and then speaks the action to which this function is bound.
- Invoke Command mode and use the help_key function and the name of a canonical key  See [[BindingRawKeys]]
- Use the 'is_bound' function inside your own functions. Given a canonical key name return true or false if it is bound in the current mode ( :_mode)

We'll just cheat and use fn_3 (function key 3)
First check if control plus p is bound:

1. Press function key 3
- Press control plus p

> no help for key ctrl_p in mode viper

Ok,  let's make a function and bind it to control plus p.

```
function ins_date() { rbang date }
```

Then test it out:

```
ins_date
```

The current date and time should appear on the line just above the  cursor.

> Sun Aug 21 15:19:44 EDT 2022

Now bind it to control plus p:


Note there must be exactly 2 code blocks given as the second and third parameters
to the 'bind' command.

All the parameters of bind

1. canonical key name. E.g. ctrl_p
2. Action code block This code block gets executed first and its output goes to Vish's standard output.
3. View code block This executed next and the output from the Action code block is piped into the  standard input for this View block.

Note: You can use the 'cat' command to send it to terminal or use 'nop' to
suppress it. In the later case, you might want to say something else.

### Our insert date function bound to the control plus p key

Note that we will suppress the spoken output and then speak the fact that
date was just inserted.

````
_mode=viper bind ctrl_p { ins_date } { nop; echo date inserted }
```


Now test it out.

- Press control plus p (ctrl_p)

You should hear:

> date inserted

And the text of the current date and time  should appear on the line above the cursor.


## Making these new functionalities more permanent

Any Vish command, alias or function can be written
into your '~/.viperrc'  command file.
Since this is a proper Vish syntax type of file, you can extend functions to
be across multiple lines, if needed.

## Further reading

To learn more about the command mode's commands, syntax, aliases and functions, see the following:

- [[Vish]]
- [[VishBuiltins]]
- [[VishFunctions]]
- [[VishAliases]]






## Proceed to the next exciting topic [[Searching]]
