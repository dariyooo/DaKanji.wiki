# Environment setup

This app was developed using dart, the flutter framework and Tensorflow (lite). 
Flutter needs to be installed. For this please follow the [guide on the official website.](https://flutter.dev/docs/get-started/install)

**Note: There are some utility scripts that require a python installation.**

Now the repository of DaKanji needs to be cloned:

```bash
git clone https://github.com/CaptainDario/DaKanji-Application
```

Then all necessary packages need to be installed:

```bash
flutter pub get
```

Now some additional files are necessary:
1. Copy the dictionary files from the release section of [DaKanji dictionary](https://github.com/CaptainDario/DaKanji-Dictionary) `assets/dict`
2. Copy the kagome binaries from [the release section of [kagome dart](https://github.com/CaptainDario/kagome_dart) to `blobs`
3. Copy the TF Lite binaries from the release section of [TFLite binaries](https://github.com/CaptainDario/TFlite-Binaries) to `blobs`

Note: the tf lite models are not included in the repo and are not available, all ml features are replaced with mock models.

# Updating icons

**iOS / Android**

For updating the icons the [flutter_launcher_icons package](https://pub.dev/packages/flutter_launcher_icons/versions/0.8.1) was used.
To update all icons, replace `media/icon.png` and run:

```bash
flutter pub run flutter_launcher_icons:main
```

**Windows**

`windows/runner/resources/app_icon.ico`

png → ico: [https://convertico.com/](https://convertico.com/)

**MacOS**

`macos/Runner/Assets.xcassets/AppIcon.appiconset`

**Linux**

*note: only snap support*

uses the default image from the assets

`assets/images/dakanji/icon.png`

# Deep Linking

**IMPORTANT: This is currently only available on Android and iOS**

Other applications can link to DaKanji via deep linking.
The base link is defined as `dakanji://dakanji`.
Adding a dictionary to the link will result in predictions opening in this dictionary.
Example:

> Setting the link to dakanji://dakanji/jisho will open DaKanji.
All look ups made, will than use [jisho.org](http://jisho.org/).
> 

For web dictionaries which are currently not supported, you can use the `dakanji://dakanji/URL/YOUR_URL_HERE` link.
Just replace `YOUR_URL_HERE` with the search url of your dictionary and put `%X%` as a placeholder for the character to search.
Example:

> If you want to link to [japandict.com](http://japandict.com/) with the search url: [https://www.japandict.com/%X%](https://www.japandict.com/%25X%25)
Setting the link to dakanji://dakanji/URL/[https://www/japandict.com/%X%](https://www/japandict.com/%25X%25) is all one needs to do.
> 

A table with all supported deep links can be found [here](https://htmlpreview.github.io/?https://github.com/CaptainDario/DaKanji-Mobile/blob/main/docs/deeplink_examples.html).
You can try them out directly in your browser.

### Android

Currently supported links are:

- `dakanji://dakanji/jisho` (web)
- `dakanji://dakanji/wadoku` (web)
- `dakanji://dakanji/weblio` (web)
- `dakanji://dakanji/URL/YOUR_URL_HERE`
- `dakanji://dakanji/akebi` (app)
- `dakanji://dakanji/takoboto` (app)
- `dakanji://dakanji/aedict` (app)