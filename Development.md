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

# Development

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