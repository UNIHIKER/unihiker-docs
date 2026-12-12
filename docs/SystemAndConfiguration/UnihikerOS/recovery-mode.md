# Recovery Mode

## **How Recovery Works**

Starting with UNIHIKER OS V0.5.0, the M10 stores the base system and user data separately. User data includes libraries and programs you install, your files, and your settings. In Recovery, you can reset that data, update the base system from a USB flash drive or microSD card, or back up and restore user data. A Recovery backup is not a full-disk image.

![Recovery overview: factory reset, system update, and user data backup and restore](img/recovery-mode/recovery-overview.png)

!!! note
    Recovery requires UNIHIKER OS V0.5.0 or later. If your board is running an earlier version, use the [Burning Guide](./unihiker_os_burn.md) to flash V0.5.0 or later from a computer first.

## **Enter Recovery Mode**

1. Power off the UNIHIKER M10 and disconnect it from power.
2. Press and hold the **A** button while reconnecting power.
3. Release **A** when the Recovery menu appears.

![UNIHIKER M10 Recovery menu](img/recovery-mode/recovery-menu.png)

## **Recovery Menu**

Use **A** and **B** to move up and down through the menu. Press **Home** to select an item.

| **Menu item** | **Function** |
| --- | --- |
| [Factory Reset](#factory-reset) | Returns the installed system to its initial state by erasing user data. |
| [System Update](#system-update-from-usb-or-microsd) | Updates the system image from a USB flash drive or microSD card. |
| [Create Backup](#create-backup) | Saves user data and settings to a new backup file on removable storage. |
| [Restore Backup](#restore-backup) | Replaces the current user data and settings with the selected backup. |
| **Reboot** | Restarts the board and exits Recovery. |

### **Factory Reset**

Use Factory Reset to recover from a software problem or clear a board before handing it to another user, for example after a class. It restores the installed system to its initial state without changing its version.

!!! warning
    A factory reset permanently erases user data, including libraries and programs you installed, files, and settings. Back up anything you want to keep before confirming.

1. Select **Factory Reset** in the Recovery menu.
2. Press **Home** to confirm or **A** to cancel.
3. When **Reset complete** appears, press **A** to go back, then select **Reboot**.

![Factory Reset confirmation, progress, and completion screens](img/recovery-mode/factory-reset.png)

### **System Update from USB or microSD**

1. Download and extract a [UNIHIKER M10 system image](./unihiker_os_image.md) for **V0.5.0 or later**. Copy the `.img` file to the root of an **exFAT**-formatted USB flash drive or microSD card. Keep the original `unihiker_vx.x.x.md5.xxxxx.img` filename or rename it to `update.img`.
2. Insert the drive or card into the M10, enter Recovery mode, and select **System Update**.
3. Press **A** to toggle **Erase user data**. Leave it unchecked to keep your installed libraries, programs, files, and settings. For major upgrades, back up your data first and select **Erase user data**. Press **Home** to start the update or **B** to cancel.
4. Recovery searches for the image and starts writing it. **Do not power off the board or remove the drive or card during the update.**
5. When **Update complete** appears, press **A** to go back, then select **Reboot**.

![System Update options, progress, and completion screens](img/recovery-mode/system-update.png)

### **Create Backup**

Create a backup to save the current user data and settings without copying the base system. Each backup is saved as a new file.

1. Connect a USB flash drive or insert a microSD card, then select **Create Backup** in the Recovery menu.
2. Check the backup name shown on the screen. Press **Home** to start or **A** to go back.
3. Leave the board powered on and the storage device connected until **Backup complete** appears. Press **A** to return to the Recovery menu.

![Create Backup prompt, progress, and completion screens](img/recovery-mode/create-backup.png)

### **Restore Backup**

!!! warning
    Restoring a backup overwrites the user data and settings currently on the board. Create a separate backup first if you need to keep them. The base system is not restored from the backup.

1. Connect the USB flash drive or insert the microSD card containing the backup, then select **Restore Backup**.
2. Use **A** and **B** to choose a backup from the list, then press **Home**. Recovery checks the backup before replacing the current user data.
3. Leave the board powered on and the storage device connected until **Restore complete** appears. Press **A** to go back, then select **Reboot**.

![Restore Backup selection, progress, and completion screens](img/recovery-mode/restore-backup.png)
