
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

----

* [Define Program Details](#define-program-details)
	* [name string](#name-string)
	* [summary string](#summary-string)
	* [version string](#version-string)
* [Define Program Actions](#define-program-actions)
	* [usage string](#usage-string)
	* [help string](#help-string)
	* [option string, description [, label]](#option-string-description--label)
	* [example string](#example-string)
	* [action name [, alias] block](#action-name--alias--block-)
	* [command string](#command-string)
	* [endcommand](#endcommand)
* [In Action Functions](#in-action-functions)
	* [say string](#say-string)
	* [resay string](#resay-string)
	* [say_status status, message, [, color]](#say_status-status-message--color)
	* [word_wrap string [, length]](#word_wrap-string--length)
	* [call string](#call-string)
	

----


Define Program Details
----------------------------------------------------------------------

### `name <string>`

Define the title of the application.  
This command is optional.

__Example:__ `name "RoadRunner"`


### `summary <string>`

Define the one line application help message.  
This command is optional.

__Example:__ `summary "My new application"`


### `version <string>`

Specify a verion string for your program.  
This command is optional.

__Example:__ `version "0.1.0"`


Define Program Actions
----------------------------------------------------------------------

### `usage <string>`

Specify the usage pattern of the following `action`.
This string is expected to be in any format recognized by docopt.

In some cases ( [compact usage example](https://github.com/DannyBen/runfile/blob/master/examples/l_compact_usage/Runfile) ) 
you may want to force-disable the usage text for the following action. 
Simply use `usage false`. 

This command is optional if the action does not have any arguments.

__Examples:__

	usage "command" 			 # The next action (:command) has no 
	                             # arguments (optional in this case)

	usage "greet <name>"         # The next action (:greet) has one
	                             # require argument, called 'name'

	usage "run [--fast --slow]"  # The next action (:run) has two 
	                             # optional flags.
	
	usage false                  # Disable usage pattern for the next 
	                             # action.


### `help <string>`

Specify the help message for the following action.
This is the message that will be displayed when you execute 
`run --help`

This command is optional.

__Example:__ `help "Greet the user with a colorful 'Hello!'"`


### `option <string>, <description> [, <label>]`

Specify the help information for any of the option flags.
This is the place where you can specify that a certain flag also has 
a short version.

Normally, the help message for all options appear under the `Options:`
caption. If you provide the third `<label>` argument, it will appear 
under a different caption.

See Also: [Options Label Example](https://github.com/DannyBen/runfile/blob/master/examples/o_options_label/Runfile)

This command is optional unless the `usage` pattern may be ambiguous. 

__Examples:__

	option "-c --color", "Show message with a color"
	option "--force", "Force delete", "Delete Options"


### `example string`

Add an example command to the general help information. 
When adding an example, the command `run --help` will show an 
`Examples:` section at the end of the help text, with all added examples.

You do not need to include the `run` or `run runfile_name` at the beginning
of your example text, it is done automatically.

See Also: [Example Command Example](https://github.com/DannyBen/runfile/blob/master/examples/q_example/Runfile)

This command is optional.

__Examples:__

	example "copy source.txt dest.txt --force"
	example "copy source.txt --here"


### `action :<name> [, :<alias>] { <block> }`

Define the actual action block that will be called.  
This command is required

__Examples:__


```ruby
# If you do not need to process any arguments:
action :command do 
	# your code here
end

# if you want to handle arguments defined in `usage`:
action :command do |args|
	# your code here
	# access any argument with arg['--flagname'] or arg['<arg>']
end

# If you wish to use commands with hyphen, simply use single quotes:
action :'drink-beer' do 
	# your code here
end

# To define an alias (shortcut) to a command, use:
action :command, :c do 
	# your code here
end
```
See Also: [Alias Example](https://github.com/DannyBen/runfile/blob/master/examples/p_alias/Runfile)

### `command <string>`

The `command` command lets you define a namespace. Once you use this
command, any subsequent action will be associated with this namespace.

This is a way to create sub commands.

Call without parameter to revert back to the global namespace.

This command is optional.

__Example:__ `command "html"`

See Also: [Namespace Example](https://github.com/DannyBen/runfile/blob/master/examples/f_namespace/Runfile)


### `endcommand`

Alias of `command`. Intended as a syntactic sugar so that you can end
a `command 'namespace'` with `endcommand` instead of an empty 
`command`.

This command is optional.


In-Action Functions
----------------------------------------------------------------------

All these commands can be used inside your `:action` blocks.

With the exception of the `call` command, which is Runfile-specific, 
all other commands are actually provided by the 
[Colsole gem](https://github.com/DannyBen/colsole) which is already 
bundled with Runfile.

### `say <string>`

Print a message to screen, with support for color markers and 
partial strings.

End the string with a space to force the cursor to stay at the same
line (otherwise, a newline is added).

__Examples:__

```ruby
say "Hello world"
say "!txtgrn!I am green"
say "Legen... wait for it... "
say "dary"
```

### `resay <string>`

Erase the current output line and print a new message. Should be 
called only after a space terminated call to `say` to ensure the 
cursor is at the same line.


__Examples:__

```ruby
say "Downloading... "
resay "Downloaded"
```

### `say_status <status>, <message> [, <color>]`

Print a message to screen, with a colored status tag.

__Examples:__

```ruby
say_status :success, "Task completed"
say_status :error, "Task failed", :txtred
```

### `word_wrap <string> [, <length>]`

If you wish to print a string and make it wrap automatically based
on the width of the terminal, use `word_wrap`.

The function is also sensitive to any leading spaces. These will be
preserved in any wrapped line, so it is easy to print indented long 
strings.

__Examples:__

```ruby
say word_wrap("one two three four", 10)
say word_wrap("   one two three four", 10)
say word_wrap "Some long line ... that ends here"
```

### `call <string>`

Call another action. This command accepts a single string argument
which should include the command as if you type it in the command 
prompt (only without the `run` prefix).

__Example:__ `call "theme watch --all"`

See Also: [Cross Call Example](https://github.com/DannyBen/runfile/blob/master/examples/i_crosscall/Runfile)
