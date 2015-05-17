Runfile is designed to help you create both project specific command
line tools, and system wide command line applications.

**Project Runfiles** are simply named **Runfile** and can only be 
accessed in the same directory.

**Named Runfiles (*.runfile)** can exist either in the current directory
or anywhere in the PATH.

When you execute `run`, this is the lookup order:

* If there is a file named **Runfile** in the current directory, use 
  it.
* If not, search the current directory and all directories in the 
  PATH for ***.runfile**.
* If any ***.runfile**s were found, the `run` command will show a list
  of all of them.

Using a project Runfile
----------------------------------------------------------------------

	$ cd /your/project

	$ run make
	Runfile Created.

	$ run
	Usage:
	  run command <arg> [--flag]
	  run (-h | --help | --version)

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


Using a Named Runfile
----------------------------------------------------------------------

	$ cd /your/project

	$ run make greet
	greet.runfile created.

	$ run
	Runfile engine v0.2.5
	Did you mean 'run greet' (/your/project/tmp/greet.runfile)

	$ run greet
	Usage:
	  run greet command <arg> [--flag]
	  run (-h | --help | --version)

	$ cd /usr/local/bin    # or anywhere in the path you can write to

	$ run make hello
	hello.runfile created.

	$ run
	Runfile engine v0.2.5
	Did you mean 'run greet' (/your/project/tmp/greet.runfile)
	Did you mean 'run hello' (/usr/local/bin/hello.runfile)

