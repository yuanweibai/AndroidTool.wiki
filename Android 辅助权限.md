## Android 辅助权限
 
辅助权限指的是 `Accessibility` 权限，有了此权限可以做如下事情：

1. 模拟用户点击；
2. 监听用户点击；
3. 获取某个 `View` 控件的区域。


###一、Accessibility 权限的使用

####1.1 继承 AccessibilityService

`AccessibilityService` 是 `sdk` 提供的，用于监听用户的所有事件。

```
public class ToolAccessibilityService extends AccessibilityService {
    private static final String TAG = "ToolAccessibility";
    @Override
    public void onCreate() {
        super.onCreate();
        Log.e(TAG, "onCreate()");
    }
    @Override
    protected void onServiceConnected() {
        super.onServiceConnected();
        Log.e(TAG, "onServiceConnected");
    }
    @Override
    public boolean onUnbind(Intent intent) {
        Log.e(TAG, "onUnbind()");
        return super.onUnbind(intent);
    }
    @Override
    public void onDestroy() {
        super.onDestroy();
        Log.e(TAG, "onDestroy()");
    }
    @Override
    public void onAccessibilityEvent(AccessibilityEvent event) {
        Log.e(TAG, "onAccessibilityEvent: packageName = " + event.getPackageName());
        AccessibilityNodeInfo eventNodeInfo = event.getSource();
        if (event.getEventType() == AccessibilityEvent.TYPE_VIEW_CLICKED) {
            Log.e(TAG, "click: text = " + eventNodeInfo.getText());
        }
        String packageName = String.valueOf(event.getPackageName());
        if (packageName.equals("com.xiaomi.market")) {
            AccessibilityNodeInfo nodeInfo = getRootInActiveWindow();
            List<AccessibilityNodeInfo> nodeInfoList = nodeInfo.findAccessibilityNodeInfosByText("评论");
            for (AccessibilityNodeInfo node : nodeInfoList) {
                if (node != null) {
                    Rect rect = new Rect();
                    node.getBoundsInScreen(rect);
                    Log.e(TAG, "left = " + rect.left + ", top = " + rect.top + ", right = " + rect.right + ", bottom = " + rect.bottom);
                }
            }
        }
    }
    @Override
    public void onInterrupt() {
        Log.e(TAG, "onInterrupt");
    }
}
```

`AccessibilityService` 是通过**绑定**的方式启动的，所以跟 `onStartCommand()` 方法没有关系；`AccessibilityService` 中把 `onBind()` 方法设置成**`final`**了，所以我们不能重写 `onBind()` 方法。

上述方法只有 `onAccessibilityEvent()` 和 `onInterrupt()` 方法是必须实现的（这两个方法是抽象方法），其他的可选。

**其他方法介绍：**

1. `onCreate()`：被创建的时候调用，只调用一次，可以做一些初始化操作；
2. `onServiceConnected()`：绑定成功的时候调用，只调一次，也可以做一些初始化操作；
3. `onUnbind()`：解绑的时候调用，只调用一次，可以做一些销毁资源的操作；
4. `onDestroy()`：`Service` 销毁的时候调用，也可以做一些销毁资源的操作；
5. `onAccessibilityEvent()`：监听用户所有的操作，**【下面详细介绍】**；
6. `onInterrupt()`：当系统想要中断 `AccessibilityService` 的时候，会调用此方法；通常是为了响应用户的操作，如：点击事件等，此方法会多次调用。

**`onAccessibilityEvent(AccessibilityEvent event)` 方法：**

通过 `event.getEventType()` 获得事件类型，如：`AccessibilityEvent.TYPE_VIEW_CLICKED`，代表点击事件。

可以通过 `event.getSource()` 得到一个 `AccessibilityNodeInfo` 对象，此对象中包含了一些相关信息，如：一个点击事件，此 `AccessibilityNodeInfo` 就包含了点击对象的一些信息，点击对象是一个 `TextView`，就可以通过 `AccessibilityNodeInfo#getText()` 获取到点击对象的文案。

通过 `AccessibilityService#getRootInActiveWindow()` 方法可以获取到当前 `window` 的 `AccessibilityNodeInfo` 对象，通过此对象可以做很多事，**【见下文】**。

####1.1.1 AccessibilityEvent

`AccessibilityEvent` 代表了一个事件，此事件包含了很多信息，如事件类型、当前应用的包名等；

**方法解释：**

1. `getPackageName()`：当前处于前台的应用的包名；
2. `getSource()`：返回一个 `AccessibilityNodeInfo` 对象，代表了跟此事件有关的信息，如一个点击事件，`getSource()` 返回的 `AccessibilityNodeInfo` 就包含了**被点击控件**的一些信息：文案等；
3. `getEventType()`：返回此事件的类型，**【常见的 `EventType`】**；
4. `getWindowId()`：获取当前 `window` 的 `Id`。

**常见的 `EventType`：** 位于 `AccessibilityEvent` 中

1. `TYPE_ALL_MASK`：所有类型；
2. `TYPE_VIEW_CLICKED`：点击事件；
3. `TYPE_VIEW_LONG_CLICKED`：长按事件；
4. `TYPE_VIEW_SELECTED`：选中；
5. `TYPE_VIEW_FOCUSED`：获取焦点；
6. `TYPE_VIEW_TEXT_CHANGED`：`EditText` 中的内容改变；
7. `TYPE_WINDOW_STATE_CHANGED`：`Window` 状态变化，如新起一个 `Dialog`；
8. `TYPE_TOUCH_EXPLORATION_GESTURE_START`：`touch` 事件开始；
9. `TYPE_TOUCH_EXPLORATION_GESTURE_END`：`touch` 事件结束；
10. `TYPE_VIEW_SCROLLED`：一个可滚动 `View` 滚动的时候，相当于调用 `View#onScrollChanged()`。

####1.1.2 AccessibilityNodeInfo

`AccessibilityNodeInfo` 代表了一个 `View` 控件，可以获取一些信息。即一个 `View` 控件，就对应一个 `AccessibilityNodeInfo` 对象。

一般我们通过 `AccessibilityService#getRootInActiveWindow()` 方法获取到当前页面 `window` 的 `AccessibilityNodeInfo` 对象，相当于一个页面的**根 `View`**。

**方法解释：**

1. `findAccessibilityNodeInfosByText(String text)`：通过文案去找对应的 `View` 控件，此方法找到的往往不止一个控件，主要看此文案在此页面中出现了几次，所以返回的是一个 `List<AccessibilityNodeInfo>` 对象。
2. `findAccessibilityNodeInfosByViewId(String viewId)`：通过 `ViewId` 去找对应的 `View` 控件；`ViewId` 的写法，如：`com.huawei.systemmanager:id/search_src_text`；
3. `getBoundsInScreen(Rect rect)`：获取到此 `View` 控件相对屏幕的区域，结果保存在 `rect` 对象中；
4. `getChild(int index)`：相当于 `ViewGroup#getChild(int index)`，返回的也是一个 `AccessibilityNodeInfo` 对象；
5. `performAction()`：对此 `View` 执行一下操作，**【常见的 `Action`】**；
6. `getClassName()`：获取当前 `View` 的类名，可以用于判断是否是某些控件，如可滚动的控件，`ScrollView`；
7. `refresh()`：刷新此控件的信息；
8. `getText()`：获取此控件的文案，相当于 `TextView#getText()` 方法；
9. `isVisibleToUser()`：用户是否能看得到；
10. `isClickable()`：是否可点击；
11. `isScrollable()`：是否可滚动。


**常见的 `Action`：** 位于 `AccessibilityNodeInfo` 中；用于 `AccessibilityNodeInfo#performAction()`
 

1. `ACTION_FOCUS`：获取焦点，如：`EditText`；
2. `ACTION_CLEAR_FOCUS`：清除焦点；
3. `ACTION_CLICK`：触发点击事件；
4. `ACTION_LONG_CLICK`：触发长按事件；
5. `ACTION_SCROLL_FORWARD`：向前滚动，用于可滚动的控件，如 `ScrollView`；
6. `ACTION_SCROLL_BACKWARD`：向后滚动；
7. `ACTION_COPY`：文本框的复制；
8. `ACTION_COPY`：文本框的粘贴；
9. `ACTION_CUT`：文本框的剪切。

`AccessibilityNodeInfo` 提供的方法基本上就是 `View` 和 `ViewGroup` 提供的方法。

####1.2 注册此 Service

在 `AndroidManifest.xml` 文件中注册，如下：

```
<service
    android:name=".accessibility.ToolAccessibilityService"
    android:enabled="true"
    android:label="@string/app_name"
    android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
    <intent-filter>
        <action android:name="android.accessibilityservice.AccessibilityService" />
    </intent-filter>
    <meta-data
        android:name="android.accessibilityservice"
        android:resource="@xml/accessibility_service_config" />
</service>
```

`android.permission.BIND_ACCESSIBILITY_SERVICE` 权限只有系统可以声明；此时指定该权限，说明该 `Service` 只能被系统绑定。声明该权限是为了防止其他应用绑定该 `Service`。

`action` 必须是 `android.accessibilityservice.AccessibilityService`。

`meta-data` 中的 `name` 必须是 `android.accessibilityservice`，`resource` 是指定的一个 `xml` 文件，是放在 `res/xml` 文件夹下的，如下：

```
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    <!--监视的动作，就是上述提到的 EevntType-->
    android:accessibilityEventTypes="typeAllMask"
    <!--提供反馈类型，语音震动等等。-->
    android:accessibilityFeedbackType="feedbackGeneric"
     <!--监视的view的状态，注意这里设置flagDefault会到时候部分界面状态改变，不触发onAccessibilityEvent(AccessibilityEvent event)的回调-->
    android:accessibilityFlags="flagDefault|flagRetrieveInteractiveWindows|flagIncludeNotImportantViews|flagReportViewIds|flagRequestTouchExplorationMode"
    <!--是否要能够检索活动窗口的内容，此设置不能在运行时改变-->
    android:canRetrieveWindowContent="true"
    <!--功能描述-->
    android:description="@string/description"
    <!--同一事件间隔时间名-->
    android:notificationTimeout="100" 
    <!--监控的软件包名-->
    android:packageNames="com.tencent.mm,com.eg.android.AlipayGphone" />
```
上述是一个比较全面的配置了，如下是我应用的配置，已经够用了：

```
<?xml version="1.0" encoding="utf-8"?>
<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:accessibilityEventTypes="typeAllMask"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:canRetrieveWindowContent="true"
    android:description="@string/accessibility_service_description"
    android:notificationTimeout="0"
    />
```

`android:description` 是会显示在系统界面中的，开启辅助权限的时候会看到。

####1.3 常用功能

#####1.3.1 回退功能

```
AccessibilityService#performGlobalAction(AccessibilityService.GLOBAL_ACTION_BACK)
```

#####1.3.2 按 home 键

```
AccessibilityService#performGlobalAction(AccessibilityService.GLOBAL_ACTION_HOME)
```

#####1.3.3 最近应用

```
AccessibilityService#performGlobalAction(AccessibilityService.GLOBAL_ACTION_RECENTS)
```

还有很多 `GLOBAL_ACTION_...`，都在 `AccessibilityServicew` 中定义的。

###二、开启 Accessibility 权限

```
public class AccessibilityUtils {

    public static final boolean IS_GOOGLE_DEVICE = "Google".equalsIgnoreCase(Build.BRAND);
    public static final boolean IS_HUAWEI_DEVICE = "Huawei".equalsIgnoreCase(Build.BRAND)
            || (!IS_GOOGLE_DEVICE && "Huawei".equalsIgnoreCase(Build.MANUFACTURER));

    /**
     * 开启 Accessibility 权限
     */
    public static void gotoAcc(){
        ToolApplication.getContext().startActivity(getAccessibilitySettingsIntent());
    }

    /**
     * 判断是否已经开启了 Accessibility 权限
     */
    public static boolean isAccessibilityGranted() {
        boolean isGranted = false;
        int accessibilityEnabled = 0;
        try {
            accessibilityEnabled = Settings.Secure.getInt(ToolApplication.getContext().getContentResolver(), Settings.Secure.ACCESSIBILITY_ENABLED);
        } catch (Settings.SettingNotFoundException e) {
            e.printStackTrace();
        }

        if (accessibilityEnabled == 1) {
            String services = Settings.Secure.getString(ToolApplication.getContext().getContentResolver(), Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES);
            if (services != null) {
                isGranted = services.toLowerCase().contains(ToolApplication.getContext().getPackageName().toLowerCase());
            }
        }
        return isGranted;
    }

    @NonNull
    private static Intent getAccessibilitySettingsIntent() {
        Intent intent = new Intent();
        intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        intent.addFlags(Intent.FLAG_ACTIVITY_NO_ANIMATION);
        intent.addFlags(Intent.FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS);
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);

        String str = "com.android.settings.accessibility.ToggleAccessibilityServicePreferenceFragment";
        if ("Xiaomi".equalsIgnoreCase(Build.BRAND)
                && (Build.VERSION.SDK_INT > 19 || (hasClassInApk(ToolApplication.getContext(), "com.android.settings", str) && Build.VERSION.SDK_INT == 19))) {
            intent.setAction("android.intent.action.MAIN");
            String packageName = ToolApplication.getContext().getPackageName();
            intent.setComponent(new ComponentName("com.android.settings", "com.android.settings.Settings"));
            intent.putExtra(":android:show_fragment_short_title", 0);
            intent.putExtra(":android:show_fragment_args", 0);
            intent.putExtra(":android:show_fragment_title", 0);
            intent.putExtra(":android:no_headers", true);
            intent.putExtra("setting:ui_options", 1);
            Bundle bundle = new Bundle();
            
            // summary 和 title 会显示在小米的系统界面上
            bundle.putString("summary",  ToolApplication.getContext().getString(R.string.accessibility_service_description));
            bundle.putString("title", ToolApplication.getContext().getString(R.string.app_name));
            bundle.putString("preference_key", packageName + "/" + ToolAccessibilityService.class.getName());
            bundle.putParcelable("component_name", new ComponentName(packageName, ToolAccessibilityService.class.getName()));
            bundle.putBoolean("checked", false);
            intent.putExtra(":android:show_fragment", str);
            intent.putExtra(":android:show_fragment_args", bundle);
        } else if (IS_HUAWEI_DEVICE) {
            intent.setAction(Settings.ACTION_ACCESSIBILITY_SETTINGS);
        } else {
            intent.setAction(Settings.ACTION_ACCESSIBILITY_SETTINGS);
        }
        return intent;
    }

    private static boolean hasClassInApk(Context context, String str, String str2) {
        boolean z = false;
        try {
            Context createPackageContext = context.createPackageContext(str, Context.CONTEXT_INCLUDE_CODE | Context.CONTEXT_IGNORE_SECURITY);
            if (createPackageContext != null) {
                Class loadClass = createPackageContext.getClassLoader().loadClass(str2);
                if (loadClass != null) {
                    z = true;
                }
            }
        } catch (Exception ignore) {
        }
        return z;
    }
}
```

检查和开启辅助权限都在上述代码中了。

###三、备注

1. 辅助权限在进程杀死后，会自动关闭。

