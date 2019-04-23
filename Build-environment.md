# macOS

# Windows 10

# Linux
## Ubuntu
1. Qtのインストーラをダウンロード<br>
  `$ wget http://download.qt.io/official_releases/qt/5.12/5.12.3/qt-opensource-linux-x64-5.12.3.run`
1. インストーラに実行属性を付ける<br>
  `$ chmod 755 qt-opensource-linux-x64-5.12.3.run`
1. インストーラ実行<br>
  `$ ./qt-opensource-linux-x64-5.12.3.run`
1. OpenGL ライブラリのインストール<br>
  `$ sudo apt-get install mesa-common-dev`<br>
  `$ sudo apt-get install libglu1-mesa-dev -y`
1. git インストール<br>
  `$ sudo apt-get install git`
1. 作業用のディレクトリを作成<br>
  `$ mkdir <作業用ディレクトリ>`
1. プロジェクトを clone<br>
  `$ git clone https://github.com/haraki/farman.git`
1. Qt Creator を起動し、clone したプロジェクトを読み込む
1. qmake 及びビルドを実行

参考 : https://qiita.com/chlochan/items/53f1276522d03f460a81

