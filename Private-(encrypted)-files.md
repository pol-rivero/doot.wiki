# How to use

> [!CAUTION]
> Read [disclaimer](#important-disclaimer) below.

## Set up for the first time

1. Run `doot crypt init` to initialize the repository for using encryption.

1. If you want to use symmetric encryption (recommended), run `doot crypt export-key <output_file>` to output the decryption key to a file. Make sure to store this file safely, you won't be able to unlock your private files if you lose it.  
If you prefer to use GPG instead, run `doot crypt add-gpg-user <user_id>` to add a given user ID as a collaborator.

1. Then, to encrypt a file or directory, just add `.doot-crypt` anywhere in its name before committing it. This extension will not be included in the created symlink. For example, `secrets.doot-crypt.json` will be applied as `secrets.json`.  
You can also pass the `--crypt` flag to the `doot add` command to automatically append this extension when copying the file.

### Examples
All of these files will be encrypted when uploaded to the remote because they contain `.doot-crypt`. For simplicity, these examples assume `implicit_dot=false`.
Path (relative to dotfiles repo) | Created symlink
--- | ---
`secret.doot-crypt` | `~/secret`
`secret.txt.doot-crypt` | `~/secret.txt`
`secret.doot-crypt.txt` | `~/secret.txt`
`secrets.doot-crypt/key.txt` | `~/secrets/key.txt`
`secrets.doot-crypt.d/key.txt` | `~/secrets.d/key.txt`
`config/secrets.doot-crypt/passwords/github.doot-crypt.txt` | `~/config/secrets/passwords/github.txt`

## Unlocking after cloning the repository

Anyone who clones the repository will only have access to the non-private files. Private files will remain encrypted (and `doot install` won't symlink them) until you unlock them with your key.

- If you use symmetric encryption, run `doot crypt unlock <key_file>` using the file you exported when setting up the repository for the first time.

- If you use GPG, run `doot crypt unlock`.

If at some time you want to undo this action, you can re-encrypt the files with `doot crypt lock`.


# ⚠️ Important disclaimer ⚠️

The `doot crypt` functionality relies on [git-crypt](https://www.agwa.name/projects/git-crypt/) internally, which has the following limitations:

- **File names**, commit messages, **symlink targets**, gitlinks, and other metadata are NOT encrypted, only file contents.
- It does NOT hide when a file does or doesn't change, the **length** of a file, or the **fact that two files are identical**.
- It does NOT support revoking access to an encrypted repository which was previously granted. This applies to both multi-user GPG mode (there's no `del-gpg-user` command) and also symmetric key mode (there's no support for rotating the key). [See issue](https://github.com/AGWA/git-crypt/issues/47)
- Encrypted files are not compressible. A small change to a big encrypted file requires git to store the entire changed file instead of just the diff.
- Similarly, line-specific git operations won't work, such as line history (`git blame`) or committing only some lines/hunks of the file (`git add --patch`).
- Of course, once you unlock the repository, your dotfiles are stored locally in plaintext (files are only encrypted when pushing to the remote). If your machine has multiple users, make sure to apply file permissions accordingly.

In the previous example `~/config/secrets/passwords/github.txt`, anyone with read access to your repository will know that you have a GitHub password and the length of that password.

You should **never** store passwords on your public dotfiles, even if they are encrypted. If your scripts need to use a password, consider reading it from an external file, and store that file in a password manager.

Please read [git-crypt documentation](https://www.agwa.name/projects/git-crypt/) and make sure that your private files contain `.doot-crypt` in the filename before committing them. I am in no way responsible for any damages that may occur due to the use of this tool.