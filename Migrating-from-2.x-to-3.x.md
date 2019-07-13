`v3.0.0` does not introduce any API breaking changes over `v2.0.0`, however, React Native `0.60` does bring some:

- [AndroidX Support](https://facebook.github.io/react-native/blog/2019/07/03/version-60#androidx-support)
- [CocoaPods by default](https://facebook.github.io/react-native/blog/2019/07/03/version-60#cocoapods-by-default)
- [Native Modules Autolinking](https://facebook.github.io/react-native/blog/2019/07/03/version-60#native-modules-are-now-autolinked)

So, in order to support this and later versions of React Native, some under the hood modifications have been made that break compatibility with older versions.

### How to migrate
First, if you are **not** using RN `0.60` or later versions, you cannot use v3 of this module. Please refer to the [compatibility table](https://github.com/matei-radu/react-native-in-app-browser#compatibility) and select the appropriate version.

If you have been using this module in a React Native project that upgraded to RN `0.60`, please refer to the official documentation on [autolinking](https://github.com/react-native-community/cli/blob/master/docs/autolinking.md) and the [Upgrade Helper](https://react-native-community.github.io/upgrade-helper/).


**TL;DR**

First unlink the module:

```sh
react-native unlink @matt-block/react-native-in-app-browser
```

Then, for iOS only, make CocoaPods install the module as a dependency:

```sh
cd ios && pod install && cd ..
```

These steps should be sufficient.
