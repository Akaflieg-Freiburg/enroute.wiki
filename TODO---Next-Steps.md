# General

## Known issues

- [ ] Generate the sprite sheet automatically
- [ ] Remove crazy large GIT LTS files from GitHub.
- [ ] Sync privacy statement in enrouteText with C++ source, ditto for "donations," "authors," and other statements
- [ ] The Wiki page "Compilation" is outdated
- [ ] The onboarding dialog does not have a proper title
- [ ] Page "Maps and Data": The headline "Manually Installed" is not properly translated.
- [ ] Connection to AT1 breaks occasionally, though I see no problems with other devices. We might need to experiment with higher timeout values.
- [ ] Traffic objects need fields for 'barometric height' and 'geometric height.' Relative heights should only be computed between heights of the same type.
- [ ] Notifications are super-ugly in dark mode

## Build System

- [ ] Add GitHub actions for iOS
- [ ] Add GitHub actions for Windows

## Manual

- [ ] Update manual: NOTAMs
- [ ] Update manual: map icons
- [ ] Update Jekyll
- [ ] Think about barometric/geometric height in SafeSky, and perhaps add a clear warning.
- [ ] Update manual when SafeSky has proper support for us

## Propaganda

- [ ] Prepare press notices for the iOS version
- [ ] Update description in Google Play: maps are updated daily

## Legalese

- [ ] Contact government privacy authorities for comment, as suggested by Heinz Blochinger. **Status:** Blöchinger is organizing this; authority has been contacted.
- [ ] Provide translations of the privacy statement

# New Features

- [ ] Allow for georeferenced approach maps
- [ ] Indicator that maps are being loaded
- [ ] METAR/TAF rewrite
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] https://www.qt.io/blog/deploying-to-linux-with-cmake
- [ ] Upgrade to Qt6.5+
- [ ] list traffic on the info page
- [ ] Use sensors to compute cabin height and density height

# iOS

## Known issues

- [ ] Crash beim Start wenn App lange inaktiv war (Zugriff auf Speicher)
- [ ] Safe area funktioniert manchmal manchmal nicht (glaube wenn App im Hintergrund war)
- [ ] Xcode warnt vor Memory leaks (verschiedene Stellen)

## Legalese

- [ ] Add a 'donation' page that complies with Apple policies
- [ ] Get permission to read SSID name, get notifications on changes in Wi-Fi status

## Not yet implemented

- [ ] Import and Export
- [ ] Update manual to mention iOS along with Android
- [ ] Offline manual

# Linux

- [ ] Add flite voice to flatpak distribution
