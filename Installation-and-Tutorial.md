On this page, we explain all the steps to install the required components for fully experience the TactJam device. We then provide explanations how to use the device with the GUI.

# TactJam Dev Kit

## What is included

- one TactJam PCB
- one ESP32 dev board by AZ-Delivery ([product page](https://az-delivery.de/en/products/esp32-developmentboard))
- eight actuators (ERM) with cable (each 1.5m) and JST connector
- two strips of Kinesio-tape (each 0.5m)


## What you need

- two micro USB cables
  - one cable to power the TactJam dev kit (no data lines needed for this purpose)
  - one cable to transfer data between your PC and the TactJam dev kit
- computer with Linux, Windows, or macOS

## Assemble the Device

1. Unpack every part and check for any visible damage. In case of any damage don’t move on to next step.
2. Unscrew the bottom plate.
3. Plug the ESP dev board onto the headers of the bottom side of the TactJam PCB.
4. Plug the actuator cables into the JST connectors on the bottom side of the TactJam PCB.
5. Screw the back plate back onto the TactJam PCB.


## How to connect

1. connect the power supply with the PCB
2. connect the ESP to the computer



# Installation

## Flashing the TactJam Firmware on the device

This part is a bit more tricky as it requires you to download a software, install required plugins, then open the source code of the TactJam firmware, and finally flash the code on the device. But no worries, we'll go through that together 🤝

1. Get the firmware source code: **choose your preferred option** *(spoiler, option 1 is the easier one 😉)*
    - **Option 1:** use git
        1. Open the Terminal and navigate to a directory where you want to clone the repository into.
        2. Type the following git command: `git clone --recurse-submodules https://github.com/TactileVision/TactJam-firmware.git`
    - **Option 2:** download from GitHub manually
        1. In your browser go to the repository [TactJam Firmware](https://github.com/TactileVision/TactJam-firmware).
        2. Select the "main" branch (dropdown menu at the top-left), then download the source code (click on the green button named "code", then "download zip") **or** download the [latest release](https://github.com/TactileVision/TactJam-firmware/releases) as ZIP archive.
        3. Unzip the archive to a directory of your choice.
        4. In your browser go to the repository [libvtp](https://github.com/lhinderberger/libvtp/tree/b4c3ca4e15f5ba8608e3869d12aac0f3847471c2).
        5. Download the source code (click on the green button named "code", then "download zip").
        6. Unzip the archive into `TACT/lib/` directory inside the TactJam Firmware.
        7. Rename the unzipped folder to **libvtp**.
2. Next, download the [Visual Code Studio](https://code.visualstudio.com/) software and install it. This software will help you connecting to the device via USB and flash the code to make everything run smoothly 😌 
3. To do this, we need the [Platform IO](https://platformio.org/) plugin. You can follow the installation instruction on [this page](https://docs.platformio.org/en/latest/integration/ide/vscode.html#installation).
4. Once the plugin is installed, you should be able to detect your device. Connect it through USB, and go to the `device panel` of the Platform IO (see image below). If you do not see the device connected, you are likely missing the driver to detect it. You can download and install the driver from [this page](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).

<p align="center">
<img alt="Platform IO - Device panel" src="https://user-images.githubusercontent.com/5594020/115366989-0f773800-a1c6-11eb-9b77-a1a539fde989.jpg" width="800"/>
</p>

5. Once you can detect the device, you can open the project you downloaded on step 1. with the Platform IO plugin. Go to the "Projects" menu of the "PIO Home" tab (similar to the step above), then click on "Add Existing" in the top-right corner. Go to the folder where you downloaded the source code, and select the `TACT` folder inside it as the root folder of the project.
6. Once the project opened, open the `platformio.ini` file and update the upload port to the one used by your machine. For example, `upload port = COM4` or `upload_port = /dev/cu.SLAB_USBtoUART` (you can check which port is used on step 4.)
7. Almost there 💪. You should now be able to build the source code by clicking on the check mark icon at the bottom of the window *see image below). If the build is successful, you can upload the binaries by clicking the arrow icon next to the checkmark (see image below). **Note**, if you get a timeout error while uploading the firmware try again and push the **BOOT** button on the ESP32 (left side of the USB connector) for a second. This should do the trick. If you still get timeout errors, unscrew the back plate and unmount the ESP32 from the device's pin headers.

<p align="center">
<img alt="Platform IO - Build and Flash" src="https://user-images.githubusercontent.com/5594020/115370116-0b004e80-a1c9-11eb-976a-6c16d0ffb149.jpg"/>
</p>

8. If everything worked, your TactJam device should now be ready to use! Enjoy 😎 



## Installing the TactJam GUI

The TactJam device is standalone, hence you do not need to install the GUI to use it. The GUI, however, enables you to visualize tactons, document them, and share them with others. It also enables you to download tactons from others, and experience them with your body! 🧍‍♂️🧍🧍‍♀️

To install the GUI follow this [link](https://github.com/TactileVision/TactJam-client/releases) and download the latest executable for your machine (.exe for Windows, .dmg for OS X, .tar.gz for Linux distributions).




# Jamming and Designing with TactJam

The TactJam device provides three modes: a _jamming_ mode in which you can quickly test tacton variants, a _recording_ mode to save the tactons and play them back, and a _data transfer_ mode to send and receive tactons from the GUI (see image below). You can switch between modes using the left-most dial of the device.

<p align="center">
<img alt="Device - Layout and Functionalities" src="https://user-images.githubusercontent.com/5594020/115373049-c7f3aa80-a1cb-11eb-918e-6716a588c2ac.png" width="700"/>
</p>


### Jamming Mode

<p align="center">
<img alt="Jamming mode" src="https://user-images.githubusercontent.com/5594020/115374101-cf678380-a1cc-11eb-983c-7bc2a586bd2a.png" width="550"/>
</p>

In this mode, you can press buttons to actuate all the actuators and experience tacton variants quickly. You can change the amplitude of the vibrations by rotating the dial in the center of the device. 


### Recording Mode

<p align="center">
<img alt="Recording Mode" src="https://user-images.githubusercontent.com/5594020/115374182-dee6cc80-a1cc-11eb-80ae-7e04de83db86.png" width="550"/>
</p>

In contrast with the _jamming_ mode, the _recording_ mode enables one to... record tactons 🤯.
You can press the record button (left button in the center), then record a tacton by pressing buttons linked to actuators, and finishing recording by pressing again the record button. To play back this tacton, you can press the play button (middle button in the center). You can also loop the playback by pressing the loop button (right button in the center) and press the play button again.
The TactJam device enables to record three tactons at once for facilitating comparison using _slots_. You can choose the slot in which you are currently recording a tacton by rotating the right-most dial.  


### Data Transfer Mode

<p align="center">
<img alt="Data Transfer Mode" src="https://user-images.githubusercontent.com/5594020/115374240-ee661580-a1cc-11eb-965c-40ef87363e5b.png" width="550"/>
</p>

Finally, to keep track of your work, you can connect the device to the TactJam GUI and save your tactons there. By plugin your device through USB to your computer with the running GUI, the device will connect automatically (a message should appear on the GUI). You can then _send_ a tacton to the GUI by pressing the send button (left button in the center) if a tacton is present in the current slot. Similarly, you can _receive_ a tacton from the GUI by pressing the receive button (middle button in the center).
