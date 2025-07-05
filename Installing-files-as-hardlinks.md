`doot` allows installing your dotfiles as either *symlinks* (default) or *hardlinks*.

I strongly recommend keeping the default behavior unless you have a specific problem that requires you to use hardlinks.

> [!IMPORTANT]
> Please keep in mind that hardlink mode will only work in Linux and macOS (not Windows).

## When to use hardlinks

1. If your `target_dir` is outside your user's `$HOME` (for example, when using the `doot root` custom command to manage root files), some programs might have security protections that prevent them from following symlinks pointing at files inside your home.

2. Some poorly coded programs might expect a given file to be a regular file instead of a symlink.

If you find yourself in any of the situations above, set `use_hardlinks = true` in your `config.toml` to install your dotfiles as hardlinks.

## Caveats

### File owner and permissions

Since hardlinks are just directory entries pointing at the same inode, all the following fields are also the shared:

- File permissions

- Owner and group IDs **(!!)**

- Timestamps

This means that the file owner of the installed file will be the user who cloned/pulled the dotfiles repository. If you encounter permission errors, you should either use `chown` to change the file owner to match the expected user or `chmod` to give write permission to all users.
You can use `doot`'s [custom hooks](https://github.com/pol-rivero/doot/wiki/Hooks) to run your command at install time.