## **UNIHIKER K10**
**Introduction**<br/>
The UNIHIKER K10 is a development board for learning programming, IoT, and AI. It includes a color LCD, Wi-Fi, Bluetooth, a camera, a microphone, a speaker, an RGB indicator, several sensors, and expansion interfaces. The built-in hardware lets you control sensors, build IoT applications, and try AI features such as face recognition, voice recognition, and speech synthesis without connecting additional devices.<br/>

![image.png](HardwareReference/img/hardwarereference_onboard/onboard6.png) 

**Features**<br/>

- Integrated camera & built-in algorithms for offline image detection
- Integrated microphone & built-in algorithm for offline speech recognition
- Integrated speaker & built-in algorithm for offline speech synthesis
- 2.8-inch color screen for displaying data
- Expansion interfaces and support for multiple programming environments

**Layout**<br/>
![image.png](img/get-started/getstarted1.png)

## **Quick Start**
- Use a USB cable to connect the K10's USB-C port to your PC, Mac, or a 5 V power adapter.
- Wait for the logo to appear on the K10's screen.
![image.png](img/get-started/getstarted2.png)
- After startup, the K10 runs the factory program so you can try its built-in features.<br/>

!!! Note 
    When connecting the K10 to a computer, use a USB cable that supports data transfer and plug it directly into the computer's USB port. Avoid extension cables and USB docks.

**Face Detection Mode**<br/>

- Press button B to switch to "Face Detection" mode. When the camera detects a face, a box appears around it on the screen.<br/>
![image.png](img/get-started/getstarted3.png)

**Voice Recognition Mode**<br/>

- Press button B again to switch to voice recognition mode. Say "Jarvis" or "Hi Telly" to wake the K10. Follow the on-screen prompts to try voice commands such as turning the light on or off, playing an animation, playing a game, or playing music.<br/>
![image.png](img/get-started/getstarted6.png)

!!! Note 
    To play music in voice recognition mode, format a TF card of up to 32 GB as FAT32 and save a file named `music.wav` on it.

**Sensor Mode**<br/>

- Press button B again to switch to "Sensor" mode and display a plant. Blow on the temperature and humidity sensor in the upper-right corner of the board to simulate rain and water the plant. Without rain, the plant eventually withers. Shine a bright light on the ambient light sensor in the upper-right corner to make the sun grow. The plant blooms when it gets enough rain and light.<br/>
![image.png](img/get-started/getstarted4.png)

**QR Display Mode**<br/>

- Press button B again to switch to "View Tutorial" mode. Scan the QR code with your phone to open the K10 tutorial.<br/>
![image.png](img/get-started/getstarted7.png)



## **Supported Platform**
The MCU-based UNIHIKER K10 supports the programming platforms below. Check each platform's system requirements before installing it.

| **Platform** | Supported versions | Windows | macOS | GNU/Linux |
| --- | --- | --- | --- | --- |
| **[Mind+](GettingStarted/gettingstarted_mindplus.md)** | V1.8.1 RC1.0 | ✅ | ❌️ | ❌️ |
| **[Arduino IDE](GettingStarted/gettingstarted_arduinoide.md)** | All versions | ✅ | ✅ | ✅ |
| **[PlatformIO](GettingStarted/gettingstarted_platformio.md)** | All versions | ✅ | ✅ | ✅ |
| **[MicroPython](GettingStarted/gettingstarted_mpy.md)** | All versions | ✅ | ✅ | ✅ |

## **Tips**
**Battery Power Supply**<br/>
When you upload a program to the K10 using Mind+ or another IDE, the board stores it in flash memory. The program stays in flash when power is lost, and the K10 runs the last uploaded program when you power it on again.

**Power Supply**<br/>

- USB-C port at 5 V DC.
- On-board PH2.0 battery port at 3.0–4.5 V DC. Recommended power sources are a 3.7 V LiPo battery or three AA or AAA cells.
- Edge connector.
- Expansion board.

!!! Note 
    For safety reasons, the UNIHIKER K10 does not have an integrated battery charging function. This is to prevent damage to the battery or potential safety hazards caused by accidentally connecting a non-rechargeable battery or using a charger with incompatible charging parameters. The K10 can be powered by a battery, but the battery must be charged using an external charger that matches the battery's specifications.

**TF card**<br/>
We recommend genuine SanDisk cards, such as the [32 GB Class 10 card](https://www.dfrobot.com/product-1715.html) from the DFRobot store.
An unreliable memory card may cause read or write errors and program crashes.
Format cards of 32 GB or larger as FAT32.

#### **K10 as a card reader**<br/>

You can use the K10 as a card reader by flashing the card reader firmware.

##### **Software preparation**<br/>

- [K10 card reader firmware](img/get-started/usb_msv_SDspi.bin) 
- [Flash download tool](https://dl.espressif.com/public/flash_download_tool.zip)

##### **Firmware burning**<br/>

- Download and extract the Flash Download Tool, run the `.exe` file, and select ESP32-S3.

    ![K10 card reader tool](img/get-started/getstarted8.png)

- Select the card reader firmware, enter `0x00` as the flash address, and check the box to the left of the file path.

    ![K10 card reader tool](img/get-started/getstarted9.png)

- Press and hold the **BOOT** button on the back of the K10 board. Connect the board to your computer and select its serial port in the Flash Download Tool.

- Click **ERASE** to erase the board's flash memory. After the erase finishes, click **START** to flash the firmware.

- After flashing finishes, press **RST** on the K10 and insert the TF card. You can then access the card on your computer as you would a USB drive.

#### Restoring initial settings

To return to graphical mode in Mind+ after flashing the card reader firmware, restore the K10's initial settings in Mind+ V1.

![image.png](img/get-started/getstarted10.png)

In Mind+ V2, connect the K10 and click **Erase**.

![image.png](img/get-started/getstarted11.png)

To restore the initial settings, press and hold **BOOT**, then connect the USB data cable. Once the port appears, release **BOOT** and click **Restore Initial Settings**. When the process finishes, press **RST** on the board to reset it.

![image.png](img/get-started/getstarted12.png)
