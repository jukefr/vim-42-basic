# vim-42-basic

Portable Vim binary and `.vimrc` setup for 42 school Linux workstations, preconfigured with `vim-plug`, `coc-clangd` C language support, and `Vimspector` debugging.

![42](https://img.shields.io/badge/42-School-000000?style=flat-square&logo=42&logoColor=white)
![Vim](https://img.shields.io/badge/Vim-019733?style=flat-square&logo=vim&logoColor=white)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](https://github.com/jukefr/vim-42-basic/blob/master/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

## Installation

```bash
git clone https://github.com/jukefr/vim-42-basic.git
cd vim-42-basic
mkdir -p ~/.local/bin
cp vim ~/.local/bin/vim
cp .vimrc ~/.vimrc
```

Add `~/.local/bin` to your `PATH` in `~/.zshrc` (if not already present) and reload your shell:

```bash
export PATH="$HOME/.local/bin:$PATH"
source ~/.zshrc
```

Then open `vim` and install the plugins and language tools:

```vim
:PlugInstall
:call coc#util#install()
:CocInstall coc-clangd
:VimspectorInstall vscode-cpptools
```

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).
