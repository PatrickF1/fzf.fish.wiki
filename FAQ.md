### How can I pass Fzf options specific to one command?
Want to change how Fzf works for one command without changing Fzf for all commands? You can change `FZF_DEFAULT_OPTS` right before executing the specific function and without clobbering its value in your shell environment by incorporating it into your key binding. For example
```fish
bind \cr 'FZF_DEFAULT_OPTS="$FZF_DEFAULT_OPTS $HISTORY_OPTS" __fzf_search_history'
bind \cv 'FZF_DEFAULT_OPTS="$FZF_DEFAULT_OPTS $SHELL_VAR_OPTS" $__fzf_search_vars_cmd'
```
Make sure the command that updates `FZF_DEFAULT_OPTS` and then calls the fzf function is in one string.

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