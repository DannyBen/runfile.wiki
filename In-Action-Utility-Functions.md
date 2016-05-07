◄ Back to [[Runfile Command Reference]]

-----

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
