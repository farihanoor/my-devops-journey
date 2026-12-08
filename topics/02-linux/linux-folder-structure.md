# Linux folder structure

Every Linux system follows the same folder layout, called the Filesystem Hierarchy Standard (FHS). Knowing it means I know where to look when I troubleshoot: logs, config files, installed tools and disks all have a standard home.

Practised hands-on in WSL Ubuntu.

## Reading the prompt
`fariha@ROGLaptop:~/my-devops-journey$`

| Part | Meaning |
|---|---|
| `fariha` | The user I'm logged in as |
| `ROGLaptop` | The hostname (the machine's name) |
| `:` | Just a separator |
| `~/my-devops-journey` | The folder I'm in now. `~` means my home folder, `/home/fariha` |
| `$` | Normal user. It changes to `#` when I'm root |

**Users:** `root` is the admin user with full control. Everyone else gets a normal user with limited access. On an AWS Ubuntu EC2 instance, the default user is `ubuntu`, not root, for security.

## The root of everything: `/`
Every file and folder sits under `/`, the root of the file system (like the top level of a Google Drive). `cd /` takes me there, and `ls -ltr` lists what's inside.

## The folders and what they're for

### Commands and libraries
| Folder | What it holds | Example |
|---|---|---|
| `/bin` | Everyday commands any user can run | `ls`, `date`, `diff`, `sed`, `mkdir` |
| `/sbin` | Admin commands for managing the system | `useradd`, `groupadd`, `userdel` |
| `/lib` | Shared libraries that programs need, and kernel modules | Code that commands like `ls` depend on |
| `/usr` | Most installed programs. On modern Ubuntu, `/bin`, `/sbin` and `/lib` are shortcuts (symlinks) to `/usr/bin`, `/usr/sbin` and `/usr/lib` | `/usr/bin/ls` |

### Configuration and startup
| Folder | What it holds | Example |
|---|---|---|
| `/etc` | System configuration files, like a computer's Settings | `/etc/passwd` (user accounts), `/etc/hosts` (hostname to IP), `/etc/os-release` (OS version) |
| `/boot` | Files needed to start the machine, such as the kernel | Empty in containers, full on an EC2 instance |

### Users
| Folder | What it holds | Example |
|---|---|---|
| `/home` | One private folder per user | `/home/fariha`, `/home/ubuntu` |
| `/root` | The root user's home. The one exception to `/home/<user>` | `/root` |

### Applications, services and data
| Folder | What it holds | Example |
|---|---|---|
| `/opt` | Third-party software, installed in one shared place instead of someone's home folder | `/opt/custom-tool`, a specific Java version |
| `/srv` | Files served by web servers and similar services | Website files |
| `/var` | Data that changes often: logs, caches, app data | `/var/log` for system and web server logs |

### Disks and devices
| Folder | What it holds | Example |
|---|---|---|
| `/mnt` | Where admins temporarily attach (mount) extra disks | A new 30 GB disk. In WSL, `/mnt/c` is my Windows C: drive |
| `/media` | Removable media like USB drives | Mostly for desktop use |
| `/dev` | Device files: Linux treats hardware as files | Disks, terminals |

### Temporary and virtual folders
| Folder | What it holds | Example |
|---|---|---|
| `/tmp` | Short-lived files. Cleared automatically, like a phone's "recently deleted" | Log files from a test script |
| `/proc` | Virtual files with live info about processes and the system | `/proc/cpuinfo` |
| `/sys` | Virtual files with live info about hardware and the kernel | Device details |
| `/run` | Data from running processes, cleared on reboot | Process ID files |

## How Linux finds a command: `PATH`
When I type `ls`, Linux doesn't search the whole disk. It checks only the folders listed in the `PATH` variable, in order.

* `echo $PATH` shows the list, separated by `:` (for example `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`)
* `which ls` shows where a command lives (`/usr/bin/ls`)
* `command not found` means the program isn't in any `PATH` folder, either because it isn't installed or because its folder isn't in `PATH`

## Why this matters in DevOps
* **Troubleshooting:** check logs in `/var/log` and config in `/etc`.
* **Installing tools properly:** use `/opt`, not `/tmp` or a random folder.
* **Disk space problems:** new disks get mounted, often via `/mnt`.
* **"command not found" errors:** usually a `PATH` problem.
* **Security:** admin commands need root, and each user's files stay private in `/home`.

## Commands from this lesson
| Command | What it does |
|---|---|
| `cd /` | Go to the root of the file system |
| `ls -ltr` | List in detail (`-l`), sorted by time (`-t`), oldest first (`-r`) |
| `cat /etc/os-release` | Show the Linux version |
| `echo $PATH` | Show where Linux looks for commands |
| `which <command>` | Show where a command is installed |
| `sudo su -` | Switch to the root user (exit with `Ctrl + D`) |
| `sudo adduser <name>` | Create a user, with a home folder in `/home` |
| `su <user>` | Switch to another user |
| `docker ps` | List running containers |
| `docker exec -it <container-id> /bin/bash` | Open a terminal inside a container |
