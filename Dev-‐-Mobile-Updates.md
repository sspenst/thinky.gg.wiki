Here is a reference PR: https://github.com/sspenst/pathology/pull/1014

- Make changes to `App.tsx`
- Increment version and build numbers `app.json` (`version`, `buildNumber`, `versionCode`)
- Run `npx expo prebuild` to propagate these changes (https://docs.expo.dev/more/expo-cli/)
- `npx expo run:ios` to test changes locally
  - If there are issues building, try removing `build/*` and `Pods/*` from `/ios`, and run `pod install` in `/ios`
- If all is working, create builds with EAS (https://docs.expo.dev/build/setup/)
  - NOTE: comment out `google-services.json` and `GoogleService-Info.plist` from `.gitignore` as these files are required during the build
  - For Android, download the `.aab` file and submit manually on the Google Play Console
  - For iOS, submit with `eas submit -p ios`
    - Verify with TestFlight and submit

