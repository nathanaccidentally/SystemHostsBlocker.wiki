This is something I am really excited about... Activator support! You guys have been asking for it, so I delivered! It should be available in v1.4.0. Here's the Activator documentation:

**Before you start, you'll need to run a few commands to get Activator support set up.**

1. Open a Terminal or SSH window.

2. Type `su` and login as root.

3. Type `cd /etc/SystemHostsBlocker`

4. Run the command `./activator`. This will set everything up for you.

To add it as an action in Activator, you'll need to follow a few steps:

1. Open Activator and find your listener.

2. Click the build button in the top right.

3. Click the 'Run Command' option.

4. When that option opens, type `sudo ./etc/SystemHostsBlocker/command`

5. Next, save it and attach it to your listener. It should return without any issues.

At the end of the Activator command where it says `/command`, you can put any of the commands I have here: https://github.com/nathanaccidentally/SystemHostsBlocker/wiki/Command-Line-(iOS)

Tell me if you find any issues! :P