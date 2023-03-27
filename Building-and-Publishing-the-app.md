# Prerequisites
First, make sure you read the prerequisites and introduction to [Expo EAS](https://docs.expo.dev/build/setup/#prerequisites). For example, you must have EAS CLI installed on your computer.

# Creating an installable APK
This is useful for generating a file that can be installed on local devices and emulators to test with.
```bash
eas login && eas build -p android --profile preview
```

# Creating a production build for the Play store
```bash
eas login && eas build --platform android
```
The Android credentials are uploaded and configured in the [Expo dashboard](https://expo.dev/accounts/eezer/projects/eezer/credentials). These will automatically be used when running the command above.
Note that for production builds that will be used to upload to the Play store, `.aab` is recommended (the default format when running `eas build`).