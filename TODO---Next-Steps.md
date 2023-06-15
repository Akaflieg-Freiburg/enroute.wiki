# General

## Known issues

- [ ] Generate the sprite sheet automatically
- [ ] Update manual: onboarding, NOTAMs, map icons
- [ ] Remove crazy large GIT LTS files from GitHub.
- [ ] Sync privacy statement in enrouteText with C++ source, ditto for other statements
- [ ] Wiki/Compilation is outdated

## Legalese

- [ ] Update privacy statement as suggested by Heinz Blochinger
- [ ] Contact government privacy authorities for comment, as suggested by Heinz Blochinger
- [ ] Update license as suggested by Simon

## Bug Fixing

- [ ] Fix problems with the upload of auto-generated screenshots for google play
- [ ] Auto-generation of screenshots conflicts with the onboarding dialog
- [ ] Auto-generation of screenshots crashes

# New Features

- [ ] Include the code of Blochinger
- [ ] Allow for georeferences approach maps
- [ ] Indicator that maps are being loaded
- [ ] METAR/TAF rewrite
- [ ] Exit app on double 'back'
- [ ] https://www.qt.io/blog/qt-for-android-storage-updates
- [ ] https://www.qt.io/blog/deploying-to-linux-with-cmake


# iOS

## Known issues:

- [X] Keyboard überdeckt UI (überall)
- [X] Manche map tiles sind manchmal leer
- [X] Beim Laden von Flugzeug aus Lib wird name nicht übernommen
- [ ] Crash beim Start wenn App lange inaktiv war (Zugriff auf Speicher)
- [X] Map zeigt manche Linien nicht an
- [ ] Safe area funktioniert manchmal manchmal nicht (glaube wenn App im Hintergrund war)
- [X] Höhe AMSL stimmt nicht
- [ ] Xcode warnt vor Memory leaks (verschiedene Stellen)
- [X] TextField: clear button does not work / Kebekus: removed clear buttons iOS; needs to be checked
- [X] ComboBoxes do not work when activated while the virtual keyboard is visible / Kebekus: removed ComboBoxes for iOS; needs to be checked

## Legalese

- [ ] Add a 'donation' page that complies with Apple policies
- [ ] Get permission to read SSID name, get notifications on changes in Wi-Fi status

## Not yet implemented

- [X] Notifications (-> need to implement ourselves, Kebekus will look at that)
- [ ] Import and Export
- [X] Kennwörter (SSID) -> sieht schwierig aus unter iOS. Viele Changes in den letzen iOS-Versionen, von Apple nicht gern gesehen. Will not implement.
- [X] Automatische Verbindung mit Verkehrsdatenempfänger
- [ ] Update manual to mention iOS along with Android
- [ ] Offline manual
