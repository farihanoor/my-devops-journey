# Troubleshooting log

Every error I hit while learning, what caused it, and how I fixed it.

## 1. WSL: "Catastrophic failure" (December 5, 2026)
- **Error:** `Catastrophic failure. Error code: Wsl/Service/E_UNEXPECTED` when opening Ubuntu for the first time.
- **Cause:** The WSL service got stuck right after installation.
- **Fix:** In PowerShell, ran `wsl --shutdown`, then `wsl --update`, then `wsl --shutdown` again, and reopened Ubuntu.
- **Lesson:** Restart and update the service before trying to reinstall anything.

## 2. "No such file or directory" when creating files (December 5, 2026)
- **Error:** `touch: cannot touch 'topics/01-devops-basics/README.md': No such file or directory`
- **Cause:** I ran the command from inside the `topics` folder, so the relative path pointed to `topics/topics/...`.
- **Fix:** Ran `cd ..` to go back to the repo's top folder and ran the command again.
- **Lesson:** Check the prompt to see which folder I'm in before using relative paths.
