`fzf.fish` is incompatible with other fzf plugins for fish.

### [fzf's out of the box fish extension](https://github.com/junegunn/fzf/blob/master/shell/key-bindings.fish)
Check if you installed it:
```sh
bind | grep -e fzf-history-widget -e fzf-file-widget
```
If there is one or more matches, you probably installed it when you ran its [installer](https://github.com/junegunn/fzf/blob/master/install). Uninstall by running its [uninstaller](https://github.com/junegunn/fzf/blob/master/uninstall). The uninstaller may already be on your system. For example, the homebrew uninstaller is here:
```sh
cd (brew --prefix)
opt/fzf/uninstall
```

If you can't find the uninstaller on your system, download the source and execute it locally.

### [jethrokuan/fzf](https://github.com/jethrokuan/fzf)
Uninstall with `fisher remove jethrokuan/fzf` if you installed using fisher.

### [usami-k/search-history](https://github.com/usami-k/search-history)
Uninstall with `fisher remove usami-k/search-history` if you installed using fisher.