# General

## Known issues

- [ ] Generate the sprite sheet automatically
- [ ] Remove crazy large GIT LTS files from GitHub.
- [ ] Sync privacy statement in enrouteText with C++ source, ditto for "donations," "authors," and other statements
- [ ] The Wiki page "Compilation" is outdated
- [ ] The onboarding dialog does not have a proper title
- [X] Gray bar at the top of the screen on the desktop when no route is set
- [ ] Page "Maps and Data": The headline "Manually Installed" is not properly translated.
- [X] Option "Disable hill-shading" should be removed from the next app version.
- [ ] Investigate why SafeSky traffic is shown without five-minute-bar
- [ ] Connection to AT1 breaks once in a while, though I see no problems with other devices. We might need to experiment with higher timeout values.

## Manual

- [X] The manual refers to the wrong app version
- [X] Explain support for SafeSky
- [ ] Add picture with SafeSky/Enroute side-by-side
- [ ] Update manual: NOTAMs
- [ ] Update manual: map icons

## Propaganda

- [ ] Prepare press notices for the iOS version
- [X] Request help with promotional graphics and explainer videos
- [ ] Update description in Google Play: maps are updated daily

## Legalese

- [ ] Contact government privacy authorities for comment, as suggested by Heinz Blochinger. **Status:** Blöchinger is organizing this; authority has been contacted.
- [ ] Provide translations of the privacy statement

# New Features

- [X] Include the code of Blochinger for OpenAir support. **Status:** The feature is ready to roll out.
- [ ] Allow for georeferenced approach maps
- [ ] Indicator that maps are being loaded
- [ ] METAR/TAF rewrite
- [ ] Exit app on double 'back.'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] https://www.qt.io/blog/deploying-to-linux-with-cmake
- [ ] Add Paypal donation page. **Status:** implemented in feature branch, web site and manual pending
- [ ] Upgrade to Qt6.5+
- [X] Explain support for SafeSky in GUI
- [ ] list traffic on the info page

# iOS

## Known issues

- [ ] Crash beim Start wenn App lange inaktiv war (Zugriff auf Speicher)
- [ ] Safe area funktioniert manchmal manchmal nicht (glaube wenn App im Hintergrund war)
- [ ] Xcode warnt vor Memory leaks (verschiedene Stellen)
- [X] Strings in PlatformAdaptor_iOS.cpp are not presented to the translators
- [X] iOS needs to associate OpenAir files with Enroute

## Legalese

- [ ] Add a 'donation' page that complies with Apple policies
- [ ] Get permission to read SSID name, get notifications on changes in Wi-Fi status

## Not yet implemented

- [ ] Import and Export
- [ ] Update manual to mention iOS along with Android
- [ ] Offline manual

# Linux

- [ ] Add flite voice to flatpak distribution
