Welcome to the zipManager-ANE wiki! Please read the FAQ below and if your question is not found here, please ask it on the [issues](https://github.com/myflashlab/zipManager-ANE/issues) page

**Q** - i have unzip file to File.applicationStorageDirectory with zip-manager … but i cant access unzipped file in air.

**A** - applicationStorageDirectory on Android is accessible from the app itself only but desktopDirectory or documentsDirectory are actually on sdcard. in the current version, you should unzip and zip on sdcard only

***
**Q** -  I got the error:
```
ArgumentError: Error #3500: The extension context does not have a method with the name command.
at flash.external::ExtensionContext/_call()
at flash.external::ExtensionContext/call()
at com.doitflash.air.extensions.zip.android::Android/unzip()[F:\project\as\com\doitflash\air\extensions\zip\android\Android.as:104]
at com.doitflash.air.extensions.zip::ZipManager/unzip()[F:\project\as\com\doitflash\air\extensions\zip\ZipManager.as:62]
```

**A** - This error message shows that the extension is not correctly implemented into your project.

***
**Q** - I'm using Download Manager ANE and ZipManager ANE at same time. No problem with Android but with iOS devices, I can’t build app. An error saying:
```
duplicate symbol _OBJC_CLASS_$_Conversions in :
libcom.doitflash.airextensions.zipManager.a …
libcom.doitflash.airextensions.downloadManager.a
```

**A** - that happens in iOS side and there is a command line called “hideAneLibSymbols” which you must set to “yes” in order to fix this issue. adobe has a complete description about this coomand. read here: http://help.adobe.com/en_US/air/build/WS901d38e593cd1bac1e63e3d128cdca935b-8000.html