## Debug and Release APP mode 
The mobile application has two modes of operation:

* The first one will be in **debug** mode and will allow access to all the interfaces to debug the AR and everything that remains to be debugged, 
 
* the second will be the **release** version. In the latter, you will have to follow the scenario of the application, i.e. you will have to be in a circle defined in the storymaker to automatically switch to augmented reality, and when you leave this circle, you will return to the navigation mode on the map. 

**Regarding the downloading and installation of the tales:**
* The **Release** version downloads the .zip archive that is generated when the story is published in the StoryMaker. It is therefore a simple download, the transfer is faster.
 
* The **debug** version on the other hand, downloads a zip which is the live version of the tale, that is to say the recorded version of the tale without taking into account the publication. In this case the Storymaker sends back a compressed .zip archive on the fly, the transfer is a bit longer.

In **Debug** version, it is possible to test and validate a story that has not been published.

## Publication in the StoryMaker

The publication of a story has the effect of
* make the story active
* register a version number 
* create a .zip file 
* save the file size
 
## Change version 
you have to clear your cache when you change any value of .env 
```
pkill node 
yarn start --reset-cache
```
## Release Version 
```
cat .env | grep DEBUG_MODE
DeBUG_MODE=false
```

## Beta version 

```
cat .env | grep DEBUG_MODE
DeBUG_MODE=true

```

