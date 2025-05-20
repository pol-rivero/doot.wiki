> [!WARNING]
> Work in progress

This is a beginner-friendly introduction to get you up and running with your own dotfiles repository using `doot`.

### Step 1: Create a GitHub repository

This is where all your config files will be backed up with version control.

To create a new repository, visit GitHub and click the `+` button in the top-right corner, or simply click [this link](https://github.com/new). Choose a descriptive name such as *"dotfiles"*. I recommend making the repository **private**.


### Step 2: Clone the repository

Clone the newly created repository locally. From now on, we will refer to this directory as your "dotfiles directory".  

```sh
git clone https://github.com/<your-name>/dotfiles.git ~/.dotfiles
```

> [!TIP]
> Choose an easily accessible directory, as it will be the centralized hub where all your configs will be located.  
> I personally use `~/.dotfiles`. For other supported directories, read [Dotfiles directory location](https://github.com/pol-rivero/doot/blob/main/README.md#dotfiles-directory-location).

If you use a GUI Git client (I like GitHub Desktop), you can now add/open this directory.


### Step 3: (Optional) Customize `doot`'s behavior

From your dotfiles directory, create a directory named `doot` and inside it create a file named `config.toml`.  
See [Configuration file](https://github.com/pol-rivero/doot/blob/main/README.md#configuration-file) for available settings and their default values.


### Step 4: Add files to your dotfiles directory

You are now ready to start adding files. Just run `doot add <some file>` and you'll see that the file gets copied to your dotfiles directory and replaced with a symlink.
   Notice that the file structure inside a dotfiles directory mimics that of your `$HOME`. See [this directory](https://github.com/pol-rivero/doot/tree/main/example) for an example.
   
   Some files that are commonly added to dotfile repos include: `~/.bashrc`/`~/.zshrc` (shell config), most files under `~/.config` (application configs), `~/.local/share/applications` (user-defined .desktop files), any helper `.sh` scripts you may have written, and any other file you would like to preserve.

1. Once you have added some files, create a commit using your preferred Git client and push to GitHub.
   You can now use the full power of git to manage your dotfiles. You have a history of all the changes you make, and you can quickly configure a new system by cloning your repository and running `doot`.

1. If you create, rename or delete a file inside your dotfiles directory, run `doot` (no arguments required) to update the symlinks.

1. (Optional) Once you are comfortable with the basic usage, explore advanced features such as host-specific files and [encrypted files](https://github.com/pol-rivero/doot/wiki/Private-(encrypted)-files).

