
`ls -l` 

Long listing, showing file and directory and ownership, permissions and sizes.

`ls -lh`

The 'h' shows the size in human readable format, must be used with 'l' switch

`ls -a` 

Show all files and folders, including hidden ones

`ls -R`

List directories recursively, generally used when you are not sure about the location of a file within a directory, and what to generally scout the structure of the directory.

`ls -S`

Sort files by size with the largest at the top

`ls -t`

Sort by last time modified displaying the newest first, most useful with the -l switch

`env`

List all of the environment variable set for the current shell environment

`PATH`

The PATH environment variable contains a list of all of the directories that Bash will look in for applications or scripts to run

`echo`

Print what follows the screen.

`echo $PATH`

Print the contents of the PATH environment variable to the screen.

`echo $VARIABLE`

Prints the value of  VARIABLE to the screen

`set`

Lists out all environment variables in alphabetical order

`VARIABLENAME=value' 

Format for declaring a new variable in Bash

`export VARIABLE`

Exports variable and its value to other shells

`which`

Display the full location of the application that was installed.

Linux and Linux like os are case sensitive.

`Whoami`

Display your currently logged in user

`su`

Substitute user, change to another user account on the system

`exit`

Leave a shell environment that you are logged into

`int 6`

Legacy command for rebooting system

`int 0`

Legacy command for shutting a system down

`halt, poweroff`

shuts down (halts) a system

`shutdown`

Can be used to power off, reboot or stop a pending shutdown request

`top`

Interactively display top running process on a system.

`uname`

Display the name in the system kernel.
-r display the kernel release number.
-v display the kernel build version.
-m display the machine type
-o display the name of the operating system
-a display all information that uname can show

`cd -`

return to last directory

`cd ~ / cd`

Change to the home directory of the current logged in user

.bash_history -> hidden file within the home directory that contains a log of commands entered at the Bash prompt.

HISTFILESIZE -> environment variable that specifies how many lines of history to keep

HISTCONTROL -> environment variable that modifies Bash's history behavior

`history`

Command that prints out commands saved in .bash_history with each command numbered

`!<history number>` 
Re-runs command from .bash_history.

`/etc/bashrc`

System-wide functions and aliases

`/etc/profile`

System-wide environment and startup programs, used during a login shell

`/etc/profile.d/`

location of extra environment setup scripts

**The following files are in the home directory of the user(note that not all distributions will use all of these files)**

`.bash_profile`

Used to set user specific shell environment preferences

`.bash_logout`

Ran when the user logs out of a login shell. not a terminal, does not exist on every system

`.bashrc`

Non-login file that stores user specific functions and aliases.

[Login & Non-login shell](https://unix.stackexchange.com/questions/38175/difference-between-login-shell-and-non-login-shell)

**The Bash Configuration File Order - Login Shell**
 During a login shell, these configuration script files are called in this order:
* /etc/profile
* Then the order branches out, the first file that is found is used, all of the others are ignored even if they exist:
    * ~/.bash_profile
    * ~/.bash_login
    * ~/.profile
    Next, .bashrc is called, followed bu /etc/bashrc

`/etc/profile => ~/.bash_profile => ~/.bashrc => /etc/bashrc`

**Globbing**

\* - Matches zero or more charactors

? - Matches any single charactor

[abc] - Matches any one of the characters in the list, case sensitive

[^abc] - Matches any one characters except those in the list, case sensitive

[0-9] - Matches any range of numbers

**Quoting**

"" - Double quotes, contains string and any variables or commands within them get evaluated or acted on

'' - Single quotes, anything within these gets treated literally, disables any special character functionality

\ - backslash, escape character, disables any special character functionality that immediately follows it

Quotes around spaces or an escape character preceding a space will be treated literally

`locate`

Searches a local database of files and folders looking for items that match the search criteria
like: locate cd

`find`

Searches the file system for files that matches the search criteria. Like: find /path/to/folder -name file
When using the find command to search for part of a file name, use globbing within single quotes: find /path/to/folder -name '*file*'

`whereis`

Locates binary, source and/or manual pages for a command.

`man`

Manual pages command, invoked by entering: man <command>

`whatis`

Command that lists summaries and related man pages based on search term, invoke by entering: whatis <command>
Some results can be obtained by: man -f <command>

`apropos`

Command that searches man page for appearances of keyword provided, invoked by entering: apropos <keyword>
Same results can be obtained by: man -k <keyword>

Arrow keys and vi key bindings can be used to navigate the man pages, Pressing the 'q' key will exit the man page.

`info`

information utility command, invoked by entering: info <command>