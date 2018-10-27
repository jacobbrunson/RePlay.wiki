# Overview

This page contains helpful information for easing your Android/Visual Studio development workflow.

## Android Emulator

### How to Make it Faster

To increase the spped of your emulator, you may need to increase its available ram by editing its [config.ini](https://stackoverflow.com/questions/9322540/how-to-change-the-android-emulator-ram-size-from-the-command-line) file. On Linux/Mac, go to your home directory by entering `cd` on the command line. Then, do `cd .android/` and then `cd avd/`. Then, do `cd your_android_tablet_name.avd/`. Then, open up the file config.ini, and then, on the line with hw.ramSize, increase the number as needed (2048 for 2GB, 2560 for 2.5GB). On Windows, navigate to "C:\Users\YourUserName\AppData\Local\Microsoft\VisualStudioEmulator\Android\Containers\Local\Devices" and edit the .cfg file corresponding to your virtual device to increase the allocated RAM (source: [https://guido1993.wordpress.com/2015/05/05/how-to-overcome-the-2-gb-ram-limit-on-android-visual-studio-2015-emulators/](https://guido1993.wordpress.com/2015/05/05/how-to-overcome-the-2-gb-ram-limit-on-android-visual-studio-2015-emulators/)).