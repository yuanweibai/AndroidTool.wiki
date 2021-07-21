##APP启动过程分析
此过程主要包括： `Application`、`ContentProvider`、`Activity` 如何创建？及其创建顺序，以及`onCreate()`的调用顺序。

[App首次启动流程图](images/app_start_progress.jpg)

[Application、ContentProvider、Activity的启动流程](images/Application-ContentProvider-Activity-start-progress.jpg)

**详细流程如上图**

####0. 重要的对象
1. `ActivityManagerService`: 
2. `ActivityThread`: 所有应用的入口
3. `ActivityThread#ApplicationThread.java`: 继承自`IApplicationThread.Stub`，通过`Handler`发送消息，主要用于`ActivityManagerService`向`ActivityThread`通信；
4. `ActivityThread#H.java`: 继承自`Handler`，通过调用`ActivityThread`的方法来处理消息，如`ApplicationThread`对象发送过来的消息；
5. `ActivityStarter.java`:
6. `ActivityStackSupervisor.java`:
7. `ActivityStack.java`:


####1. Lauancher#onClick() --> ActivityStarter#startActivityUnchecked()

此过程会把一些重要信息传递给`ActivityManagerService`，如：`Intent`、用于向`ActivityThread`通信的`ApplicationThread`对象等。

把目标`Activity`的信息对象压入栈顶，保存起来；

####2. ActivityStackSupervisor#resumeFocusedStackTopActivityLocked() --> ActivityThread#handlePauseActivity() --> ActivityStack#completePauseLocked()

`pause` 当前`Activity`；

如果是手机开机，当前`Activity`还不存在，则不需要`pause`，直接启动第一个`Activity`。

####3. ActivityStackSupervisor#resumeFocusedStackTopActivityLocked() --> ActivityThread#main()

判断目标`Activity`的进程是否存在，存在则直接启动目标`Activity`；否则创建进程`Process#start()`。

创建完进程，会走`ActivityThread#main()`程序入口。

####4. ActivityThread#main() --> Activity#onCreate()

首先会调用`Looper#prepareMainLooper()`准备消息队列；

创建`Application`并调用其`attachBaseContext(Context context)`方法，我们可以通过重写此方法来获取`Context`对象，然后再创建所有的`ContentProvider`，并调用其`onCreate()`方法，最后再调用`Application#onCreate()`方法，最后在启动`Activity`，并调用其`onCreate()`方法。


### App 启动页创建流程

[StartingWindow流程分析](https://www.jianshu.com/p/9740ab570df7)

启动页叫 `starting window`

![](images/starting_window.png)

![](images/starting_window_2.png)

![](images/starting_window_3.png)

**启动页的加载时机：**以点击桌面上的应用图标为例

在桌面 `activity` 的 `onPause()` 方法之前就会由系统加载好启动页，这样我们就会先看到启动页，而不会黑屏了。

也就是说在被点击应用的进程创建前，该启动页就加载好了。

**启动页的销毁时机：**

当被点击应用的 `Activity` 组件启动完成之后，在显示第一个 `Activity` 的窗口时，该启动页就会被销毁；且先销毁启动页，在显示第一个 `Activity` 的窗口。

#### 启动页相关设置方法

**自定义 `starting window`:**

```
<style name="LaunchTheme" parent="TransparentBgTheme">
    <item name="android:windowBackground">@drawable/splash</item>
</style>
```

`splash.xml` 如下：

```
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android"
    android:opacity="opaque">
    <!-- The background color, preferably the same as your normal theme -->
    <!-- Your product logo - 144dp color version of your app icon -->
    <item>
        <bitmap android:src="@drawable/splash_bg" />
    </item>
    <item>
        <bitmap
            android:gravity="center"
            android:src="@drawable/img_launch" />
    </item>

</layer-list>
```

**禁止使用 `starting window`：**

```
<style name="LaunchTheme" parent="TransparentBgTheme">
    <item name="android:windowDisablePreview">true</item>
</style>
```

**使用透明的 `starting window`：**

```
<style name="LaunchTheme" parent="TransparentBgTheme">
    <item name="android:windowIsTranslucent">true</item>
</style>
```