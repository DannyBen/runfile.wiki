Runfile is designed to help you create both project specific command
line tools, and system wide command line applications.

**Project Runfiles** are simply named **Runfile** and can only be 
accessed in the same directory they live in.

**Named Runfiles (*.runfile)** can exist in several places:

- `*.runfile` in the current folder or sub folders
- `~/runfile/**/*.runfile`
- `/etc/runfile/**/*.runfile`
- `*.runfile` anywhere in the PATH (or sub folders)

When you execute `run`, this is what happens:

- If there is a file called __Runfile__ in the current directory, 
  we will use it.
- If not, search for __*.runfiles__ in the runfile search directories and 
  subdirectories.
- If one or more were found, show a list of all of them.




## Using a project Runfile ##

	$ cd /your/project

	$ run make
	Runfile created.

	$ run
	Usage:
	  run command <arg> [--flag]
	  run (-h|--help|--version)

	$ run command hello
	Command running...

	$ cat Runfile
	summary "Application description"
	version "0.1.0"

	usage  "command <arg> [--flag]"
	help   "Help line for command"
	option "-f --flag", "Help text for option"
	action :command do |args|
	  say "Command running..."
	end


## Using a Named Runfile ##

	$ cd /your/project

	$ run make greet
	greet.runfile created.

	$ run
	Runfile engine v0.4.0

	Tip: Type 'run make' or 'run make name' to create a runfile.
	For global access, place named.runfiles in ~/runfile/ or in /etc/runfile/ or 
	anywhere in the PATH.

	  run greet ........................ /path/to/file

	$ run greet
	Usage:
	  run greet command <arg> [--flag]
	  run greet (-h|--help|--version)

	$ cd /usr/local/bin    # or anywhere in the path you can write to

	$ run make hotdog
	hotdog.runfile created.

	$ run
	Runfile engine v0.4.0

	Tip: Type 'run make' or 'run make name' to create a runfile.
	For global access, place named.runfiles in ~/runfile/ or in /etc/runfile/ or 
	anywhere in the PATH.

	  run greet ........................ /path/to/file
	  run hotdog ....................... /path/to/file


## Ignoring the local Runfile ##

In case you using both local Runfiles and global named runfiles, you may find
yourself in a situation where you are trying to run a named runfile from a 
folder that contains a local Runfile.

The local Runfile will take precedence and not allow access to your global 
runfiles. 

To overcome this issue, **use `run!` instead of `run`**.

The `run!` command will ignore the local Runfile and only look for 
named runfiles.
