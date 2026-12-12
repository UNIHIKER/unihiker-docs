# UNIHIKER OS
If you need to update your UNIHIKER system to the latest version or restore a malfunctioning system, you can follow these steps to flash a new OS. Please note that the UNIHIKER comes with a Linux operating system based on Debian and various built-in features, which may be updated periodically.

## **1. File Backup**

- Flashing the OS image from a computer clears all files on the UNIHIKER, including those in the root directory. Back up any files you need first. When updating in [Recovery mode](./recovery-mode.md), you can keep user data by leaving **Erase user data** unchecked.
- To save personal files from the root directory before flashing the OS, you can use the SMB function to copy them to your computer. After the OS is refreshed, you can copy the files back to the UNIHIKER. Please note that hidden files will not be copied.

## **2. Download OS file**
Before burning the system image, you need to download the image file first. You can choose the appropriate image file according to the release log.

- [click here](./unihiker_os_image.md)

## **3. Burning OS**
After preparing the system image file and UNIHIKER, you can choose the appropriate burning tool according to your situation.

- [Burning Guide](./unihiker_os_burn.md): Flash a system image from a computer.
- [Recovery Mode](./recovery-mode.md): Update from a USB flash drive or microSD card if the M10 already runs V0.5.0 or later.

## **4. Initial Setup**
After the system image is burned, the system is in its initial state, and you need to select the language and calibrate the touch screen.

- 1.On the language selection screen, you can use the AB buttons to move the cursor up and down, and the Home button to confirm your selection. After making your selection, the UNIHIKER will reboot.
!!! note
    If you accidentally select the wrong language, you can reselect your desired language from the [Home Menu](https://www.unihiker.com/wiki/homemenu).  
![image.png](img/7.Burn OS Image/1720595689703-97b17e0f-a1c5-4413-88f4-64181213aa4d.png)

- 2.After selecting your language, the UNIHIKER logo will appear. Press the HOME button to enter the HOME menu. Use the A and B buttons to move the cursor up and down, and use the HOME button to confirm. Select "Enter" to check the system information and make sure that the system version matches the version of the system image that was just installed. If it does, then the system image has been successfully burned.

![image.png](img/7.Burn OS Image/1720595822202-c2a4c407-6bc1-4602-8eea-3fbfa102ae24.png)

- 3.After flashing the system, the touch screen will need to be re-calibrated before use. To do this, select "Calibrate touch screen" in the HOME menu. The screen will display five touch points in sequence. Click on each touch point, and the system will restart to complete the calibration process.

![image.png](img/7.Burn OS Image/1720595955376-6df51d9f-e91d-40b1-8a71-6d255c4d04ad.png)![](img/7.Burn OS Image/1720593368534-3be7c218-249a-4cc6-b912-b5196528d3a0.png)![](img/7.Burn OS Image/1720593376334-36d176b6-a6ed-4ca8-b27f-fc7ffc8d5c9d.gif)


## **5. FAQ**

| **Q** | **If the device to be burned is not displayed, what should I do?** |
| --- | --- |
| A | First, make sure your computer can access the UNIHIKER board correctly. When the board is powered on normally and displays the logo on the screen, you should be able to access the board's webpage menu by entering 10.1.2.3 in your web browser.Then, make sure to follow the steps for burning the system image carefully. It's important to turn off the board and disconnect it from power first, then press and hold the Home button before connecting the USB cable to the PC to let the board enter system image burning mode.|
|   | If the device still does not appear, try using a different USB port on your computer. For desktop PCs, rear USB ports (directly on the motherboard) are often more stable than front ports, as they are less frequently plugged/unplugged and tend to provide more reliable communication during the high-speed flashing process. |

| **Q** | **The system burning is complete and the progress reaches 100%, but the UNIHIKER still cannot boot up after one minute.** |
| --- | --- |
| A | Maybe the system file is not fully downloaded. You can try to downloading the file from a different source. |

| **Q** | **What should I do if I get stuck at the "Starting" or "Installing Driver" step for more than 5 minutes?** |
| --- | --- |
| A | Restart the burning tool and try burning again. If it still exists, power off the board and re-enter the burning mode, then restart the burning tool to burn. or try using the Command-line Tool.If it still doesn't work, you can try reinstalling the driver, or changing the computer. |

| **Q** | **How do I manually install the driver for the legacy V2.3 Batch Tool?** |
| --- | --- |
| **A** | Download the driver package,and run zadig as an administrator: [driver](https://zadig.akeo.ie/) |
| 1 | To select the unihiker option in the Zadig list, unplug and hold the home button while plugging in the unihiker (checking or unchecking "List All Device" in Options refreshes the list). Click "Install Driver" to install the driver. When prompted, check "Always trust..." and click "Install." The installation is successful when "successfully" appears. <br> ![image.png](img/7.Burn OS Image/59fffc6c52ff1d158d5436afb7979b28.png) |
| 2|After the driver is successfully installed, unplug the unihiker USB, then hold the Home button while plugging it back in. The dropdown list in Zadig should now show "USB-MSC" or "Unknown Device." Click "Replace Driver" and wait until "successfully" appears, indicating the installation is complete.  <br> ![image.png](img/7.Burn OS Image/1e6f0bfea40c631f5938ffcf07df71ae.png) |
| 3| After completing the previous step, unplug the unihiker USB, then hold the **Home** button while plugging it back in.<br>Next, run the flashing tool as an administrator and try flashing the image again. If a progress bar appears, the process is working correctly.|
| **Note:** |- Do not use other driver installation tools.<br>- If **Rockusb Device** appears in **Device Manager**, right-click and uninstall it. |


| **Q** | **How can I create a full image backup for the UNIHIKER?** |
| --- | --- |
| A | [click](https://www.dfrobot.com/forum/topic/327538) |

| **Q** | **Can I use a working UNIHIKER to flash a system image onto another UNIHIKER?** |
| --- | --- |
| A |  [click here](https://www.dfrobot.com/forum/topic/339927) |

| **Q** | **Can I update the system directly from a USB flash drive or microSD card?** |
| --- | --- |
| A | Yes, if your UNIHIKER M10 is already running V0.5.0 or later. Copy an extracted V0.5.0 or later `.img` file to the root of an exFAT USB flash drive or microSD card. Insert it, hold **A** while powering on the board, and select **System Update** in Recovery. See [System Update from USB or microSD](./recovery-mode.md#system-update-from-usb-or-microsd) for the full steps. If your board is running an older image, flash V0.5.0 or later from a computer first. |

If you encounter any issues that cannot be resolved during use, please don't hesitate to contact us through either of the methods listed below:

1. Join our UNIHIKER channel by the link https://discord.gg/rvvfNCvBKv.
2. Send emails to our mailbox: unihiker@dfrobot.com  

## **6. System Image Source Code**

The source code for building UNIHIKER M10 system images is available on GitHub in two editions:

- **[Full system (Product BSP)](https://github.com/UNIHIKER/unihikerM10-product-BSP):** Builds a system image with the same features as the system preinstalled on the UNIHIKER M10, including the bundled libraries and UNIHIKER interface. This is the long-term maintained edition.
- **[Minimal system (BSP)](https://github.com/UNIHIKER/unihikerM10-bsp):** Builds an image with only the core Debian system and the hardware drivers needed for the M10. It does not include the full system's bundled libraries or the UNIHIKER-specific UI. It is intended for hobbyists who want to experiment with a minimal system.

See each repository's README for build instructions.
