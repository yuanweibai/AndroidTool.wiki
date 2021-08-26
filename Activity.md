## Activity 生命周期

![activity](images/Activity_Lifecycle.jpg)


**主动调用 `finish()` 方法：**

1. 如果直接在`onCreate()`方法中调用`finish()`方法，则`Activity`整个生命周期只会调用`onCreate()`和`onDestroy()`方法；
2. 如果直接在`onStart()`方法中调用`finish()`方法，则`Activity`整个生命周期只会调用`onCreate()` 、`onStart()` 、`onStop()` 和`onDestroy()`方法；
3. 如果直接在`onReStart()`方法中调用`finish()`方法，则`Activity` 再次回来的时候会会调用`onRestart()` 和`onDestroy()`方法；
4. 如果直接在`onResume()`方法中调用`finish()`方法，则`Activity`整个生命周期会调用`onCreate()` 、 `onStart()` 、 `onResume()` 、`onPause()` 、`onStop()` 和`onDestroy()`方法；
5. 如果直接在`onAttachToWindow()`方法中调用`finish()`方法，则`Activity`整个生命周期会调用`onCreate()` 、 `onStart()` 、 `onResume()` 、`onAttachedToWindow()` 、`onPause()` 、`onStop()` 、`onDestroy()` 和 `onDetachedFromWindow()` 方法； 

**总结：**

在 `Activity` 的生命周期内调用 `finish` 方法，就会从当前状态开始销毁该 `Activity`，如在 `onStart()` 方法中调用 `finish()` 方法，则就会从此时的状态开始销毁 `Activity`，就不会调用 `onResume()` 、`onPause()` 方法，直接调用 `onStop()` 和 `onDestroy()` 方法销毁此 `Activity`。

从 `onRestart()` 方法中调用 `finish()` 方法，就会直接调用 `onDestroy()` 方法。

**手机灭屏：**

会调用当前 `Activity` 的 `onPause()` 和 `onStop()` 方法；

**手机解锁成功：**

会调用当前 `Activity` 的 `onRestart()` 、 `onStart()` 和 `onResume()` 方法；

手机亮屏后，如果还没有解锁，是不会调用任何方法的。

**点击手机返回键：**

相当于在 `onAttachedToWindow()` 中调用 `finish()` 方法，会调用 `onPause()` 、`onStop()` 、`onDestroy()` 和 `onDetachedFromWindow()` 方法；

**在主动启动`Activity`时，会调用`onNewIntent()` 方法：**

只有在要启动的 `Activity` 是 `singleTop` 、`singleTask` 或者 `singleInstance` 的启动模式且都是复用上一个 `Activity` (不需要创建新的 `Activity` 实例)时才会调用 `onNewIntent()` 方法，具体如下：

1. 当此 `Activity` 处于 `onStop()` 的状态时，会依次调用 `onNewIntent()` -> `onRestart()` -> `onStart()` -> `onResume()`
2. 当在当前 `Activity` 中重新启动当前 `Activity` 时，会依次调用 `onPause()` -> `onNewIntent()` -> `onResume()`
3. 当把 `Launcher` 设默且此 `Launcher` 处于 `onResume()` 状态，此时点击 `home` 键，会再次启动 `Launcher`，但是此时只会调用 `onNewIntent()` 方法。

在 `Android 10` 及其以上，`onNewIntent()` 方法是在 onStart() 方法之后调用，如：`onRestart()` -> `onStart()` ->  `onNewIntent()`  -> `onResume()`

**其他：**

1. `onDestroy()` 方法只有在出 `Activity` 任务栈的时候调用，且有时候由于系统资源紧张，回收了`Activity`，那此 `Activity` 的 `onDestroy()` 就不会调用了；
2. 调用 `finish()` 方法 或者点击返回键，都是主动销毁当前 `Activity`，当前任务栈的下一个 `Activity` 被迫启动，因此要启动的那个 `Activity` 会调用 `onRestart()` 、`onStart()` 和 `onResume()` 方法；**肯定不会调用 `onNewIntent()` 方法，此方法只有在主动启动该 `Activity` 的时候才有可能调用。**
3. `onNewIntent()` 方法中必须调用 `setIntent()`方法重新设置 `Intent`，否则通过 `getIntent()` 获得的 `Intent` 对象是老的 `Intent` 对象；

**总结：**

1. 由于 `onDestroy()` 方法只有在出栈的时候才可能调用，所以最好是在 `onStop()` 方法中做一些释放资源等操作；

### Activity生命周期分析：

####1. 当Activity：A启动另一个Activity：B的生命周期过程：
 
 A.onPause() -> B.onCreate() -> B.onStart() -> B.onResume() ->  A.onStop();    

####2、当activity退到后台，再回到前台的生命周期过程：
                    
 - 退到后台： onPause() -> onStop();
 - 回到前台：onRestart() -> onStart() -> onResume();

####3、只调用onPause()方法，不调用onStop()方法的时机：
                        
**只有当要启动的 `Activity: B` 的 `theme` 满足以下三个条件中的任意一个条件时，都是只调用 `onPause()` 不调用 `onStop()`:**

1. `theme ＝"@android:style/Theme.Dialog"`;
2. `theme` 中包含 `<item name="android:windowIsFloating">true</item>`;
3. `theme` 中包含 `<item name="android:windowIsTranslucent">true</item>`;

那在另一个Activity：A中启动Activity：B时，**一定是 `Activity：B` 的 `Theme` 中满足以上三个条件之一**；生命周期过程：

- 弹出Activity：B时：A.onPause() -> B.onCreate() -> B.onStart() -> B.onResume(); 
- 退出Activity：B时：B.onPause() -> A.onResume() -> B.onStop() -> B.onDestroy();

当处于 Activity: B 的 onResume 状态时，此时灭屏就会调用 B.onPause() -> B.onStop() -> A.onStop()。
 
经过实验所得，用AlertDialog、DialogFragment等非Activity式的dialog作为Dialog弹出时，并不会调用当前Activity的onPause方法；
    
猜想：只有在Activity之间跳转时，才会有Activity的生命周期的调用。

####4、同时调用onPause()、onStop()方法的时机：

1. Activity: A 跳转到Activity: B的生命周期过程: A.onPause() -> B.onCreate() -> B.onStart() -> B.onResume() ->  A.onStop();    
2. 退到后台：onPause() -> onStop();    

####5、同时调用onPause()、onStop()、onDestroy()方法的时机：
                        
onDestroy()方法是在主动调用activity.finish()或者此activity被剔出任务栈的时候调用；

1. 点击返回键，其实也是调用了activity的finish()方法，Activity: B是当前activity，Activity: A是返回后的Activity，生命过程如下（如果A还没被回收）：**B.onPause() -> A.onRestart() -> A.onStart() -> A.onResume() -> B.onStop() -> B.onDestroy()**;
2. 出栈，假如从栈低到栈顶的Activity顺序如: **A -> B -> C -> D -> E**，现在要从Activity: E跳转到Activity: A，且Activity: A的启动模式是singleTask，那在启动A的时候，必先将A上面的activity剔出任务栈，其生命周期过程如下：（A、B、C、D目前都已经调了onStop()方法）B.onDestroy() -> C.onDestroy() -> D.onDestroy() -> E.onPause() -> A.onRestart() -> A.onStart() -> A.onResume() -> E.onStop() -> E.onDestroy();
    
####6、当一个activity处于onPause()、onStop()时，系统内存不足的情况下，就会回收此Activity，且剔出任务栈，但并不会走onDestroy()方法；当再次需要此Activity时，会重新创建此Activity;

####7、当一个应用突然被kill掉的时候，onPause()方法是一定会走的，而onStop()、onDestroy()就不一定会走了；因此我们可以在onPause()方法中做一些数据的保存等，以便将来可以恢复；（？？？？？）
                               
####8、状态区：

整个生命周期：onCreate() -> onDestroy()， onCreate()方法中可以做一些初始化操作，onDestroy()方法中做一些资源释放的操作，尽量放在onStop()方法中吧，onDestroy()方法可能调用不及时，也可能会不调；

可见生命周期：onStart() -> onStop(),  当activity完全不可见时，就会调用onStop()方法，我们可以在onStart()方法注册BroadcastReceiver来监听一些事件，在onStop()方法中注销BroadcastReceiver;

前台生命周期：onResume() -> onPause(),  这段时间，此activity在其他activity的前面，可以获取到用户的焦点；

####9、activity:A 启动activity:A 

当 Activity:A 的启动模式是singleTop 、singleTask、singleInstance的时候, 其生命周期如下：
> A.onPause() -> A.onNewIntent() -> A.onResume();

当Activity:A 的启动模式是standard的时候，会重新创建一个Activity:A 的实例，记为A1，其生命周期如下：
> A.onPause() -> A1.onCreate() -> A1.onStart() -> A1.onResume() -> A.onStop();

####10、横竖屏切换

当发生横竖屏切换时，会把当前 `Activity` 销毁，并再次创建一个 `Activity`，生命周期如下：

> `onPause()` -> `onSaveInstanseState()` -> `onStop()` -> `onDestroy()` -> `onCreate()` -> `onStart()` -> `onRestoreInstanceState()` -> `onResume()`


####11、onActivityResult()

**举例：** 从 `ActivityA` 跳转到 `ActivityB`

1. 在 `ActivityA` 中启动 `ActivityB` 的时候，利用 `startActivityForResult()`;
2. 在 `ActivityA` 中重写 `onActivityResult()` 方法；
3. 在 `ActivityB` 中返回 `ActivityA` 的时候，调用 `setResult()` 方法。

`onActivityResult()` 方法是为了从 `ActivityB` 返回 `ActivityA` 时，能够带回来一些数据。

**`startActivityForResult(Intent intent,int requestCode)`:**

- `intent`: 是要启动的 `Activity`；
- `requestCode`: 在 `onActivityResult()` 方法中可以根据此 `requestCode` 是从哪儿来的；

**`onActivityResult(int requestCode,int resultCode, Intent data)`:**

- `requestCode`: 就是从 `startActivityForResult()` 传过来的；
- `resultCode`: 用于判断是否成功，一般的值有：`Activity.RESULT_CANCELED` 和 `Activity.RESULT_OK`；
- `data`: 就是从 `setResult()` 方法中传过来的。

**`setResult(int resultCode, Intent data)`:**

- `resultCode`: 就是传给 `onActivityResult()` 的，用于判断是否成功，一般的值有：`Activity.RESULT_CANCELED` 和 `Activity.RESULT_OK`；
- `data`: 也是传给 `onActivityResult()` 的，携带的数据。

如果不调用 `setResult()` 方法，在 `onActivityResult()` 中：`resultCode == Activity.RESULT_CANCELED`，`data == null`。

从 `ActivityB` 返回到 `ActivityA`的生命周期方法调用顺序：

- `ActivityA` 处于 `onStop()`状态

> `B.onPause()` -> `A.onActivityResult()` -> `A.onRestart()` -> `A.onStart()` -> `A.onResume()` -> `B.onStop()` -> `B.onDestroy()`

- `ActivityA` 处于 `onPause()`状态

> `B.onPause()` -> `A.onActivityResult()` -> `A.onResume()` -> `B.onStop()` -> `B.onDestroy()`

**什么情况下 `onActivityResult()` 方法不管用：**


从 `ActivityA` 跳转到 `ActivityB` 时，当设置 `Intent.FLAG_ACTIVITY_NEW_TASK` 的时候，会立即调用 `onActivityResult()` 方法，且 `resultCode == Activity.RESULT_CANCELED`，`data == null`。

此时的生命周期变化：

> `A.onPause()` -> `A.onActivityResult()` -> `A.onResume()` -> `A.onPause()` -> `B.onCreate()` -> `B.onStart()` -> `B.onResume()`

此时从 `ActivityB` 返回 `ActivityA` 的时候，就不会调用 `A.onActivityResult()` 方法来。

**其实此时 `ActivityA` 和 `ActivityB` 也可能是在同一个任务栈中。**

**原因：**可以查看 `ActivityStackSupervisor.java` 的源码

```
if (r.resultTo != null && (launchFlags & Intent.FLAG_ACTIVITY_NEW_TASK) != 0
        && r.resultTo.task.stack != null) {
    // For whatever reason this activity is being launched into a new
    // task...  yet the caller has requested a result back.  Well, that
    // is pretty messed up, so instead immediately send back a cancel
    // and let the new task continue launched as normal without a
    // dependency on its originator.
    Slog.w(TAG, "Activity is launching as a new task, so cancelling activity result.");
    r.resultTo.task.stack.sendActivityResultLocked(-1,
            r.resultTo, r.resultWho, r.requestCode,
            Activity.RESULT_CANCELED, null);
    r.resultTo = null;
}
```

上面注释大概就是这个意思：Android认为不同的Task之间对这种要求返回结果的启动方式会产生一些依赖（对Task），所以干脆简单粗暴在跳转前直接返回RESULT_CANCELED结果。

**`startActivityForResult()` 方法造成的问题：**

`startActivityForResult()` 会导致启动模式 `singleInstance` 失效。

如从 `ActivityA` 利用 `startActivityForResult()` 启动 `ActivityB`，`ActivityB` 的启动模式是 `singleInstance`，则 `ActivityB` 会压入 `ActivityA` 的栈顶，并不会新建一个任务栈来存放 `ActivityB`。

**Android 5.0 之前还有很大的问题。**

## Android 四种启动模式
`Android` 四大组件中，只有 `Activity` 具有该属性，其他的没有。

任务栈是存放 `Activity` 的容器，一个应用可以拥有多个任务栈，是否在同一个任务栈，是由两个属性决定的：

1. 启动模式：`launchMode`
2. 关联: `taskAffinity`
3. 启动方式：`startActivity()` 或者 `startActivityForResult()`

**已知：**`startActivityForResult()` 会导致 `singleInstance` 失效。

**备注：**

- `Activity` 是否在同一个任务栈，跟是否在同一个进程是没有关系的。（不管是私有进程，还是全局进程）
 
### 一、[taskAffinity](https://developer.android.com/guide/topics/manifest/activity-element?hl=zh-cn#aff)
同一个应用中，默认 `taskAffinity`是一样的，都是包名，即具有关联性；除非单独指定一个值（字符串），这就没有关联了。

`taskAffinity` 值的规范：xxx.yyy，如果设置为xxx，就会导致该应用安装不上，提示错误：

> Installation failed with message `INSTALL_PARSE_FAILED_MANIFEST_MALFORMED`. It is possible that this issue is resolved by uninstalling an existing version of the apk if it is present, and then re-installing.

### 二、在一个应用中新起一个进程
`android:process=` ，如果是冒号（":"）开头，则是私有进程，如果是小写字母开头，则是全局进程；

设置全局进程时，值的规范是 xxx.yyy，如果是xxx，就会导致该应用安装不上，提示错误:

> Installation failed with message `INSTALL_PARSE_FAILED_MANIFEST_MALFORMED`. It is possible that this issue is resolved by uninstalling an existing version of the apk if it is present, and then re-installing.

### 三、启动模式
####1. standard (默认模式)
存放位置跟 `taskAffinity` 没有关系；

首先是判断启动该 `Activity` 的 `Activity` 的启动模式，如果是 `singleInstance`，则继续往前找，直到找到启动模式不是 `singleInstance` 的 `Activity`（假设此 `Activity` 是 `Activity_C`）,然后才开始以下操作：

- 新建一个该 `Activity` 实例，放在 `Activity_C` 所在任务栈的栈顶。

####2. singleTop
存放位置跟 `taskAffinity` 没有关系；

首先是判断启动该 `Activity` 的 `Activity` 的启动模式，如果是 `singleInstance`，则继续往前找，直到找到启动模式不是 `singleInstance` 的 `Activity`（假设此 `Activity` 是 `Activity_C`）,然后才开始以下判断：

检查 `Activity_C` 所在任务栈的栈顶：

- 如果是该 `Activity` 的实例，则复用该 `Activity` 的实例，且通过调用其 `onNewIntent()` 方法向其传 `Intent` 对象；
- 如果不是该 `Activity` 的实例，则新建一个该 `Activity` 的实例，放在 `Activity_C` 所在任务栈的栈顶；

####3. singleTask
首先是判断启动该 `Activity` 的 `Activity` 的启动模式，如果是 `singleInstance`，则继续往前找，直到找到启动模式不是 `singleInstance` 的 `Activity`（假设此 `Activity` 是 `Activity_C`）,然后才开始以下判断：

检查 `Activity_C` 所在任务栈中是否存在该 `Activity` 的实例：

- 存在该 `Activity` 的实例，则先把该 `Activity` 实例之上的任务（其他 `Activity` 实例）从 `Activity_C` 所在任务栈中弹出，然后复用该 `Activity` 实例，且通过调用其 `onNewIntent()` 方法向其传 `Intent` 对象；
- 不存在该 `Activity` 的实例，且该 `Activity` 的 `taskAffinity` 与 `Activity_C` 的 `taskAffinity` 相同，则会新建一个该 `Activity` 的实例，并压入 `Activity_C` 所在的任务栈，放在栈顶；
- 不存在该 `Activity` 的实例，且该 `Activity` 的 `taskAffinity` 与 `Activity_C` 的 `taskAffinity` 不同，则先新建一个任务栈来存放该 `Activity` 的实例。

####4. singleInstance
存放位置跟 `taskAffinity` 没有关系；

首先全局检查，判断是否存在该 `Activity` 的实例，如果有，则复用该 `Activity` 实例，且通过其 `onNewIntent()` 方法向其传 `Intent` 对象；

如果不存在，则新建一个任务栈来存在该 `Activity` 的实例，且该 `Activity` 实例始终是**该任务栈唯一仅有**的成员。

### 四、总结
1. `Activity` 存放在那个任务栈中，跟此 `Activity` 所属的进程没有关系，只跟 `launchModel` 和 `taskAffinity` 有关；
2. 当 `Activity` 的启动模式是 `singleTop` 、 `singleTask` 或者 `singleInstance` 的时候，记得必须要重写其 `onNewIntent()` 方法，并调用 `setIntent()` 方法，覆盖老的 `intent`；因为有时候 `Intent` 对象是通过 `onNewIntent()` 方法传递的，**完整的流程：`onNewIntent()` -> `onRestart()` -> `onStart()` -> `onResume()`**;


###五、`startActivityForResult` 失效的情况

```
Intent intent = new Intent(LaunchMode1Activity.this, LaunchMode3Activity.class);
intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
startActivityForResult(intent, 1);
```

利用上述方式启动 `Activity`，会造成 `LaunchMode1Activity#onActivityResult()` 在 `LaunchMode3Activity` 启动过程中就会调用，且 `resultCode` 是 `RESULT_CANCELED`，即`startActivityForResult` 失效。

**原因：**

添加了 `Intent.FLAG_ACTIVITY_NEW_TASK` 后，导致 `LaunchMode1Activity` 与 `LaunchMode3Activity` 不在同一个任务栈中，就会导致 `startActivityForResult` 提前结束，且失效。**即主要原因就是两个 `Activity` 不在同一个任务栈就导致 `startActivityForResult` 失效。**

####那当 `LaunchMode3Activity` 的 `launchMode` 设置成 `singleInstance`，是不是也会导致 `startActiviyForResult` 失效？？？

**实验：** android 6.0.1

```
<activity android:name=".launchmodel.LaunchMode3Activity"
    android:launchMode="singleInstance"
/>
```

**结论：**

`startActivityForResult` 并不会失效，但是 `singleInstance` 失效了，`LaunchMode1Activity` 与 `LaunchMode3Activity` 在同一个任务栈。

**总结：**

`Intent.FLAG_ACTIVITY_NEW_TASK` 会导致两个 `Activity` 不在同一个任务栈，因此导致 `startActivityForResult` 失效。

`startActivityForResult` 的前提条件是两个 `Activity` 要在同一个任务栈，因此它会导致 `launchMode` 与 `taskAffinity` 失效，即 `singleIntance` 与 `singleTask` 不起作用，尽管设置了 `singleIntance`，两个 `Activity` 仍然在同一个任务栈。


##Activity 异常销毁

####1. 什么情况 activity 会被异常销毁？

1. 系统由于内存不足会导致 `Activity` 被销毁；
2. 改变屏幕方向，`Activity` 会被销毁并重建；
3. 改变设备语言设定, 键盘弹出等。


####2. onSaveInstanceState() 和 onRestoreInstanceState() 方法

```
/**
 * Called to retrieve per-instance state from an activity before being killed
 * so that the state can be restored in {@link #onCreate} or
 * {@link #onRestoreInstanceState} (the {@link Bundle} populated by this method
 * will be passed to both).
 *
 * This method is called before an activity may be killed so that when it
 * comes back some time in the future it can restore its state.  For example,
 * if activity B is launched in front of activity A, and at some point activity
 * A is killed to reclaim resources, activity A will have a chance to save the
 * current state of its user interface via this method so that when the user
 * returns to activity A, the state of the user interface can be restored
 * via {@link #onCreate} or {@link #onRestoreInstanceState}.
 */
protected void onSaveInstanceState(@NonNull Bundle outState) {
}

/**
 * This method is called after {@link #onStart} when the activity is
 * being re-initialized from a previously saved state, given here in
 * <var>savedInstanceState</var>.  Most implementations will simply use {@link #onCreate}
 * to restore their state, but it is sometimes convenient to do it here
 * after all of the initialization has been done or to allow subclasses to
 * decide whether to use your default implementation.  The default
 * implementation of this method performs a restore of any view state that
 * had previously been frozen by {@link #onSaveInstanceState}.
 *
 * <p>This method is called between {@link #onStart} and
 * {@link #onPostCreate}.
 */
protected void onRestoreInstanceState(@NonNull Bundle savedInstanceState) {
}
```

**`onSaveInstanceState()` 方法和 `onRestoreInstanceState()` 方法不是成对调用的。**

####2.1 onSaveInstanceState() 方法的调用时机

`onSaveInstanceState()` 的调用遵循一个重要原则，当存在系统 **“未经你的许可”** 就销毁`activity`的**可能**，则 `onSaveInstanceState()` 会被系统调用。

当某个 `activity` 变得 **"容易"** 被系统销毁时，该 `activity` 的 `onSaveInstanceState()` 就会被执行，除非该 `activity` 是被用户主动销毁的，例如当用户按`BACK` 键的时候。

注意上面的双引号，何为 **"容易"**？意思就是说该activity还没有被销毁，而仅仅是一种可能性。这种可能性有哪些？

1. **当用户按下HOME键时：**系统不知道你按下 `HOME` 后要运行多少其他的程序，自然也不知道该 `activity` 是否会被销毁，因此就会调用 `onSaveInstanceState()` 方法；
2. 从最近程序中选择其他程序；
3. 按下电源按键（关闭屏幕显示）时；
4. 从当前 `activity` 中启动一个新的 `activity`，且该 `Activity` 不可见，即调用了 `onStop` 方法；该 `Activity` 方法的调用顺序：`onPause` -> `onSaveInstanceState()` -> `onStop`；
5. 横竖屏切换时。

以上五种情况下，都会调用 `onSaveInstanceState()` 方法，当再次启动时，不一定会调用 `onRestoreIntanceState()` 方法。

`onSaveInstanceState()` 的调用时机经常发生在 `onPause()` 或 `onStop()` 方法之前；经测试，`onSaveInstanceState()` 方法发生在 `onPause()` 方法之后，`onStop()` 方法之前。

####2.2 onRestoreIntanceState() 方法的调用时机

`onRestoreInstanceState()` 被调用的前提条件是: **在未经你的许可下，`activity` 确实被系统销毁了。**

当 `Activity` 退到后台（按 `home` 键、灭屏、跳转到其他程序等），都有可能因为系统内存不足而回收此 `Activity`，当发生了类似的情况，`onRestoreInstanceState()` 方法就会被调用。

**例1：**横竖屏切换，此时 `onSaveInstanceState()` 和 `onRestoreIntanceState()` 方法都会被调用。

**例2：**按 `home` 键退出，立即再回到该 `activity`，此时只会调用 `onSaveInstanceState()` 方法，不会调用 `onRestoreInstanceState()` 方法。

####3. FragmentActivity#onSaveInstanceState() 方法的实现

```
/**
 * Save all appropriate fragment state.
 */
@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    markFragmentsCreated();
    Parcelable p = mFragments.saveAllState();
    if (p != null) {
        outState.putParcelable(FRAGMENTS_TAG, p);
    }
    if (mPendingFragmentActivityResults.size() > 0) {
        outState.putInt(NEXT_CANDIDATE_REQUEST_INDEX_TAG, mNextCandidateRequestIndex);
        int[] requestCodes = new int[mPendingFragmentActivityResults.size()];
        String[] fragmentWhos = new String[mPendingFragmentActivityResults.size()];
        for (int i = 0; i < mPendingFragmentActivityResults.size(); i++) {
            requestCodes[i] = mPendingFragmentActivityResults.keyAt(i);
            fragmentWhos[i] = mPendingFragmentActivityResults.valueAt(i);
        }
        outState.putIntArray(ALLOCATED_REQUEST_INDICIES_TAG, requestCodes);
        outState.putStringArray(REQUEST_FRAGMENT_WHO_TAG, fragmentWhos);
    }
}
```

看代码可知，`Activity` 被系统异常回收后，会把所有的 `Fragment` 保存下来，当再次展示的时候，“可能” 会恢复保存的 `Fragment`；但是我们往往并不需要这些 `Fragment`，所以我们就可以在自己的 `Activity#onCreate()` 中这样做，如下：

```
@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    if (savedInstanceState != null){
        final String FRAGMENTS_TAG = "android:support:fragments";
        savedInstanceState.putParcelable(FRAGMENTS_TAG, null);
    }
    super.onCreate(savedInstanceState);
}
```

####4. View 的状态也是会被保存的

`Activity` 在调用 `onSaveInstanceState()` 的时候，也会调用 `View#onSaveInstanceState()` 对 `View` 的状态进行保存，在 `Activity#onRestoreInstanceState()` 方法中也会调用 `View#onRestoreInstanceState()` 方法。

**想要保存 `View` 的状态，必须为此 `View` 指定一个 `id`，否则无法保存。且此 `id` 在此 `Activity` 中是唯一的，否则就会被后保存的相同 `id` 的 `View` 的状态覆盖。**

##Activity、WindowManagerService、ViewRootImpl 的关系

参考 Android 9.0 的源码。

####1. 启动 `Activity` 的入口

**`ActivityThread#performLaunchActivity()`:**

```
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {=
    ContextImpl appContext = createBaseContextForActivity(r);
    Activity activity = null;
    try {
        java.lang.ClassLoader cl = appContext.getClassLoader();
        
        // 新建一个 activity 对象
        activity = mInstrumentation.newActivity(
                cl, component.getClassName(), r.intent);
    } catch (Exception e) {
    }
    try {
        Application app = r.packageInfo.makeApplication(false, mInstrumentation);
        if (activity != null) {
            
            appContext.setOuterContext(activity);
            
            //调用 Activity 的 attach() 方法
            activity.attach(appContext, this, getInstrumentation(), r.token,
                    r.ident, app, r.intent, r.activityInfo, title, r.parent,
                    r.embeddedID, r.lastNonConfigurationInstances, config,
                    r.referrer, r.voiceInteractor, window, r.configCallback);
         
            //调用 Activity 的 onCreate() 方法
            if (r.isPersistable()) {
                mInstrumentation.callActivityOnCreate(activity, r.state, r.persistentState);
            } else {
                mInstrumentation.callActivityOnCreate(activity, r.state);
            }
        }
    } catch (SuperNotCalledException e) {
        throw e;
    } catch (Exception e) {
    }
    return activity;
}
```

1. 创建 `Activity` 对象；
2. 调用 `Activity#attach()` 方法；
3. 调用 `Instrumentation#callActivityOnCreate` 方法，从而调用 `Activity#onCreate()` 
方法。

####2. 先看 `Activity#attach()` 方法

```
final void attach(Context context, ActivityThread aThread,
                  Instrumentation instr, IBinder token, int ident,
                  Application application, Intent intent, ActivityInfo info,
                  CharSequence title, Activity parent, String id,
                  NonConfigurationInstances lastNonConfigurationInstances,
                  Configuration config, String referrer, IVoiceInteractor voiceInteractor,
                  Window window, ActivityConfigCallback activityConfigCallback) {
    mWindow = new PhoneWindow(this, window, activityConfigCallback);
 
    mUiThread = Thread.currentThread();
    mWindow.setWindowManager(
            (WindowManager)context.getSystemService(Context.WINDOW_SERVICE),
            mToken, mComponent.flattenToString(),
            (info.flags & ActivityInfo.FLAG_HARDWARE_ACCELERATED) != 0);
    mWindowManager = mWindow.getWindowManager();
}
```

1. 创建 `PhoneWindow` 对象；
2. 获取 `WindowManager`，并保存在创建出的 `PhoneWindow` 对象中。

此 `WindowManager` 是一个 `WindowManagerImpl` 对象，`WindowManagerImpl` 是通过 `WindowManagerGlobal` 完成交互的。

####3. `Activity#onCreate()` 方法

一般情况下在 `Activity#onCreate()` 方法中会调用 `setContentView()` 方法，此方法中会初始化 `DecorView` 等。

###4. `ActivityThread#handleResumeActivity()` 方法

```
public void handleResumeActivity(IBinder token, boolean finalStateRequest, boolean isForward,
                                 String reason) {
   
    // TODO Push resumeArgs into the activity for consideration
    final ActivityClientRecord r = performResumeActivity(token, finalStateRequest, reason);
    if (r == null) {
        // We didn't actually resume the activity, so skipping any follow-up actions.
        return;
    }
    final Activity a = r.activity;
    if (r.window == null && !a.mFinished && willBeVisible) {
        r.window = r.activity.getWindow();
        View decor = r.window.getDecorView();
        decor.setVisibility(View.INVISIBLE);
        ViewManager wm = a.getWindowManager();
        WindowManager.LayoutParams l = r.window.getAttributes();
        l.type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION;
        
        if (a.mVisibleFromClient) {
            if (!a.mWindowAdded) {
                a.mWindowAdded = true;
                
                //很关键，此处就是去创建 `ViewRootImpl` 对象
                wm.addView(decor, l);
            }
        }
    }
}
```

经过重重调用，最后走到此方法。

1. `wm.addView(decor, l)` 就是把 `View` 添加到屏幕上。

####5. `WindowManager#addView()`

上面提到过，此 `WindowManager` 是一个 `WindowMangerImpl` 对象，其 `addView()` 方法如下：

```
@Override
public void addView(@NonNull View view, @NonNull ViewGroup.LayoutParams params) {
    applyDefaultToken(params);
    mGlobal.addView(view, params, mContext.getDisplay(), mParentWindow);
}
```

`mGlobal` 是一个 `WindowManagerGlobal` 对象，其 `addView()` 方法如下：

```
public void addView(View view, ViewGroup.LayoutParams params,
                    Display display, Window parentWindow) {
    final WindowManager.LayoutParams wparams = (WindowManager.LayoutParams) params;
 
    ViewRootImpl root;
    View panelParentView = null;
    synchronized (mLock) {
   
        // If this is a panel window, then find the window it is being
        // attached to for future reference.
        if (wparams.type >= WindowManager.LayoutParams.FIRST_SUB_WINDOW &&
                wparams.type <= WindowManager.LayoutParams.LAST_SUB_WINDOW) {
            final int count = mViews.size();
            for (int i = 0; i < count; i++) {
                if (mRoots.get(i).mWindow.asBinder() == wparams.token) {
                    panelParentView = mViews.get(i);
                }
            }
        }
        
        //创建 ViewRootImpl
        root = new ViewRootImpl(view.getContext(), display);
        
        view.setLayoutParams(wparams);
        mViews.add(view);
        mRoots.add(root);
        mParams.add(wparams);
        // do this last because it fires off messages to start doing things
        try {
            root.setView(view, wparams, panelParentView);
        } catch (RuntimeException e) {
            // BadTokenException or InvalidDisplayException, clean up.
            if (index >= 0) {
                removeViewLocked(index, true);
            }
            throw e;
        }
    }
}
```

可以看到此时创建了 `ViewRootImpl` 对象，并调用了其 `setView()` 方法，并最后调用了 `doTraversal()` 方法，开始绘制 `View`。

**主要流程如下：**

![](images/views/ViewRootImpl的创建.jpg)

**总结：**

`ViewRootImpl` 是在 `Activity#onResume()` 方法之后创建的。















