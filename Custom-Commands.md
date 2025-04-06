In order to give you as much flexibility as possible, `doot` allows you to define custom commands which you can then execute like this:

```sh
doot some-command arg1 arg2 ...
```

Custom commands are shell scripts (or any executable file) located inside `<dotfiles_dir>/doot/commands/`. The name of the file must exactly match the command you want to define. Therefore, for the example above, you would create this file: `<dotfiles_dir>/doot/commands/some-command`.

>[!Important]
> Notice how the command files don't include any file extension.

## Passing arguments to your command

The first non-flag argument passed to `doot` will be interpreted as the command name, and any arguments after it will be passed verbatim to your script. For example:

```sh
# Runs '<dotfiles_dir>/doot/commands/my-cmd --foo bar'
# Additionally, doot will print extra info due to --verbose
doot --verbose my-cmd --foo bar
```

The working directory (`$PWD`) of the script will be your dotfiles directory, regardless of where the `doot` command was run from.  
If your command needs to receive relative paths as arguments, you will need to opt out of this behavior by restoring the old PWD. Simply run `cd "$ORIGINAL_PWD"` at the start of your script (or use your language's equivalent if it's not a shell script).
