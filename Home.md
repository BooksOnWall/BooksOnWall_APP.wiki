# Books On Wall Mobile Application 

please read the readme:

for developers: 

=> [Road Map ](/wiki/Roadmap)

=> [Build Script](/wiki/Build+Script) here is the script to pre-build the framework :

=> [Android build](/wiki/Android+build) here how to build the android version of the application

=> [List of dependencies](/wiki/Dependencies) that need to change xcode or android code

=> [Total Dependencies](/wiki/Total+Dependencies)

=> [Design](/wiki/Design)

=> [Audio & Video Formats](/wiki/Audio+and+Video+Formats)

=> [Tools](/wiki/Tools)

=> [Translations](/wiki/Translations)

=> [Release and Debug versions](/wiki/Release+and+Debug+versions)

=> [ViroVideo](/wiki/ViroVideo)

=> [ViroAudio](/wiki/ViroAudio)

=> [Maps and geolocalized navigation](/wiki/Maps+and+geolocalized+navigation)

=> [Button and navigation](/wiki/Viro+Button+and+navigation)

=> [Offline Mode](/wiki/Offline+Mode)

=> [AR Scenes types: ](/wiki/AR+Scenes+types)

=> [Portal](/wiki/Portal)

=> [Beta Testers](/wiki/Beta+Testers)

## Devices compatibles with ARCore 
    android: https://developers.google.com/ar/discover/supported-devices#android_play
    ios: https://developers.google.com/ar/discover/supported-devices#ios

## Prerequisites 

    Viro use ArCore: [ARCore](https://developers.google.com/ar/) 

    [Sdk:](https://developers.google.com/ar/develop/downloads)

    [Ndk:](https://developers.google.com/ar/develop/c/quickstart)

If your devive is eligible but you don't have arCore installed the app should automatically ask you to download it from the playstore 

#### Mannually install the ARCore Lib on android market
    https://play.google.com/store/apps/details?id=com.google.ar.core&hl=fr

If your device is not in the list : 

#### Enable ARCore on Any Android Phone 

[Hack ArCore Device List](https://android.gadgethacks.com/how-to/enable-arcore-any-android-phone-0199789/)

## Download and install 

```
$ git clone git@git.pulsar113.org:BooksOnWall/BooksOnWall.git
$ cd BooksOnWall
$ yarn 

```
## Set your .env file
If your application has been build by BooksOnWall_cli then you already have a .env file in your BooksOnWall directory. If not here is what you need tu put in:
```
VIROAPI_KEY="unnecesssary since viro release 2.17"
MAPBOX_KEY='mapbox key of your project'
SERVER_URL=Url of your api ex: https://api.booksonwall.art
PROJECT_NAME=Name of the mobile application ex: BooksOnWall

```
## Build for android 
### Version debug 
```
$ react-native run-android --variant=arDebug
```
### Version production

see [Android build](/wiki/Android+build)

## Build for ios 

### Version debug
```
$ react-native run-ios --variant=arDebug
```

### Version production



## Upgrade project to React-native > 0.61.5

[HowTo](https://dev.to/maniekm/how-to-upgrade-react-native-to-the-latest-version-49lc)
