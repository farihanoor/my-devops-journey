# Day 2 – December 6, 2026 (finished December 7)

## What I did
* Learned Linux fundamentals: operating systems, the Linux kernel, distributions and package managers
* Learned the Linux folder structure and explored every top-level folder in WSL Ubuntu
* Practised every command hands-on in WSL Ubuntu
* Wrote my notes in [Linux notes](../topics/02-linux/README.md) and [Linux folder structure](../topics/02-linux/linux-folder-structure.md), and started my [Linux cheatsheet](../topics/02-linux/linux-cheatsheet.md)

## What I learned today

### Linux fundamentals
* An operating system sits between users or apps and the hardware, and manages processes, memory, devices and the network
* The Linux kernel is the core of Linux. Distributions like Ubuntu and Red Hat add their own tools on top of it
* Most servers and cloud workloads run on Linux, because it's open source, free and community maintained
* apt is Ubuntu's package manager. Always run `sudo apt update` before installing anything

### Folder structure
* Every Linux system uses the same layout under `/`: configs in `/etc`, logs in `/var/log`, users in `/home`, third-party tools in `/opt`, extra disks in `/mnt`
* `/bin` holds everyday commands anyone can run, and `/sbin` holds admin commands that need root
* The prompt shows who I am and where I am: `user@hostname:path$`, and `$` changes to `#` for root
* Linux finds commands through the `PATH` variable. "command not found" means the program isn't in any `PATH` folder
* In WSL, `/mnt/c` is my Windows C: drive

## Commands I used most
* `pwd`, `ls -la`, `ls -ltr`, `cd /`, `mkdir`, `touch`, `cat`, `echo`, `man`, `sudo apt install`, `echo $PATH`, `which ls`
