# My Reading Notes for Day 5

## Why does this matter?

Now that I know how these commands started makes things more understandable now. This also helps when needing to navigate your computer when you don't have the modern systems in place.

## Explain the terms “shell”, “terminal”, “cli”, and “command prompt”. Why are these still used today, when we have graphical interfaces?
<i>Command prompt can perform tasks such as shutdown the system ('shutdown /s'), and also be used to access parts of the operating system that are not available through the graphical user interface.</>
[Source](https://www.itpro.com/microsoft-windows/30414/command-prompt-windows-10#:~:text=Command%20prompt%20can%20perform%20tasks,through%20the%20graphical%20user%20interface.)

Shell is the master program that could then be used to launch any of the others. The user's commands were wrapped in this "shell" program.

The terminal is how the users were able to connect to Unix mainframe computers. Just a keyboard and screen.

Cli - Command Line Interface - The command line interface is a program on your computer that allows you to create and delete files, run programs, and navigate through folders and files. On a Mac, it's called Terminal, and on Windows, it's Command Prompt.
[Source](https://www.codecademy.com/article/command-line-interface)

Command Prompt - It is the path displayed to prompt user to enter a command. Like command line, it is another way of talking about a shell running in a terminal.

## What are the commands to change directories, list the file’s contents and rename/move files?
Each of these tasks required its own program or command: one to change directories (cd), another to list their contents (ls), a third to rename or move files (mv), and so on.

##What are relative and absolute paths? What is special about starting with a ~ (tilde) or a ‘/’ character in the path?
cd ../ ../etc
pwd
To go straight from our home directory to the etc directory

Those above are called relative paths because the .. will send you back or forth is relative to where you begin.

Absolute paths - No matter what your current working directory, it will have the same effect. Like,
cd - always takes you to home directory.
cd/ to switch to the root directory
Any path that starts with a forward slash / is an absolute path
whoami command will remind you of the username

##Explain what Linux is, using anything except English.

<img src="image url" alt="alt text" title="image Title" width="150"/>

![Image](https://commons.wikimedia.org/wiki/File:Linux_logo.jpg)

[Penguin](https://commons.wikimedia.org/wiki/File:Linux_logo.jpg)

## My Notes and Things I want to learn more about.

One of the early operating systems was called Unix. Users could connect to it remotely via individual terminals. They would send keystrokes to the server. By using only short text, it was efficient.

Linux is a sort-of-descendent of Unix. The core part of Linux is designed to behave similarly to a Unix system, such that most of the old shells and other text-based programs run on it quite happily.

cd - change directory
ls - list contents
mv - move file
Ctrl-Alt-T - To open the terminal or use the launcher and type terminal, command, prompt, or shell.
pwd - print working directory - it will print out the shell's current directory path - Example, /home/YOUR_USERNAME - referred to as the prompt - it will tell you exactly what the current working directory is.
/ - where your working directory is - root directory - base of that unified file system - everything branches from there.

cd home
pwd
- will move you into the home directory

cd ..
pwd
Use two dots when changing directory

Cd ../..
If you need to move up through multiple levels of parent directories
These are moving a folder back each time.



There’s one other handy shortcut which works as an absolute path. As you’ve seen, using “/” at the start of your path means “starting from the root directory”. Using the tilde character (”~”) at the start of your path similarly means “starting from my home directory”.
cd ~
pwd

cd ~/Desktop
pwd

On a Ubuntu system it shows your username, your computer’s network name and the current working directory. But if you’re somewhere inside your home directory, it will use “~” as an abbreviation. Let’s wander around the file system a little, and keep an eye on the prompt as you do so:

cd
cd /
cd ~/Desktop
cd /etc
cd /var/log
cd ..
cd

[Source](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview)

Top 50 Linux Commands You Must Know as a Regular User

* ls - The most frequently used command in Linux to list directories
* pwd - Print working directory command in Linux
* cd - Linux command to navigate through directories
* mkdir - Command used to create directories in Linux
* mv - Move or rename files in Linux
* cp - Similar usage as mv but for copying files in Linux
* rm - Delete files or directories
* touch - Create blank/empty files
* ln - Create symbolic links (shortcuts) to other files
* cat - Display file contents on the terminal
* clear - Clear the terminal display
* echo - Print any text that follows the command
* less - Linux command to display paged outputs in the terminal
* man - Access manual pages for all Linux commands
* uname - Linux command to get basic information about the OS
* whoami - Get the active username
* tar - Command to extract and compress files in Linux
* grep - Search for a string within an output
* head - Return the specified number of lines from the top
* tail - Return the specified number of lines from the bottom
* diff - Find the difference between two files
* cmp - Allows you to check if two files are identical
* comm - Combines the functionality of diff and cmp
* sort - Linux command to sort the content of a file while outputting
* export - Export environment variables in Linux
* zip - Zip files in Linux
* unzip - Unzip files in Linux
* ssh - Secure Shell command in Linux
* service - Linux command to start and stop services
* ps - Display active processes
* kill and killall - Kill active processes by process ID or name
* df - Display disk filesystem information
* mount - Mount file systems in Linux
* chmod - Command to change file permissions
* chown - Command for granting ownership of files or folders
* ifconfig - Display network interfaces and IP addresses
* traceroute - Trace all the network hops to reach the destination
* wget - Direct download files from the internet
* ufw - Firewall command
* iptables - Base firewall for all other firewall utilities to interface with
* apt, pacman, yum, rpm - Package managers depending on the distro
* sudo - Command to escalate privileges in Linux
* cal - View a command-line calendar
* alias - Create custom shortcuts for your regularly used commands
* dd - Majorly used for creating bootable USB sticks
* whereis - Locate the binary, source, and manual pages for a command
* whatis - Find what a command is used for
* top - View active processes live with their system usage
* useradd and usermod - Add new user or change existing users data
* passwd - Create or update passwords for existing users

[Source](https://www.digitalocean.com/community/tutorials/linux-commands)