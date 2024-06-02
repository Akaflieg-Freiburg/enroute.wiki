# General

## Known issues

- [ ] Cleanup ShareActivity JAVA code
- [ ] Waypoint Library page: The textfield "Filter" should filter items as we type.
- [ ] Use proper concurrency for TripKit import
- [ ] W enroute_flight_navigation: qrc:/qml/dialogs/WaypointEditor.qml:121:13: QML WordWrappingItemDelegate: Binding loop detected for property "implicitHeight"
- [ ] qrc:/qml/dialogs/WaypointDescription.qml:394:13: QML ColumnLayout: Layout polish loop detected for QQuickColumnLayout(0x6000268fe2b0, parent=0x60000d789e80, geometry=0,0 512x198). Aborting after two iterations. 
- [ ] Dialog "Import Waypoint Data" - must use global dialog loader
- [ ] Dialog "Import Waypoint Library" - must use global dialog loader
- [ ] Dialog "Import Trip Kit" - must use global dialog loader
- [ ] The Wiki page "Compilation" is outdated
- [ ] Connection to AT1 breaks occasionally, though I see no problems with other devices. We might need to experiment with higher timeout values.
- [ ] Investigate user complaints about connections to traffic receivers


## Build System

- [ ] Fix flathub builds
- [ ] Cleanup messy CMake files
- [ ] https://www.qt.io/blog/revisited-i18n-with-cmake



## Propaganda

- [ ] List awards that Enroute has won

# New Features

- [ ] Add a monitor feature to Settings/Data connection, which would be useful for debugging.
- [ ] No decent menu entries under macOS
- [ ] Support Google Plus Codes
- [ ] Inject NOTAMs via GeoJSON for better GUI performance.
- [ ] Show NOTAM airspaces.
- [ ] Indicator that maps are being loaded
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] Show the list of traffic on the info page
- [ ] Consider air humidity when computing density height
- [ ] Check if there is something I can do with https://www.eurocontrol.int/service/european-ais-database or https://www.ead.eurocontrol.int/cms-eadbasic/opencms/en/login/ead-basic/



## Optimizations/Cleanup

- [ ] Use Qt's bindings for C++
- [ ] METAR/TAF rewrite
- [ ] Use new QML Global Object
  - [ ] Use global toast
  - [ ] Use global dialog loader
  - [ ] Delete all other dialog loaders
  - [ ] Load more dialogs instead of constructing them
- [ ] Update LongTextDialog to set an automatic OK button

# iOS

## Features

- [ ] Use iOS style
- [ ] Read log files

## AppStore

- [ ] Provide country boundary file

## Legalese

- [ ] Add a 'donation' page that complies with Apple policies
- [ ] Get permission to read SSID name, get notifications on changes in Wi-Fi status

## Not yet implemented

- [ ] Update manual to mention iOS along with Android

# Linux

- [ ] Add flite voice to flatpak distribution
