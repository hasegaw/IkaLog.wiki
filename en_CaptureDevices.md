# Capture Devices

## Products for Windows

- These devices should work with WinIkaLog and IkaLog.py on Windows.

| Recommended | Manufacturer | Product | Spec | Remarks |
|----------|------|-----|----|----|
| * | AVerMedia | [AVT-C875](http://www.avermedia.co.jp/product_swap/avt-c875.html) | 1080p 60fps | USB 2.0 <br> Needs Stream Engine. Set bitrate to highest as possible <br> Device "LGP Stream Engine" <br> HW-based H.264 Encoder |
|   | BlackMagic Design | Intensity Pro | 720p 59.94fps <br> 1080i 59.94fps | Device "Decklink Video Capture" <br> PCIe card |
|  | SKNET | [SK-MVXU3R](http://www.sknet-web.co.jp/product/mvxu3r/) | 1080p 60fps | デバイス名 "MonsterX U3.0R Capture" <br> USB 3.0 接続タイプ <br> IkaLog 開発に利用 <br> アマレコを介して接続確認 |
|  | SKNET | [SK-MVX3A](http://www.sknet-web.co.jp/product/mvx3a/) | 1080p 24fps | PCIe 拡張カードタイプ <br> デバイス名 "SKNET MonsterX3 HD Capture (Path0)" <br> Twitter上で動作報告あり |
|  | SKNET | [SK-MVX3](http://www.sknet-web.co.jp/product/mvx3/) | 1080p 24fps | PCIe 拡張カードタイプ <br> デバイス名 "SKNET MonsterX3 HD Capture (Path0)" <br> 入力画像が全体的に明るめの傾向 |
<br>

Requirements to work with CVCapture:
- Must have a driver for Windows.
- The driver must support 32bit applications.
- Must be operable from OpenCV VideoCapture.

## Products for MacOS X

- These devices should work with IkaLog.py on MacOS X.

| Recommended | Manufacturer | Product | Spec | Remarks |
|----------|------|-----|----|----|
| * | Black Magic<br>Design | [UltraStudio Mini Recorder](https://www.blackmagicdesign.com/jp/store/record-capture-playback/ultrastudiothunderbolt/W-DLUS-04) | 1080p30fps<br>1080i 60fps<br>720p 60fps | Thunderbolt <br> AVFoundation Input |
| * | Black Magic<br>Design | [Intensity Shuttle USB3.0](https://www.blackmagicdesign.com/jp/store/record-capture-playback/ultrastudiothunderbolt/W-DLUS-04) | 1080p30fps<br>1080i 60fps<br>720p 60fps | USB 3.0 Version <br> AVFoundation Input |

Requirements to work with IkaLog on AVFoundationCapture for Mac:
- Must have a driver supports AVFoundation.
- AVFoundationCapture is very early stage of development. Devices not listed on the table above may not work without modifying the code.
