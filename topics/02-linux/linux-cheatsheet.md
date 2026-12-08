# Linux cheatsheet

My quick reference for Linux, organised in the order I learned each topic.

**Lessons:** [1. Fundamentals](#lesson-1-fundamentals) · [2. Folder structure](#lesson-2-folder-structure) · 3. Users, files and vi · 4. File permissions · 5. Processes, monitoring, networking and disks

## Lesson 1: Fundamentals

### Navigation
| Command | What it does | Example |
|---|---|---|
| `pwd` | Show which folder I'm in | `pwd` |
| `ls` | List files in this folder | `ls` |
| `ls -la` | List all files, including hidden ones, with details | `ls -la` |
| `cd <folder>` | Go into a folder | `cd daily-log` |
| `cd ..` | Go up one folder | `cd ..` |
| `cd ~` | Go to my home folder | `cd ~` |

### Files and folders
| Command | What it does | Example |
|---|---|---|
| `mkdir <name>` | Create a folder | `mkdir notes` |
| `mkdir -p <path>` | Create a folder and any missing parent folders | `mkdir -p labs/linux` |
| `touch <file>` | Create an empty file | `touch notes.md` |
| `mv <from> <to>` | Move or rename a file | `mv day-01.md daily-log/` |
| `rmdir <folder>` | Delete an empty folder | `rmdir old-folder` |

### Viewing and writing files
| Command | What it does | Example |
|---|---|---|
| `cat <file>` | Show what's in a file | `cat README.md` |
| `echo "text"` | Print text on the screen | `echo "hello"` |
| `echo "text" >> <file>` | Add a line to the end of a file | `echo "private/" >> .gitignore` |
| `echo "text" > <file>` | Replace the whole file with this text (careful!) | `echo "new" > test.txt` |
| `nano <file>` | Edit a file in the terminal | `nano notes.md` |

### Getting help
| Command | What it does | Example |
|---|---|---|
| `man <command>` | Open the manual for a command (`q` to quit) | `man ls` |
| `<command> --help` | Short help for a command | `ls --help` |

### Packages (apt)
| Command | What it does | Example |
|---|---|---|
| `sudo apt update` | Refresh the list of available packages (run first) | `sudo apt update` |
| `sudo apt upgrade -y` | Install all available updates | `sudo apt upgrade -y` |
| `sudo apt install <package>` | Install a package | `sudo apt install python3` |
| `apt search <name>` | Search for a package | `apt search python3` |
| `apt list --installed` | Show installed packages | `apt list --installed` |
| `sudo apt autoremove -y` | Remove packages that are no longer needed | `sudo apt autoremove -y` |

## Lesson 2: Folder structure
Full notes: [linux-folder-structure.md](linux-folder-structure.md)

### File system and system information
| Command | What it does | Example |
|---|---|---|
| `cd /` | Go to the root of the file system | `cd /` |
| `ls -ltr` | Detailed list, sorted by time, oldest first | `ls -ltr /etc` |
| `cat /etc/os-release` | Show the Linux version | `cat /etc/os-release` |
| `echo $PATH` | Show where Linux looks for commands | `echo $PATH` |
| `which <command>` | Show where a command is installed | `which ls` |

### User management (first look)
| Command | What it does | Example |
|---|---|---|
| `sudo su -` | Switch to root (`Ctrl + D` to exit) | `sudo su -` |
| `sudo adduser <name>` | Create a user with a home folder | `sudo adduser testuser` |
| `su <user>` | Switch to another user | `su testuser` |

## Setup and everyday tools

### WSL (run these in Windows PowerShell)
| Command | What it does |
|---|---|
| `wsl -l -v` | List installed Linux distributions and their WSL version |
| `wsl --shutdown` | Fully stop WSL (fixes many errors) |
| `wsl --update` | Update WSL |

### Terminal shortcuts
| Shortcut | What it does |
|---|---|
| `Tab` | Auto-complete a file or folder name |
| `↑` (up arrow) | Bring back my previous command |
| `Ctrl + C` | Stop the command that's running |
| `Ctrl + D` | Exit the current shell or user |
| `Ctrl + L` or `clear` | Clear the screen |
| `Ctrl + Shift + V` | Paste into the terminal |
