# Day 1 – December 5, 2026

## What I did
- Installed WSL 2 and Ubuntu on my Windows laptop
- Set up Windows Terminal, VS Code (WSL extension) and Docker Desktop
- Created an SSH key and connected it to GitHub

## Error I hit and how I fixed it
- Ubuntu showed "Catastrophic failure, Error code: Wsl/Service/E_UNEXPECTED"
- Fixed it by running `wsl --shutdown` and `wsl --update` in PowerShell

## Commands I used most
- `wsl -l -v`, `docker run hello-world`, `code .`