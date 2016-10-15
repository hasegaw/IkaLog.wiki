# IkaLog Users & Developers Wiki

See [[en_Home]] for English pages.

* [はじめてのWinIkaLog](ja_WinIkaLog) - ダウンロードしたらほぼそのまま使える Windows 版バイナリ
* [よくある質問とその回答](ja_FAQ)
* [HDMI キャプチャデバイスの選び方](CaptureDevices) - 動作確認済みキャプチャ機器などの情報はこちら
* [IkaLog-ja](https://groups.google.com/forum/#!forum/ikalog-ja) - Google グループ(Webフォーラム)
* [IkaLog Store （IkaLog 作者に還元できるアフィリエイトリンク集）](http://d.ballade.jp/2015/10/IkaLogStore.html)
* [「スプラトゥーン」リアルタイム画像解析ツール 「IkaLog」の裏側 ](http://www.slideshare.net/TakeshiHasegawa1/20151016ssmjpikalog) - 動作原理を知りたい方はこちら

## 環境構築方法

下記は IkaLog の動作に必要な Python 環境および関連モジュールを導入し IkaLog を動かすための解説です。
WinIkaLog をそのまま使うのではなく、自分でカスタマイズしたい場合、開発したい場合に参照してください。

動作／開発に必要な環境の構築方法
* [開発環境の構築(Windows)](開発環境の構築(Windows))
* [開発環境の構築(Mac)](開発環境の構築(Mac))
* [開発環境の構築(Linux)](開発環境の構築(Linux))

IkaLog の導入
* [GitHubからのIkaLog導入](ja_Installation_CLI)

## IkaLog.py (IkaLog CLI)

* [IkaConfig.py の設定方法](en_IkaConfig) ※英語の説明のみ
* [IkaWatcher](ja_IkaWatcher) - ビデオ録画ファイルを検出したら IkaLog で自動処理するツール
* [Project Inq](en_Installation_Pynq) - Digilent Pynqボードでの実行方法 ※英語の説明のみ


## 開発者向け

下記は IkaLog 開発にあたって参考となるような情報をまとめています。

IkaLog プロジェクト全般
* [基本デザイン](基本デザイン)
* [IkaLog開発指針](IkaLog開発指針)
* [Pull Request ルール](Pull Request ルール)

IkaLogソースのいじり方
* [既存の認識シーンの調整、テスト](既存の認識シーンの調整、テスト)
* [IkaMatcher](IkaMatcher)

IkaLogの動作テストなど
* [IkaUIのPy2exe手順](IkaUI_py2exe) - 動作テスト用Windows向け実行ファイルの生成方法
* [インプットプラグインを単体で動かす](インプットプラグインを単体で動かす)

新要素への対応、機械学習
* [ブキの追加](ブキの追加)
* [ブキ画像の学習](ブキ画像の学習)
* [死因画像の学習](死因画像の学習)

