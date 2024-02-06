# General

## Known issues

- [ ] qrc:/qml/dialogs/AircraftSaveDialog.qml:120: ReferenceError: text is not defined
- [ ] qrc:/qml/dialogs/RenameVACDialog.qml:48:9: QML MyTextField: Binding loop detected for property "implicitWidth"
- [ ] Dialog "Import Waypoint Data" - must use global dialog loader, must not use toolbutton
- [ ] Dialog "Import Waypoint Library" - must use global dialog loader
- [ ] Dialog "Import Trip Kit" - must use global dialog loader
- [ ] The Wiki page "Compilation" is outdated
- [ ] Connection to AT1 breaks occasionally, though I see no problems with other devices. We might need to experiment with higher timeout values.
- [ ] Investigate user complaints about connections to traffic receivers
- [ ] MBTILES: if "minzoom" and "maxzoom" values are not given explicitly, then the program should generate meaningful values from the "tiles" table

## Build System

- [ ] Add GitHub actions for iOS
- [ ] Add GitHub actions for Windows
- [ ] Generate binaries for MacOS (and tell Michael Paus once we are done)
- [ ] Need documentation of enrouteDependencies
- [ ] Cleanup messy CMake files


## Propaganda

- [ ] List awards that Enroute has won

# New Features

- [ ] Check if the internal HTTP server is really needed.
- [ ] Indicator that maps are being loaded
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] Upgrade to Qt6.6+
  - [ ] Evaluate DMG generation on MacOS
  - [ ] Update GitHub Actions for MacOS
  - [ ] Update GitHub Actions for iOS
- [ ] Show the list of traffic on the info page
- [ ] Consider air humidity when computing density height

## Optimizations/Cleanup

- [ ] METAR/TAF rewrite
- [ ] Use new QML Global Object
  - [ ] Use global toast
  - [ ] Use global dialog loader
  - [ ] Delete all other dialog loaders
  - [ ] Load more dialogs instead of constructing them
- [ ] Update LongTextDialog to set an automatic OK button
- [ ] Unify API for file reading classes in geomaps/*

# iOS

## Features

- [ ] Provide offline manual
- [ ] Use iOS style
- [ ] Read log files

## AppStore

- [ ] Provide country boundary file

## Legalese

- [ ] Add a 'donation' page that complies with Apple policies
- [ ] Get permission to read SSID name, get notifications on changes in Wi-Fi status

## Not yet implemented

- [ ] Update manual to mention iOS along with Android
- [ ] Offline manual

# Linux

- [ ] Add flite voice to flatpak distribution
