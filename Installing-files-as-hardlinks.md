`doot` allows installing your dotfiles as either *symlinks* (default) or *hardlinks*.

I strongly recommend keeping the default behavior unless you have a specific problem that requires you to use hardlinks.

> [!IMPORTANT]
> Please keep in mind that hardlink mode will only work in Linux and macOS (not Windows).

## When to use hardlinks

1. If your `target_dir` is outside your user's `$HOME` (for example, when using the `doot root` custom command to manage root files), some programs might have security protections that prevent them from following symlinks pointing at files inside your home.

2. Some poorly coded programs might expect a given file to be a regular file instead of a symlink.

If you find yourself in any of the situations above, set `use_hardlinks = true` in your `config.toml` to install your dotfiles as hardlinks.

