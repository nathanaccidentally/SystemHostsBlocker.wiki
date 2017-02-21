On iOS versions of System Hosts Blocker, you can access a settings like command line interface via SSH or MTerminal. Before you start running commands, you'll need to enter this into your Terminal or SSH:

`su` (To login as root)

`alpine` (Default SSH Password)

`cd /etc/SystemHostsBlocker` (Moves you to command directory)

Now you can start running commands. Before each command, you'll need to include `./`; This tells Terminal that you  want to run a shell script. Here are some of the available commands and what they do:

`./enable`: Enables System Hosts Blocker.

`./disable`: Disables System Hosts Blocker.

`./restore`: Restores hosts file to stock iOS.

`./stash`: Re-stashes hosts file.

These are all the commands are available right now. I will surely be adding more soon!

I don't think you can run these via Activator because you can't run as root. :(