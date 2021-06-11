Don't like the new changes? Don't have enough time to migrate? Freeze your plugin at its current version and update when you're ready. See the [Cookbook](https://github.com/PatrickF1/fzf.fish/wiki/Cookbook#how-can-i-use-a-specific-release-of-fzffish).

# v7
## Search directory's key binding changed
The default key binding for search directory has been changed from <kbd>Ctrl</kbd>+<kbd>F</kbd> to <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F</kbd>. This is to avoid conflict with the oft-used `forward-char`.

## New wrapper for configuring your key bindings
The old method of customizing your key bindings by setting `fzf_fish_custom_keybindings` and then installing all the bindings yourself has been abolished. Enter a new, much easier and flexible wrapper for configuring your bindings: `fzf_install_bindings`. Run `fzf_install_bindings --help` for docs.

Users who customize their bindings **must** migrate to this method, because I also took opportunity of this release to change function names now that they are properly abstracted. However, even users who did not customize their bindings (probably because doing so was tedious and ugly) are encouraged to use this to customize their bindings to their hearts' content now that this is a first-class, documented and adaptable feature.

# v5
If you do not use custom key bindings, there is nothing you need to do to upgrade to v5. However, if you do, you need to update your key binding to call `__fzf_search_current_dir` with two new arguments:
```fish
# If you use custom key bindings, change this...
bind \cv '__fzf_search_current_dir'
bind --mode insert \cv '__fzf_search_current_dir'

# ...to this...
set --local search_vars_cmd '__fzf_search_shell_variables (set --show | psub) (set --names | psub)'
bind \cv $search_vars_cmd
bind --mode insert \cv $search_vars_cmd
```
See [conf.d/fzf.fish](https://github.com/PatrickF1/fzf.fish/blob/53c522aef128686e2960c9057d6336b7032f89a4/conf.d/fzf.fish#L6) for more details.

# v2
After much feedback around Search Git Log's `Ctrl+L` key binding conflicting with clear screen, I have decided to change its key binding to `Ctrl+Alt+L`. An alternative option I considered was just `Alt+L`, which is shorter but I realized conflicts with `__fish_list_current_token`, which is actually quite useful.