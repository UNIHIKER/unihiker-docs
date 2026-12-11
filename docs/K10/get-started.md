## **UNIHIKER K10**
**Introduction**<br/>
The UNIHIKER K10 (hereafter referred to as the K10) is a development and learning board designed to help users quickly gain hands-on experience with artificial intelligence. It meets the needs of learners studying programming, IoT, and AI. The board integrates a color LCD screen, Wi-Fi, Bluetooth, a camera, a microphone, a speaker, an RGB indicator, multiple sensors, and a range of expansion interfaces. With the highly integrated on-board resources, learners can control sensors, build IoT applications, and try artificial intelligence projects such as face recognition, voice recognition, and speech synthesis without needing to connect additional devices during lessons.<br/>

![image.png](HardwareReference/img/hardwarereference_onboard/onboard6.png) 

**Features**<br/>

- Integrated camera & built-in algorithms for offline image detection
- Integrated microphone & built-in algorithm for offline speech recognition
- Integrated speaker & built-in algorithm for offline speech synthesis
- 2.8-inch colour screen for clearer data presentation
- A wide range of interfaces, compatibility with multiple programming tools, and good scalability

**Layout**<br/>
![image.png](img/get-started/getstarted1.png)

## **Quick Start**
- Use a USB cable to connect the K10's USB-C port to your PC or Mac or to a 5 V adapter.
- Wait for the K10's screen to display a logo, which means the K10 is ready to go.
![image.png](img/get-started/getstarted2.png)
- After a successful boot-up, the K10 runs the built-in factory program, so you can quickly try most of its features.<br/>

!!! Note 
    Please make sure the USB cable is plugged directly into your computer's USB port. Avoid intermediate components such as extension cables or USB docks, and make sure the USB cable supports data transfer.

**Face Detection Mode**<br/>

- Press button B to switch to "Face Detection" mode. When a face appears in the picture taken by the camera, a recognition frame will automatically appear around it.<br/>
![image.png](img/get-started/getstarted3.png)

**Voice Recognition Mode**<br/>

- Press button B again to switch to voice recognition mode. You can wake up the K10 by saying "Jarvis" or "Hi Telly". Then follow the on-screen prompts to give voice commands such as turning the light on or off, playing an animation, playing a game, or playing music.<br/>
![image.png](img/get-started/getstarted6.png)

!!! Note 
    To use the play music function in voice recognition mode, prepare a microSD card of 32 GB or less, format it as FAT32, and store a music file named `music.wav` on it.

**Sensor Mode**<br/>

- Press button B again to switch to "Sensor" mode. In this mode, the screen will display a plant. When you blow on the temperature and humidity sensor in the upper right corner of the board, the K10 simulates rain to water the plant. When it doesn't rain for a long time, the plant will wither. When you shine a strong light on the ambient light sensor in the upper right corner of the board, the sun will grow larger to simulate sunlight. When it rains and there is enough light, the plant will bloom.<br/>
![image.png](img/get-started/getstarted4.png)

**QR Display Mode**<br/>

- Press button B again to switch to "View Tutorial" mode, and scan the QR code with your cell phone to view the K10 tutorial.<br/>
![image.png](img/get-started/getstarted7.png)



## **Supported Platform**
As an MCU-based development board, the UNIHIKER K10 is compatible with the following mainstream programming platforms.
Please refer to the system requirements for each programming platform to select the appropriate programming software.

| **Platform** | Platform version requirements | Windows | macOS | GNU/Linux |
| --- | --- | --- | --- | --- |
| **[Mind+](GettingStarted/gettingstarted_mindplus.md)** | V1.8.1 RC1.0 | ✅ | ❌️ | ❌️ |
| **[Arduino IDE](GettingStarted/gettingstarted_arduinoide.md)** | All versions | ✅ | ✅ | ✅ |
| **[PlatformIO](GettingStarted/gettingstarted_platformio.md)** | All versions | ✅ | ✅ | ✅ |
| **[MicroPython](GettingStarted/gettingstarted_mpy.md)** | All versions | ✅ | ✅ | ✅ |

## **Tips**
**Battery Power Supply**<br/>
After you upload a program to the K10 in Mind+ or another IDE, the program will be stored in the board's flash memory and will not be lost during a power failure. When the K10 is powered on again, it will run the program that was uploaded last.

**Power Supply**<br/>

- Supports power supply via the Type-C port at 5 V DC.
- Supports power supply via the on-board PH2.0 battery port at 3.0–4.5 V DC. The recommended power source is a 3.7 V LiPo battery or three AA/AAA cells.
- Supports power supply via the edge connector.
- Supports power supply via an expansion board.

!!! Note 
    For safety reasons, the UNIHIKER K10 does not have an integrated battery charging function. This is to prevent damage to the battery or potential safety hazards caused by accidentally connecting a non-rechargeable battery or using a charger with incompatible charging parameters. The K10 can be powered by a battery, but the battery must be charged using an external charger that matches the battery's specifications.

**microSD card**<br/>
The K10 takes a microSD card, also called a TF card (short for TransFlash). The slot is marked **SD card** on the board.

We recommend using genuine SanDisk cards from the DFRobot Store, such as the [32 GB Class 10](https://www.dfrobot.com/product-1715.html) card.
Using an unknown brand of memory card may cause problems such as card read/write failures and program crashes.
If you use a memory card of 32 GB or more, you need to format it as FAT32.

#### **K10 as a microSD card reader**<a id="k10-as-a-card-reader"></a><br/>

The K10 can be turned into a microSD card reader by uploading special firmware.

##### **Software preparation**<br/>

- [K10 microSD card reader firmware](img/get-started/usb_msv_SDspi.bin)
- [Flash download tool](https://dl.espressif.com/public/flash_download_tool.zip)

##### **Firmware burning**<br/>

- After downloading and extracting the Flash Download Tool, run the `.exe` file and select ESP32-S3.

    ![K10 card reader tool](img/get-started/getstarted8.png)

- Select the corresponding file, enter the corresponding address, and check the box at the start of the row.

    ![K10 card reader tool](img/get-started/getstarted9.png)

- Press and hold the BOOT button on the back of the K10 board, connect the board to the computer, and select the corresponding port in the software.

- First, click "ERASE" to clear the flash file. After successfully clearing it, click "START" to burn the file.

- After the burning process is complete, press the "RST" reset button on the blank K10 board and insert the microSD card. You can access the microSD card on your computer in the same way as you would access files on a USB drive.

#### Restoring initial settings

After flashing the card reader firmware, restore the initial settings of the K10 in Mind+ V1 to use graphical mode in Mind+ again.

![image.png](img/get-started/getstarted10.png)

Alternatively, connect the K10 in Mind+ V2 and click "Erase".

![image.png](img/get-started/getstarted11.png)

To restore the initial settings, first press and hold the BOOT button, then connect the data cable. Once the port is recognized, release the BOOT button. Then click "Restore Initial Settings". After completion, press the RST button on the board to reset it and finish the restoration process.

![image.png](img/get-started/getstarted12.png)
