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
