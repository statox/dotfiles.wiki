# dotfiles
Welcome to the dotfiles wiki!

## Installation

### Clone the repo
On a new system clone the repo under ~/.dotfiles

`git clone https://github.com:statox/dotfiles ~/.dotfiles`

### Select which files to manage
In `~/.dotfiles/scripts/files_list` 

delete files you dont want to be managed with git

### Execute the script
Execute scripts/set-dotfiles.sh

`sh ~/.dotfiles/scripts/set-dotfiles.sh`

### And voila
The dotfiles in your ~/ are now symlinks to the files in ~/.dotfiles!

Originals dotfiles aren't deleted they are copied under ~/.dotfiles/saved-dotfiles

