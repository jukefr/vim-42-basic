# vim-42-basic

1. put `vim` in `~/.local/bin`
2. add `export PATH=$HOME/.local/bin:$PATH` in your `~/.zshrc`
3. copy the `.vimrc` in your `~`
4. open vim run `:PlugInstall`
5. in vim again run `:call coc#util#install()`
6. still in vim run `:CocInstall coc-clangd`
7. all done
