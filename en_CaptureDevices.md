# Capture Devices

## Products for Windows

- These devices should work with WinIkaLog and IkaLog.py on Windows.

| Recommended | Manufacturer | Product | Spec | Remarks |
|----------|------|-----|----|----|
| * | AVerMedia | [AVT-C875](http://www.avermedia.co.jp/product_swap/avt-c875.html) | 1080p 60fps | USB 2.0 <br> Needs Stream Engine. Set bitrate to highest as possible <br> Device "LGP Stream Engine" <br> HW-based H.264 Encoder |
|   | BlackMagic Design | Intensity Pro | 720p 59.94fps <br> 1080i 59.94fps | Device "Decklink Video Capture" <br> PCIe card <br> Use DirectShow Input (IkaLog CLI only) <br> or via AmarecLive! |
|   | BlackMagic Design | Intensity Shuttle USB3.0 | 720p 59.94fps <br> 1080i 59.94fps | Use DirectShow Input (IkaLog CLI only) <br> or via AmarecLive! |
|  | SKNET | [SK-MVXU3R](http://www.sknet-web.co.jp/product/mvxu3r/) | 1080p 60fps | デバイス名 "MonsterX U3.0R Capture" <br> USB 3.0 <br> an IkaLog developer has one <br> Use DirectShow Input (IkaLog CLI only) <br> or via AmarecLive! |
|  | SKNET | [SK-MVX3A](http://www.sknet-web.co.jp/product/mvx3a/) | 1080p 24fps | PCIe card <br> device "SKNET MonsterX3 HD Capture (Path0)" <br> Reported on Twitter |
|  | SKNET | [SK-MVX3](http://www.sknet-web.co.jp/product/mvx3/) | 1080p 24fps | PCIe card <br> device "SKNET MonsterX3 HD Capture (Path0)" <br> Weird color range |
<br>
- Elgato Game Capture series are not supported.It seems there are product-specific initialization issues. You still can try ScreenCapture (Desktop Capture) in WinIkaLog with the bundled softwares, or purchase XSplit premium license.
- Though I won't spend my time for Elgato hardwares, looking for someone can develop a workaround. I have a modified version of OBS (on Mac) that can redistribute WiiU image to IkaLog, as a proof of concept. It needs the knowledge of C, Python, basic knowledge of  image formats/codecs, and enough experience to modifiy OBS by oneself. Let me know if you are interested in. 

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
- I'm looking for someone can develop extended version of OBS that allows IkaLog, broadcasting, and recording simultaneously. I have a modified version of OBS (on Mac) that can redistribute WiiU image to IkaLog, as a proof of concept. It needs the knowledge of C, Python, basic knowledge of  image formats/codecs, and enough experience to modifiy OBS by oneself. Let me know if you are interested in. 


Requirements to work with IkaLog on AVFoundationCapture for Mac:
- Must have a driver supports AVFoundation.
- AVFoundationCapture is very early stage of development. Devices not listed on the table above may not work without modifying the code.
