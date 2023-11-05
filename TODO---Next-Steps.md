# General

## Known issues

- [ ] The Wiki page "Compilation" is outdated
- [ ] Connection to AT1 breaks occasionally, though I see no problems with other devices. We might need to experiment with higher timeout values.
- [ ] Fix error messages in enrouteServer/python scripts
- [ ] GitHub actions for Linux/Android fail
- [ ] Investigate user complaints about connections to traffic receivers
- [ ] Warning: volume was registered multiple times by following Cpp classes:  Units::Pressure, Units::Volume

## Build System

- [ ] Add GitHub actions for iOS
- [ ] Add GitHub actions for Windows
- [ ] Generate binaries for MacOS (and tell Michael Paus once we are done)

## Manual

- [ ] Evaluate MKDocs in lieu of sphinx

## Propaganda

- [x] Add markdown file for the organization "Akaflieg Freiburg"
- [ ] List awards that Enroute has won

# New Features

- [ ] Use new QML Global Object
  - [ ] Use global toast
  - [ ] Use global dialog loader
  - [ ] Delete all other dialog loaders
  - [ ] Load more dialogs instead of constructing them
- [ ] Update LongTextDialog to set an automatic OK button
- [x] Renaming of VACs
- [ ] Indicator that maps are being loaded
- [ ] METAR/TAF rewrite
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] https://www.qt.io/blog/deploying-to-linux-with-cmake
- [ ] Upgrade to Qt6.5+
- [ ] list traffic on the info page
- [ ] Consider air humidity when computing density height
- [ ] Unify API for file reading classes in geomaps/*

# iOS

## Legalese

- [ ] Add a 'donation' page that complies with Apple policies
- [ ] Get permission to read SSID name, get notifications on changes in Wi-Fi status

## Not yet implemented

- [ ] Update manual to mention iOS along with Android
- [ ] Offline manual

# Linux

- [ ] Add flite voice to flatpak distribution
