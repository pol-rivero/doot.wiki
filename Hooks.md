You can extend the functionality of `doot` by defining custom hooks to be run at different stages of execution.

Hooks are shell scripts (or any executable files) located inside `<dotfiles_dir>/doot/hooks/<hook_name>/`. When a given condition is met, all files inside the corresponding hook directory are executed sequentially, *in alphabetical order*. If you need your hooks to run in a specific order, I recommend adding a number prefix (`01.prepare-files.sh`, `02.other-actions.sh`, ...).

The working directory (`$PWD`) of the executed scripts will always be the dotfiles repository, regardless of where the `doot` command was executed from.

## Available hooks

- `doot/hooks/before-update/*`: Before the dotfiles directory is scanned for changes. Affects `install`, `clean` and `bootstrap` commands (see lifecycles below).

- `doot/hooks/after-update/*`: After the symlinks have been created or removed. Affects `install`, `clean` and `bootstrap` commands (see lifecycles below).

- `doot/hooks/before-bootstrap/*`: After the dotfiles repository has been cloned, before it is installed.

- `doot/hooks/after-bootstrap/*`: After the bootstrap process. This is a good place to install packages and enable services. 

## Lifecycles

**Install:**

1. Run `before-update` hooks.
1. Scan the dotfiles directory for changes.
1. Create and delete symlinks.
1. Run `after-update` hooks.

**Clean:**

1. Run `before-update` hooks.
1. Delete symlinks.
1. Run `after-update` hooks.

**Bootstrap:**

1. Clone dotfiles repository.
1. Unlock private files with decryption key (if applicable).
1. Run `before-bootstrap` hooks.
1. Run `before-update` hooks.
1. Scan the dotfiles directory for links to be created.
1. Create symlinks.
1. Run `after-update` hooks.
1. Run `after-bootstrap` hooks.