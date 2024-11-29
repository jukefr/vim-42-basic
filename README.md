# vim-42-basic

1. put `vim` in `~/.local/bin`
2. add `export PATH=$HOME/.local/bin:$PATH` in your `~/.zshrc`
3. `source ~/.zshrc` or open a new terminal
4. copy the `.vimrc` in your `~`
5. open vim run `:PlugInstall`
6. in vim again run `:call coc#util#install()`
7. still in vim run `:CocInstall coc-clangd`
8. still in vim run `:VimspectorInstall vscode-cpptools`
9. all done press SPACE to see keybinds
