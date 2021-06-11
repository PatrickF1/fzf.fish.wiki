Don't like the new changes? Don't have enough time to migrate? Freeze your plugin at its current version and update when you're ready. See the [Cookbook](https://github.com/PatrickF1/fzf.fish/wiki/Cookbook#how-can-i-use-a-specific-release-of-fzffish).

# v7
## Search directory's key binding changed
The default key binding for search directory has been changed from <kbd>Ctrl</kbd>+<kbd>F</kbd> to <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F</kbd>. This new binding avoids conflict with the oft-used `forward-char`. To revert to the original binding, add this to your `config.fish`:
```fish
fzf_configure_bindings --directory=\cf
```

## Custom key binding mechanism completely replaced
The former method of customizing your key bindings by setting `fzf_fish_custom_keybindings` and then installing all the bindings yourself has been abolished. Hallelujah! Enter a new, much easier and flexible wrapper for configuring your bindings: `fzf_configure_bindings`. It has no learning curve and is thoroughly documented.

Users who customize their bindings **must** migrate to this method because I also took opportunity of this _major_ release to change several of the function names now that they are properly abstracted. It should only take one line--one invocation of `fzf_configure_bindings`--to port over all your custom bindings. Hopefully, the migration process is painless and worth it.

Users who did not customize their bindings (probably because doing so was tedious and hacky) are encouraged to use this to customize their bindings to their hearts' content now that this is a much smoother process.

Here's how I would migrate:.
1. Read `fzf_configure_bindings --help`
2. Play around with it on your command line until you've achieve your desired set of key bindings. There are no side effects of repeatedly executing it in the same session.
3. Add your `fzf_configure_bindings` command to your `config.fish`: it is safe to do so and it is expected to live there if you want your changes to persist.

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