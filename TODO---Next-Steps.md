# General

## Known issues

- [ ] Flight Route Editor: Do not offer to 'reverse route' when only one item in the route.
- [ ] Clean up messy import manager code, separate between file and URL imports.
- [ ] Cleanup ShareActivity JAVA code
- [ ] Waypoint Library page: The textfield "Filter" should filter items as we type.
- [ ] Use proper concurrency for TripKit import
- [ ] W enroute_flight_navigation: qrc:/qml/dialogs/WaypointEditor.qml:121:13: QML WordWrappingItemDelegate: Binding loop detected for property "implicitHeight"
- [ ] Export menu entries don't work under macOS
- [ ] qrc:/qml/dialogs/WaypointDescription.qml:394:13: QML ColumnLayout: Layout polish loop detected for QQuickColumnLayout(0x6000268fe2b0, parent=0x60000d789e80, geometry=0,0 512x198). Aborting after two iterations. 
- [ ] Dialog "Import Waypoint Data" - must use global dialog loader
- [ ] Dialog "Import Waypoint Library" - must use global dialog loader
- [ ] Dialog "Import Trip Kit" - must use global dialog loader
- [ ] The Wiki page "Compilation" is outdated
- [ ] Connection to AT1 breaks occasionally, though I see no problems with other devices. We might need to experiment with higher timeout values.
- [ ] Investigate user complaints about connections to traffic receivers


## Build System

- [ ] Fix flathub builds
- [ ] Add GitHub actions for iOS
- [ ] Add GitHub actions for Windows
- [ ] Generate binaries for MacOS (and tell Michael Paus once we are done)
- [ ] Need documentation of enrouteDependencies
- [ ] Cleanup messy CMake files
- [ ] https://www.qt.io/blog/revisited-i18n-with-cmake
- [ ] Evaluate DMG generation on MacOS
- [ ] Update GitHub Actions for MacOS
- [ ] Update GitHub Actions for iOS


## Propaganda

- [ ] List awards that Enroute has won

# New Features

- [ ] No app icon under macOS
- [ ] No decent menu entries under macOS
- [ ] Support geo URLs
- [ ] Support Google Map Pins
- [ ] Support Google Plus Codes
- [ ] Inject NOTAMs via GeoJSON for better GUI performance.
- [ ] Show NOTAM airspaces.
- [ ] Check if the internal HTTP server is needed.
- [ ] Indicator that maps are being loaded
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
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
