### **Description**
The OLED 2864 display module is a compact monochrome graphics display module from DFRobot. It has a 0.96-inch OLED screen with a resolution of 128 × 64. Thanks to OLED technology, the module has wider viewing angles and improved brightness compared with a character LCD.
UNIHIKER is equipped with a microcontroller that is responsible for controlling the onboard components and GPIO pins. To achieve this, we will utilize the Python PinPong library to connect and control the OLED 2864 Display Screen externally through the side pins of the board.
### **Common functions**


#### 1.1 SSD1306_I2C( )
| **Syntax**          | **Object=SSD1306_I2C(width=128, height=8*8)**      |   
| :--------------     | :--------------------      |
| **Description**     | Define the initialization function for the OLED 2864.      |  
| **Parameters**      | **width**: User can define OLED width.  |  
|                     | **height**: Users can define OLED height. |
| **Return**          | **None    |  


#### 1.2 fill( )
| **Syntax**          | **oled1.fill(num)**      |   
| :--------------     | :--------------------      |
| **Description**     | Control whether the OLED lights up in full screen.      |  
| **Parameters**      | **num:** There are two values: 0 and 1. 0 represents not illuminating the full screen, and 1 represents illuminating the full screen.  |  
| **Return**          | **None    |  



#### 1.3 text( )
| **Syntax**          | **Object.text("t",x,y)**      |   
| :--------------     | :--------------------      |
| **Description**     | Control the text displayed on the screen.      |  
| **Parameters**      | **t:** User defined display of text.  |  
|                     | **x:** The x-axis value displayed in text. |
|                     | **y:** The y-axis value displayed in text. |
| **Return**          | Text displayed on the screen.    |  





#### 1.4 show( )
| **Syntax**          | **Object.show()**      |   
| :--------------     | :--------------------      |
| **Description**     | Control the text displayed on the screen.      |  
| **Parameters**      | **None  |  
| **Return**          | **None    |  




### **Example Description**
In this example, UNIHIKER is first initialized with Board().begin(). Then, we use oled1=SSD1306_I2C() to initialize the pin. At the same time, we need to initialize the screen image, we use oled1.fill(). Then we use the oled1.text("Mind+",8,8) method to display the text the users want to show. At last, we use oled1.show() to turn on the screen. 
### **Hardware Required**

- [UNIHIKER](https://www.dfrobot.com/product-2691.html)
- [Gravity: I2C OLED-128x64 Display](https://www.dfrobot.com/product-1576.html)

![image.png](img/5_OLED_2864_Display_Screen/1723026180145-7277492c-49cc-4762-b770-28e88cf955e6.png)
```python
#  -*- coding: UTF-8 -*-

# MindPlus
# Python
import sys
sys.path.append("/root/mindplus/.lib/thirdExtension/liliang-gravityvoicerecognition-thirdex")
from pinpong.board import Board
from pinpong.libs.dfrobot_ssd1306 import SSD1306_I2C

Board().begin()
oled1=SSD1306_I2C(width=128, height=8*8)
oled1.fill(0)
oled1.text("Mind+",8,8)
oled1.show()

while True:
    pass
```
**Program Effect:**
![image.png](img/5_OLED_2864_Display_Screen/1723026261581-748208c2-d665-40de-a0ea-707011099e3d.png)

!!! note "Temporary afterimages"
    Displaying the same image on this OLED for a long time can leave a temporary afterimage, which can clear after the display is left unused. [Panel datasheet, section 8.5](https://dfimg.dfrobot.com/wiki/18672/DFR0486_ssd1306-oled-display-module_datasheet_v1.0.pdf#page=30)


---
