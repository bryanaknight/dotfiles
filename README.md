# dotfiles
_everything at my fingertips_

## Installation
- clone and run script/bootstrap
- `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/bryanaknight/dotfiles/master/script/bootstrap)"`

## VSCode
`vscode/settings.json` and `vscode/keybindings.json` are symlinked from `~/Library/Application Support/Code/User/` (set up by `script/bootstrap`), so editing settings/keybindings in VSCode updates this repo directly. `vscode/extensions.txt` is a manual snapshot of installed extensions (`code --list-extensions > vscode/extensions.txt`) — regenerate it after installing/removing extensions and commit the update.

## Copilot
`.copilot/copilot-instructions.md` is symlinked to `~/.copilot/copilot-instructions.md` (set up by `script/bootstrap`), so Copilot loads it as global instructions and edits there update this repo directly. Copilot cloud sessions copy this repo into the sandbox's home directory because it has a root `.copilot/` directory, so the same instructions apply there without running bootstrap.

Each skill in `.copilot/skills/` is symlinked into `~/.copilot/skills/` individually, so skills installed some other way are left alone. Current skills: `pr-review`, `pr-author`, and `issue-author`.
