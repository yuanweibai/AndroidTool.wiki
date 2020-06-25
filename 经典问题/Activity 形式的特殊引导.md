## Activity 形式的引导


![](images/activity_guide.png)

如上图所示，具体功能如下：

1. 引导 `Activity` 在其他 `Activity` 之前，且透明，只占用一小部分；
2. 下层 `Activity` 中未被盖住的部分可以响应事件，即可以滚动，可以点击；
4. 点击引导 `Activity` 的部分，引导 `Activity` 会**拦截事件**，并响应该事件；

### 具体实现方法

**关键类：**

```
public class ActivityHook {

    public static void tryToHook(Activity activity) {
        StringBuilder stringBuilder = new StringBuilder();
        stringBuilder.append("hookOrientation : targetSdkVersion=");
        stringBuilder.append(activity.getApplicationInfo().targetSdkVersion);
        stringBuilder.append(",Build.VERSION_CODES.O=");
        stringBuilder.append(26);
        stringBuilder.append(",Build.VERSION.SDK_INT=");
        stringBuilder.append(Build.VERSION.SDK_INT);
        if (activity.getApplicationInfo().targetSdkVersion >= 26 && Build.VERSION.SDK_INT == 26 && ActivityHook.hookTranslucentOrFloating(activity)) {
            ActivityHook.hookScreenOrientation(activity);
        }
    }

    private static void hookScreenOrientation(Activity activity) {
        try {
            Field declaredField = Activity.class.getDeclaredField("mActivityInfo");
            declaredField.setAccessible(true);
            ((ActivityInfo) declaredField.get(activity)).screenOrientation = ActivityInfo.SCREEN_ORIENTATION_UNSPECIFIED;
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private static boolean hookTranslucentOrFloating(Activity activity) {
        boolean z = false;
        try {
            Field declaredField = Class.forName("com.android.internal.R$styleable").getDeclaredField("Window");
            declaredField.setAccessible(true);
            TypedArray obtainStyledAttributes = activity.obtainStyledAttributes((int[]) declaredField.get(null));
            Method declaredMethod = ActivityInfo.class.getDeclaredMethod("isTranslucentOrFloating", new Class[]{TypedArray.class});
            declaredMethod.setAccessible(true);
            z = ((Boolean) declaredMethod.invoke(null, new Object[]{obtainStyledAttributes})).booleanValue();
            return z;
        } catch (Exception e) {
            e.printStackTrace();
            return z;
        }
    }
}
```

`ActivityHook.java` 的作用就是更改 `Activity` 中 `Window` 的 `isTranslucentOrFloating` 属性，已经 `Activty` 的方向。

**引导 `Activity`:**

```
public class GuideActivity extends Activity {

    @Override
    protected void onCreate(Bundle bundle) {
        ActivityHook.tryToHook(this);
        super.onCreate(bundle);

        initView();
    }

    private void initView() {
        getWindow().getDecorView().setPadding(ScreenUtils.dp2px(18), ScreenUtils.dp2px(36), ScreenUtils.dp2px(18), 0);
        LayoutParams layoutParams = getWindow().getAttributes();
        getWindow().setFlags(32, 32);
        layoutParams.gravity = 48;
        layoutParams.width = -1;

        View view = View.inflate(this, R.layout.activity_guide, null);
        setContentView(view, layoutParams);
        view.setOnClickListener(v -> finish());
    }

    @Override
    public void onPause() {
        super.onPause();
        finish();
    }
}
```

```
<activity
    android:name="rango.tool.androidtool.guide.GuideActivity"
    android:configChanges="keyboardHidden|orientation"
    android:excludeFromRecents="true"
    android:launchMode="singleInstance"
    android:screenOrientation="portrait"
    android:theme="@style/ActivityGuideTransparent" />
```

```
<style name="ActivityGuideTransparent">
    <item name="android:windowBackground">@android:color/transparent</item>
    <item name="android:windowFrame">@null</item>
    <item name="android:windowContentOverlay">@null</item>
    <item name="android:windowNoTitle">true</item>
    <item name="android:windowIsFloating">true</item>
    <item name="android:windowFullscreen">true</item>
    <item name="android:windowIsTranslucent">false</item>
    <item name="android:backgroundDimEnabled">false</item>
</style>
```

上述就是实现的方式。

当引导 `Activity` 的出现的时候，下层 `Activity` 会调用 `onPause()` 方法，即此时下层 `Activity` 处于 `onPause()` 状态，但是此时只要点到下层 `Activity`，下层 `Activity` 就可以响应事件。