# IkaLog on Digilent Pynq board (Project Inq)

Pynq is the evaluation board of Xilinx Zynq PSOC(Programmable System on Chip) that has dual-core ARM processors, 512MB DDR3 Memory, and 2X HDMI Ports. Xilinx also provides Linux image that can be written to micro SD card and boot the board easily.

Generally, IkaLog needs these goods to run:

* A computer (Windows, Mac, and Linux) to run IkaLog
* An HDMI Capture Device supported by corresponding operating system
* An HDMI video splitter to feed the video to the computer, as well as your TV
* Cables to connect these devices
* And, Wii U console, of course

To obtain these, you may need to spend $300 or more. If you don't have a computer that works with IkaLog, additional thousands of dollars will be spent.

Project Inq aims to run IkaLog on an inexpensive computer. 

We do know Raspberry Pi 3 is available today and it's performance is quite good, but video input features are lacking if you want to run IkaLog on the board. Of course, you still need to get a splitter.

Digilent Pynq board have everything we need to run IkaLog. It has dual-core ARM processors (not so powerful indeed), and HDMI Input/Output that we have an opportunity to configure those ports as HDMI video capture device and splitter. PL also can be algorithm accelerator.

Project Inq is still Proof of Concept.

## How to run IkaLog on Pynq

This procedure is subject to change.

* Write Linux image to a micro SD card. pynq_z1_image_2016_09_14.img should work.
* Insert the micro SD card into Pynq, set the jumper to SD mode. Linux should come up.
* Login to Pynq using id/pass = xilinx/xilinx. The default IP address is 192.168.2.99/24.
* Install dependencies.
```
pip3 install u-msgpack-python
...
```
* Clone IkaLog from GitHub.
```
https://github.com/hasegaw/IkaLog.git
```
* Configure IkaConfig.py. <br> Since Pynq doesn't have X Window system, you should disable `Screen` output. Source `PYNQ` is available.
```
INPUT_SOURCE='PYNQ'
```
* `PYNQ` Input utilizes `base.bit` overlay used by Jupiter Notebook demonstration. Make sure loading the overlay before running IkaLog. Run python and do (as root):
```
from pynq import Overlay
Overlay("base.bit").download()
```
* Run IkaLog.py (as root; IkaLog needs to access to HDMI interface)
```
python3 IkaLog.py
```
* Have a fun and hack!


