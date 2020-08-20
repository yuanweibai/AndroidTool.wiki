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

不在程序申请的内存过大，而是剩余的内存不足；而往往**内存泄漏**就会导致程序占用的内存越来越大，最后导致剩余的内存不足，从而引发 `OOM`。

当然，如果程序申请一个很大很大的内存，只要超过剩余内存，也会发生 `OOM`，这属于极端例子了。

**什么是内存泄漏？**

内存泄漏指程序中的垃圾无法被虚拟机回收。假如一个没有用的对象（垃圾对象），由于其被长生命周期的对象引用着，导致虚拟机无法回收此对象，这就造成了**内存泄漏**。

**内存泄漏的原因：**

**长生命周期**的对象持有**短生命周期**对象的引用。

##内存泄漏的场景

###一、 非 `Application` 类型的 `Context` 造成的内存泄漏

`Application` 类型的 `Context` 的生命周期是最长的，跟程序的生命周一样长，因此它不会造成内存泄漏。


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

当 `MessageQueue` 中没有新的消息时，当前线程就会被阻塞；**同时上一条被回收的消息会暂时被当前`Looper` 持有，即 `msg` 虽然被清空内容，并放入消息池了，但是仍然被当前 `Looper` 所持有，直到 `msg` 再次被赋值。**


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


