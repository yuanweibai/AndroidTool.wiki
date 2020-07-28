##只能在UI线程中更新UI吗？

[参考：每日一问](https://wanandroid.com/wenda/show/12922)

规定：`ui thread` 就代表的是**主线程**。

```
CrashReport: android.view.ViewRootImpl$CalledFromWrongThreadException: Only the original thread that created a view hierarchy can touch its views.
        at android.view.ViewRootImpl.checkThread(ViewRootImpl.java:6611)
        at android.view.ViewRootImpl.invalidateChildInParent(ViewRootImpl.java:949)
        at android.view.ViewGroup.invalidateChild(ViewGroup.java:5089)
        at android.view.View.invalidateInternal(View.java:12769)
        at android.view.View.invalidate(View.java:12733)
        at android.view.View.invalidate(View.java:12717)
        at android.widget.TextView.checkForRelayout(TextView.java:7162)
        at android.widget.TextView.setText(TextView.java:4350)
        at android.widget.TextView.setText(TextView.java:4207)
        at android.widget.TextView.setText(TextView.java:4182)
        at rango.tool.androidtool.experiments.activity.UIActivity$1$1.run(UIActivity.java:29)
        at java.lang.Thread.run(Thread.java:818)
```

上述问题关键词：

> Only the original thread that created a view hierarchy can touch its views.

**`original thread`** 而不是 **`ui thread`**

因此上述问题，并不是说只能在 `ui thread` 中更新 `ui`，而是只能在 `original thread` 中更新`ui`。

###那 `original thread` 究竟是哪个线程？

从上述异常信息中可以看出，最终是在 `ViewRootImpl#checkThread()` 方法中抛出此异常的，源码如下：

```
void checkThread() {
    if (mThread != Thread.currentThread()) {
        throw new CalledFromWrongThreadException(
                "Only the original thread that created a view hierarchy can touch its views.");
    }
}
```

**关键点：**`mThread` 就是此 `original thread`，那 `mThread` 是啥时候赋值的？

通过我敏锐的洞察力，发现 `mThread` 是在 `ViewRootImpl` 的构造方法中赋值的，源码如下：

```
public ViewRootImpl(Context context, Display display) {
    ......
    mThread = Thread.currentThread();
    ......
}
```

###此时就应该去找 `ViewRootImpl` 是啥时候创建的？

不同的场景，`ViewRootImpl` 创建的时机不一样，以 `Activity` 为例。

之前分析过 `Activity、WindowManagerService、ViewRootImpl` 之间的关系，可以知道 **`ViewRootImpl` 是在 `Activity#onResume()` 方法之后，且在 `ui thread` 中创建的**。

`Activity` 中的 `View` 也是在 `Activity#onResume()` 方法之后才通过 `WindowManager` 真正添加到 `window` 上的，在调用 `WindowManagerGlobal#addView()` 方法时，就创建了 `ViewRootImpl` 对象，此时才开始绘制等操作。

因此只要在创建 `ViewRootImpl` 之前更新 `View` 的状态、内容等，就不会发生异常；表现就是在 `Activity#onCreate()、onStart()、onResume()` 方法中新起一个线程去更新 `View`，是不会发生异常的。


###在非UI线程中更新UI的例子

```
findViewById(R.id.update_btn).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        new Thread(new Runnable() {
            @Override
            public void run() {
                Looper.prepare();
                Dialog dialog = new CustomDialog(AnyThingActivity.this);
                dialog.show();
                Looper.loop();
            }
        }).start();
    }
});
```

`Dialog` 在子线程中创建，并在子线程中调用 `show()` 方法。

`Dialog#show()` 方法中会调用 `WindowManager#addView()` 方法，从而会去创建 `ViewRootImpl` 对象，因此 `ViewRootImpl` 是在子线程中创建的，因此就可以在此子线程中更新UI了。
 