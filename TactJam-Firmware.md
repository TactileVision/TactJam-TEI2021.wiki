## Flash the Firmware

If you just assembled your TactJam dev kit you can load the firmware onto the ESP in two different ways - 1) build the binary from sources or 2) use precompiled binaries provided with each release (see [list of releases](https://github.com/TactileVision/TactJam-firmware/releases)).


### Build from Sources

#### Install Visual Studio Code and PlatformIO

First download and install Visual Studio Code ([official website](https://code.visualstudio.com/Download)).

![Visual Studio Code download](https://github.com/TactileVision/TactJam-TEI2021/wiki/img/VSC.png)

Then open VS Code and click on the extensions button (left menu bar) and search for **platformio**. Click on install and restart VS Code afterwards to activate the extension.

![Visual Studio Code and PlatformIO](https://github.com/TactileVision/TactJam-TEI2021/wiki/img/VSC_PIO.png)


#### Clone the Firmware Repository

Clone the TactJam firmware repository from [https://github.com/TactileVision/TactJam-firmware](https://github.com/TactileVision/TactJam-firmware) and make sure to include its submodules. To do so run `git clone --recurse-submodules https://github.com/TactileVision/TactJam-firmware.git` from your terminal. Then open the **PIO Home** panel from the left menu bar in VS code and select the **Projects** tab. Click on **Add Existing** and choose the directory where you cloned the TactJam firmware into.

![PIO Home](https://github.com/TactileVision/TactJam-TEI2021/wiki/img/PIO_home.png)


#### Configure the Project

Open the **platformio.ini** file from the project's root directory. There are a couple of options you can choose from to customize the build process and binary. The most important sections are board selection and the USB port. Make sure to select board revision **1** since this is the one we shipped. If you want to disable debug information, simply comment out or remove `${debug.build_flags}` from the tact-environment's build flags. 

```
[board]
build_flags = -D TACT_BOARD_REV=1

[env:tact]
upload_port = /dev/cu.SLAB_USBtoUART # or COM port on Windows
build_flags =
	${version.build_flags}
	${board.build_flags}
#	${debug.build_flags}
```

#### Build and upload the Firmware

If you never used an ESP32 before on your computer you may need to install the correct UART driver. Otherwise the ESP won't show up in the list of detected devices. For the ESP dev board we shipped you can get the driver from [Silicon Laboratories](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).

After you checked that the ESP is connected and recognized by your computer you can run the **Upload** command from the PlatformIO **Project Tasks**. This will compile the binary and upload it to the selected port.

![PIO Home](https://github.com/TactileVision/TactJam-TEI2021/wiki/img/PIO_upload.png)


### Upload precompiled Binaries

...