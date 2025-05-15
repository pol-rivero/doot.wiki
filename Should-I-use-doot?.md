Should you give `doot` a try? The answer mostly depends on which dotfiles manager you are currently using:

<details>
<summary>None. What's a dotfiles manager?</summary>
If you use Linux or macOS, you will likely have a collection of configuration files from different applications scattered around your home directory. These files are usually hidden (start with a dot) and are often called *dotfiles*.

It is highly recommended to store these files in a Git repository (e.g., on GitHub) to keep track of changes, share them between different machines and have a backup in case of data loss. You could do this manually, but using a dotfiles manager will make your life much easier.

`doot` has been designed to be extremely easy and fast to use, so I recommend giving it a try. Of course, my opinion is quite biased, so take it with a grain of salt and investigate other options as well.
</details>

<details>
<summary>GNU Stow</summary>
Yes, you should definitely use `doot` instead of Stow. Despite being the program most people recommend for beginners, using it to manage dotfiles is actually dangerous.

The main problem with Stow is that it symlinks **the whole directory** instead of individual files. This, in turn, has 3 main consequences:

1. The installation behavior is not deterministic, it depends on the previous state of your home directory. If the directory already exists, Stow will add the files as individual symlinks, and if it doesn't, it will symlink the whole directory. Which one of the two happens may seem inconsequential, but it will have a huge impact on the long run (see below).

1. If a directory is symlinked, all future files created inside it will be automatically added to your dotfiles repository (after all, that's where the directory actually resides). In a handful of cases this is desirable and saves you from having to add that file manually (in `doot` you would run `doot add <file>`), *but* in a lot of cases you will have to create one big (or many small) `.gitignore` file(s) to ignore those undesired files.

1. This is the dangerous part: if anything were to happen to your dotfiles repository (you ever need to reset the branch, decide to switch to another dotfiles manager, etc.), you will *lose* all the gitignored files. This is because those files were stored in the dotfiles repository, but had not been committed to Git. These files are often important, since they were stored in a config directory, and you will have to recreate them from scratch.

Don't get me wrong, Stow is a great program for what it was designed for: managing packages. However, please don't ever use it for dotfiles. I don't care if you pick `doot` or any other dotfiles manager, just don't use Stow.

Additionally, with a dedicated dotfiles manager such as `doot`, you will get other nice benefits such as:
  - Support for host-specific files, if you have more than one machine and want to use slightly different configurations on each one.
  - Native support for private (encrypted) files.

</details>


WORK IN PROGRESS

---

- [RCM](https://thoughtbot.github.io/rcm/): It's almost perfect, except for a [couple of issues](https://github.com/thoughtbot/rcm/issues/306) (see below) that I worked around by adding post-install hooks. However, it's also very slow, and adding the hooks made it even slower.  
  Updating my personal dotfiles repository with RCM (adding or removing 1 file and then running `rcup`) takes around 10 seconds, while `doot` does it incrementally in just 2 or 20 milliseconds [1]. 10 seconds doesn't seem like much time to wait, but I add and remove files from my dotfiles constantly, and waiting every time I do that gets old very quickly.
  - RCM doesn't allow linking files/directories that start with a dot and are inside nested directories.
  - It doesn't clean up stale/dead symlinks when a filed is moved/renamed/deleted in the dotfiles repository. 
  - The last release was in 2022 and doesn't seem to be actively maintained.
  - No native support for encrypted files. This is not a deal-breaker, but it's nice to have.

- [yadm](https://yadm.io/) and [chezmoi](https://www.chezmoi.io/): Both are very mature and have tons of features. However, having that many features (especially *templates*) forces them to create dotfiles as *files* instead of *symlinks*, meaning that:
  - Automatic changes to the dotfiles (made by other programs) won't be *automagically* reflected in the dotfiles repository. You need to remember to check for changes periodically.
  - It forces you to use their CLI to manage the dotfiles, and I prefer to use a Git GUI for that.

- [dotbot](https://github.com/anishathalye/dotbot): The configuration file is mandatory, and it requires you to manually list each file to be symlinked, instead of deducing it from the directory structure. This is a deal-breaker for me as it requires double the work for no reason.


[1]: Time greatly depends on whether the file reads are cached in memory by the OS. After restarting the computer, all reads reach the disk and the command execution takes around 20ms. Subsequent executions take around 2ms since most disk reads are cached. Your mileage may vary depending on the *random read* speed of your disk and the size of your repo. 