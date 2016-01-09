# Testing your capture device with IkaLog

IkaLog needs HDMI capture devices to handle Splatoon video in realtime. This article describes how to test your capture device as IkaLog input.

- This article does not apply to WinIkaLog (binary distribution).

See also:
- [[en_WiiUSetup]]
- [[en_CaptureDevices]]


## CVCapture (Windows)

CVCapture is typical video capture method based on OpenCV VideoCapture feature. This method has some limitations.


* Needs DirectShow driver for Capture Device that compatible with your Python binary. 
* The DirectShow must be compatible with your python binary. If you are running 64bit version of Python.exe, your driver must be compatible with 64bit applications.
* We found OpenCV VideoCapture feature is incompatible with some drivers. It means CVCapture cannot handle all of video capture devices.

Tested with:
- AVerMedia AVT-C825 (needs StreamEngine software)

````
(Windows)
> SET PYTHONPATH=.
> python3 ikalog/inputs/cvcapture.py
````

````
(MacOS X)
dhcp44-82:IkaLog hasegaw$ export PYTHONPATH=.
dhcp44-82:IkaLog hasegaw$ python3 ikalog/inputs/cvcapture.py
````

````
0: Input source 1 *(Windows only - You should see list of capture devices here)*
1: Input source 2
2: Input source 3
3: Input source 4
4: Input source 5
5: Input source 6
6: Input source 7
7: Input source 8
8: Input source 9
9: Input source 10
Please input number (or name) of capture device: 0
<__main__.CVCapture object at 0x10e588518>: initalizing capture device 0
*(Preview window should show up)*
````
To configure the device in IkaConfig.py:
````
    source = inputs.CVCapture()
    source.start_camera(1)     # Specify your device's number
````

## AVFoundationCapture (for MacOS X)

AVFoudationCapture is available for MacOS X environment. This captures video through AVFoundation framework. 

Tested with:
* BlackMagic Design UltraMini Studio Recorder
* BlackMagic Design UltraMini Intensity Shuttle (USB3.0 Version)

Procedure:
* Power Wii U and make sure HDMI out is active.
* Configure WiiU to output 720p (1280x720).
* Connect your Capture Device to Wii U.
* Connect the device to your Mac.
* Follow the instructions below.
````
$ cd IkaLog/
$ export PYTHONPATH=.
$ python3 ikalog/inputs/osx/avfoundation_capture.py
2015-10-22 16:56:05.402 Python[4652:460945] Device[0]: FaceTime HD Camera
2015-10-22 16:56:05.402 Python[4652:460945] Device[1]: Blackmagic UltraStudio Mini Recorder
Please input number of capture device: 1 *(Type the device number)*
<__main__.AVFoundationCapture object at 0x10f0b4b38>: initializing capture device 1
2015-10-22 16:56:12.291 Python[4652:460945] Seleted capture device: Blackmagic UltraStudio Mini Recorder | uniqueID:(snip) | modelID:UltraStudio Mini Recorder
*(Preview window should show up)*
````
To configure the device in IkaConfig.py:
````
    source = inputs.AVFoundationCapture()
    source.start_camera(1)     # Specify your device's number
````

## GStream Capture
