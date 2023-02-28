# Prerequisites
First, make sure you read the prerequisites and introduction to [Expo EAS](https://docs.expo.dev/build/setup/#prerequisites). For example, you must have EAS CLI installed on your computer.

# Creating an installable APK
This is useful for generating a file that can be installed on local devices and emulators to test with.
```bash
expo login && eas build -p android --profile preview
```

# Creating a production build for the Play store
```bash
eas build --platform android
```
