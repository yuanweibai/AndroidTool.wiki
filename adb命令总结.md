##超好用的 adb 命令

###一. 应用的安装与卸载

```
adb install apk
adb install -t apk
adb install -r apk

adb uninstall 包名
```

###二. 查看log

```
//查看所有log
adb logcat 
```

####1. 查看启动时长

**第一种方法：**

```
adb logcat | grep ActivityManager
```
查看如下 `log`：

```
// 782ms 就是启动时长
 ActivityManager: Displayed com.sec.android.gallery3d/.app.GalleryOpaqueActivity: +782ms
```

**第二种方法：**

```
// W 一定要大写
adb shell am start -W 包名/activity路径
```
结果如下：

```
adb shell am start -W com.emoticon.screen.home.launcher/com.honeycomb.launcher.desktop.LauncherEntryActivity
Starting: Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=com.emoticon.screen.home.launcher/com.honeycomb.launcher.desktop.LauncherEntryActivity launchParam=MultiScreenLaunchParams { mDisplayId=0 mFlags=0 } }
Status: ok
Activity: com.emoticon.screen.home.launcher/com.honeycomb.launcher.desktop.LauncherExtension
ThisTime: 2760
TotalTime: 2760
WaitTime: 5361
Complete
```

只需要关注`TotalTime`就行了。
