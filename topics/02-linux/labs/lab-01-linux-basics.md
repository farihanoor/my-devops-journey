# Lab 1: Linux basics

**Goal:** get comfortable moving around and managing files in Linux.
**Environment:** WSL 2, Ubuntu, on Windows

## What I did
1. Moved around the file system with `pwd`, `ls -la` and `cd`
2. Created folders and files with `mkdir -p` and `touch`
3. Read and wrote files with `cat` and `echo >>`
4. Looked up commands with `man`
5. Updated the system and installed packages with `apt`

## What I noticed
* My prompt `fariha@ROGLaptop:~$` shows my user, my machine's name and that I'm in my home folder (`~` is `/home/fariha`)
* When `sudo` asks for my password, nothing appears on screen while I type. That's normal in Linux
* `apt` told me some packages were "no longer required". `sudo apt autoremove -y` cleans these up
* `ls` hides files that start with a dot, like `.gitignore`. `ls -a` shows them
* Running a command prints nothing when it works, for example `mkdir`

## Problems and fixes
* **`touch: cannot touch 'topics/...': No such file or directory`.** I ran the command from inside the `topics` folder, so the relative path pointed to `topics/topics/...`. Fixed by running `cd ..` first. Lesson: check the prompt to see where I am before using relative paths.
* **`git mv` failed with "not under version control"** for a file I hadn't committed yet. Fixed by using the normal `mv` command. Lesson: `git mv` only works on files Git already tracks.
