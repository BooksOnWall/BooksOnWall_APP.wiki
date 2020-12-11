# Android Build !

## Build as dev 
make sure you have a phone connected to your computer or an emulator that has arCore installed

you have to open 2 terminals:

in the first one type:

```
$ yarn start 
```
yarn start is an alias for react-native start see package.json for details
Tis will start a server that will upload your react-native scripts to the app at first start

in the second terminal type 
```
$ yarn android 
```
yarn android is an alias for react-native run-android --variant=arDegug
This will compile your dev apk and have it installed directly in your phone 

NB: react-viro require that the option debug js remotely is activated , you can do that by checking your phone when the app start it open a menu 

Building the app as Dev require therefore to use the app always with the phone connected by usb cable to the computer 

## Build as release
[How To](https://itnext.io/react-native-publish-signed-android-apk-c374e09e3fd7)

[Documentation react-native](https://reactnative.dev/docs/signed-apk-android)

[Documentation Android studio](https://developer.android.com/studio/publish/app-signing#generate-key)

[Documentation Google Play](https://support.google.com/googleplay/android-developer/answer/7384423)

### Signing Google sdk licence 
```
$ cd Android/Sdk/tools/bin/
$ ./sdkmanager --licenses
```
### Assembling release package 
```
$ cd android 
$ ./gradlew assembleArRelease
$ ./gradlew bundleArReleaseJsAndAssets (usually done by the command assembleArRelease)

```
Troubleshootings: 

[Expiring Daemon because JVM heap space is exhausted](https://stackoverflow.com/questions/56075455/expiring-daemon-because-jvm-heap-space-is-exhausted)

## Signing your application (handmade or google upload.der way)
### HowTo signing by certificate process
![Keytool](/raw/master/wiki/certttt.png)


### Keytool import from google signed upload_cert.der

```
$ keytool -import -alias mvd -file upload_cert.der -keystore booksonwallKey.keystore

Entrez le mot de passe du fichier de clés :  
Ressaisissez le nouveau mot de passe : 
Propriétaire : CN=Tom Bouillut, OU=BooksOnWall, O=BooksOnWall, L=Montevideo, ST=Montevideo, C=UY
Emetteur : CN=Tom Bouillut, OU=BooksOnWall, O=BooksOnWall, L=Montevideo, ST=Montevideo, C=UY
Numéro de série : 777e25d8
Valide du : Fri Mar 06 22:06:39 UYT 2020 au : Tue Feb 28 22:06:39 UYT 2045
Empreintes du certificat :
	 MD5 : 0A:86:53:35:33:0A:C6:11:00:EF:28:7D:43:B5:F5:6F
	 SHA1 : C6:F9:E8:47:17:60:46:AB:02:D4:01:E8:F1:2E:3F:83:0D:5D:EA:D2
	 SHA256 : 60:5D:B2:EC:05:D4:3D:45:E1:03:05:76:9A:48:D4:64:56:46:B3:16:FE:07:6F:3B:5D:38:60:1F:B3:EF:18:DE
Nom de l'algorithme de signature : SHA256withRSA
Algorithme de clé publique du sujet : Clé RSA 2048 bits
Version : 3

Extensions : 

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: BE 52 4A 40 F1 78 F0 A6   8E C2 B7 59 7D 38 40 6D  .RJ@.x.....Y.8@m
0010: 28 83 44 BA                                        (.D.
]
]

Faire confiance à ce certificat ? [non] :  oui
Certificat ajouté au fichier de clés


```
### Or generate your own certificate 
**With Android Studio :**

```

```
**With command line:**
```
keytool -genkeypair -v -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```
### Convert to pcks12 certificate 

```
keytool -importkeystore -srckeystore booksonwall-key.jks  -destkeypass ooksonwall-key.jks -deststoretype  pkcs12

Import du fichier de clés booksonwall-key.jks vers /home/tom/.keystore...
Entrez le mot de passe du fichier de clés de destination :  
Ressaisissez le nouveau mot de passe : 
Avertissement : les mots de passe de clé et de banque distincts ne sont pas pris en charge pour les fichiers de clés d'accès PKCS12. La valeur -destkeypass spécifiée par l'utilisateur est ignorée.
Entrez le mot de passe du fichier de clés source :  
Entrez le mot de passe de la clé pour <mvd>
L'entrée de l'alias mvd a été importée.
Commande d'import exécutée : 1 entrées importées, échec ou annulation de 0 entrées


```

## Add certificate to android/gradle
**Copy your file to the android/app directory**
```
$ cp booksonwall-key.keystore /path/to/BooksOnWall/android/app/.
```
**Add Aliases to gradle.properties**
```
$ echo -e "APP_UPLOAD_STORE_FILE=booksonwall-key.keystore \n
APP_UPLOAD_KEY_ALIAS=mykey \n
APP_UPLOAD_STORE_PASSWORD=storepasswd \n
APP_UPLOAD_KEY_PASSWORD=upload key password \n " >> android/gradle.properties

```
**Add signingConfigs release in android/app/build.gradle**
```
@@ -111,6 +111,16 @@ android {
         versionCode 1
         versionName "1.0"
     }
+    signingConfigs {
+        release {
+            if (project.hasProperty('APP_UPLOAD_STORE_FILE')) {
+                storeFile file(APP_UPLOAD_STORE_FILE)
+                storePassword APP_UPLOAD_STORE_PASSWORD
+                keyAlias APP_UPLOAD_KEY_ALIAS
+                keyPassword APP_UPLOAD_KEY_PASSWORD
+            }
+        }
+    }
     splits {
         abi {
             reset()
@@ -138,6 +148,7 @@ android {
         release {
             minifyEnabled enableProguardInReleaseBuilds
             proguardFiles getDefaultProguardFile("proguard-android.txt"), "proguard-rules.pro"
+            signingConfig signingConfigs.release
         }
     }

```
### Implement politica de privacidad 
[HowTo](https://doapps.me/blog/implementar-politica-privacidad-en-aplicaciones-android/)
[Exemplo](https://www.androidexperto.com/politica-de-privacidad/)

#### Android resource linking failed
happend when SDK version is set inferior to 8 in build.gradle:

=> react-native-fs

=> react-native-keep-awake

=> react-native-splash-screen

=> rn-fetch-blob

=> react-native-vector-icons


how to solve:
```
vim ../node_modules/react-native-splash-screen/android/build.gradle
change compileSdkVersion or SDK_VERSION from 26 or 27 to 28 and build_tools_version to 28.0.3

```

NB: we could use a command yarn ressource:linking to script those changes afer yarn install 

### Build release 

```
react-native run-android --variant=ArRelease
```

### Find your apk 
```
your apk is in /BooksOnWall_cli/BooksOnWall/android/app/build/outputs/apk/ar/release/app-ar-release.apk
```

### Install in your phone 
```
adb install -r my.apk 
```
### Publish in Android PlayStore_ar

=> **Connect to playstore fr developpers:**

[PlayStore developpers app management](https://play.google.com/apps/publish/?account=6191771496782599228#AppListPlace)
### optimize memory size RN > 0.60.4
https://dev.to/witalobenicio/smaller-and-faster-react-native-apk-1een?fbclid=IwAR37_26GVYHFZ1DnhBwYl8Slsr7CdjsmwVF8gF6XWc4Upc7Ko72417DUwOM
