# Runfile Command Reference

**(TODO: to be completed)**

## Program Details

### summary

> Optional command

Define the one line application help message 

Example:

	summary "My new application"

### version

> Optional command

Specify a verion string for yoru program

Example: 

	version "0.1.0"


## Action Definition

### usage

> Optional command if the action does not have any arguments.

Specify the usage pattern of the following `action`.
This string is expected to be in any format recognized by docopt.

Examples:

	usage "command" # optional in this case
	usage "greet <name>"
	usage "run [--fast --slow]"

### help

> Optional command

Specify the help message for the following action.
This is the message that will be displaye when you execute 
`run --help`

Example: 

	help "Command help message"

### option

> Optional command unless the `usage` pattern may be ambiguous. 

Specify the help information for any of the option flags.
Also note that this is the place where you can specify that
a certain flag also has a short version.

Example: 
	
	option "-l --long", "Option help message"


### action

> This command is required

Define the actual action block that will be called.

Examples:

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

Example: 

	command "html"


## Global Functions

### say

Prints a message to screen, with support for color markers and 
partial strings.

### resay

Erase the current output line and print a new message.

### call

Call another action.

Example: `call "theme watch --all"`

