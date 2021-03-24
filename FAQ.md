### How can I pass Fzf options specific to one command?
This is now a first-class feature. See https://github.com/PatrickF1/fzf.fish#pass-fzf-options-to-a-specific-command

### How can I customize only one key binding?
To change one key binding without having to set `fzf_fish_custom_keybindings` and thereby erasing all default bindings, erase the default key binding for the command and set a new one. For example, to change "search current directory" to Ctrl+t, put in your `config.fish`:
```fish
bind --erase \cf
bind \ct __fzf_search_current_dir
```

### How can I open fzf in a new Tmux-pane?
Unlike [jethrokuan/fzf](https://github.com/jethrokuan/fzf), `fzf.fish` does not integrate with [fzf-tmux](https://github.com/junegunn/fzf#fzf-tmux-script). And this is because it requires minimal effort. Simply make the following function accessible, weather by defining it in your `config.fish` or in `~/.config/fish/functions/fzf.fish` (so that it will be autoloaded):
```fish
function fzf --wraps=fzf --description="Use fzf-tmux if in tmux session"
  if set --query TMUX
    fzf-tmux $argv
  else
    command fzf $argv
end
```

### How can I exclude the command timestamp from the search scope when searching previously executed commands?
While being able to search the command timestamp has been useful for me when I want to find the commands I executed from a particular day, you may want to exclude it to make use of fzf's [prefix matcher ^](https://github.com/junegunn/fzf/blob/master/README.md#search-syntax). To do this, we can take advantage of `--nth` option to show the timestamps but exclude them from the search scope:
```fish
bind \cr 'FZF_DEFAULT_OPTS="$FZF_DEFAULT_OPTS '--nth=4..'" __fzf_search_history'
```
See [#128](https://github.com/PatrickF1/fzf.fish/issues/128).

# How can I use a specific release of fzf.fish?
Does the latest version contain bugs or changes that don't jibe with your workflow? Please open a new discussion and I'll get on it. And in the meantime, feel free to use an older version. For example:
```console
fisher remove patrickf1/fzf.fish        # first uninstall the current version or fisher will complain about conflicting files
fisher install patrickf1/fzf.fish@v5.7  # lock in the plugin at 5.7, subsequent calls to fisher update will not cause this to update
```
I recommend taking a look at ensuing releases to make sure the release you picked doesn't contain not-yet-fixed impactful bugs.