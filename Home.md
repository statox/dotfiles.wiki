# dotfiles
Welcome to the dotfiles wiki!

## Installation

On a new system clone the repo under ~/.dotfiles

`git clone https://github.com:statox/dotfiles ~/.dotfiles`

In `~/.dotfiles/scripts/files_list` delete files you dont want to be managed with git

and then execute scripts/set-dotfiles.sh

`sh ~/.dotfiles/scripts/set-dotfiles.sh`

Originals dotfiles aren't deleted they are copied under ~/.dotfiles/saved-dotfiles
Then symlinks are made between the files in ~/.dotfiles and your home directory