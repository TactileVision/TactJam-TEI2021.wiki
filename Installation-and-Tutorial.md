On this page, we explain all the steps to install the required components for fully experience the TactJam device. We then provide explanations how to use the device with the GUI.


# Installation


## Installing the TactJam GUI

This is the simplest part of the procedure. You can go to the following [link](https://github.com/TactileVision/TactJam-client/releases) and download the latest executable for your machine (.exe for Windows, .dmg for OS X, .tar.gz for Linux distributions).


## Flashing the TactJam Firmware on the device

This part is a bit more tricky as it requires you to download a software, install required plugins, then open the source code of the TactJam firmware, and finally flash the code on the device. But no worries, we'll go through that together 🤝

1. Go to the firmware repository ([TactJam Firmware](https://github.com/TactileVision/TactJam-firmware)) and clone it or download the source code (click on the green button named "code", then "download zip")
2. Next, download the [Visual Code Studio](https://code.visualstudio.com/) software and install it. This software will help you connecting to the device via USB and flash the code to make everything run smoothly 😌 
3. To do this, we need the [Platform IO](https://platformio.org/) plugin. You can follow the installation instruction on [this page](https://docs.platformio.org/en/latest/integration/ide/vscode.html#installation).
4. Once the plugin is installed, you should be able to detect your device. Connect it through USB, and go to the `device panel` of the Platform IO (see image below).



