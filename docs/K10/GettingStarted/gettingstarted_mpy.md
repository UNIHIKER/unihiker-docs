## **UNIHIKER K10 with MicroPython**
MicroPython is a Python interpreter that runs on microprocessors, enabling users to write Python scripts to control hardware. It is highly consistent with the standard Python interpreter (CPython) in terms of syntax and runs on microprocessors with limited resources.
In this tutorial, we will guide you through the process of downloading and installing MicroPython and its IDE "Thonny" on your computer.<br/>
![mpy](img/gettingstarted_mpy/micropython.png)


!!! Note 
    Before using MicroPython to program the UNIHIKER K10, the MicroPython firmware has to be uploaded to the board.<br/>
    The Flash Download Tool currently supports Windows only. macOS and GNU/Linux users can flash firmware using [ESP LAUNCHPAD](https://igrr.github.io/esp-launchpad/).

    For users who prefer block-based programming, we recommend using Mind+ V2 to flash the MicroPython firmware.
    For users who prefer other MicroPython code editors, we recommend using the Flash Download Tool or ESP LAUNCHPAD to flash the MicroPython firmware.


### **Flash MicroPython Firmware on Windows via Mind+ V2**
!!! Note 
    In the current version (0.9.8), AI features such as facial recognition, cat/dog recognition, and QR code recognition consume significant hardware resources. Therefore, simultaneous use of AI and Wi-Fi functionality is not supported at this time.
#### **Download**
| **Download** |  |
| --- | --- |
| **Mind+ V2** | [Click to download Mind+ V2](https://mindplus.cc/en/download.html)<br/>|

- Open Mind+ V2 and select MicroPython Block Mode
![mind+](img/gettingstarted_mpy/Mind+1.png)

- Expand and select the 0.0.5 version (or higher) of UNIHIKER K10 in the lower left corner and install it. After the installation is complete, select UNIHIKER K10.
![mind+](img/gettingstarted_mpy/Mind+2.png)

- Then, press and hold the BOOT button on the back of the K10 and connect it to the computer via USB.
- Return to the previous interface, click on the device connection, then click on Erase, Burn -> 0.9.8. Flash the firmware
![mind+](img/gettingstarted_mpy/Mind+3.png)

- Wait until the terminal on the lower right corner is finished burning the code. When "Hard resetting via RTS pin..." appears, it indicates that the burning is complete. At this point, you can click the RST button behind K10 to perform a hardware reset. Then, click the connection again to connect the UNIHIKER K10 in the MicroPython mode.


### **Flash MicroPython Firmware on Windows via Flash Download Tool**
### **Download**
| **Download** |  |
| --- | --- |
| **MicroPython Firmware:** | [Google Drive Download(0.9.8)](https://drive.google.com/file/d/14d7ziQHWjk0BLEEK1jS4lcNuRWWqhiTP/view?usp=drive_link)<br/>[Google Drive Download(V0.9.2)](https://drive.google.com/file/d/1KAQAJJqcSX-ypoEthFkJ0ItVk6Jy7bOx/view?usp=drive_link)<br/>[Google Drive Download(V0.5)](https://drive.google.com/file/d/1jzlGrbEmur0Sg263MxGxotl6H2WHMf41/view?usp=drive_link) |
| **Flash Download Tool (Windows only):** | [Click to download](https://dl.espressif.com/public/flash_download_tool.zip) |
| **ESP LaunchPad (web tool for all operating systems):** | [Click to visit](https://igrr.github.io/esp-launchpad/) |
| **Thonny** | [Click to download](https://thonny.org/) |
- Click to open the Flash Download Tool, then choose the ESP32-S3.<br/>![image.png](img/gettingstarted_mpy/flashdownload1.png)

- Select the firmware and fill up the address with 0x00, then click on √.<br/>![image.png](img/gettingstarted_mpy/flashdownload2.png)

- Press and hold the BOOT button on the back of K10, connect the board to the computer and select the corresponding port in the software.<br/>
- First, click "ERASE" to clear the flash. After the erase succeeds, click "START" to flash the firmware.<br/>
- Press the RST reset button on the K10 board after the flash is completed.<br/>

### **Flash MicroPython Firmware on Mac/GNU Linux**
- Visit [ESP LAUNCHPAD](https://igrr.github.io/esp-launchpad/)
- Press and hold the BOOT button on the back of K10, connect the board to your Mac/PC then release BOOT button.
- Click "connect" to choose the port.
![image.png](img/gettingstarted_mpy/flashdownload3.png)
- Open the "DIY" page and choose the `.bin` firmware file you downloaded from Google Drive.
- Set the flash address to `0x00`.
- Click "Program" to flash firmware.
![image.png](img/gettingstarted_mpy/flashdownload4.png)

## **Coding**
- Open up Thonny as the MicroPython Editor.<br/>
- Select the ESP32 device in Thonny.<br/>
![image.png](img/gettingstarted_mpy/Thonny1.png)

- Create a new file and enter the code.<br/>
![image.png](img/gettingstarted_mpy/Thonny2.png)

````python title="Screen Display"
from unihiker_k10 import screen
import time
from k10_base import Camera

camera = Camera()
camera.init()
screen.init(dir=2)
screen.show_camera(camera)
screen.show_bg(color=0xFFFF00)
screen.set_width(width=5)
screen.draw_line(x0=0,y0=0,x1=80,y1=80,color=0x0000FF)
screen.draw_point(x=100,y=10,color=0xFF0000)
screen.draw_rect(x=120,y=100,w=80,h=120,bcolor=0xFF6666,fcolor=0x0000FF)
screen.draw_rect(x=120,y=100,w=40,h=60,bcolor=0x012345)
screen.draw_circle(x=80,y=80,r=40,bcolor=0x00FF00,fcolor=0x0000FF)
screen.draw_circle(x=80,y=80,r=20,bcolor=0xFF0000)
screen.draw_text(text="Hello\n23",x=10,y=0,font_size=24,color=0xFF0000)
screen.draw_text(text="line\n456\nhgjh\n",line=2,font_size=24,color=0xFF0000)
screen.show_draw()
time.sleep(2)
screen.clear()

while True:
    time.sleep(1)
````

- CTRL+S to save to micropython device. Choose to save to This computer is also fine, but if the program save to local computer, the program will be lost after K10 was reboot, it is more suitable for saving to the computer when debugging.<br/>
![image.png](img/gettingstarted_mpy/Thonny3.png)

- Save the code and name as main.py
![image.png](img/gettingstarted_mpy/Thonny4.png)

- Click to run the code
![image.png](img/gettingstarted_mpy/Thonny5.png)

## **MicroPython Example**
Click either the [MicroPython Block Example](../Examples/examples_mpy_block.md) link or the [MicroPython Example](../Examples/examples_mpy.md) link.

## **Flash back to Arduino C firmware**
The original firmware for the K10 is Arduino C firmware, which supports development in Arduino environments such as Mind+ and the Arduino IDE. If you want to switch back to Arduino development after using MicroPython, you can use either of the following methods to flash the Arduino C firmware.<br/>
**Method 1**<br/>
Restore the device to the factory Arduino firmware in [Mind+ V1](https://www.unihiker.com/wiki/K10/GettingStarted/gettingstarted_mindplus/).<br/>

![image.png](img/gettingstarted_mpy/Restore1.png)

Or click on erase after the K10 is connected to Mind+ V2.
![image.png](img/gettingstarted_mpy/Restore3.png)

!!! Note 
    Mind+ is available for Windows only at the moment.

**Method 2**<br/>
On macOS or GNU/Linux, users can flash the Arduino C firmware back onto the K10 using the Arduino IDE.

- Download and configure Arduino IDE by following [this tutorial](../GettingStarted/gettingstarted_arduinoide.md).<br/>
- Choose the model as "EN".
![image.png](img/gettingstarted_mpy/Restore2.png)
- Upload an empty program, like this one:
````c++ title="Empty program"
void setup() {
// put your setup code here, to run once:
}

void loop() {
// put your main code here, to run repeatedly:
}
````