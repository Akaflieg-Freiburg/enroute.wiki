# Core App

The app is written in C++/Qt.

- I need Qt code that converts airspace files from "openAir" format to the GeoJSON that is described [here](https://github.com/Akaflieg-Freiburg/enrouteServer/wiki/GeoJSON-files-used-in-enroute-flight-navigation).
- I need Qt code that converts waypoint files from "CUP" format to the GeoJSON that is described [here](https://github.com/Akaflieg-Freiburg/enrouteServer/wiki/GeoJSON-files-used-in-enroute-flight-navigation).
- The GUI needs some improvements. Ideally, users should be able to move items around in the flight route editor, and remove items from the flight route by swiping them to the left.

## Requirements

Proficiency in C++/Qt.

# Platform specifics

## Android

The app interfaces to the Android platform via JAVA code. I have almost no idea about Android and would be extremely grateful for any help. 

- I need code that tells me if we are on WIFI or not, that tells me the network name, and that informs me whenever WIFI gets connected, disconnected or switches to a new network.
- I need help with Android background processing
- I need help with the new storage permission under Android 10 - 11
- I need help with screen layout

### Requirements

Proficiency in Java, knowledge of the Android platform.

## Windows and MacOS

In principle, the app should run fine under Windows and MacOS.

- I need help with packaging and deployment. I presume that the Qt installer framework could be a solution, but perhaps there is a better, native solution?
- We need a mechanism for automatic updates.
- Some native platform code has to be written (retrieving network status, native notifications, …)

### Requirements

Knowledge of Windows and/or MacOS

## iOS

The app should run fine on iOS, but I do not have any iOS device. Many users ask for iOS versions of the app.

- Some native code has to be written
- The app has to be uploaded and maintained in the Apple store

### Requirements 

Very good knowledge of C++ and Qt, very good knowledge of iOS and of the Apple store. Willingness to maintain the iOS version of the app for a long time.

# Aviation Maps

- The aviation maps are generated from data that comes from the "openAIP" and from the "open flightmaps". At present, there are Phython scripts that download and extract the data and convert them to GeoJSON format. The scripts are not well-written, they need editing and documentation.
- In the long term, I want to move away from GeoJSON and provide maps in MBTILES format. This would allow for much more detailed maps. I do not understand MBTILES very well and would need help with that.

### Requirements 

Good knowledge of Python. For the second project: knowledge of the MBTILES, and perhaps of the mapbox platform.



