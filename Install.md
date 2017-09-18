## Install

**PHPCD requires you**
 - [vim-plug](https://github.com/junegunn/vim-plug) installed
 - php 5.3 or later

**after these confirmed, you can**
 - add `Plug 'xiaohuilam/phpcd.vim', { 'for': 'php' }` between `call plug#begin()` and `call plug#end()` in your .vimrc or init.vim file
 - run `:PlugInstall` in vim

**trouble shooting**
 - if error throwing while composer processing, try cd into your dir plugged( **call plug#begin(**`this is path`**)** ), manually run composer install/update command.