### What is an operating system?
Users and applications both need the hardware (CPU, memory, storage, network), but neither can talk to it directly. The operating system is the software layer in between. It handles:
* **Process management:** which program gets the CPU and when
* **Memory management:** giving each program the memory it needs
* **Device management:** disks, keyboards, displays
* **Network management**

Users talk to the OS through a GUI (Windows is GUI-first) or a CLI (Linux is CLI-first).

### Short history
* **Unix** (Bell Labs, from 1969): one of the first widely used operating systems
* **Windows** (1985): made computers easy with a graphical interface
* **Minix** (1987): a small Unix-like system built for teaching
* **Linux** (1991): Linus Torvalds released the Linux kernel, open source

### Why companies use Linux
* Open source: anyone can see and improve the code, and a large community keeps it secure
* Free to use
* Most servers and cloud workloads run on Linux

### Linux structure (bottom to top)
1. **Hardware**
2. **Linux kernel:** the engine. Does process, memory, file system and network management.
3. **System libraries and utilities:** basic commands and libraries that come with the OS
4. **Shell (CLI) or GUI:** how users interact. On servers it's almost always the CLI.

### Linux distributions
Because Linux is open source, companies take the kernel, add their own tools and features, and release it as a distribution:
* **Ubuntu** (by Canonical): beginner friendly, the one I use
* **Red Hat (RHEL)**, **Fedora**, **Debian**, **Alpine**

They share the same core, so a shell script written on Ubuntu usually also works on Red Hat, but not on Windows.

### Ways to run Linux for learning
1. **WSL 2 on Windows** (what I use): `wsl --install`. It runs a real Linux kernel in a lightweight virtual machine.
2. **A Docker container** running Ubuntu
3. **A cloud VM** (EC2, Azure VM): works, but costs money and has to be stopped after use

### Package managers
A package manager installs, upgrades and removes software from trusted online repositories. Ubuntu's package manager is **apt** (Red Hat uses dnf/yum). If a package isn't in apt, I can download it with `curl` or `wget`.

### Folder structure
See [Linux folder structure](linux-folder-structure.md): what every top-level folder is for, the prompt, and how `PATH` works.

## Labs

| Lab | File | What it does |
|---|---|---|
| Linux basics in WSL | [lab-01-linux-basics.md](labs/lab-01-linux-basics.md) | Ran pwd, ls -la, cd, mkdir, touch, cat, echo and man in WSL Ubuntu, and started my cheatsheet |
| Linux folder structure | [lab-02-folder-structure.md](labs/lab-02-folder-structure.md) | Explored /, /etc, /var/log, /home, /opt, /mnt and PATH in WSL Ubuntu |
