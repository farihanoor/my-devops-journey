# Day 1 – December 5, 2026

## What I did
* Set up my DevOps lab on Windows: WSL 2 with Ubuntu, Windows Terminal, VS Code with the WSL extension, and Docker Desktop
* Ran my first container with `docker run hello-world`
* Created an SSH key, connected it to GitHub, and created this repo
* Checked my AWS budget alerts
* Learned DevOps fundamentals and the software development life cycle: [DevOps basics](../topics/01-devops-basics/README.md)

## Error I hit and how I fixed it
* Ubuntu showed "Catastrophic failure, Error code: Wsl/Service/E_UNEXPECTED"
* Fixed it by running `wsl --shutdown` and `wsl --update` in PowerShell
* Details in [troubleshooting.md](../troubleshooting.md)

## What I learned today
* DevOps is a culture that improves application delivery through automation, quality, monitoring and continuous testing
* Before DevOps, releases were slow because many separate roles did everything by hand
* SDLC has 6 stages: planning, defining, designing, building, testing and deployment
* DevOps focuses on automating the building, testing and deployment stages
* Practised how to introduce myself for a DevOps role

## Commands I used most
* `wsl -l -v`, `docker run hello-world`, `code .`, `git add`, `git commit`, `git push`