## tuck command has several options 

### commands to tuck to everlist

`tuck`  tuck last command to your **everlisting**

The `-h` switch must always be first if used. If the `-f` switch (or another find/search switch) is not used, `-h 1` is implied. This limitation may be removed in a future version of the bash "shim" script.

`tuck -h` show last _n_ commands, lets user pick which ones to tuck (_n_ is defined in their .tuck file, default 10)

`tuck -h <number>` show last <number> of commands, lets users pick (like -h alone)

`tuck -n "<note text>"` lets user append a note to the command being tucked

`tuck -r` includes git repo name of current directory

basename `git rev-parse --show-toplevel`

`tuck -t <word1> <word2> ... <wordn>` lets users add tags. must be last parameter if bare words are used.

`tuck -t "<phrase1>, <phrase2>, ... <phrasen>"` can be used if spaces are needed in tags, or if not the last param.


### commands to search and display from everlist

`tuck -f <word1> <word2> ... <wordn>` finds these words and returns a few matches

`tuck -f "<phrase1>, ... , <phrasen>` finds terms that have spaces

### clipboard commands

`tuck -c` tuck what's on the computer's clipboard

`tuck -v` take last everlisting and put it on computer's clipboard

### continuously-updating commands

If you want to leave open a terminal window or tmux pane as an output for your searches

`tuck -w` will open this, and keep a pipe open to the Tuck EverListing website. 

Commands that would normally show results inline in your terminal will display results here instead.
Usually, you'd open two windows or tmux panes, and start `tmux -w` in one of them, and continue your work 
in the other.
Moving to this terminal and using <ctrl>-c will quit the process. 


