## **UNIHIKER K10 with PlatformIO**<a id="unihiker-k10-with-platform-io"></a>
PlatformIO is a cross-platform, cross-architecture, multiple framework, professional tool for embedded systems engineers and for software developers who write applications for embedded products.
In this tutorial, we will guide you through the entire process of downloading, installing, and configuring PlatformIO on your computer.<br/>
![platformio](img/gettingstarted_platformio/Platformio.png)

## **Download Code Editor**
PlatformIO is typically installed via a code editor or IDE like CLion or VSCode. This tutorial will show how to configure PlatformIO in these two IDEs.
If you are using another IDE, please refer to [this document](https://docs.platformio.org/en/latest/integration/ide/index.html) to learn how to configure PlatformIO in your IDE.

| **Download** |  |
| --- | --- |
| **CLion** | [Download](https://www.jetbrains.com/clion/) |
| **VSCode** | [Download](https://code.visualstudio.com/Download) |

!!! Note 
    The following configuration needs to be performed only once. Once the PlatformIO SDK for K10 is successfully configured, you can directly find DFRobot->Unihiker K10 in PlatformIO IDE when creating new projects.

## **Install PlatformIO extension/plug-in**<a id="install-platform-io-extensionplug-in"></a>
### PlatformIO in CLion<a id="platform-io-in-clion"></a>
[CLion](https://www.jetbrains.com/clion/) is a cross-platform C/C++ IDE for GNU Linux, macOS, and Windows. CLion includes such features as a smart editor, code generation, code quality assurance, automated refactorings, on-the-fly code analysis, project manager, integrated version control systems and debugger.

![CLion logo](https://resources.jetbrains.com.cn/storage/products/company/brand/logos/CLion.svg)

Refer to the [CLion Documentation page](https://www.jetbrains.com/clion/features/) for more detailed information.


!!! Note 
    **Step 1** is a temporary step and depends on [CLion #CPP-19412: Automatically install PlatformIO Core](https://youtrack.jetbrains.com/issue/CPP-19412). You may also skip Step 1 and proceed from Step 2 to install the PlatformIO IDE and  CLion.

    **About Unihiker K10:** The Unihiker K10 cannot currently be selected directly in PlatformIO. You must first create a PlatformIO project using another random DFRobot board, then modify the ``platformio.ini`` file and download the SDK before you can begin development.

    **Other plugins**: It is also recommend to install [Ini](https://plugins.jetbrains.com/plugin/6981-ini) plugin that provides syntax highlighting, formatting, code folding, and viewing structure for [“platformio.ini” (Project Configuration File)](https://docs.platformio.org/en/latest/projectconf/index.html#projectconf).

1. **Install** PlatformIO Core (CLI). See [Installation](https://docs.platformio.org/en/latest/core/installation/index.html#core-installation) guide.

2. **[Download](https://www.jetbrains.com/clion/download/?section=windows)**, install and open CLion IDE

3. **Install** official [PlatformIO for CLion](https://plugins.jetbrains.com/plugin/13922-platformio-for-clion) plugin.<br/>
Open **File > Settings.. > Plugins** and go to the "Marketplace" tab. Search for ``PlatformIO`` and click the "Install" button.
![clion2](img/gettingstarted_platformio/clionExtension2.png)

4. **Restart** CLion IDE after the plug-in is successfully installed.

5. **Setting Up** the Project
    - Please open “New Project” wizard, select board and framework, and create a new PlatformIO project. Please USE ONLY Latin characters (a-z) in a project name to avoid further issues with project compilation. Numbers and some symbols are allowed depending on different OS:
    ![clion3](img/gettingstarted_platformio/clionExtension3.png)

    - Open ``platformio.ini`` file, then copy and paste the following configure text in it. And use ``ctrl+s`` hot key to save the configure file.<br/>
    Wait for the SDK download.
        ````bash title="platformio.ini"
        [env:unihiker]
        platform = https://github.com/DFRobot/platform-unihiker.git
        board = unihiker_k10
        framework = arduino
        build_flags = 
            -DARDUINO_USB_CDC_ON_BOOT=1
            -DARDUINO_USB_MODE=1
            -DModel=None
        ````

6. **Run** this test code on Unihiker K10
    - Once the SDK download is complete, PlatformIO in CLion is ready to go.
    - Open ``main.cpp`` file from ``src`` folder and replace its contents with the next:

    ````c++ title="Hello Unihiker"
    #include "unihiker_k10.h"

    UNIHIKER_K10 k10;
    uint8_t screen_dir = 2;

    void setup() {
        k10.begin();
        k10.initScreen(screen_dir);
        k10.creatCanvas();
        k10.setScreenBackground(0xFFFFFF);
        k10.canvas->canvasText("UNIHIKER", 1, 0x0000FF);
        k10.canvas->updateCanvas();
        delay(1000);
        k10.canvas->canvasText("UNIHIKER", 2, 0xFF0000);
        k10.canvas->updateCanvas();
        delay(1000);
        k10.canvas->canvasText("UNIHIKER", 3, 0x00FF00);
        k10.canvas->updateCanvas();
        delay(1000);
        k10.canvas->canvasText("UNIHIKER", 4, 0x000000);
        k10.canvas->updateCanvas();
        delay(1000);
    }

    void loop() {
    }
    ````

    - Build your project and upload code with ``ctrl+F5`` hotkey. The text "Unihiker" will appear on the Unihiker K10 screen.<br/>
    ![image.png](../Examples/img/example_mindplus/exampleMindplus6.gif){: width="250px"}

### PlatformIO in VSCode<a id="platform-io-in-vscode"></a>
[Visual Studio Code](https://code.visualstudio.com/) is a lightweight but powerful source code editor which runs on your desktop and is available for Windows, macOS and Linux. It comes with built-in support for JavaScript, TypeScript and Node.js and has a rich ecosystem of extensions for other languages (such as C++, C#, Python, PHP, Go) and runtimes (such as .NET and Unity)


 ![image.png](img/gettingstarted_platformio/vscode.png){: width="240px"}

!!! Note 
    Please note that you do not need to install [PlatformIO Core(CLI)](https://docs.platformio.org/en/latest/core/index.html#piocore) separately if you are going to use [PlatformIO IDE for VSCode](https://docs.platformio.org/en/latest/integration/ide/vscode.html#ide-vscode). [PlatformIO Core(CLI)](https://docs.platformio.org/en/latest/core/index.html#piocore) is built into PlatformIO IDE and you will be able to use it within PlatformIO IDE Terminal.

    **Git:** If you are going to use Git for installing upstream development platforms, cloning
    external projects, installing library dependencies from a repository, please ensure
    that ``git --version`` command works from a system terminal. Otherwise, please
    install a [Git client](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

    **Linux Users:** To ensure a smooth experience with PlatformIO, it is essential to have the
    [python3-venv](https://github.com/platformio/platformio-core-installer/issues/85) package installed on your system.

    **About Unihiker K10:** The Unihiker K10 cannot currently be selected directly in PlatformIO. You must first create a PlatformIO project using another random DFRobot board, then modify the ``platformio.ini`` file and download the SDK before you can begin development.

1. **Open** VSCode Package Manager
2. **Search** for the official ``platformio ide`` [extension](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)
3. **Install** PlatformIO IDE.<br/>
![vscodeExtension1](img/gettingstarted_platformio/vscodeExtension1.png)

4. **Install Unihiker K10 SDK**
    - Click on “PlatformIO Home” button on the bottom [PlatformIO Toolbar](https://docs.platformio.org/en/latest/integration/ide/vscode.html#ide-vscode-toolbar)
    ![vscodeExtension3](img/gettingstarted_platformio/vscodeExtension3.png)

    - Click on “New Project”, select a random DFRobot board and create new PlatformIO Project.
    ![vscodeExtension2](img/gettingstarted_platformio/vscodeExtension2.png)

    - Open ``platformio.ini`` file, then copy and paste the following configure text in it. And use ``ctrl+s`` to save the configure file.<br/>
    Wait for the SDK download.
        ````bash title="platformio.ini"
        [env:unihiker]
        platform = https://github.com/DFRobot/platform-unihiker.git
        board = unihiker_k10
        framework = arduino
        build_flags = 
            -DARDUINO_USB_CDC_ON_BOOT=1
            -DARDUINO_USB_MODE=1
            -DModel=None
        ````

5. **Run test code on Unihiker K10**
Open ``main.cpp`` file from ``src`` folder and replace its contents with the next:
````c++ title="test code"
#include "unihiker_k10.h"

UNIHIKER_K10 k10;
uint8_t screen_dir = 2;

void setup() {
    k10.begin();
    k10.initScreen(screen_dir);
    k10.creatCanvas();
    k10.setScreenBackground(0xFFFFFF);
    k10.canvas->canvasText("UNIHIKER", 1, 0x0000FF);
    k10.canvas->updateCanvas();
    delay(1000);
    k10.canvas->canvasText("UNIHIKER", 2, 0xFF0000);
    k10.canvas->updateCanvas();
    delay(1000);
    k10.canvas->canvasText("UNIHIKER", 3, 0x00FF00);
    k10.canvas->updateCanvas();
    delay(1000);
    k10.canvas->canvasText("UNIHIKER", 4, 0x000000);
    k10.canvas->updateCanvas();
    delay(1000);
}

void loop() {
}
````

- Build your project with ``ctrl+alt+b`` hotkey
- Connect your K10 to PC/Mac and upload code with ``ctrl+alt+u`` hotkey. The text "Unihiker" will appear on the Unihiker K10 screen.<br/>
    ![image.png](../Examples/img/example_mindplus/exampleMindplus6.gif){: width="250px"}


### Serial Setup
Like other ESP32-S3-based development boards, the UNIHIKER K10 does not automatically map its serial output to the USB-C port by default.<br/>
We have already included the serial port mapping in the ``platformio.ini`` file above. Starting with the second project, the serial port settings in ``platformio.ini`` need to be set up manually.<br/>
Before uploading the code, please copy and paste the following serial port settings at the end of ``platformio.ini``. You can then see your code's serial output in the Serial Monitor.<br/>

````bash title="platformio.ini"
build_flags = 
            -DARDUINO_USB_CDC_ON_BOOT=1
            -DARDUINO_USB_MODE=1
            -DModel=None
````

The ``platformio.ini`` should look like this:
![serialsetup](img/gettingstarted_platformio/serialsetup.png)

## **PlatformIO Example**<a id="platform-io-example"></a>
Click the [PlatformIO Example](../Examples/examples_arduinoide.md) link.