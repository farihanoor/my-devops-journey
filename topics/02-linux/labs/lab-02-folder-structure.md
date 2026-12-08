# Lab 2: Linux folder structure

**Goal:** explore the standard Linux folders and see what each one holds.
**Environment:** WSL 2, Ubuntu, on Windows

## What I did
1. Went to the root with `cd /` and listed everything with `ls -ltr`
2. Checked the OS version with `cat /etc/os-release`
3. Looked inside `/var/log`, `/home`, `/opt` and `/mnt`
4. Found where commands live with `which ls`, and read the `PATH` with `echo $PATH`

## What I noticed
* `cat /etc/os-release` shows I'm running Ubuntu 26.04 LTS (codename "resolute")
* `/home` contains my user folder, `fariha`
* `/mnt` contains `c`, which is my Windows C: drive. WSL mounts it there so Linux can reach my Windows files
* `which ls` shows that `ls` lives in `/usr/bin/ls`
* My `PATH` includes the standard Linux folders (`/usr/local/bin`, `/usr/bin`, `/bin` and others) and also Windows folders under `/mnt/c/...`. That's why I can run Windows programs like `code` and `explorer.exe` from Linux

## Problems and fixes
* None. Everything worked as expected.

