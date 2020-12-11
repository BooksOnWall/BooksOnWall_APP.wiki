# Beta Testers enrollment page
## Prerequisites

=> You need to have a smartphone or tablet that is [in that list](https://developers.google.com/ar/discover/supported-devices#android_play)

## People participating



| Name | Brand Model | Android version | smartphone or tablet ? |
| -------- | -------- | -------- | -------- |
| Tom    | LG Q6     | 7.1.1     | smartphone |
| Tom    | LG Q6     | 8.1   | smartphone to root ... pending upgrade |
| Tom    | Xiaomi Redmi Note 7     | 9     | smartphone |
| Fulvio    | Xiaomi Redmi Note 7  | 9   | smartphone |
| Cristobal    | ?    | 6 | smartphone |
| Brian    | Samsung SM-J530F  | 9   | smartphone |
| Jose    | Lenovo Tab 4 7 TB-7504X  | 10   | tablet cuando le vas a comprar|
| Jordi  | Huawei P30|   10   | smartphone |
| Jordi  | LG V30|   9   | smartphone |


## Application to install 

You need to install adb : once it is done please go to [that page](/wiki/adb-logcat)

### Mac os X

#### **Option 1 - Using Homebrew**
This is the easiest way and will provide automatic updates.
open a Terminal and copy/paste the lines  
**Install homebrew**

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

```
**Install adb**

`brew install android-platform-tools`

**Start using adb**

```
adb devices
List of devices attached
LGM700872f15d	device
```
#### **Option 2 - Manually (just the platform tools)**

This is the easiest way to get a manual installation of ADB and Fastboot.

**Delete your old installation (optional)**

`rm -rf ~/.android-sdk-macosx/`

Navigate to https://developer.android.com/studio/releases/platform-tools.html and click on the SDK Platform-Tools for Mac link.

Go to your Downloads folder

`cd ~/Downloads/`

**Unzip the tools you downloaded**

`unzip platform-tools-latest*.zip `

**Move them somewhere you won't accidentally delete them**

`
mkdir ~/.android-sdk-macosx

mv platform-tools/ ~/.android-sdk-macosx/platform-tools

`
**Add platform-tools to your path**

`echo 'export PATH=$PATH:~/.android-sdk-macosx/platform-tools/' >> ~/.bash_profile`

**Refresh your bash profile (or restart your terminal app)**

`source ~/.bash_profile`

**Start using adb**

`adb devices`

## Troubleshootings Mac

if your adb devices is empty , then adb don't see your telephone, in developer mode, connected with usb, with your computer.



### Windows

### Linux 