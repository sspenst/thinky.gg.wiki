Here is a reference PR: https://github.com/sspenst/pathology/pull/1014

- Make changes to `App.tsx`
- Increment version and build numbers `app.json` (`version`, `buildNumber`, `versionCode`)
- Run `npx expo prebuild` to propagate these changes (https://docs.expo.dev/more/expo-cli/)
  - `/android` and `/ios` folders can be deleted and recreated from scratch with this command
  - This may be necessary to reset your local dev environment or if there are major changes to app.json (eg title change)
  - If necessary, follow the steps here to setup Notifee: https://notifee.app/react-native/docs/ios/remote-notification-support
- `npx expo run:ios` to test iOS changes locally
  - If there are issues building, try removing `build/*` and `Pods/*` from `/ios`, and run `pod install` in `/ios`
- `npx expo run:android` to test Android changes locally
  - Make sure `java -version` matches Gradle build version
    - Check `gradle-wrapper.properties` for Gradle version and find the applicable Java version
    - Then set the correct version with `` export JAVA_HOME=`/usr/libexec/java_home -v 18.0` ``
- If all is working, create builds with EAS (https://docs.expo.dev/build/setup/)
  - NOTE: comment out `google-services.json` and `GoogleService-Info.plist` from `.gitignore` as these files are required during the build
  - For Android, download the `.aab` file and submit manually on the Google Play Console
  - For iOS, submit with `eas submit -p ios`
    - Verify with TestFlight and submit

