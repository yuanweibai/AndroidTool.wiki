## Android 中的弹窗实现
### 一、弹窗的实现

弹窗可以用 **悬浮窗（`WindowManager`)、`Activity` 、`Dialog`或者 `View`** 来实现；

**悬浮窗（`WindowManager`）**

[悬浮窗权限适配](https://github.com/zhaozepeng/FloatWindowPermission)

需要获取悬浮窗权限，而且需要适配不同的机型。

`Window` 是分层的，每个`Window`都会对应一个 `z-ordered`，层级大的`window`会覆盖在层级小的`window`上面，根据层级可以分为三类窗口，`window`层级是由`WindowManager#LayoutParams#type`控制，如下：

- 应用窗口：`1<= type <=99`，如`Activity`、`Dialog`中的`Window`;
- 子窗口：`1000<= type <=1999`，如 `PopupWindow`;
- 系统窗口：`2000<= type <=2999`，如 `Toast`、锁屏等，**且此类型的窗口必须申请`SYSTEM_ALERT_WINDOW`权限**；

**悬浮窗的应用**

**1. `Activity`**

简单、高效，也可以在程序外弹出；

`Activity` 正常是不能在锁屏上弹出的，但是通过给添加 `FLAG_SHOW_WHEN_LOCKED` 可以实现，如下：

```
getWindow().addFlags(WindowManager.LayoutParams.FLAG_SHOW_WHEN_LOCKED);
```

`Activity` 对应的`WindowManager#LayoutParams#type == TYPE_BASE_APPLICATION`，且`TYPE_BASE_APPLICATION == 1`。

此弹窗是应用弹窗，不需要申请`SYSTEM_ALERT_WINDOW`权限。

**2. `Dialog`**

`Dialog` 对应的`WindowManager#LayoutParams#type == TYPE_APPLICATION`，此`TYPE_APPLICATION == 2`，此	`type`的注释如下：

```
 /**
  * Window type: a normal application window.  The {@link #token} must be
  * an Activity token identifying who the window belongs to.
  * In multiuser systems shows only on the owning user's window.
  */
  public static final int TYPE_APPLICATION        = 2;
```
注释说的很清楚了，此类型`Window`的`token`必须是一个`Activity`的`token`，因此创建`Dialog`的时候必须是用`Activity`类型的`Context`去创建，否则就会报如下`crash`:

```
android.view.WindowManager$BadTokenException: Unable to add window -- token null is not for an application
```

由于`Dialog`是应用弹窗，因此不需要申请`SYSTEM_ALERT_WINDOW`权限。

**3. `PopupWindow`**

`PopupWindow ` 对应的`WindowManager#LayoutParams#type == TYPE_APPLICATION_PANEL`，此`TYPE_APPLICATION_PANEL == 1000`，此	`type`的注释如下：

```
/**
 * Start of types of sub-windows.  The {@link #token} of these windows
 * must be set to the window they are attached to.  These types of
 * windows are kept next to their attached window in Z-order, and their
 * coordinate space is relative to their attached window.
 */
public static final int FIRST_SUB_WINDOW = 1000;
/**
 * Window type: a panel on top of an application window.  These windows
 * appear on top of their attached window.
 */
public static final int TYPE_APPLICATION_PANEL = FIRST_SUB_WINDOW;
```
此类型的窗口是一个**子窗口**，是显示在它们的父窗口之上的。

**总结：** 添加 `window` 肯定会进行进程间通信，因为会去调用`WindowManagerService`去添加`Window`，因此应尽可能少去添加`window`，来减少进程间通信。所以能用`View`实现的弹窗，尽可能用`View`实现。



### 二、`Activity` 与 `WindowManager`

- 在`Activity#attach()`方法中初始化`PhoneWindow`
- 在`Activity#onCreate`方法中会调用`setContentView()`方法，此方法中会初始化`DecorView`
- 在调用`ActivityThread#handleResumeActivity()`方法中，会先调用`Activity#makeVisible()`方法，然后再调用`Activity#onResume()`方法，`makeVisible()`方法如下：

```
 void makeVisible() {
     if (!mWindowAdded) {
         ViewManager wm = getWindowManager();
         
         // 此 WindowManager#LayoutParams#type == TYPE_BASE_APPLICATION
         // 这是在调用makeVisible()方法之前设置的
         wm.addView(mDecor, getWindow().getAttributes());
         mWindowAdded = true;
     }
     mDecor.setVisibility(View.VISIBLE);
 }
```

**总结：**
直到`Activity#onResume()`方法，`window` 才真正的显示在屏幕上。

### 三、Window Token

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
