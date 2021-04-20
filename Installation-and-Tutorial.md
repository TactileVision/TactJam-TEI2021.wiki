On this page, we explain all the steps to install the required components for fully experience the TactJam device. We then provide explanations how to use the device with the GUI.


# Installation


## Installing the TactJam GUI

This is the simplest part of the procedure. You can go to the following [link](https://github.com/TactileVision/TactJam-client/releases) and download the latest executable for your machine (.exe for Windows, .dmg for OS X, .tar.gz for Linux distributions).


## Flashing the TactJam Firmware on the device

This part is a bit more tricky as it requires you to download a software, install required plugins, then open the source code of the TactJam firmware, and finally flash the code on the device. But no worries, we'll go through that together 🤝

1. Go to the firmware repository ([TactJam Firmware](https://github.com/TactileVision/TactJam-firmware)) and clone it or download the source code (click on the green button named "code", then "download zip")
2. Next, download the [Visual Code Studio](https://code.visualstudio.com/) software and install it. This software will help you connecting to the device via USB and flash the code to make everything run smoothly 😌 
3. To do this, we need the [Platform IO](https://platformio.org/) plugin. You can follow the installation instruction on [this page](https://docs.platformio.org/en/latest/integration/ide/vscode.html#installation).
4. Once the plugin is installed, you should be able to detect your device. Connect it through USB, and go to the `device panel` of the Platform IO (see image below). If you do not see the device connected, you are likely missing the driver to detect it. You can download and install the driver from [this page](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).

![Platform IO - Device panel](https://user-images.githubusercontent.com/5594020/115366989-0f773800-a1c6-11eb-9b77-a1a539fde989.jpg)

5. Once you can detect the device, you can open the project you downloaded on step 1. with the Platform IO plugin. Go to the "Projects" menu of the "PIO Home" tab (similar to the step above), then click on "Add Existing" in the top-right corner. Go to the folder where you downloaded the source code, and select the `TACT` folder inside it as the root folder of the project.
6. Once the project opened, open the `platformio.ini` file and update the upload port to the one used by your machine. For example, `upload port = COM4` or `upload_port = /dev/cu.SLAB_USBtoUART` (you can check which port is used on step 4.)
7. Almost there 💪. You should now be able to build the source code by clicking on the check mark icon at the bottom of the window *see image below). If the build is successful, you can upload the binaries by clicking the arrow icon next to the checkmark (see image below).

![Platform IO - Build and Flash](https://user-images.githubusercontent.com/5594020/115370116-0b004e80-a1c9-11eb-976a-6c16d0ffb149.jpg)

8. If everything worked, your TactJam device should now be ready to use! Enjoy 😎 
