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

###三、查看 Activity 任务栈

```
adb shell dumpsys activity activities
```

结果：

```
ACTIVITY MANAGER ACTIVITIES (dumpsys activity activities)
Display #0 (activities from top to bottom):
  Stack #1:
    Task id #1666
    * TaskRecord{e19ccbb #1666 A=xx.dd U=0 sz=1}
      userId=0 effectiveUid=u0a273 mCallingUid=u0a273 mCallingPackage=rango.tool.androidtool
      affinity=xx.dd
      intent={flg=0x10000000 cmp=rango.tool.androidtool/.launchmodel.LaunchMode3Activity}
      realActivity=rango.tool.androidtool/.launchmodel.LaunchMode3Activity
      autoRemoveRecents=false isPersistable=true numFullscreen=1 taskType=0 mTaskToReturnTo=0
      rootWasReset=false mNeverRelinquishIdentity=true mReuseTask=false mLockTaskAuth=LOCK_TASK_AUTH_PINNABLE
      Activities=[ActivityRecord{774da8e u0 rango.tool.androidtool/.launchmodel.LaunchMode3Activity t1666}]
      askedCompatMode=false inRecents=true isAvailable=true
      lastThumbnail=null lastThumbnailFile=/data/system/recent_images/1666_task_thumbnail.png
      stackId=1
      hasBeenVisible=true mResizeable=false firstActiveTime=1588148089125 lastActiveTime=1588148089125 (inactive for 1s)
      * Hist #0: ActivityRecord{774da8e u0 rango.tool.androidtool/.launchmodel.LaunchMode3Activity t1666}
          packageName=rango.tool.androidtool processName=rango.tool.androidtool
          launchedFromUid=10273 launchedFromPackage=rango.tool.androidtool userId=0
          app=ProcessRecord{ff55d8 31754:rango.tool.androidtool/u0a273}
          Intent { flg=0x10000000 cmp=rango.tool.androidtool/.launchmodel.LaunchMode3Activity }
          frontOfTask=true task=TaskRecord{e19ccbb #1666 A=xx.dd U=0 sz=1}
          taskAffinity=xx.dd
          realActivity=rango.tool.androidtool/.launchmodel.LaunchMode3Activity
          baseDir=/data/app/rango.tool.androidtool-2/base.apk
          dataDir=/data/user/0/rango.tool.androidtool
          stateNotNeeded=false componentSpecified=true mActivityType=0
.......

  mFocusedActivity: ActivityRecord{774da8e u0 rango.tool.androidtool/.launchmodel.LaunchMode3Activity t1666}
  mFocusedStack=ActivityStack{dbf50b2 stackId=1, 7 tasks} mLastFocusedStack=ActivityStack{dbf50b2 stackId=1, 7 tasks}

```

输出结果中有四个关键字：

1. `Stack`: 表示 `ActivityStack` 类，可以忽略；
2. `Task`: 就是所谓的任务栈；
3. `Hist #0`: 代表就是栈内的 `Activity`；
4. `mFocusedActivity`: 就是当前 `Activity`。

如图：

![](images/任务栈.png)

###四、获取手机上应用的安装包（apk）

命令如下：

```
adb shell pm path packageName // 找到packageName对应apk的路径
adb pull apk路径  // 把apk复制到电脑上
```

举例：

```
➜  adb shell pm path rango.tool.androidtool
package:/data/app/rango.tool.androidtool-Q-i5f5pagF7GvNovval75Q==/base.apk
➜  adb pull /data/app/rango.tool.androidtool-Q-i5f5pagF7GvNovval75Q==/base.apk
/data/app/rango.tool.androidtool-Q-i5f5pagF7GvNovval75Q==/...le pulled, 0 skipped. 19.9 MB/s (17911982 bytes in 0.860s)
```














