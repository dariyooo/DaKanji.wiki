# Environment setup

This app was developed using dart, the flutter framework and Tensorflow (lite). 
Flutter needs to be installed. For this please follow the [guide on the official website.](https://flutter.dev/docs/get-started/install)

Now the repository of DaKanji needs to be cloned:

```bash
git clone https://github.com/CaptainDario/DaKanji-Application
```

Than all necessary packages need to be installed:

```bash
flutter pub get
```

# Features

## Platform dependent features

This is a (hopefully) complete table of features which need platform 
dependent implementations and if they are currently implemented.
<html>
<body>
<!--StartFragment-->

  |   |   |   |   |  
-- | -- | -- | -- | -- | --
rate app in store | ✅ | ✅ | ❌ | ❌ | ❌
deep linking | ✅ | ✅ | ❌ | ❌ | ❌
app dictionaries | ✅ | ✅ | ❌ | ❌ | ❌
OS browser for dict | ✅ | ✅ | ✅ | ✅ | ✅
WebView | ✅ | ✅ | 🛑 | 🛑 | 🛑
Single Kanji CNN | ✅ | ✅ | ✅ | ✅ | ✅
use system theme | ✅ | ✅ | ❌ | ❌ | 🛑


<!--EndFragment-->
</body>
</html>
*Legend:* **✅** - done | **🛑** - waiting for plugin / flutter | **❌** - not started

## Updating icons

**iOS / Android**

For updating the icons the [flutter_launcher_icons package](https://pub.dev/packages/flutter_launcher_icons/versions/0.8.1) was used.
To update all icons, replace `media/icon.png` and run:

```bash
flutter pub run flutter_launcher_icons:main
```

**Windows**

windows/runner/resources/app_icon.ico

png → ico: [https://convertico.com/](https://convertico.com/)

**MacOS**

macos/Runner/Assets.xcassets/AppIcon.appiconset

**Linux**

*note: only snap support*

add to