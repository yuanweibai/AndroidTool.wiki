## Android OOM 分析

`OOM` 全称 `OutOfMemory`，内存溢出。

当程序申请一块大小为 `x` 的内存时，虚拟机剩余的内存大小不足 `x` 时，此时就会造成内存溢出，错误信息如下：

```

main(1)
java.lang.OutOfMemoryError

Failed to allocate a 1518 byte allocation with 16777120 free bytes and 59MB until OOM; failed due to fragmentation (required continguous free 131072 bytes for a new buffer where largest contiguous free 94208 bytes)

java.lang.AbstractStringBuilder.enlargeBuffer(AbstractStringBuilder.java:95)
java.lang.AbstractStringBuilder.append0(AbstractStringBuilder.java:133)
java.lang.StringBuilder.append(StringBuilder.java:124)
org.json.JSONStringer.string(JSONStringer.java:344)
......
```

上述信息表明，程序要申请一个大小为 `131072 bytes` 的连续内存，但是虚拟机剩余最大的连续内存是 `94208 bytes`，因此无法满足程序的需求，就抛出了 `OOM` 异常。

**根本原因：**

程序申请的内存过大，而是剩余的内存不足；而往往**内存泄漏**就会导致程序占用的内存越来越大，最后导致剩余的内存不足，从而引发 `OOM`。

当然，如果程序申请一个很大很大的内存，只要超过剩余内存，也会发生 `OOM`，这属于极端例子了。

**什么是内存泄漏？**

内存泄漏指程序中的垃圾无法被虚拟机回收。假如一个没有用的对象（垃圾对象），由于其被长生命周期的对象引用着，导致虚拟机无法回收此对象，这就造成了**内存泄漏**。

**内存泄漏的原因：**

**长生命周期**的对象持有**短生命周期**对象的引用。

##内存泄漏的场景

###一、 非 `Application` 类型的 `Context` 造成的内存泄漏

`Application` 类型的 `Context` 的生命周期是最长的，跟程序的生命周期一样长，因此它不会造成内存泄漏。


**场景1：**定义了静态的 `Activity`、`Fragment`、`View`等直接持有 `Context` 对象的引用或者间接持有 `Context` 对象的引用的对象。

```
private static Activity sActivity; 
private static Fragment sFragment;
private static View sView;

//赋值步骤省略
```

静态变量的生命周期是跟程序一样长，因此就会导致这些 `Activity`、`Fragment`、`View` 无法被虚拟机回收，**这就造成了内存泄漏**。

跟静态变量类似的，还有 **单例**、**`Application`**，这些长生命周期的，都不能引用短生命周期的对象。

**场景2：** 定义了静态的 `Drawable` 对象，并设置给一个 `View`。

在 `Android 4.0` 之前会造成内存泄漏，但是在 `Android 4.0` 之后就不会了。

```
private static Drawable sDrawable;

@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_any_thing_layout);
    ImageView imageView = findViewById(R.id.image_view);
    
    if (sDrawable == null) {
        sDrawable = getResources().getDrawable(R.drawable.solon);
    }
    
    imageView.setImageDrawable(sDrawable);
}
```

关键在于 `ImageView#setImageDrawable()` 方法，其内部会调用 `ImageView#updateDrawable()` 方法，如下：

```
private void updateDrawable(Drawable d) {
    if (mDrawable != null) {
        sameDrawable = mDrawable == d;
        mDrawable.setCallback(null);
    }
    mDrawable = d;
    if (d != null) {
        
        //关键代码
        d.setCallback(this);
    }
}
```

可以看到 `d.setCallback(this)`，这就导致 `Drawable` 持有了该 `View` 的引用。

`Drwable#setCallback()` 方法：

```
public final void setCallback(@Nullable Callback cb) {
    mCallback = cb != null ? new WeakReference<>(cb) : null;
}
```

进一步查看 `setCallback()` 源码得知，`View` 是作为一个**弱引用**被 `Drawable` 持有的，**因此这不会导致内存泄漏**。

`Android 4.0` 之前是**强引用**，`Android 4.0` 及其以后就改成 **弱引用**了。因此在 `Android 4.0` 之前会造成内存泄漏，但是在 `Android 4.0` 之后就不会了。

###二、监听器造成的内存泄漏

通常我们会在 `Activity`、`Fragment`、`View` 中注册一些监听器，这些监听器都会持有当前对象的引用，如果在当前对象销毁的时候，没有取消这些监听器，就会造成内存泄漏。

当然，如果监听器的生命周期比监听对象的生命周期都短，那就不会造成内存泄漏；反之，就会造成内存泄漏。

**场景1：** 广播的动态注册，一定要在 `onStop()` 或者 `onDestroy()` 中 `unregisterReceiver()`。

**场景2：**`Service` 的绑定，一定要在 `onStop()` 或者 `onDestroy()` 中 `unbindService()`。

###三、非静态的内部类造成的内存泄漏

**非静态的内部类会隐式的持有外部类对象的引用。**

当一个内部类对象被另一个长生命周期的对象所持有，则这个长生命周期的对象也会间接的持有外部类对象，这就导致外部类对象无法被回收，造成了内存泄漏。

**场景1：** 在 `Activity` 中定义一个 `Handler`，并周期性的发送一个延迟消息。

```
 private Handler handler = new Handler() {
     @Override
     public void handleMessage(@NonNull Message msg) {
         //do something......
     }
 };
```

由于此 `Handler` 是一个非静态的匿名内部类，因此它会持有该 `Activity` 的引用。

当周期性的发送一个延迟消息（`message`）后，该 `message` 对象持有该 `Handler` 的引用，且该 `message` 会存放在 `MessageQueue` 对象中，因此 `MessageQueue` 持有 `message` 的引用，且 `MessageQueue` 又被 `Looper` 所持有；因此 `Looper` 间接的持有该 `Activity` 的引用，这就造成了该 `Activity` 无法被回收，从而造成了内存泄漏。

**场景2：** 一个长生命周期的线程，如下：

```
new Thread(new Runnable() {
    @Override
    public void run() {
        try {
            Thread.sleep(TimeUnit.SECONDS.toMillis(40));
        } catch (Exception e) {
            e.printStackTrace();
        }
        //do some thing......
    }
}).start();
```

在 `Activity` 中开启一个线程，此线程需要 40秒 的时间才能执行，`Runnable` 对象持有外部类对象的引用，因此当 `Activity` 销毁时，此线程还没有执行完，就会导致此 `Activity` 无法被回收，造成内存泄漏。

**解决方案：**

1. 使用静态的内部类代替非静态的内部类，静态内部类中使用弱引用的方式引用外部类对象。
2. 在外部类对象销毁的时候，主动移除内部类对象的所有引用。

###四、Handler 造成的内存泄漏

在上述已经说明了 `Handler` 造成内存泄漏的一种场景。

本质就是 `Looper` 是一个长生命周期的对象，`Looper` 持有 `MessageQueue` 的引用，因此在 `MessageQueue` 中的消息持有其他对象，那这些对象在销毁的时候，就无法销毁了，这就造成了内存泄漏。

`Handler` 发送消息的方式除了 `Handler#sendMessage(Message)` 之外，还有 `Handler#post(Runnable)`。

采用 `post()` 方式时，往往会这样写：

```
handler.post(new Runnable() {
    @Override
    public void run() {
    }
});
```
此时的 `Runnable` 对象也是一个匿名内部类，它也会持有外部类对象的引用，当此消息一直在 `MessageQueue` 中，也会造成内存泄漏。

**`Message` 的生命周期如下：**

![](images/OOM/message_lifecycle.jpg)

在回收进消息池之前，会解除 `Message` 引用的所有对象，代码如下：

```
void recycleUnchecked() {
    // Mark the message as in use while it remains in the recycled object pool.
    // Clear out all other details.
    flags = FLAG_IN_USE;
    what = 0;
    arg1 = 0;
    arg2 = 0;
    obj = null;
    replyTo = null;
    sendingUid = UID_NONE;
    workSourceUid = UID_NONE;
    when = 0;
    target = null;
    callback = null;
    data = null;
    synchronized (sPoolSync) {
        if (sPoolSize < MAX_POOL_SIZE) {
            next = sPool;
            sPool = this;
            sPoolSize++;
        }
    }
}
```

**解决方法：**

在当前对象销毁的时候，把关于该 `Handler` 的消息全部移除。

假如当前对象是 `Activity`，那可以在 `Activity#onStop()` 方法中移除所有消息，代码如下：

```
@Override
protected void onStop() {
    super.onStop();
    stopSendMessage(); // 停止发送消息
    handler.removeCallbacksAndMessages(null); //移除 MessageQueue 中所有关于该 Handler 的消息
}
```

**备注：`Looper` 是如何处理 `Message`的？**

`Looper` 是跟着线程走的，每个线程的 `Looper` 是独有的，相互独立，互不影响，我们以 `HandlerThread` 为例。

`HandlerThread` 就是一个具有 `Handler` 机制的 `Thread`；在 `run()` 方法创建了 `Looper`。

当调用 `HandlerThread#start()` 方法之后，此 `Looper` 就开始无限循环从 `MessageQueue` 中取消息，并处理，如下：

```
for (;;) {
    Message msg = queue.next(); // 在 MessageQueue 中没有新的消息时, 阻塞当前线程
    if (msg == null) {
        return;
    }
    msg.target.dispatchMessage(msg);
    msg.recycleUnchecked();
}
```

**备注：**

`MessageQueue` 中会持有一条消息的引用，当 `MessageQueue` 中没有新的消息时，当前线程就会被阻塞；**同时上一条被回收的消息会暂时被当前`MessageQueue` 持有，间接的被 `Looper` 持有，即 `message` 虽然被清空内容，并放入消息池了，但是仍然被当前 `Looper` 所持有，直到 `message` 再次被赋值。**


###五、DialogFragment 造成的内存泄漏

[记一次 DialogFragment 造成的内存泄漏](https://juejin.im/entry/6844904001515831310)

本质上还是由于 `Handler` 造成的内存泄漏。

造成 `DialogFragment` 内存泄漏的代码主要是在 `DialogFragment#onActivityCreated()` 方法中，源码如下：

```
public void onActivityCreated(@Nullable Bundle savedInstanceState) {
    super.onActivityCreated(savedInstanceState);
    if (this.mShowsDialog) {
       
        // 关键代码，mDialog 是一个 Dialog 对象
        this.mDialog.setOnCancelListener(this);
        this.mDialog.setOnDismissListener(this);  
    }
}
```

`Dialog#setOnDismissListener()` 方法的源码：

```
public void setOnDismissListener(@Nullable OnDismissListener listener) {
    if (mCancelAndDismissTaken != null) {
        throw new IllegalStateException(
                "OnDismissListener is already taken by "
                + mCancelAndDismissTaken + " and can not be replaced.");
    }
    if (listener != null) {
        mDismissMessage = mListenersHandler.obtainMessage(DISMISS, listener);
    } else {
        mDismissMessage = null;
    }
}
```

1. 可以看到，`mListenersHandler` 是一个 `Handler` 对象，在 `Dialog` 的构造方法中创建的；
2. 利用传进去的 `listener` 构造了一个 `mDismissMessage` 对象，即`Message.obj` 指向了当前的 `DialogFragment`；此时仅仅是构造，还没发送到 `MessageQueue` 中。
2. 在 `DialogFragment#onDestroyView()` 方法中，会调用 `Dialog#dismiss()` 方法，此方法最后会调用一个 `Dialog#sendDismissMessage()`，源码如下：

```
private void sendDismissMessage() {
    if (mDismissMessage != null) {
        // Obtain a new message so this dialog can be re-used
        Message.obtain(mDismissMessage).sendToTarget();
    }
}
```

可以看到，根据 `mDismissMessage` 复制了一个一样的 `Message` 对象，然后发送出去；这样做的目的请看注释。

复制的 `Message` 对象会被发出去，并很快就会执行，执行后，就会解除此 `Message` 引用的所有对象，因此此 `Message` 并不会造成内存泄漏。

`mDismissMessage` 是一值被 `Dialog` 所持有，并不会发出去，因此它不会被解除引用的所有对象。

`mDismissMessage` 赋值的时候，是从消息池取的，刚好取到的是一个被**已经阻塞的 `HandlerThread`** 所持有的消息。因此 `HandlerThread` 持有 `Message` 的引用，`Message` 持有 `DialogFragment` 的引用，所以 `DialogFragment` 就无法被回收，这就造成了内存泄漏。

**总结：**

`Dialog` 中有三个 `Message` 类型的成员变量，因此在使用 `DialogFragment` 时，应避免给这三个 `Message` 类型的成员变量赋值。

**禁止在 `DialogFragment` 中调用以下三个方法。**

```
public void setOnCancelListener(@Nullable OnCancelListener listener) {
    if (listener != null) {
        mCancelMessage = mListenersHandler.obtainMessage(CANCEL, listener);
    } else {
        mCancelMessage = null;
    }
}

public void setOnDismissListener(@Nullable OnDismissListener listener) {
    if (listener != null) {
        mDismissMessage = mListenersHandler.obtainMessage(DISMISS, listener);
    } else {
        mDismissMessage = null;
    }
}

public void setOnShowListener(@Nullable OnShowListener listener) {
    if (listener != null) {
        mShowMessage = mListenersHandler.obtainMessage(SHOW, listener);
    } else {
        mShowMessage = null;
    }
}
```

**解决方案：**

####1. 重写 `DialogFragment#onActivityCreate()` 方法，使得 `super.onActivityCreated()` 方法不执行 `Dialog#setOnCancelListener()` 和 `Dialog#setOnDismissListener()` 方法。

```
@Override
public void onActivityCreated(Bundle savedInstanceState) {

    if (getShowsDialog()) {
        setShowsDialog(false);
    }
    super.onActivityCreated(savedInstanceState);
    setShowsDialog(true);
    dialog = getDialog();
    View view = getView();
    if (view != null) {
        if (view.getParent() != null) {
            PigFarmException.handleException("DialogFragment can not be attached to a container view");
        }
        dialog.setContentView(view);
    }
    final Activity activity = getActivity();
    if (activity != null) {
        dialog.setOwnerActivity(activity);
    }
    if (savedInstanceState != null) {
        Bundle state = savedInstanceState.getBundle("android:savedDialogState");
        if (state != null) {
            dialog.onRestoreInstanceState(state);
        }
    }
}
```

####2. 重写 `DialogFragment#onCreateDialog()` 方法，返回自己实现的 `Dialog`，自己实现的 `Dialog` 如下：

```
public class MyDialog extends Dialog {
    public MyDialog(@NonNull Context context) {
        super(context);
    }
    @Override
    public void setOnCancelListener(@Nullable OnCancelListener listener) {
        // 空实现
    }
    @Override
    public void setOnDismissListener(@Nullable OnDismissListener listener) {
        // 空实现
    }
    @Override
    public void setOnShowListener(@Nullable OnShowListener listener) {
        // 空实现
    }
}
```

如上所示，三个方法都必须是空实现。

**上述解决内存泄漏的方法会导致的问题：**

上述两种解决方法会导致 `DialogFragment` 通过 `back` 物理键销毁的时候销毁不了，即表现如下：

>1. 显示一个 DialogFragment
>2. 按 back 物理键，DialogFragment 消失
>3. 跳转到其他 Activity，再返回当前 Activity
>4. 发现刚刚弹出的 DialogFragment 又出现了

为了解决此问题，我们需要在 `DialogFragment` 中监听 `back` 物理键，具体方法如下：

```
@Override
public void onActivityCreated(Bundle savedInstanceState) {
    super.onActivityCreated(savedInstanceState);
    
    getDialog().setOnKeyListener((dialogInterface, keyCode, keyEvent) -> {
        if (keyEvent.getAction() == KeyEvent.ACTION_UP && keyCode == KeyEvent.KEYCODE_BACK) {
            onBackPressed(); // 此方法是自己定义的，自己实现
            return true;
        }
        return false;
    });
}
```

在 `onBackPressed()` 方法中写自己的逻辑，销毁 `DialogFragment`。

###六、动画造成的内存泄漏

当写出一个**时间特长**或者**周期性**的动画，就有可能会造成内存泄漏。

在当前对象销毁的时候，要记得把这些动画 `cancel`，否则就会造成内存泄漏。


###七、资源未关闭造成的内存泄漏

对于 `File`、`Cursor`、`Stream` 等资源的使用，应当使用完立即 `close` 掉，且在 `Activity`   销毁时，强制关闭这些资源。否则就可能造成内存泄漏。

###八、AppCompatDelegate 造成的内存溢出

[Android OOM案例分析](https://tech.meituan.com/2017/04/14/oom-analysis.html)

`AppCompatDelegate#setCompatVectorFromResourcesEnabled(boolean enabled)`

>Sets whether vector drawables on older platforms (< API 21) can be used within DrawableContainer resources.
>
>This feature defaults to disabled, since enabling it can cause issues with memory usage, and problems updating Configuration instances. If you update the configuration manually, then you probably do not want to enable this. You have been warned.

默认是 `false`，当设置为 `true` 时会造成额外的内存使用，并可能导致 `OOM`，还会导致更新配置时出问题。

##分析 LeakCanary 的栈信息

![](images/OOM/memory_leak_stack_msg.jpeg)

上图就是 `LeakCanary` 捕获的内存泄漏的栈信息。

**头部：** 矩形圈起来的部分

```
open Heap Dump

......

Library Leak: instance field
android.os.Message#obj
```

关键信息：`Library Leak`，表明了内存泄漏的位置是 `Message#obj`。

**栈信息：**

从栈信息也可以看到，`HandlerThread` -> `Message#obj` -> `BaseDialogFragment`

因此，我们就要查看在 `BaseDialogFragment` 中有没有用到 `Message` 对象，包括 `BaseDialogFragment` 的父类，及其成员变量。

##总结

**内存泄漏的本质：**

长生命周期的对象持有短生命周期对象的引用。

**长生命周期的对象：**

1. 静态变量；
2. 单例；
3. `Appliation` 实例；
4. 线程，`run()` 方法执行时间长，则此线程的生命周期就长；
5. `Looper`，尤其是主线程的 `Looper`，这跟程序的生命周期一样长；`Looper` 可以由 `Looper#quit()` 方法控制其生命周期。`Looper` 持有 `MessageQueue` 的引用，因此 `MessageQueue` 的生命周期跟 `Looper` 的生命周期一样长；

**特殊的长生命周期对象：**

特殊的局部变量

```
public static void loop() {
    for (;;) {
        Message msg = queue.next(); // 在 MessageQueue 中没有新的消息时, 阻塞当前线程
        if (msg == null) {
            return;
        }
        msg.target.dispatchMessage(msg);
        msg.recycleUnchecked();
    }
}
```

可以看到在此方法中，有一个无限循环，当 `queue.next()` 阻塞时，会导致上一个局部变量 `msg` 对象回收不了，且此 `msg` 对象一直被当前线程所持有，直到下次重新赋值为止。

从而得出一个**结论：**局部变量只有在该方法执行完，或者该局部变量被重新赋值之后，才会变成垃圾对象，被虚拟机回收，否则该局部变量对象就一直被当前线程所持有。


##手机系统给应用分配的内存

**获取手机内存分配情况的方法：**

```
object Devices {

    fun logMemoryInfo() {
        val rt = Runtime.getRuntime()
        val maxMemory = rt.maxMemory() / (1024 * 1024)
        Log.e("App-MaxMemory:", maxMemory.toString())
        val activityManager: ActivityManager = (ToolApplication.getContext().getSystemService(Context.ACTIVITY_SERVICE)) as ActivityManager
        Log.e("App-MemoryClass:", activityManager.memoryClass.toString())
        Log.e("App-LargeMemoryClass:", activityManager.largeMemoryClass.toString())


        val memoryInfo = ActivityManager.MemoryInfo()
        activityManager.getMemoryInfo(memoryInfo)
        Log.e("System-totalMemory:", (memoryInfo.totalMem / (1024 * 1024)).toString())
        Log.e("System-availMemory:", (memoryInfo.availMem / (1024 * 1024)).toString())
        Log.e("System-threshold:", (memoryInfo.threshold / (1024 * 1024)).toString())
        Log.e("System-lowMemory:", memoryInfo.lowMemory.toString())
    }
}
```

`Xiaomi-MI-MAX-Android-7.1.1` 的内存分配情况
```
当前应用的内存情况
E/App-MaxMemory: 512 ------代表当前应用可以用的最大内存，超过此内存就会 OOM
E/App-MemoryClass: 192 ----- 未开启 largeHeap  的最大内存
E/App-LargeMemoryClass: 512 ------- 开启 largeHeap  的最大内存

手机系统的总内存情况
E/System-totalMemory: 3596 ----- 系统的总内存大小
E/System-availMemory: 1720 ----- 目前系统可用的总内存大小
E/System-threshold:  216  ----- 当可用内存低于此值时，系统就会进入低内存模式运行
E/System-lowMemory: false ----- 目前系统是不是处于低内存模式
```

`HUAWEI-Android-10` 的内存分配情况
```
当前应用的内存情况
E/App-MaxMemory:: 512
E/App-MemoryClass:: 384
E/App-LargeMemoryClass:: 512

手机系统的总内存情况
E/System-totalMemory:: 5639
E/System-availMemory:: 2669
E/System-threshold:: 216
E/System-lowMemory:: false
```

**开启 largeHeap 的方法：**

```
<application
        ...
        android:largeHeap="true"
        ...>
        ...
</application>
```

**总结：**

正常情况下，系统给应用分配的内存时 192M、384M等，但不超过 512M。当开启 largeHeap 后，最大内存是 512M，超过此值就会内存溢出（OOM）。

##图片占用的内存大小

JVM 中的图片占用的内存大小：

**公式：**

```
JVM 中占用的内存 ＝ bitmap的宽 ＊ bitmap 的高 ＊ 单位像素在 JVM 内存中占用的字节数；
```
图片在 **硬盘** 上占用的大小 **不等于** JVM 中占用的内存大小。往往图片在 JVM 中占用的内存要大很多。

###一、单位像素在 JVM 内存中占用的字节数

单位像素在 JVM 内存中占用的字节数与图片的色彩模式有关系，色彩模式分为`A-alpha`、`R-red`、`G-green`、`B-blue`，即透明度、红、绿、蓝。

此色彩模式由 `BitmapFactory.Options#inPreferredConfig` 决定，共有如下六个值：

1. `Bitmap.Config.ALPHA_8`: 只有透明度，单位像素占用8位（8 bit），即一个字节（1 B） 
2. `Bitmap.Config.RGB_565`: 没有透明度，只有红、绿、蓝色彩通道，单位像素占用16位（5+6+5），即2个字节（2 B）
3. `Bitmap.Config.ARGB_4444`: 单位像素占用16位（4+4+4+4），即2个字节（2B），但是此值在 API 19 以上就遗弃了，自动转成 `Bitmap.Config.ARGB_8888`
4. `Bitmap.Config.ARGB_8888`: 单位像素占用32位（8+8+8+8），即4个字节（4B）
5. `Bitmap.Config.RGBA_F16`: 单位像素占用8个字节，此值一般不用
6. `Bitmap.Config.HARDWARE`: 此值也一般用不到

Android 在加载图片时，默认情况下，都是采用 `Bitmap.Config.ARGB_8888` 模式，所以**默认情况下，单位像素占用的内存大小就是4个字节。**

**举例：**

如一个图片是 1080*1920，则默认情况下，在 JVM 中占用的内存大小如下：

```
1080*1920*4 = 8294400 字节 = 8100KB = 7.91M
```

因此在一个标准屏（1080*1920）的手机上，跟手机屏一样大小的图，在 JVM 内存中占用的大小就是 **7.91M**，这是很可怕的，系统最多给整个应用分配的内存才是 **512M**。

###二、优化方案

####2.1 利用 BitmapFactory 创建 Bitmap 的情况

**正常创建：**

```
val bitmap = BitmapFactory.decodeResource(resources, R.drawable.test_big_picture)
```
这种方法采用的色彩格式是默认的，即 `Bitmap.Config.ARGB_8888`，因此单位像素占用 4个字节。

**改进：**

```
val options = BitmapFactory.Options()
options.inPreferredConfig = Bitmap.Config.RGB_565
val bitmap = BitmapFactory.decodeResource(resources, R.drawable.test_big_picture, options)
```
此方法是规定了色彩格式是 `Bitmap.Config.RGB_565`，其他格式我们也用不到了， `Bitmap.Config.ARGB_4444` 在 API 19 以上就被遗弃了，不能用了，设置成 `Bitmap.Config.ARGB_4444` 不管用，会自动转成 `Bitmap.Config.ARGB_8888`。

`Bitmap.Config.RGB_565` 适合在没有透明度的情况下，如果图片有透明度，则会自动转成 `Bitmap.Config.ARGB_8888`。

**扩展：**

当一个有透明度的图片，其实我们不需要透明度，可以给此图片加个白色底或者黑色底，此时我们可以这样做，如下：

```
public static Bitmap getBitmap() {
    Bitmap bitmap = BitmapFactory.decodeResource(PigFarmApplication.getContext().getResources(), R.drawable.pig_1);
    
    Bitmap convertedBitmap = Bitmap.createBitmap(bitmap.getWidth(), bitmap.getHeight(), Bitmap.Config.RGB_565);
    //创建一个画布
    Canvas canvas = new Canvas(convertedBitmap);
    Paint paint = new Paint();
    
    //黑色底
    paint.setColor(Color.BLACK);
    canvas.drawBitmap(bitmap, 0, 0, paint);
    bitmap.recycle();
    return convertedBitmap;
}
```

####2.2 Glide 加载图片的情况

Glide 默认是采用 `Bitmap.Config.ARGB_8888` 色彩格式的，即单位像素占用 4个字节。因此可以更改此色彩模式，方法如下：

```
@GlideModule
public class PigFarmGlideModule extends AppGlideModule {
 
    @Override
    public void applyOptions(@NonNull Context context, GlideBuilder builder) {
 
        RequestOptions requestOptions = new RequestOptions();
        requestOptions.diskCacheStrategy(DiskCacheStrategy.AUTOMATIC)
                .dontAnimate()
                .dontTransform()
                .format(DecodeFormat.PREFER_RGB_565);
        builder.setDefaultRequestOptions(requestOptions);
    }
}
```

但是在 Android 8.0 以上，`DecodeFormat.PREFER_RGB_565` 不会在用了，详情看注释，如下：

```
   * <p>On Android O+, this format will will use ARGB_8888 only when it's not possible to use
   * {@link android.graphics.Bitmap.Config#HARDWARE}.
   */
  PREFER_RGB_565;
```

####2.3 调整 Bitmap 的大小防止OOM

图片的宽和高缩小，占用的内存大小就会跟着缩小。

**通过 Matrix 来缩放图片：**

```
fun getScaledBitmap(bitmap: Bitmap, width: Int, height: Int): Bitmap {
    val w = bitmap.width
    val h = bitmap.height
    val matrix = Matrix()
    val scaleW = width.toFloat() / w
    val scaleH = height.toFloat() / h
    matrix.postScale(scaleW, scaleH)
    return Bitmap.createBitmap(bitmap, 0, 0, w, h, matrix, true)
}
```
此方案可以放大也可以缩小，也可以以任意比例放大缩小。

**通过 BitmapFactory.Options 来缩小图片：**

```
fun getScaledBitmap(resId: Int): Bitmap {
    val options = BitmapFactory.Options()
    //长和宽变位原来的四分之一
    options.inSampleSize = 4
    options.inPreferredConfig = Bitmap.Config.RGB_565
    return BitmapFactory.decodeResource(ToolApplication.getContext().resources, resId, options)
}
```
此方案只能缩小，不能放大，关键是由 Options.inSampleSize 来决定的，此参数的官方解释如下：

```
/**
 * If set to a value > 1, requests the decoder to subsample the original
 * image, returning a smaller image to save memory. The sample size is
 * the number of pixels in either dimension that correspond to a single
 * pixel in the decoded bitmap. For example, inSampleSize == 4 returns
 * an image that is 1/4 the width/height of the original, and 1/16 the
 * number of pixels. Any value <= 1 is treated the same as 1. Note: the
 * decoder uses a final value based on powers of 2, any other value will
 * be rounded down to the nearest power of 2.
 */
public int inSampleSize;
```
翻译过来就是 inSampleSize 只能大于等于1，否则就按1来处理，且必须是2的整数倍，否则就会向下取最接近的2的整数倍的数，如下：

> inSampleSize = 0，最终就按 1 来处理
> 
> inSampleSize = 3, 最终就按 2 来处理
> 
> inSampleSize = 7, 最终就按 6 来处理
> 
> inSampleSize = 10, 这是正确的写法，最终也是按 10 来处理

inSampleSize 代表的是宽和高分别缩小为原来的 1/inSampleSize，如下：

> 原图：width = 100, height = 400
> 
> inSampleSize = 4
> 
> 缩小后的图：width = 25，height = 100

**扩展：**

`Options#inJustDecodeBounds = true` 属性可以提高性能，如下：

```
/**
 * If set to true, the decoder will return null (no bitmap), but
 * the <code>out...</code> fields will still be set, allowing the caller to
 * query the bitmap without having to allocate the memory for its pixels.
 */
public boolean inJustDecodeBounds;
```

翻译过来就是不创建 Bitmap，也能获取到此 Bitmap 的宽和高，如下：

```
val options = BitmapFactory.Options()
options.inJustDecodeBounds = true
val bitmap = BitmapFactory.decodeResource(ToolApplication.getContext().resources, resId, options) // 此时获取的 bitmap 等于 null
val width = options.outWidth    // 图片的宽
val height = options.outHeight  // 图片的高
```

**在 xml 中指定 ImageView 的宽高，会不会改变 Bitmap 的大小？**

答案：不会

1. ImageView 先通过 resId 获取到 BitmapDrawable，此时在内存中已经加载了该图片，且该图片是原始大小；
2. ImageView 在绘制的时候，会根据 scaleType 来定义一个 Matrix ，从而利用 canvas.concat(matrix) 方法，来缩放图片。

总结：图片的宽高不会因为 ImageView 的宽高而改变，在内存中始终存在一份原始大小的图片。

