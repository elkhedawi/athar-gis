# أثر GIS | Athar GIS

*كل نقطة علم، وكل خريطة أثر* - an offline-first surveying and GIS app for Android (Flutter). Arabic-first (RTL) with English.

## Features
- Coordinate converter: DD / DMS / DDM / UTM / WGS 84 and Egyptian CRS (Egypt 1907 Red Belt, Purple Belt, Extended Purple Belt) with a datum accuracy warning (7-parameter transform, about 1.2 m).
- Calculators: distance, azimuth/bearing, direct problem, area and perimeter (ellipsoidal and planar), traverse (Bowditch / transit, angular and linear misclosure, no adjusted coordinates when the check fails), unit converter.
- Map (OpenStreetMap): draw points, lines and polygons, measure distance and area, select / edit / delete, GPS location, import and export.
- Field survey: GPS capture with accuracy shown (never presented as survey-grade), photos, search, sort, export.
- Projects stored in local SQLite (with migrations): duplicate, auto-save, restore after restart.
- Import: CSV, GeoJSON, KML, GPX, GeoPackage. Export: CSV, GeoJSON, KML, GPX, PDF report, `.athar` backup.
- Academy: 12 bilingual lessons with quizzes and progress, plus a library of references.
- No login, no ads, no analytics. See [PRIVACY.md](PRIVACY.md).

## Offline maps and OSM tile policy
Tiles you view are cached on the device. You can save the visible area on demand (maximum 100 tiles per action) and switch to cache-only mode. The app sends a descriptive User-Agent and shows the OpenStreetMap attribution. Bulk downloading from tile.openstreetmap.org is not done; for large offline areas use your own tile source.

## Build
Requirements: Flutter 3.x, JDK 17, Android SDK 36 (+ CMake from the SDK manager).
```
flutter pub get
flutter analyze
flutter test
flutter build apk --release --target-platform android-arm64
```
On a low-memory machine (2 GB) run `flutter assemble` for the Dart stage first and then `./gradlew assembleRelease -x compileFlutterBuildRelease -x lintVitalAnalyzeRelease -x lintVitalReportRelease -x lintVitalRelease -Ptarget-platform=android-arm64`.

## Signing and release
Create a keystore (keep it safe, you need the same one for every update):
```
keytool -genkeypair -v -keystore athar-gis-release.jks -storetype PKCS12 -alias athar_gis -keyalg RSA -keysize 2048 -validity 10000
```
Create `android/key.properties` (never commit it):
```
storeFile=/absolute/path/athar-gis-release.jks
storePassword=...
keyAlias=athar_gis
keyPassword=...
```
Build the release APK, then upload `app-release.apk` to a GitHub Release (Releases > Draft a new release > attach the APK). Without `key.properties` the build falls back to the debug key, which is not for distribution.

## Install
Download the APK from the Releases page, allow installation from this source, open the file. Requires Android 7.0 (API 24) or later.

## Limits
- Phone GPS is an estimate and is not survey-grade.
- Egyptian datum conversion is approximate (about 1.2 m); it does not use an official datum grid.
- Results are for education and preliminary planning.

## Tests
`test/core_test.dart` covers angle parsing, UTM (round trip and known values), CRS transforms, Vincenty (published Flinders Peak to Buninyong reference), areas and traverse. `test/widget_test.dart` covers basic UI. Device/emulator integration tests were not run in the build environment.
