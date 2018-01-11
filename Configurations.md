### Tabline, Statusline, Lint Message, Command line and Message

Disable Statusline by using

```vim
let g:gonvim_draw_statusline = 0
```

Disable Tabline by using

```vim
let g:gonvim_draw_tabline = 0
```

Disable the lint message popup using

```vim
let g:gonvim_draw_lint = 0
```

Start in fullscreen mode

```vim
let g:gonvim_start_fullscreen = 1
```

### Fuzzy finder in GUI

![](https://raw.githubusercontent.com/wiki/dzhou121/gonvim/screenshots/fuzzy.png)

To set up fuzzy finder :

* Install [dzhou121/gonvim-fuzzy](https://github.com/dzhou121/gonvim-fuzzy).

Add any these in your `init.vim` file based on your plugin manager.

```vim
Plug 'dzhou121/gonvim-fuzzy'       " Vim plug
Neobundle 'dzhou121/gonvim-fuzzy'  " Neobundle
Plugin 'dzhou121/gonvim-fuzzy'     " Vundle
```

Now you have the following commands available for fuzzy gui search:

```
GonvimFuzzyFiles   - For Files
GonvimFuzzyBLines  - For Lines in the Current File
GonvimFuzzyAg      - For runing FZF_AG ( searches current directory )
GonvimFuzzyBuffers - For searching opened Buffers
```

## Autocomplete Menu and Function signature

![Readme](https://raw.githubusercontent.com/wiki/dzhou121/gonvim/screenshots/popup.png)
![Readme](https://raw.githubusercontent.com/wiki/dzhou121/gonvim/screenshots/signature.png)

## Miscellaneous Configuration

#### Disable drawing of split by gonvim

```vim
let g:gonvim_draw_split = 0
```

#### Font and Line spacing

To change font and line spacing

* Install [equalsraf/neovim-gui-shim](https://github.com/equalsraf/neovim-gui-shim)

Add any these in your `init.vim` file based on your plugin manager.

```vim
Plug 'equalsraf/neovim-gui-shim'       " Vim plug
Neobundle 'equalsraf/neovim-gui-shim'  " Neobundle
Plugin 'equalsraf/neovim-gui-shim'     " Vundle
```

* Now use the following in your `ginit.vim`

```vim
GuiFont Monaco:h13
GuiLinespace 8
```
