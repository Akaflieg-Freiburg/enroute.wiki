# General

## Known issues

- [ ] The Wiki page "Compilation" is outdated
- [ ] Connection to AT1 breaks occasionally, though I see no problems with other devices. We might need to experiment with higher timeout values.
- [ ] Fix error messages in enrouteServer/python scripts
- [ ] GitHub actions for Linux/Android fail
- [ ] Investigate user complaints about connections to traffic receivers

## Build System

- [ ] Add GitHub actions for iOS
- [ ] Add GitHub actions for Windows
- [ ] Generate binaries for MacOS (and tell Michael Paus once we are done)
- [ ] Need documentation of enrouteDependencies
- [x] Fix flathub build problems
- [ ] Cleanup messy CMake files
- [x] Document scripts in enrouteDependencies

## Manual

- [ ] Evaluate MKDocs in lieu of sphinx

## Propaganda

- [ ] List awards that Enroute has won

# New Features

- [ ] Indicator that maps are being loaded
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] Upgrade to Qt6.6+
  - [ ] Find the correct Gradle settings and make sure the minimum API is set correctly
  - [ ] Work on CMake policy warnings when compiling for Android
  - [ ] Evaluate AppImage generation on Linux
  - [ ] Evaluate DMG generation on MacOS
  - [ ] Make use of new CMake installation features, https://www.qt.io/blog/deploying-to-linux-with-cmake
  - [x] Rotation Gesture does not work 
  - [ ] Build FlatPak für Qt6.6
  - [ ] Update GitHub Actions for Linux, MacOS, Android
  - [x] Set correct min/max API levels
  - [x] Fix scrolling problems in the main menu (scroll in the menu will scroll the map)
  - [x] Fix sluggish zoom gesture
  - [x] When showing VAC: North Arrow is too much down
  - [x] Fix ugly rounded edges in the main menu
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
