# How to log your errors or crash !

**As we are in the early alpha release process**,  sometimes , and there can be for just one model or version android , some functionality are not working or it can be crashing the app. 

**Please help us resolve this by providing a crash or bug report**

## Prerequisite

you need to have installed adb , if you don't please [go there](/wiki/Beta+Testers)

## Connect your phone or tablet with a usb cable to your computer

if you have adb installed and well configured you can see your phone by running in your terminal:

```
adb devices 
List of devices attached
LGM700872f15d	device
```
## run adb logcat 

this command will help you accessing 

```
adb logcat 
 
```
**Quit adb logcat**

```
ctrl+c

```

## run adb shell 

this command makes you enter in the device shell command 

```
adb shell 
logcat 
```
**Quit adb shell**

```
ctrl+c
exit
```
