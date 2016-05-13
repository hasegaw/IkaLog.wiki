# IkaWatcher 

IkaWatcher は、指定したディレクトリを監視します。新しいビデオファイルを検出したら IkaLog.py を実行してビデオファイルを解析します。

### おことわり

IkaWatcher を動作させるためには IkaLog を GitHub から入手し、実行環境を準備する必要があります。これらの手順については Wiki 上の情報を確認してください。個別の環境構築サポート依頼には応じません。

## IkaWatcher 実行の準備

* watchdog モジュールをインストールしてください。 <br> https://pypi.python.org/pypi/watchdog
* IkaConfig.py を設定してください。

## IkaWatcher の実行方法

### コマンドライン
```
dhcp44-80:IkaLog_github12 hasegaw$ ./tools/IkaWatcher.py --help
usage: IkaWatcher.py [-h] --video_dir VIDEO_DIR [--video_ext VIDEO_EXT]

optional arguments:
  -h, --help            show this help message and exit
  --video_dir VIDEO_DIR, -d VIDEO_DIR
  --video_ext VIDEO_EXT, -e VIDEO_EXT
```

| オプション | 説明 | 設定例 |
|----|----|----|
| --h, --help |ヘルプを表示します。| |
| --video_dir VIDEO_DIR <br>-d VIDEO_DIR | 監視先となる、ビデオファイルが置かれるディレクトリを指定します。(必須) | -d ~/Videos |
| --video_ext VIDEO_EXT <br>-e VIDEO_EXT | ビデオファイルに付けられる拡張子を指定します。 | -e .avi |

### 実行例

コマンドラインからオプションを指定し実行します。

```
dhcp44-80:IkaLog_github12 hasegaw$ ./tools/IkaWatcher.py -d videos/
==== Started IkaWatcher ====
Automatically run IkaLog when the following files are created.
Target video files: videos/*.mp4
```

IkaWatcher 動作中、パターン（例: videos/*.mp4）にマッチするビデオファイルが生成されると、 IkaWatcher が IkaLog.py を起動してビデオファイルを処理します。実行されるコマンドは下記相当となります。

```$IKALOG_PATH/IkaLog.py -f ビデオファイル.mp4```

終了する場合は Ctrl-C を押下します。

```
^C==== KeyboardInterrupt ====
dhcp44-80:IkaLog_github12 hasegaw$
```