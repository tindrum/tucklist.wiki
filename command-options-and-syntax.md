## tuck command has several options 

### commands to tuck to everlist

`tuck`  tuck last command to your **everlisting**

The `-d` switch must always be first if used. If the `-f` switch (or another find/search switch) is not used, `-d 1` is implied. This limitation may be removed in a future version of the bash "shim" script.

`tuck -d <number>` tucks the command with the number <number> from the command history.

`tuck -n "<note text>"` lets user append a note to the command being tucked

`tuck -s <command suite>` will save the "command suite" that the command belongs to. This will use the user's chosen word in place of the first word of the command, which is used if the -s flag is not used.

### commands to search and display from everlist

`tuck -f <word1> <word2> ... <wordn>` finds these words and returns a few matches

`tuck -f "<phrase1>, ... , <phrasen>` finds terms that have spaces

### continuously-updating commands

If you want to leave open a terminal window or tmux pane as an output for your searches

`tuck -w` will open this, and keep a pipe open to the Tuck EverListing website. 

Commands that would normally show results inline in your terminal will display results here instead.
Usually, you'd open two windows or tmux panes, and start `tmux -w` in one of them, and continue your work 
in the other.
Moving to this terminal and using <ctrl>-c will quit the process. 


