# ROOTSGH730M2026
This is a guide to root the SGH-730M Samsung Galaxy DIscover in 2026, and it contains all the necessary files to do so. 

STEP 1. Install ClockWorkMod unto the device. 

1) Put your phone into download mode by holding VOLUME DOWN + POWER. A warning screen about custom OS will appear. Press VOLUME UP to confirm this is what you want to do. You should then be showing a screen with the Android logo and the "Downloading... Do not turn off target!!" text.

2) Now connect your phone to the computer using the USB cable, and open Odin from the folder you extracted it to. If your phone is connected properly you should see something similar to "0:[COM10]" in the box under ID:COM in the upper left of the window.

**VERY IMPORTANT** MAKE SURE THE ONLY TWO BOXES CHECKED UNDER "OPTIONS" ARE AUTO REBOOT AND F. RESET TIME!! NO OTHER BOXES SHOULD BE CHECKED

3) Under "Files [Download]" click the PDA button. Navigate to where you placed the CWM tar file and click okay.It is important that you ONLY click "PDA" for this. If you have followed the directions carefully, Odin should check the MD5 sum of the file to verify validity. 

4) Click "Start". DO NOT TURN OFF OR DISCONNECT YOUR PHONE DURING THIS PROCESS. If everything goes well, your phone will reboot automatically after install. To check if your install worked properly, follow the next instructions to boot into recovery and make a stock backup.

OPTIONAL BUT RECOMMENDED SAFETY STEP BEFORE PROCEEDING WITH ROOT (REQUIRES AN EXTERNAL MICRO SD CARD) - CWM recovery works without root permission. It is HIGHLY recommended that you make a complete backup of your stock image before proceeding. This will make it easier to recover from a soft brick, or to return your phone to stock in the future should you choose to do so. A)Power off your phone. To boot into recovery, hold VOLUME UP+POWER until the Samsung logo is displayed. After the logo displays, release the POWER button. Keep holding the VOLUME UP button until your phone boots into the CWM recovery screen. B) Using the volume keys to navigate the menu, scroll down to "backup and restore". Use the power button to select. C) Select backup using the power button. D) After your backup is complete, go back to the main menu and select "reboot system now".

STEP 2. Root with ADB. 

Get ADB here, https://developer.android.com/. 
You can create symlink to ADB for convenience, it will not be explained how to do it here. 

Boot into recovery, hold VOLUME UP+POWER until the Samsung logo is displayed. After the logo displays, release the POWER button. Keep holding the VOLUME UP button until your phone boots into the CWM recovery screen. 
Using the volume keys to navigate the menu, select install zip from sideload while the phone is still connected to your computer. 

Go to the myrom folder that contains boot.img 
# From PC Cmd 
adb push boot.img /sdcard/boot.img
adb push system /sdcard/system
adb push system/xbin/su /sdcard/su

# From ADB Shell 
adb shell
mount /system
dd if=/sdcard/boot.img of=/dev/block/mmcblk0p8
cp -r /sdcard/system/* /system/
cp /sdcard/su /system/xbin/su
chmod 6755 /system/xbin/su

