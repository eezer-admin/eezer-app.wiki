The app is built using the [Expo framework](https://expo.dev/) which wraps [React Native](https://reactnative.dev/). It helps us build a cross platform app using only one programming language (TypeScript).

The app heavily relies on [Context – React](https://reactjs.org/docs/context.html) to make data available globally in the app. It also utilizes [AsyncStorage - Expo Documentation](https://docs.expo.dev/versions/latest/sdk/async-storage/) to persist data between app uses.

## Navigation
Navigation is done using [React Navigation 6](https://reactnavigation.org/) with a [Drawer Navigator](https://reactnavigation.org/docs/drawer-based-navigation). 

## Authentication
The authenticated user is stored in the local AsyncStorage in order to be persisted when the app is shut down, without having to make a new network request to the backend.
When the app loads, the local storage is checked to see if the user exists. If so, it is assigned to the AuthContext which makes it available all throughout the app.
If not, the login screen is loaded and the user has to sign in. When they do, a network request is sent to the backend (using the `clients/EezerClient` class) and an access token is returned. If successful, we also make a network request to get the full profile details. Once that is done, the user is persisted in the local storage and assigned to the AuthContext.

To retrieve the authenticated user, check login state, or log out, the AuthContext should always be used. Under the hood the AuthService is used by the AuthContext, but that should never be called from the app components.

## Localization
Localization (translating strings) in the app is done using the [i18n-js](https://github.com/fnando/i18n-js) package. When the app is loaded we load the translations (found in `localization/Translations.ts`) and configure the package. 

The device locale is determined on app load and assigned to LanguageContext to make it available all throughout the app.

We also have a small wrapper method for translating strings, `__([string goes here])`. This method will attempt to find the translation or fall back to the input string.

## Error reporting
We have error reporting set up using Bugsnag. This means app crashes and errors will automatically be tracked including a stack trace and context details. This is currently set up using Mattias' custom account, in the long run that should probably be changed to Eezer.