`doot` assumes that the symlinks it creates won't be modified or deleted externally. This assumption allows it to maintain a cache of installed files, minimizing disk access and significantly improving performance.

However, this also comes with the following implications:

- **If another program deletes or replaces a symlink, `doot` will not restore it.**  

  **Solution:** Use the `--force-create` flag with the `install` command (`doot install --force-create` or simply `doot --force-create`). This forces `doot` to ignore its cache and attempt to recreate all symlinks.  

- **If another program creates, moves or renames a broken symlink, `doot` will not remove it.**  

  **Solution:** Use the `--full-clean` flag with either the `install` or `clean` command. This searches for all symlinks pointing to the dotfiles directory and adds them to the cache, so that they can be deleted if needed.

> [!IMPORTANT]  
> Use `--full-clean` **only when necessary**, as it scans the entire target directory (usually `$HOME`), which can be extremely slow depending on disk size.  
>
> The `--force-create` flag is not as slow and can be used freely.  