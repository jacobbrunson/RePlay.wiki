# Overview

This page contains helpful information for easing your Android/Visual Studio development workflow.

## Android Emulator

### How to Make it Faster

To increase the spped of your emulator, you may need to increase its available ram by editing its [config.ini](https://stackoverflow.com/questions/9322540/how-to-change-the-android-emulator-ram-size-from-the-command-line) file. 

#### Linux/Mac

On Linux/Mac, go to your home directory by entering `cd` on the command line. Then, do `cd .android/` and then `cd avd/`. Then, do `cd your_android_tablet_name.avd/`. Then, open up the file config.ini, and then, on the line with hw.ramSize, increase the number as needed (2048 for 2GB, 2560 for 2.5GB).

#### Windows

On Windows, navigate to "C:\Users\YourUserName\AppData\Local\Microsoft\VisualStudioEmulator\Android\Containers\Local\Devices" and edit the [cfg](https://guido1993.wordpress.com/2015/05/05/how-to-overcome-the-2-gb-ram-limit-on-android-visual-studio-2015-emulators/) file corresponding to your virtual device to increase the allocated RAM.

## Git

## Pretty Commit History

To view a nicely formatted graph output of your commit history, enter the following on your command line

> git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --

and press `Enter`. You can also save this as a function wherever your preferred shell (be it Bash, Fish, Zsh, etc.) loads its scripts/functions and give it an easy to remember name like `gitpprint` or `gpprint`. The above code is the credit of [http://garmoncheg.blogspot.com/2012/06/pretty-git-log.html](http://garmoncheg.blogspot.com/2012/06/pretty-git-log.html).