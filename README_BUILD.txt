# Chiikawa Macaron — Android icon pack project

Generated from the supplied chiikawa-macaron-v1.0.zip.

## Included
- 120 original 512x512 transparent PNG icons in app/src/main/res/drawable-nodpi/
- appfilter.xml and drawable.xml in both res/xml and assets
- Android launcher activity and ADW/Nova icon-pack intent declarations
- mappings imported from the supplied CSV only

## Build APK
1. Open this folder in Android Studio (Giraffe or newer).
2. Allow Gradle sync and install Android SDK Platform 35 if prompted.
3. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK will be at app/build/outputs/apk/debug/app-debug.apk.

## OnePlus / OxygenOS 16 compatibility notes
This is a standards-based icon-pack APK project. The original source pack README explicitly lists Samsung as primary and OPPO support; it does not certify OnePlus. OxygenOS support for third-party icon packages varies by launcher/build. If the installed APK does not appear in the stock icon picker, it may require a OnePlus-specific conversion workflow such as Alembicons; this project does not claim verified device-side compatibility.

## Mapping limitations
The source CSV maps several system icons to Samsung package/component names. Those mappings will not automatically theme OnePlus system apps. App mappings for other apps are carried over from the supplied manifest. No guessed OnePlus package names have been inserted.

Package: com.chiikawa.macaron
