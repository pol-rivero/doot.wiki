# How to use

First, run `doot crypt init` to initialize the repository for using encryption. This command will also create or modify `.gitattributes`. Commit this change to your repository before doing anything else.

Then, to encrypt a file or directory, just add `.doot-crypt` anywhere in its name before committing it. This extension will not be included in the created symlink. For example, `secrets.doot-crypt.json` will be applied as `secrets.json`

Here are some more examples of files that will be encrypted when uploaded to the remote:

Path (relative to dotfiles repo) | Created symlink

--- | ---

./secret-file.doot-crypt | ~/secret-file

./secret.doot-crypt.txt | ~/secret.txt

./secrets.doot-crypt/key.txt | ./secrets/key.txt

./secrets.doot-crypt.d/key.txt | ./secrets.d/key.txt

./config/secrets.doot-crypt/passwords/github.doot-crypt.txt | ./config/secrets/passwords/github.txt

# Important disclaimer

The `doot crypt` functionality relies on [git-crypt](https://www.agwa.name/projects/git-crypt/) internally, which has the following limitations:

- **File names**, commit messages, **symlink targets**, gitlinks, and other metadata are NOT encrypted, only file contents.
- It does NOT hide when a file does or doesn't change, the **length** of a file, or the **fact that two files are identical**.
- It does NOT support revoking access to an encrypted repository which was previously granted. This applies to both multi-user GPG mode (there's no `del-gpg-user` command) and also symmetric key mode (there's no support for rotating the key). [GitHub issue](https://github.com/AGWA/git-crypt/issues/47)
- Encrypted files are not compressible. A small change to a big encrypted file requires git to store the *entire* changed file.
- Similarly, line-specific git operations won't work, such as line history (git blame) or committing only some lines/hunks of the file (git add --patch).
- Of course, once you unlock the repository, your dotfiles are stored locally in plaintext (files are only encrypted when pushing to the remote). If your machine has multiple users, make sure to apply file permissions accordingly.

In the previous example `./config/secrets/passwords/github.txt`, anyone with read access to your repository will know that you have a GitHub password and the length of that password.

You should **never** store passwords on your public dotfiles, even if they are encrypted. If your scripts need to use a password, consider reading it from an external file, and store that file in a password manager.

Please read [git-crypt documentation](https://www.agwa.name/projects/git-crypt/) and make sure that your private files contain `.doot-crypt` in the filename before committing them. I am in no way responsible for any damages that may occur due to the use of this tool.