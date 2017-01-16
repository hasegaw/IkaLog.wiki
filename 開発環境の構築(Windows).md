# 開発環境の構築(Windows)

IkaLog 開発（もしくは実行）に必要な Python 3.4 環境を Windows 上に開発するための手順です。

下記は Python 3.4 を C:\IkaLog\python34\ に新規インストールする前提の解説

## インストール先ディレクトリの作成

コマンドプロンプト(cmd.exe)を起動し、下記コマンドを実行

mkdir c:\IkaLog
mkdir c:\IkaLog\archives

## Python 3.4.3 のインストール

下記サイトから Python 3.4.3 を入手する
 https://www.python.org/downloads/release/python-343/
 https://www.python.org/ftp/python/3.4.3/python-3.4.3.msi

上記MSIファイルを下記ディレクトリにインストールする
 C:\IkaLog\Python34

## NumPy, OpenCV 3.0 のインストール

以下のサイトから NumPy, OpenCV をダウンロードし、ファイルを c:\IkaLog\archives\ に配置する。

URL:
  http://www.lfd.uci.edu/~gohlke/pythonlibs/

ダウンロードするファイル:
  numpy‑1.9.3+mkl‑cp34‑none‑win32.whl
  opencv_python‑3.0.0‑cp34‑none‑win32.whl

※ cp34 は CPython 3.4, win32 は 32bit 版を示している

## インストール作業

````
cd c:\IkaLog\Python34\Scripts
pip install "C:\IkaLog\Archives\numpy-1.9.3+mkl-cp34-none-win32.whl"
pip install "C:\IkaLog\Archives\opencv_python-3.0.0-cp34-none-win32.whl"
pip install slackweb
pip install fluent-logger
pip install requests-oauthlib
pip install urllib3
pip install u-msgpack-python
pip install Pillow
pip install tornado
pip install certifi
````

IkaUI を動かす場合はさらに PyYAML, wxPython 3.x の Wheel パッケージを探してきて pip install