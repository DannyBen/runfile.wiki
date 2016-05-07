◄ Back to [[Runfile Command Reference]]

Runfile also comes with additional commands to help you run external commands
in the foreground or background in an easy and natural way.

These commands are provided by the `Runfile::Exec` module and are not added 
to your Runfile automatically.

## Including the Commands

Simply add `Runfile::Exec` to your Runfile:

```ruby
include Runfile::Exec

name    "My Runfile"
summary "My nicer Runfile summary"
# ... the rest of the file
```

## Commands

Now you can use any of these commands in your Runfile actions:

```ruby
# Print and run a command. Wait until it is done and continue.
run 'pwd'

# Print and run a command. Wait until it is done and exit.
run! 'pwd'

# Run a command in the background
run_bg 'some/long-running/process'

# Run a command in the background, log to a log file and save the process 
# ID in a pid file for later reference
run_bg 'some/long-running/process', log: 'my.log', pid: 'daemon'

# Stop a command started with 'run_bg'. Provide the name of he pid file you 
# used in 'run_bg'
stop_bg 'daemon'

# Intercept each call before executed. Can be used to modify the command, run
# something before it, or cancel it altogether.
# Your block receives the command as argument, and should return a command to
# run or false to stop execution.
before_run do |command|
  cmd.gsub /^(rails|rake|cucumber)/, "bin/\\1"
end

# Intercept each call before it exits. Note this is only useful with `run` and
# `run_bg` but not with `run!` which exits after execution.
after_run do |command|
  puts "Finished #{command}"
end
```

## Configuration

You can configure several aspects of `Runfile::Exec`.

Configuration can be done in one of two ways. Either use the direct 
syntax: `Exec.option = value`, or provide a block:

```ruby
Exec.setup do |config|
  config.option = value
end
```

Add the configuration anywhere in your Runfile (either inside an
action or outside, at the beginning of the file).

### `pid_dir` - configure folder for PID files

PID files are stored in the working directory by default.

```ruby
Exec.pid_dir = './tmp/pids'
```

### `quiet` - run without echoing the command

By default, calls to `run` will show the command before running it.
Set `quiet` to true to change that.

```ruby
Exec.quiet = true
```

## Example

See this [example file] sample usage or this [feature file] to get an idea of
what is possible with this extension.


[example file]: https://github.com/DannyBen/runfile/blob/master/examples/r_exec/Runfile
[feature file]: https://github.com/DannyBen/runfile/blob/master/features/n_exec.feature
