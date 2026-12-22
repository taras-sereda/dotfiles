# dotfiles

## Installation
1. tmux conf: `cp .tmux.conf $HOME/ && git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`
1. vim conf: `cp .vimrc $HOME/`
1. cp relevant part of .bashrc to $HOME/.bashrc
1. fd ignore conf for rust's fd: `cp .fdignore <git-repo>`
1. For fish shell: `cp config.fish $HOME/.config/fish/`
1. Show NVIDIA GPU requests in the K9s Pods view with `mkdir -p ~/.config/k9s && cp k9s/views.yaml ~/.config/k9s/`
1. git conf global: `cp .gitconfig $HOME/`
1. git conf local repo: `cd <git-repo> && git config --local include.path .gitconfig`

## Dependecies
1. vim-plug - vim plugin manager. Follow official installation [instructions](https://github.com/junegunn/vim-plug?tab=readme-ov-file#vim) to install
1. fd - `cargo install fd-find`
1. fzf - follow official insallation instratcion to [install from sources](https://github.com/junegunn/fzf?tab=readme-ov-file#using-git)

## Vimrc Post Installation
1. Open vim and run `:PlugInstall` to install plugins listed in the config
1. YouCompleteMe requires to run additional installation step: `cd $HOME/.vim/plugged/YouCompleteMe && python3 install.py --clang-completer`

## tmuxp
1. mkdir $HOME/.config/tmuxp
1. cp tmux-ml.yaml $HOME/.config/tmuxp/
1. tmuxp load tmux-ml

## misc
1. `urldecode` - decodes url encoded file with python's `urllib.parse`

   Example:`urldecode < file.txt`

## firefox
1. make tabs smaller. Open `about:config` set `browser.uidensity=1`
