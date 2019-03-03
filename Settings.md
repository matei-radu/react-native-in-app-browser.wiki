## Behavior
* All properties are optional.
* Settings can be applied with either [`InAppBrowser.open(url [, settings])`](https://github.com/matt-block/react-native-in-app-browser/wiki/InAppBrowser#inappbrowseropenurl--settings) or [`InAppBrowser.configure(settings)`](https://github.com/matt-block/react-native-in-app-browser/wiki/InAppBrowser#inappbrowserconfiguresettings).
## `Settings` object
```javascript
{
  android: {
    //...,
  },
  ios: {
    //...,
  }
}
```
## Reference
### `android` [[SettingsAndroid](https://github.com/matt-block/react-native-in-app-browser/wiki/Android-Settings)]
#### Default: `undefined`
Android specific settings.

### `ios` [[SettingsIOS](https://github.com/matt-block/react-native-in-app-browser/wiki/iOS-Settings)]
#### Default: `undefined`
iOS specific settings.
