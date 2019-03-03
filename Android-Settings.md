## Behavior
* All properties are optional.
* If a property is set incorrectly the configuration process will not fail and its default value will be used instead.
* [Chrome Custom Tabs](https://developer.chrome.com/multidevice/android/customtabs) is not Chrome specific and other browsers, like [Firefox](https://www.mozilla.org/en-US/firefox/android/57.0/releasenotes/#developer) and [Samsung Internet](https://medium.com/samsung-internet-dev/custom-tabs-for-samsung-internet-8563e4754b22), support it. However, implementation across different browsers may vary and so could the results of applying these settings.
## `SettingsAndroid` object
```javascript
{
  toolbarColor: "#AA0000",
  showTitle: true,
  addDefaultShareMenu: true,
  closeButtonIcon: myIcon // const myIcon = require('./image.jpg');
}
```
## Reference
### `toolbarColor` [string]
#### Default: `undefined`
The color to tint the background of the toolbar. Provided color can be in any [TinyColor](https://github.com/bgrins/TinyColor) supported format.

### `showTitle` [boolean]
#### Default: `false`
Flag to toggle if the page title should be shown in the custom tab.


### `addDefaultShareMenu` [boolean]
#### Default: `false`
Flag to toggle the default share menu.

### `closeButtonIcon` [number]
#### Default: `undefined`
Custom close button icon. The Icon image file should be imported with something like `require('./image.jpg')`.

Provided icon must be a `.png`, `.jpg`, or `.gif` file.
