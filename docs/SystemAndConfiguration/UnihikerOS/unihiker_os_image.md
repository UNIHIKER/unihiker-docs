## **OS Image**

- To begin, download the OS img image file that needs to be flashed.
- Once downloaded and extracted, you will have an img format image file.

**Download Latest Version System Image**

- **Version:** V0.5.0
- **Name:** `unihiker_v0.5.0.md5.19fd3bff3748a2eb92789d4eee8ea154.7z`
- **Extracted file:** `unihiker_v0.5.0.md5.19fd3bff3748a2eb92789d4eee8ea154.img`

| **Download channel** | |
| --- | --- |
| **Download:** | [Click to download](https://download3.dfrobot.com.cn/unihiker/img/unihiker_v0.5.0.md5.19fd3bff3748a2eb92789d4eee8ea154.7z) |
| **Older downloads:** | [Google Drive](https://drive.google.com/drive/folders/1JU73SOyN5VmpB6ilbxVNvCB9qXfc-Qo-?usp=sharing) |

## **Release Logs**

### **V0.5.0 :**

!!! note
    To flash V0.5.0 or later from a computer, use UNIHIKER Batch Tool V2.4 or later (Windows, macOS, or Linux) or the new command-line tool. On Windows, the flashing driver has changed. See the [Burning Guide](./unihiker_os_burn.md) for details.

- Upgraded the base system to Debian 12 (Bookworm) with Linux kernel 6.1.
- Retained all features from V0.4.2.
- Added Wi-Fi connection and software package source settings to the Home menu.
- Switched the default Python environment to Python 3.12 managed by pyenv.
- Pre-installed the Mind+ V2 remote desktop service.
- Added [Recovery mode](./recovery-mode.md). Hold the A button during power-on to enter Recovery, where you can reset the device, update the system from a USB flash drive or microSD (TF) card, and back up or restore user data.

### **V0.4.2 :**

[Download V0.4.2](https://download3.dfrobot.com.cn/unihiker/img/unihiker_v0.4.2_20260128_2257.7z)

- Pre-installed Libraries: Integrated various Python libraries, including model_mp_io and model_mp_core for model inference.
- SIoT Upgrade: Updated SIoT V2 to fix web pop-up error issues.

### **V0.4.1 :**

- Added pyenv tool with built-in Python 3.8.5 and 3.12.7. [Pyenv Usage Guide](/Troubleshooting/How_to_Install_Multiple_Python_Versions_on_Unihiker)  
- Updated Home menu  
- Added M10 logo to the cover  
- Added USB IP reset network function on click  
- Added language switch quick icon in the menu  
- Added more parameter displays to the system information page.
- Updated apt source files  
- Added v4l-utils library  
- Updated built-in siotV2 package  
- Unihiker library updated to version 0.0.28  
- Pinpong library updated unihiker recognition method  

### **V0.4.0 :**

- Pinpong library upgraded to the latest V0.6.1 version (greatly improved stability, speed, and threading compatibility)
- The function of switching wireless hotspot has added the feature of switching security protocol
- unihiker library upgraded to the latest V0.0.27 version
- Several new Python libraries have been built in: torch,tensorflowjs,tf2onnx,xedu-hub
- The links of the Local Web Page have been updated and the function of switching between siot V1 and V2 has been added
- WiFi connection supports names with special symbols
- Block pip version update prompts

### **V0.3.6 :**

- The Local Web Page has been optimized to improve the WiFi connection process and reduce errors.
- The WiFi list on the Local Web Page can now be filtered to remove the self hotspot, improving the user experience.
- Modify some texts in Home Menu.
- The link for the "View Tutorial" page in the Home menu has been changed for better accessibility.
- The issue of non-existent files in the auto-startup process has been resolved.
- Increase CPU frequency setting.
- The tun driver has been updated with the latest version.
- Zip and 7z have been added to the built-in package for easier file compression and extraction.
- Update siot, pinpong, df-xfyun-speech libraries to the latest version.

### **V0.3.5 :**

- Added language switching function in Home menu, supports Chinese and English.
- The demo folder is added in the switching running program, which contains 7 demo programs.
- Add the mindplus folder in the switching program, so that it is convenient to quickly run the program transferred from Mind+.
- Added automatic reconnection after USB disconnection, improving the stability of USB connection.
- Increase the function of recording hotspot switch status.
- Increase the screen brightness adjustment command (brightness).
- The calibration page adds Chinese and English bilingual prompts.
- fix apt upgrade error.
- Update three built-in dedicated libraries (siot, pinpong, unihiker) to the latest version.
- Add a batch of built-in libraries:
  - webssh
  - opencv_contrib_python
  - pyzbar
  - dominate
  - pypinyin
  - lsusb
  - onnxruntime
  - graphviz
