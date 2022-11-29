### ddc_vimをUNIXで使う設定に変更

```markdown
git clone git@github.com:takkii/ddc_vim.git

git@github.com:takkii/ddc_spring_load.git
```

※ 両方の設定ファイルは$HOMEに置いてください。

<s>ddc_win (Windows/Vim/ddc.vim)</s>

_環境構築(Win版)_

```markdown
# python3 >= 3.10.x downloads
https://www.python.org/downloads/windows/

※ INSTALL_PATH: C:\Python3

# Windows環境変数
PYTHONWARNINGS
ignore::DeprecationWarning

# vim downloads
https://github.com/vim/vim-win32-installer/releases

# ダウンロード例
gvim_8.2.3908_x64.exe

# denoをscoopで入れる
https://scoop.sh/

iwr -useb get.scoop.sh | iex
scoop install deno

# vim-plug
iwr -useb https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim |`
>>     ni $HOME/vimfiles/autoload/plug.vim -Force

# Vim起動
:PlugInstall
:LspInstallServer
```

#### 設定

```markdown
cd $HOME

git clone https://github.com/takkii/ddc_win.git
git clone https://github.com/takkii/ddc_spring_load.git

# $HOME/.vimrc
" ddc_win.
if filereadable(expand('~/ddc_win/.vimrc'))
  source ~/ddc_win/.vimrc
endif

" ddc setting load.
if filereadable(expand('~/ddc_spring_load/autoload/spring_load.vim'))
  source ~/ddc_spring_load/autoload/spring_load.vim
endif

# $HOME/.gvimrc
if filereadable(expand('~/ddc_win/.vimrc'))
  source ~/ddc_win/.gvimrc
endif
```