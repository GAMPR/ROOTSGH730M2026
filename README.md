# ROOTSGH730M2026

This is a complete guide to root the **SGH-730M Samsung Galaxy Discover** in 2026. It contains all the necessary files and step-by-step instructions.

---

## STEP 1: Install ClockWorkMod (CWM)

### 1. Enter Download Mode
1. Power off your device.
2. Hold **VOLUME DOWN + POWER**.
3. A warning screen about custom OS will appear. Press **VOLUME UP** to confirm.
4. You should see the Android logo and the text:


Downloading... Do not turn off target!!


### 2. Connect to Odin
1. Connect your phone to your computer via USB.
2. Open **Odin** from the folder where you extracted it.
3. If your phone is connected correctly, you should see something like:


0:[COM10]


under **ID:COM** in Odin.

> **VERY IMPORTANT:** Only check **Auto Reboot** and **F. Reset Time** under "Options". **No other boxes should be checked.**

### 3. Select CWM File
1. Click **PDA** under "Files [Download]".
2. Navigate to the CWM `.tar` file and click **OK**.
3. Odin will verify the file’s MD5 checksum automatically.

### 4. Start the Installation
1. Click **Start** in Odin.
2. DO NOT TURN OFF OR DISCONNECT YOUR PHONE during this process.
3. Your phone should reboot automatically after installation.

---

### Optional: Backup Stock Image (Highly Recommended)
> Requires an external microSD card.

1. Power off your phone.
2. Boot into recovery by holding **VOLUME UP + POWER** until the Samsung logo appears.
3. Release **POWER**, but keep holding **VOLUME UP** until CWM recovery loads.
4. Navigate using volume keys:
   - Scroll to **Backup and Restore**
   - Press **POWER** to select
   - Select **Backup**
5. After backup completes, go back to the main menu and select **Reboot System Now**.

---

## STEP 2: Root with ADB

### 1. Install ADB
Download ADB from: [https://developer.android.com/](https://developer.android.com/)

> You can create a symlink to ADB for convenience.

---

### 2. Boot into Recovery
1. Hold **VOLUME UP + POWER** until the Samsung logo appears.
2. Release **POWER**, continue holding **VOLUME UP** until CWM recovery loads.
3. Navigate to **Install zip from sideload** (while connected to PC).

---

### 3. Push Files to Device
From your PC command line:

```bash
adb push boot.img /sdcard/boot.img
adb push system /sdcard/system
adb push system/xbin/su /sdcard/su
4. Apply Files from ADB Shell
adb shell
mount /system
dd if=/sdcard/boot.img of=/dev/block/mmcblk0p8
cp -r /sdcard/system/* /system/
cp /sdcard/su /system/xbin/su
chmod 6755 /system/xbin/su

