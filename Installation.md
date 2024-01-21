# Installing the Firmware
## Backup first!

If you mess-up your clock, it's only your fault. Backup images from other uses DO NOT WORK as the firmware is locked by MAC address of ESP32.

### Install the USB Serial Port Device Driver

[EleksTube instructions](https://wiki.eleksmaker.com/doku.php?id=ips) instruct for installing a serial port driver.

On Windows 10, plug-in the cable and run Windows Update. It will find and install the driver.

On Linux and Mac it works out of the box.

### Save your original FW

#### Linux/Mac

* Install [esptool.py](https://docs.espressif.com/projects/esptool/en/latest/esp32/). On Mac I used [homebrew](https://brew.sh/) to install it.
* Figure out what the port is, and use esptool.py to read the image. For me:
  esptool.py --port /dev/cu.usbserial-120 read_flash 0x00000 0x400000 backup1.bin

#### windows

* Use the same process as for Linux above or...
* Download the esp32 flash download tool and use it as document in [this reddit discussion](https://community.platformio.org/t/export-of-binary-firmware-files-for-esp32-download-tool/9253).

## Building the Firmware

These instructions assume you already know how to use platform.io, and just need to know WHAT to do.

### Download the Code

You're either reading this file after downloading it already, or you're reading it on github.  I'll assume you can figure out how to get the code from github and put it somewhere on your local machine.  This is your preference.

### Setup Platform IO

If you don't already have platform.io installed, go to [https://platformio.org/](https://platformio.org/install/ide?install=vscode) and follow the instructions there. This project uses the VSCode version.

#### Modify platformio.ini

* Change _upload_port_ and _monitor_port_ to match whatever port your clock is plugged in to.
* For "SI HAI clock" also add RTC by Makuna (developed on 2.3.5) https://github.com/Makuna/Rtc/wiki

## Upload New Firmware

Connect the clock to your computer with USB.

### Upload SPIFFS

In the alien tab, under esp32dev/Platform, select *Upload Filesystem Image*. It should download all the tools it needs and upload the result.

### Compile and Upload the Code

Once the SPIFFS have uploaded, build and upload the code - In the alien tab, under esp32dev/General select *Upload and Monitor*. It will build the binary and upload it. The clock will restart and display the time, though the timezone may be incorrect (you can change this after you have connected the clock to WiFi).
