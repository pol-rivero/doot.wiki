If your repository contains large directories that are excluded by `exclude_files` (for example, `node_modules` or `venv`), you can get a large performance boost by setting this to `false`.

> ![WARNING]
> Doing so means that all files inside an excluded directory will always be excluded, even if they would have matched a pattern in `include_files`