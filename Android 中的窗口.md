##Android 中的窗口
**参考：**

​1. [http://www.jianshu.com/p/f9c3c9a19772](http://www.jianshu.com/p/f9c3c9a19772)

###定义
`Window` 是一个抽象类，定义了顶级窗体样式和行为，一个`Window`实例作为顶级View添加到`WindowManager`中，它提供了标准的`UI`规则：背景、标题、关键过程等。

**`Window` 有且仅有一个实现类`PhoneWindow`。**

`WindowManager` 把窗口分为很多类型，由 `WindowManager#LayoutParams#type` 属性决定，`type` 的值在 1～2999。共分为以下三大类：

**应用窗口`Application Window`:**`type` 在 1～99 之间，如`Activity`、`Dialog` 中的`Window`。
  
**子窗口`Sub Window`:** `type` 在 1000～1999 之间，如`ContextMenu`、`PopupWindow`等。

**系统窗口`System Window`：**`type`在 2000～2999 之间，如`Toast`、锁屏等。弹出系统窗口必须添加权限：`android.permission.SYSTEM_ALERT_WINDOW`。

###Window Token

在`WindowManager#LayoutParams`中有个成员变量，如下：

```
/**
 * Identifier for this window.  This will usually be filled in for you.
 */
public IBinder token = null;
```
此`token`是在跨进程通信时，用于`Window`的身份验证，是`Window`与`WindowManagerService`交流的凭证。

**子窗口会继承父窗口的`token`。**

如果`Window`没有父窗口，`WindowManagerService`就会为其创建一个`token`。

`token`可以通过`Window#adjustLayoutParamsForSubWindow()`方法来设置（此方法是在`WindwoManagerGlobal#addView()`中通过parentWindow 调用的），代码如下：

```
void adjustLayoutParamsForSubWindow(WindowManager.LayoutParams wp) {
        CharSequence curTitle = wp.getTitle();
        if (wp.type >= WindowManager.LayoutParams.FIRST_SUB_WINDOW &&
                wp.type <= WindowManager.LayoutParams.LAST_SUB_WINDOW) {
            if (wp.token == null) {
                View decor = peekDecorView();
                if (decor != null) {
                    wp.token = decor.getWindowToken();
                }
            }
            //......
​
        } else if (wp.type >= WindowManager.LayoutParams.FIRST_SYSTEM_WINDOW &&
                wp.type <= WindowManager.LayoutParams.LAST_SYSTEM_WINDOW) {
​
            // We don't set the app token to this system window because the life cycles should be
            // independent. If an app creates a system window and then the app goes to the stopped
            // state, the system window should not be affected (can still show and receive input
            // events).
            if (curTitle == null || curTitle.length() == 0) {
                //......
            }
        } else {
            if (wp.token == null) {
                wp.token = mContainer == null ? mAppToken : mContainer.mAppToken;
            }
            //......
        }
        //......
    }
    
```
**总结：**

* 子窗口的`token ＝View#getWindowToken()`（此`View`是该`Window`的`DecorView`）; 
* 系统窗口的`token = null`, 这是因为系统窗口是独立的，要脱离`app`的生命周期，这样才能保证当`app`销毁时，系统窗口才不被销毁；
* 应用窗口的`token`就是当前`Activity`的`token`。

###WindowManager

`WindowManager`是通过`Context#getSystemService(Context.WINDOW_SERVICE)`来获取的。

在`Activity`中重写了`getSystemService()`方法，如下：

```
@Override
    public Object getSystemService(@ServiceName @NonNull String name) {
        if (getBaseContext() == null) {
            throw new IllegalStateException(
                    "System services not available to Activities before onCreate()");
        }
​
        if (WINDOW_SERVICE.equals(name)) {
            return mWindowManager;
        } else if (SEARCH_SERVICE.equals(name)) {
            ensureSearchManager();
            return mSearchManager;
        }
        return super.getSystemService(name);
    }
```
**直接返回mWindowManager 成员变量。**

mWindowManager 是在Activity#attach() 方法中通过成员变量mWindow.getWindowManager()来获取的，而mWindow 也是在Activity#attach() 方法中初始化的，如下：

mWindow = new PhoneWindow(this, window, activityConfigCallback);
PhoneWindow 是Window 的唯一子类，在Window 中有getWindowManager() 的方法，如下：

/**
 * Return the window manager allowing this Window to display its own
 * windows.
 *
 * @return WindowManager The ViewManager.
 */
public WindowManager getWindowManager() {
    return mWindowManager;
}
而成员变量mWindowManager 是通过Window#setWindowManager(WindowManager,...) 来设置的，如下：

 /**
 * Set the window manager for use by this Window to, for example,
 * display panels.  This is <em>not</em> used for displaying the
 * Window itself -- that must be done by the client.
 *
 * @param wm The window manager for adding new windows.
 */
public void setWindowManager(WindowManager wm, IBinder appToken, String appName,
            boolean hardwareAccelerated) {
    mAppToken = appToken;
    mAppName = appName;
    mHardwareAccelerated = hardwareAccelerated
                || SystemProperties.getBoolean(PROPERTY_HARDWARE_UI, false);
    if (wm == null) {
        wm = (WindowManager)mContext.getSystemService(Context.WINDOW_SERVICE);
    }
    mWindowManager = ((WindowManagerImpl)wm).createLocalWindowManager(this);
}
接下来看一下WindowManagerImpl#createLocalWindowManager() 的代码，如下：

 public WindowManagerImpl createLocalWindowManager(Window parentWindow) {
        return new WindowManagerImpl(mContext, parentWindow);
 }
结论：通过Activity#getSystemService(Context.WINDOW_SERVICE) 获取的WindowManager 是有父窗口的，即当父窗口销毁（Activity 销毁）时，该窗口也就销毁；

注意：如果该窗口是系统窗口，即type 值在 2000～2999 之间，父窗口销毁（Activity 销毁）时，该窗口也不会销毁，直到该app的进程被杀死；但是持有的是Activity 的Context 对象，那这就造成了内存泄漏，所以如果要弹出系统窗口，则使用Application 来获取Context 对象，从而来获取WindowManager 对象。

Application

通过Application 类型的Context 对象的getSystemService(Context.WINDOW_SERVICE) 方法获取的WindowManager 对象，适用于系统窗口的添加。

当是非系统窗口时，需要给其WindowManager#LayoutParams#token 指定一个值，系统窗口是不需要token 这个值的，如下：

应用窗口：我暂时没有找到这个token 值；
子窗口：我们可以用这个值getWindow().getDecorView().getWindowToken() 
如果非系统窗口的token = null 就会抛出异常，如下：

android.view.WindowManager$BadTokenException: 
      Unable to add window -- token null is not valid; is your activity running?
      at android.view.ViewRootImpl.setView(ViewRootImpl.java:574)
      at android.view.WindowManagerGlobal.addView(WindowManagerGlobal.java:310)
      at android.view.WindowManagerImpl.addView(WindowManagerImpl.java:86)
      at rango.tool.androidtool.experiments.activity.WindowActivity.showWindow(WindowActivity.java:47)
如果非系统窗口的token 值不正确，也会抛出异常，如下：

 android.view.WindowManager$BadTokenException:
      Unable to add window--token android.view.ViewRootImpl$W@3852eac is not valid;is your activity running?
      at android.view.ViewRootImpl.setView(ViewRootImpl.java:574)
      at android.view.WindowManagerGlobal.addView(WindowManagerGlobal.java:310 
      at android.view.WindowManagerImpl.addView(WindowManagerImpl.java:86)
      at rango.tool.androidtool.experiments.activity.WindowActivity.showWindow(WindowActivity.java:47)
总结

Activity#getSystemService(Context.WINDOW_SERVICE) 适用于应用窗口和子窗口;

Application#getSystemService(Context.WINDOW_SERVICE) 适用于系统窗口。

最常见的 WindowManager 的应用：Activity

我们都知道Activity 是通过setContentView() 方法来设置View 的，其源码如下：

  /**
   * Set the activity content from a layout resource.  The resource will be
   * inflated, adding all top-level views to the activity.
   *
   * @param layoutResID Resource ID to be inflated.
   *
   * @see #setContentView(android.view.View)
   * @see #setContentView(android.view.View, android.view.ViewGroup.LayoutParams)
   */
  public void setContentView(@LayoutRes int layoutResID) {
      getWindow().setContentView(layoutResID);
      initWindowDecorActionBar();
  }
首先在Activity#getWindow() 方法返回的是成员变量mWindow ，而mWindow 是在Activity#attach() 方法中初始化的，如下：

mWindow = new PhoneWindow(this, window, activityConfigCallback); // PhoneWindow 是 Window 的唯一实现类
然后是PhoneWindow#setContentView() 方法，如下：

@Override
public void setContentView(int layoutResID) {
    if (mContentParent == null) {
        installDecor(); 
    } else {
        mContentParent.removeAllViews();
    }
    mLayoutInflater.inflate(layoutResID, mContentParent);
    final Callback cb = getCallback();
    if (cb != null && !isDestroyed()) {
        cb.onContentChanged();
    }
}
mContentView 就是除了状态栏之外的View ；

在PhoneWindow#installDecor() 方法中初始化了PhoneWindow 的最外层View ，即mDecor ，如下：

private void installDecor() {
   if (mDecor == null) {
       mDecor = generateDecor();
       mDecor.setDescendantFocusability(ViewGroup.FOCUS_AFTER_DESCENDANTS);
       mDecor.setIsRootNamespace(true);
    }
   if (mContentParent == null) {
       mContentParent = generateLayout(mDecor);
​
        //......
    }
}
mDecor 是一个DecorView 对象，看PhoneWindow#generateDecor() 方法，如下：

protected DecorView generateDecor() {
    return new DecorView(getContext(), -1);
}
DecorView 是FrameLayout的子类；

mContentParent 就是除状态栏之外的View ，即我们自己写的View 的容器，看PhoneWindow#generateLayout() 方法的源码，如下：

protected ViewGroup generateLayout(DecorView decor) {
        //......
        // Inflate the window decor.
        int layoutResource;
        int features = getLocalFeatures();
        // System.out.println("Features: 0x" + Integer.toHexString(features));
        if ((features & ((1 << FEATURE_LEFT_ICON) | (1 << FEATURE_RIGHT_ICON))) != 0) {
            layoutResource = ......
        } 
        //...... 
        else {
            // Embedded, so no decoration is needed.
            layoutResource = com.android.internal.R.layout.screen_simple;
            // System.out.println("Simple!");
        }
        mDecor.startChanging();
        View in = mLayoutInflater.inflate(layoutResource, null);
        decor.addView(in, new ViewGroup.LayoutParams(MATCH_PARENT, MATCH_PARENT));
        ViewGroup contentParent = (ViewGroup)findViewById(ID_ANDROID_CONTENT);
        //......
        mDecor.finishChanging();
        return contentParent;
    }
在generateLayout() 方法中根据各种样式来决定不同的layoutResource ，我们看一个简单的layoutResource ，如com.android.internal.R.layout.screen_simple :

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    android:orientation="vertical">
    <ViewStub android:id="@+id/action_mode_bar_stub"
              android:inflatedId="@+id/action_mode_bar"
              android:layout="@layout/action_mode_bar"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:theme="?attr/actionBarTheme" />
    <FrameLayout
         android:id="@android:id/content"
         android:layout_width="match_parent"
         android:layout_height="match_parent"
         android:foregroundInsidePadding="false"
         android:foregroundGravity="fill_horizontal|top"
         android:foreground="?android:attr/windowContentOverlay" />
</LinearLayout>
如上所示，ViewStub 用于懒加载状态栏，即android:layout="@layout/action_mode_bar" 所对应的布局文件；FrameLayout 就是我们自己写的View 的容器，即PhoneWindow#mContentParent ;

我们把View 初始化好了，是怎么添加到WindowManager 上的？？？

看ActivityThread#handleResumeActivity 的源码，如下：

final void handleResumeActivity(IBinder token, boolean clearHide, boolean isForward) {
        //......
        ActivityClientRecord r = performResumeActivity(token, clearHide);
        if (r != null) {
            final Activity a = r.activity;
            //......
            if (r.window == null && !a.mFinished && willBeVisible) {
                r.window = r.activity.getWindow();
                View decor = r.window.getDecorView();
                decor.setVisibility(View.INVISIBLE);
                ViewManager wm = a.getWindowManager();
                WindowManager.LayoutParams l = r.window.getAttributes();
                a.mDecor = decor;
                l.type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION;
                l.softInputMode |= forwardBit;
                if (a.mVisibleFromClient) {
                    a.mWindowAdded = true;
                    wm.addView(decor, l);
                }
            // If the window has already been added, but during resume
            // we started another activity, then don't yet make the
            // window visible.
            } else if (!willBeVisible) {
                if (localLOGV) Slog.v(
                    TAG, "Launch " + r + " mStartedActivity set");
                r.hideForNow = true;
            }
            // Get rid of anything left hanging around.
            cleanUpPendingRemoveWindows(r);
            // The window is now visible if it has been added, we are not
            // simply finishing, and we are not starting another activity.
            if (!r.activity.mFinished && willBeVisible
                    && r.activity.mDecor != null && !r.hideForNow) {
                //......
                if (r.activity.mVisibleFromClient) {
                    r.activity.makeVisible();
                }
            }
            //......
        }else{
         //......
        }
    }
我们可以看到通过WindowManager#addView() 方法把DecorView 添加到WindowManager 上的，且type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION 。

Previous
Gradle文件中各个sdkVersion的含义
Next
Android 中的状态栏、虚拟按键
Was this page helpful?
Let us know how we did
Edit this page
CONTENTS
Android 窗口：Window
定义
Window 的类型
