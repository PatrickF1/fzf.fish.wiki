The design philosophy can be summed up as this ([quoting @JorgeBucaran](https://github.com/jorgebucaran/fisher/issues/610)):
> Small is beautiful, make each program do one thing well, and use composition.

## Small is beautiful
- less functionality generally means less bugs
- less functionality will make this plugin faster to understand and master
- less functionality means less maintenance burden for me, which is important because I am developing this plugin at the cost of my own free time

## Make each program do one thing well
What `fzf.fish` focuses on is helping users _complete_ their commands more efficiently and accurately. It does not aim to help users _execute_ their commands. This is why all its features have to do with inserting the user's selection into the command line and has no functionality for instant `cd` or open with `$EDITOR`.

## Use composition
One advantage of focusing on helping users insert entities into their command line each feature can be easily composed into a command to do perform a wide swath of actions. For example, the find file feature can be combined with `cd`, `vim`, `emacs`, `code`, `rmdir`, `ln`--you name it. A command that only `cd`s into a directory cannot have such flexibility.