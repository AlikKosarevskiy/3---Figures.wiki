Raspberry pi 4 + 1 display DSI + 2 HDMI Displays
START 
1 - image Raspbrry Pi OS
2 - Start with DSI only
3 - fix a sensor screen Bug (https://spotpear.com/index.php/index/product/detail/id/1022.html)
Note:

1. Not include Raspberry Pi and SD Card

2. Not Support the Raspberry Pi Zero/Zero W/Zero 2W

3. Display not need configuration But Touch need add configuration , More see this weblink: https://www.spotpear.com/index.php/index/study/detail/id/715.html
Please download the latest version of the image on the Raspberry Pi official website.

1) Add the following lines to the end of config.txt, then save and eject the TF card safely.

dtoverlay=gt911-3b
dtoverlay=gt911-4b
dtparam=i2c_arm=on


2) Download [gt911-3b.dtbo](https://cdn.static.spotpear.com/uploads/download/diver/rpi-dsi-board/gt911-3b.dtbo) and [gt911-4b.dtbo](https://cdn.static.spotpear.com/uploads/download/diver/rpi-dsi-board/gt911-4b.dtbo) Copy these two files to the overlays directory (/boot/overlays/)

3) Save and quit the TF card safely, and insert the TF card into the Raspberry Pi.
