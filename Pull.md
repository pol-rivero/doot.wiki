If you have 2 or more machines sharing a dotfiles repository, a common usage pattern is to pull and apply the changes made on another computer by running:
```sh
cd $DOOT_DIR && git pull && doot install
```

You can accomplish the same thing by simply running:
```sh
doot pull
```

> [!TIP]
> Like all other `doot` commands, you can run it from anywhere in your system. It doesn't require being inside the dotfiles directory, as long as you use a standard location (`~/.dotfiles`, `$XDG_DATA_HOME/dotfiles`) or you have set the `$DOOT_DIR` environment variable.