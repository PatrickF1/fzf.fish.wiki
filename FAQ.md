## How can I pass Fzf options specific to one command?
Want to change how Fzf works for one command without changing Fzf for all commands? You can change `FZF_DEFAULT_OPTS` in the shell environment right before executing the specific function by incorporating it into your key binding. For example
```fish
bind \cr 'FZF_DEFAULT_OPTS="$FZF_DEFAULT_OPTS $HISTORY_OPTS" __fzf_search_history'
bind \cv 'FZF_DEFAULT_OPTS="$FZF_DEFAULT_OPTS $SHELL_VAR_OPTS" __fzf_search_shell_variables (set --show | psub) (set --names | psub)'
```
Make sure the command that updates `FZF_DEFAULT_OPTS` and then calls the fzf function is in one string.