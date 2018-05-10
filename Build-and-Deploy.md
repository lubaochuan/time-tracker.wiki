# Build
source: https://docs.expo.io/versions/latest/distribution/building-standalone-apps

Configure app.json with
* name
* icon.png
* splash.png
* SDK version
* ios or Android version

```
exp login
npm install -g exp
exp start
exp build:ios
exp build:android
```

# Test on iPhone simulator
```
exp build:ios -t simulator
xcrun simctl install booted Time_Tracker.app/
xcrun simctl launch booted Time_Tracker.app/
```
## take and save screenshots
https://stackoverflow.com/questions/7092613/take-screenshots-in-the-ios-simulator

# Apple Deploy
https://developer.apple.com/support/itunes-connect/

sign in to iTunes connect https://itunesconnect.apple.com/login with your developer Apple ID.

https://developer.apple.com/account/

# Update
https://docs.expo.io/versions/v18.0.0/guides/building-standalone-apps.html#7-update-your-app

When updating the app, one must "publish" before "build" https://forums.expo.io/t/android-version-code-not-updating/6546

apk versionCode https://docs.expo.io/versions/latest/guides/configuration.html#versionCode

## Advertising Identifier (IDFA)
https://forums.expo.io/t/how-to-build-for-ios-apple-store-account/3233/6

You’ll want to check the following three boxes:

* “Attribute this app installation to a previously served advertisement”
* “Attribute an action taken within this app to a previously served advertisement”
* “I, YOUR_NAME, confirm that this app, and any third party…”
Note, you should not check the box labeled “Serve advertisements within the app” unless you are actually going to display ads.

# Android Deploy
https://developer.android.com/distribute/console/

# Google map
https://medium.com/nycdev/create-a-react-native-app-with-google-map-using-expo-io-68041252023d
https://developers.google.com/maps/documentation/android-sdk/signup


# Icons
Create customizable icons https://icons8.com/

Generate different size icons
http://appiconmaker.co/