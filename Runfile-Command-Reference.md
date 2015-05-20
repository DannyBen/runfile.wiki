
**Runfile is ruby**. You can write any ruby code in it as usual.

> **Tip:** To create an initial Runfile, go to a folder that does not 
> contain one already, and execute `run make`.

Runfile provides several commands to help you define your program 
and a handful of utility functions to make writing beautiful 
command line applications a breeze.

A simple Runfile looks like this ( [more examples](https://github.com/DannyBen/runfile/tree/master/examples) ):

```ruby
usage  "greet <name>"
help   "Say hello to <name>"
action :greet do |args|
	say "Hello #{args['<name>']}" 
end
```

The commands are divided to three categories:

1. Commands to specify information about the program
2. Commands to define program actions
3. Commands that can be executed in an action


Define Program Details
----------------------------------------------------------------------

### name

> Optional command

Define the title of the application.

##### Example:

	name "RoadRunner"


### summary

> Optional command

Define the one line application help message.

##### Example:

	summary "My new application"

### version

> Optional command

Specify a verion string for your program.

##### Example: 

	version "0.1.0"


Define Program Actions
----------------------------------------------------------------------

### usage

> Optional command if the action does not have any arguments.

Specify the usage pattern of the following `action`.
This string is expected to be in any format recognized by docopt.

In some cases ( [compact usage example](https://github.com/DannyBen/runfile/blob/master/examples/l_compact_usage/Runfile) ) 
you may want to force-disable the usage text for the following action. 
Simply use `usage false`. 

##### Examples:

	usage "command" # optional in this case
	usage "greet <name>"
	usage "run [--fast --slow]"
	usage false





### help

> Optional command

Specify the help message for the following action.
This is the message that will be displaye when you execute 
`run --help`

##### Example: 

	help "Command help message"

### option

> Optional command unless the `usage` pattern may be ambiguous. 

Specify the help information for any of the option flags.
Also note that this is the place where you can specify that
a certain flag also has a short version.

##### Example: 
	
	option "-l --long", "Option help message"


### action

> This command is required

Define the actual action block that will be called.

##### Examples:

If you do not need to process any arguments:

```ruby
action :command do 
	# your code here
end
```

if you want to handle arguments defined in `usage`:

```ruby
action :command do |args|
	# your code here
	# access any argument with arg['--flagname'] or arg['<arg>']
end
```

If you wish to use commands with hyphen, simply use single quotes:

```ruby
action :'drink-bear' do 
	# your code here
end
```

### command

> Optional command

The `command` command lets you define a namespace. Once you use this
command, any subsequent action will be associated with this namespace.

This is a way to create sub commands.

Call without parameter to revert back to the global namespace.

##### Example: 

	command "html"

See Also: [Namespace Example](https://github.com/DannyBen/runfile/blob/master/examples/f_namespace/Runfile)

### endcommand

> Optional command

Alias of `command`. Intended as a syntactic sugar so that you can end
a `command 'namespace'` with `endcommand` instead of an empty 
`command`.

In-Action Functions
----------------------------------------------------------------------

All these commands can be used inside your `:action` blocks.

With the exception of the `call` command, which is Runfile-specific, 
all other commands are actually provided by the 
[Colsole gem](https://github.com/DannyBen/colsole) which is already 
bundled with Runfile.

### say

Print a message to screen, with support for color markers and 
partial strings.

End the string with a space to force the cursor to stay at the same
line (otherwise, a newline is added).

##### Examples:

```ruby
say "Hello world"
say "!txtgrn!I am green"
say "Legen... wait for it... "
say "dary"
```

### resay

Erase the current output line and print a new message. Should be 
called only after a space terminated call to `say` to ensure the 
cursor is at the same line.

##### Examples:

```ruby
say "Downloading... "
resay "Downloaded"
```

### word_wrap

If you wish to print a string and make it wrap automatically based
on the width of the terminal, use `word_wrap`.

The function is also sensitive to any leading spaces. These will be
preserved in any wrapped line, so it is easy to print indented long 
strings.

##### Examples:

```ruby
say word_wrap("one two three four", 10)
say word_wrap("   one two three four", 10)
```

### call

Call another action. This command accepts a single string argument
which should include the command as if you type it in the command 
prompt (only without the `run` prefix).

##### Example: 

	call "theme watch --all"

See Also: [Cross Call Example](https://github.com/DannyBen/runfile/blob/master/examples/i_crosscall/Runfile)
