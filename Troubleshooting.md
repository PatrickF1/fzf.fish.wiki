### Key bindings do not work

- Execute `bind` and check if there are bindings overriding the bindings starting with `__fzf_`.
- Ensure [jethrokuan/fzf](https://github.com/jethrokuan/fzf) and the [Fish extension](https://github.com/junegunn/fzf/blob/master/shell/key-bindings.fish) that ships with fzf are uninstalled.
- Ensure you're using Fish 3.1.2 or newer.
- In your terminal's settings, map Option to Meta (see [#54](https://github.com/PatrickF1/fzf.fish/issues/54)).

### File search feature does not work

- If you are on certain distribution of Linux, you will need to alias `fdfind` to `fd` (see [#23](https://github.com/patrickf1/fzf.fish/issues/23)).
- `fd`, by default, ignores files also ignored by git. Check your local and global `.gitignore` files to see if the files not showing up have been ignored.
- Ensure [fdclone](https://hp.vector.co.jp/authors/VA012337/soft/fd/index.html) is not installed.