##Service 详解

###一、简介

`Service` 四大组件之一，是在后台运行的组件，它是没有 `UI` 的，`Service` 也是 `Context` 的子类，直接父类是 `ContextWrapper`，而 `activity` 的直接父类是 `ContextThemeWrapper`，而 `ContextThemeWrapper` 的直接父类是 `ContextWrapper`，`ContextWrapper` 的直接父类就是 `Context`;

`Service` 是 `android` 中实现程序后台运行的解决方案，非常适用于那些不需要与用户交互而且需要长期运行的任务；

`Service` 默认是运行在主进程、主线程的，如果要执行耗时任务，需开启子线程来完成，或者用`IntentService`；如果需要在单独的进程中执行，可以在 `AndroidManifest.xml` 文件中注册时指定 `android:process=":name"` 属性。

###二、Service 的生命周期

![](images/service/ServiceLifecycle.jpg)

####2.1 仅以 startService() 方式启动 Service

通过 `startService(Intent intent)` 方法启动的 `Service`，如果这个 `service` 还没有创建，就会去调用 `onCreate() -> onStartCommand()` 方法；如果这个service已经创建了，就不会去调用 `onCreate()` 方法了，只会调用 `onStartCommand()` 方法；

当调用 `stopService(Intent intent)` 方法时，会调用 `onDestroy()` 方法销毁 `service`，至此此 `service` 的生命周期就走完了，下次 `startService` 后，再次从 `onCreate()` 方法开始。

####2.2 仅以 bindService() 方式绑定 Service
           
通过 `bindService(Intent intent,ServiceConnection conn,int flags)` 方法绑定的`Service`，如果是首次绑定，就会调用 `onCreate() -> onBind()` 方法；**如果这个 `service` 已经绑定了，就会什么方法也不会调了**；

当调用 `unbindService(ServiceConnection conn)` 方法时，会调用 `onUnbind() -> onDestroy()` 方法销毁 `service`，至此此 `service` 的生命周期就走完了，下次 `bindService` 后，再次从 `onCreate()` 方法开始；

####2.3 startService() 与 bindService() 混着调用

混合型的生命周期：同一个service被startService() 、stopService()、bindService()、unbindService()四个方法乱整。

**启动的方式如下几种：**

* `startService()` ---> `bindService()`: `onCreate()` ---> `onStartCommand()` ---> `onBind()`

 如果是先调用 `stopService()`，后调用 `unbindService()`，情况如下：
 
 ---> `stopService()`: 什么方法也不会调用，因为此时 `service` 还处于绑定的状态
 
 ---> `unbindService()`: `onUnbind()` ---> `onDestroy()`
 
 如果是先调用 `unbindService()`，后调用 `stopService()`，情况如下：
 
 ---> `unbindService()`: `onUnbind()`
 
 ---> `stopService()`: `onDestroy()`

* `bindService()` ---> `startService()`: `onCreate()` ---> `onBind()` ---> `onStartCommand()`

 如果是先调用 `unbindService()`，后调用 `stopService()`，情况如下：
 
 ---> `unbindService()`: `onUnbind()`
 
 ---> `stopService()`: `onDestroy()`

 如果是先调用 `stopService()`，后调用 `unbindService()`，情况如下：
 
 ---> `stopService()`: 什么方法也不会调用，因为此时 `service` 还处于绑定的状态
 
 ---> `unbindService()`: `onUnbind()` ---> `onDestroy()`
 
**备注：**`stopService()` 与 `unbindService()` 方法必须都调了，该 `Service` 才会被销毁。

**特殊情况：**

前提条件：当 `startService()` 和 `bindService()` 方法都调用了，不管先后；`unbindService()` 和 `stopService()` 两个方法只调用一个，因此此 `service` 不会销毁，即不会走 `onDestroy()` 方法；

分情况讨论：

* 调用 `unbindService()` 方法，但是不调用 `stopService()` 方法:（`super.onUnbind()` 默认返回 `false`）

   此时调用 `unbindService()` 方法解绑该服务，会调用 `onUnbind()` 方法，如果 `onUnbind()` 返回 `false`，那然后此时在调用 `bindService()` 方法，绑定该 `service`，此时并不会调用 `bind()` 方法，且什么方法也不会调用；如果 `onUnbind()` 方法返回 `true`，就只会去调用 `onRebind()` 方法。
   
* 调用 `stopService()` 方法，但是不调用 `unbindService()` 方法:

   此时调用 `stopService()` 方法，什么方法也不会调用，那然后此时在调用 `startService()` 方法，此时由于 `service` 还活着，不会调用 `onCreate()` 方法，直接调用 `onStartCommand()` 方法。
   
**基本原则：**

1. 调用 `startService()` 或者 `bindService()` 后，如果此 `service` 已经创建了（不管是通过 `startService()` 创建的，还是通过 `bindService()` 创建的），就不会调用 `onCreate()` 方法，否则调用 `onCreate()` 方法；
2. 调了 `startService()`，如果想销毁此 `service`，就必须得调 `stopService()`，只有第一次调 `stopService` 是有效果的，以后多调是没有效果的，但也不会报错；
3. 如果在调 `stopService()` 方法之前，调用了 `bindService()` 方法，那此时调用 `stopService()` 方法，是不会走任何方法的，但是也是有效果的，此时当调用 `unbindService()` 方法时，会走`onUnbind() -> onDestroy()` 方法；
4. 调了 `bindService()`，如果想销毁此 `service`，就必须得调 `unbindService()`，只能调一次，否则会抛出异常；
5. 如果是在调用 `unbindService()` 方法之前调用了 `startService` 方法，那此时只会调用 `onUnbind()` 方法，要想销毁 `service` ，就必须得调用 `stopService()` 方法；
6. 每调用一次 `startService()`，就会执行一次 `onStartCommand()` 方法，不管 `service` 有没有创建；
7. 不管 `startService()` 方法调用了几次，销毁时，只调用一次 `stopService()` 方法即可；
8. `onBind()` 方法只会第一次调用 `bindService()` 方法时调用，后续不管重复调用多少次`bindService()`，都不会再次调用 `onBind()`，也不会调用其他方法，除非调用了`unbindService()`解除绑定，并销毁此 `service`，重新调用 `bindService()`,才会调用 `onBind()` 方法；
9. 如果没有调用 `bindService()`，就去调用 `unbindService()`，就会抛出异常;
10. 如果没有调用 `startService()`，就去调用 `stopService()` 是没有任何效果的，也不会抛出异常；

**总结：**

1. `service` 的整个生命过程就是从 `onCreate() -> onDestroy()`；
2. 通过 `bindService()` 启动的 `service` 依赖于启动它的 `context`，应在此 `context` 销毁的时候，解绑该 `service`，否则就会造成内存泄漏调用；
3. 通过 `startService()` 方法启动的 `service` 是独立的，不受启动该 `service` 组件的影响；
4. 当是一个 `activity` 绑定 `service` 时，此 `activity` 退出时，必须解绑该 `service`，否则就造成 `activity` 的内存泄漏了，这是因为还没有解绑 `service`，且此 `service` 还活着，所以导致此 `activity` 一直销毁不了。

###三、Service 关键方法

####3.1 ContextWrapper#bindService(Intent service, ServiceConnection conn, int flags) 方法

`flags` 有很多：

* `BIND_ABOVE_CLIENT`

   代表此 `service` 比绑定该 `service` 的组件 `A` 更重要，当内存不足时，会先杀死组件 `A` 所在的进程，然后才会轮到该 `service` 所在的进程；（不靠谱）
   
   不会自动创建 `service`，即不会回调 `service` 的生命周期方法；
   
* `BIND_ADJUST_WITH_ACTIVITY`
  
   如果绑定该 `service` 的是一个 `activity`，该 `service` 就会根据此 `Activity` 是否对用户可见，来改变自身的重要性（忽略其他 `flag` 的影响）；
   
   不会自动创建 `service`，即不会回调 `service` 的生命周期方法；
   
   此 `flag` 适用于绑定者是一个 `Activity`。

* `BIND_ALLOW_OOM_MANAGEMENT`

* `BIND_AUTO_CREATE`

   当发生绑定时，会自动创建 `service`，调用其生命周期方法；
   
* `BIND_EXTERNAL_SERVICE`

   使用该 `flag` 的 `service`，需要注册在另一个进程中；其他的不知道了。
   
* `BIND_IMPORTANT`

   **官方文档：**此 `flag` 代表该 `service` 是很重要的，如果是 `Activity-A` 绑定了该 `service`，如果 `Activity-A` 处于 `onResume()` 状态，那该 `service` 所在的进程为前台进程；而其他的 `flag` 最多把该 `service` 所在的进程提高到可见进程；（不靠谱）
   
   经过测试，通过 `BIND_AUTO_CREATE` 绑定的 `service`，只要 `Activity` 处于 `onResume` 状态，该 `service` 所在的进程就处于前台进程。
   
* `BIND_INCLUDE_CAPABILITIES`

   使两个进程具有相同的能力；

* `BIND_NOT_FOREGROUND`

   不允许该 `service` 所在的进程升级为前台进程；（不靠谱）

* `BIND_NOT_PERCEPTIBLE`

* `BIND_WAIVE_PRIORITY`

**总结：**

**`flag` 确实很多，但是正真用到的就是 `BIND_AUTO_CREATE`，其他的 `flag` 代表的意义要么不管用，要么 `BIND_AUTO_CREATE` 已经有了。**

*某些 `flag` 不管用，也可能是我测试的有问题，得在某些特定环境下才起作用。*

####3.2 Service#onBind()

`onBind()` 的方法是在以 `bindService()` 启动的时候调用的，此方法返回一个 `IBinder` 对象，此 `IBinder` 对象可以用作进程间通信，`AIDL` 就是利用 `onBind()` 方法返回 `IBinder` 对象的。

####3.3 Service#onStartCommand(Intent intent, int flags, int startId)

此方法是在以 `startService()` 方式启动的时候调用的；此方法是有返回值的，返回一个 `int` 型，代表当该 `service` 被系统杀死了，该 `service` 应该如何继续执行此任务，`sdk` 帮我们定义了一些返回值，如下：

* `START_NOT_STICKY`

  该 `service` 已经启动了，即调用了 `onStartCommand()` 方法，并返回 `START_NOT_STICKY`，那当 `service` 被系统杀死后，该 `service` 将不会自动重启，直到下次 `startService`；
  
  适用于一般的 `service`，即死就死了，无所谓；
  
* `START_STICKY`

  该 `service` 已经启动了，即调用了 `onStartCommand()` 方法，并返回 `START_STICKY`，那当该 `service` 被系统杀死后，过段时间，系统会尝试重新启动该 `service`，但是不会重新传递最后的 `intent` 对象，如果此时没有 `intent` 对象等待启动服务，系统就会传一个空的 `intent` 对象；
  
  `service` 第一次被异常杀死后会在 **5秒** 内重启，第二次被杀死会在 **10秒** 内重启，第三次会在 **20秒** 内重启，一旦在短时间内 `service` 被杀死达到 **5次**，则系统不再拉起。
  
  进程被取得 `Root` 权限的管理工具或系统工具通过 `forestop` 停止掉，无法重启。
  
  适用于无限期的工作，等待任务的到来，如音乐播放器的 `service`；
  
* `START_STICKY_COMPATIBILITY`

  兼容 `START_STICKY`，与 `START_STICKY` 的区别在于当 `service` 被系统杀死后，`START_STICKY` 会保证去重启该 `service` ，但是 `START_STICKY_COMPATIBILITY` 不能保证，有可能去重启，也有可能不会去重启；
  
* `START_REDELIVER_INTENT`

   该 `service` 已经启动了，即调用了 `onStartCommand()` 方法，并返回 `START_REDELIVER_INTENT `，那当该 `service` 被系统杀死后，系统会尝试重新启动该 `service`，并重新传递最后的 `intent` 对象，且等待的 `intent` 也会依次传递；
   
   适用于那些需要立即恢复正在执行的工作任务，如下载任务。
  
**总结：**

`START_NOT_STICKY` 是最常用的，退到后台后，无所谓 `service` 的死活；`START_STICKY` 和 `START_REDELIVER_INTENT` 可以用于保活机制，都是被系统杀死后，会去尝试重新启动该 `service`，*但是此功能在 `sdk>=26` 的机子上肯定不管用了。*

####3.4 Service#stopSelf(int startId)

该方法只有在 `startId` 是最新值的时候，`startId` 是在 `onStartCommand()` 方法中获取的，才会真正销毁 `Service`，并调用 `onDestroy()` 方法；如果 `startId` 是 `-1`，就会强制杀死该 `service`。

####3.5 Service#stopSelf() 

该方法内部就是调用 `stopSelf(-1)`， 就会直接销毁 `Service`，且调用 `onDestroy()` 方法。

####3.6 Service#stopSelfResult(int startId)

该方法与 `stopSelf(int startId)` 的区别就是该方法有返回值，代表是否销毁成功，而 `stopSelf(int startId)` 方法没有返回值。

####3.7 Service#onUnbind()

此方法在解绑的时候调用，且有返回值，此返回值控制着再次绑定已经解绑但是还活着的 `service` 会不会调用 `onRebind()` 方法，如果是 `true`，就会去调用，反之，不会；

如果是返回值是 `false`，再次去绑定一个已经解绑但是还活着的 `service` 的时候，就什么方法也不会调用。

####3.8 Service#onRebind()

此方法只有在 `onUnbind()` 方法返回 `true`，且再次去绑定一个已经解绑但是还活着的 `service` 的时候，才会调用此方法；且只调用 `onRebind()` 方法，没有调用 `onBind()` 方法。

####3.9 Service#startForeground(int id,Notification notifiation)

开启一个通知栏，使该 `service` 变成前台 `service`，使当前进程变成前台进程。

要注意的是 `android4.3` 之后 `Service#startForeground()` 会强制弹出通知栏，解决办法是再启动一个service和推送共用一个通知栏，然后stop这个service使得通知栏消失。

`Android 7.1` 之后 `google` 修复这个`bug`，目前没有解决办法。

* `sdk >= 26`: 8.0 以及 8.0 以上的机子

   在构造 `notification` 的时候，需要传入一个 `channelId`，此 `channelId` 是一个自己定义的字符串，如下：
   
   ```
   String channelId = "com.rango.androidtool.frontDeskNotification";
   NotificationChannel channel = new NotificationChannel(channelId, "rango", NotificationManager.IMPORTANCE_LOW);
   NotificationManager manager = (NotificationManager) getSystemService(NOTIFICATION_SERVICE);
   if (manager != null) {
       manager.createNotificationChannel(channel);
   }
Notification notification = new Notification.Builder(this, channelId)
        .setSmallIcon(R.drawable.test_3)
        .setContentTitle("Rango")
        .setContentText("Running....")
        .build();
startForeground(NOTIFICATION_ID, notification);
   ```
   
* `sdk < 26`: 8.0 以下的机子
  
  8.0 以下的机子可以直接使用默认的配置，如下：
  
  ```
  startForeground(NOTIFICATION_ID, new Notification())
  ```
  但是在某些国产机型上，此通知是显示不出来的，如小米7.1的机子。
  
  当然我们可以利用 `Notification.Builder` 来创建 `notification`，如下：
  
  ```
  Notification.Builder builder = new Notification.Builder(this);
builder.setSmallIcon(R.mipmap.ic_launcher);
builder.setContentTitle("FrontDeskService");
builder.setContentText("Service is running...");
startForeground(NOTIFICATION_ID, builder.build());
  ``` 

####3.10 Service#stopForeground(boolean removeNotification)

使**前台 `service`** 变成**后台 `service`**，`removeNotification` 代表是否要移除通知，如果是 `false`，则此 `servcie` 变成后台 `service`，但是通知不会移除；如果是 `true`，则此 `service` 变成后台 `service`，同时移除通知。

###四、Service 的分类

`Service` 分为 **`前台Service`**和 **`后台Service`**。前台 `service` 在通知栏中是有用户可见的通知，而后台 `service` 没有。

`service` 还可以分为**本地 `service`**和**远程 `service`**。本地 `service` 是在主应用程序在同一个进程中，而远程 `service` 是运行在另一个进程中（跟主应用程序不同的进程）。

###五、IntentService

`IntentService` 是 `HandlerThread` 与 `Service` 的结合。需要继承 `IntentService`，实现其 `onHandleIntent` 方法，且必须通过 `startService()` 方法来启动该 `Service`，不能通过 `bindService()` 方法绑定。

**`Service#stopSelf(int startId)` 方法只有在 `startId` 是最新值的时候，才会真正销毁 `Service`，并调用 `onDestroy()` 方法；`stopSelf()` 或 `stopSelf(-1)` 就会直接销毁 `Service`，且调用 `onDestroy()` 方法。**

`IntentService` 中调用的 `stopSelf(int startId)` 方法，**这因为如此`IntentService` 才可以在一个生命周期内处理多个请求**。在上一个请求还没有处理完之前，发送下一个请求，这样 `onStartCommand()` 方法再次被调用，`startId` 更新，因此上一个请求中执行 `stopSelf(int startId)` 无效，`IntentService` 这就实现了在一个生命周期内处理多个请求。

**优点：**

1. 任务是串行的，需要排队，不会存在线程安全的问题；
2. 一个生命周期内可以执行多个请求，即当上一个请求还没有执行完时，发送下一个请求；当最后一个请求执行完时，还没有新的请求，就会销毁 `Service`，调用 `onDestroy()` 方法。

**缺点：**

线程的优先级默认是 `Process#THREAD_PRIORITY_DEFAULT`，与 `UI线程` 的优先级一样，且不能更改。

**备注：**

Android 8.0 及以上由于对后台 `service` 的限制，`IntentService` 已经不能用了，因为当应用处于后台时，无法使用 `startService()` 来启动该 `service`。但是可以把 `IntentService` 改造成前台 `service` 或者使用 `JobIntentService` 来代替。

### 六、Android 漏洞

####1. 在不改变 `service` 的级别的前提下，取消前台 `service` 通知的方法

在利用前台 `service` 保活的时候，我们并不想让用户看到前台 `service` 的通知，可以利用新起一个 `service`，在此 `service` 的 `onStartCommand()` 方法中创建一个相同 `notification_id` 的通知，然后在取消此通知，并销毁此 `service`，就可以取消保活 `service` 的通知，且此保活 `service` 仍然是前台 `service`。

关键代码如下：`FrontDeskService` 就是用于保活的 `service`

```
Notification.Builder builder = new Notification.Builder(this);
builder.setSmallIcon(R.mipmap.ic_launcher);
builder.setContentTitle("FrontDeskService");
builder.setContentText("Service is running...");

// 覆盖 FrontDeskService 的通知
startForeground(FrontDeskService.NOTIFICATION_ID, builder.build());

new Thread(new Runnable() {
    @Override public void run() {
        
        // 取消CancelNotificationService的通知
        stopForeground(true);
        stopSelf();
    }
}).start();
```

**`Android 7.1` 之后 `google` 修复这个`bug`，目前没有解决办法。**

##8.0 以上对 service 的限制

[官方文档](https://developer.android.com/about/versions/oreo/background?hl=zh-cn)

主要是针对后台运行的 `service` 做了限制。只有当 `targetSdkVersion` 大于等于 `26` 时，才开始限制，否则就不会限制。

此限制只针对 `startService`，对 `bindService` 没有任何影响，不管是后台还是前台都可以绑定 `service`。**官方文档有说明。**

**前台与后台的定义如下：**

* 具有可见 Activity（不管该 Activity 已启动（`onResume()`）还是已暂停（`onPause()`））。
* 具有前台 `Service`。
* 另一个前台应用已关联到该应用（不管是通过绑定到其中一个 `Service`，还是通过使用其中一个内容提供程序）。 例如，如果另一个前台应用绑定到该应用的 `Service`，那么该应用处于前台。

如果以上条件均不满足，应用将被视为处于后台。

当应用处于前台时，不受影响。进入后台时，**在一定时间内(经过测试，灭屏后5分钟左右)**，应用仍可以创建和使用 `servcie`。在该时间过后，应用将被视为处于**空闲状态**，此时，系统停止应用所有的 `service`，就像 `service` 已经调用了 `stopSelf()` 一样，且不能通过 `startService()`  方法创建 `service`。

**测试：**

机型：`Smartisan DE106 Android 8.1.0`

测试方法：启动应用，给一个按钮设置一个监听，点击此按钮后，`5分钟` 后通过 `startService` 启动一个 `service`；然后点击该按钮，点击 `home` 键，启动微信，灭屏。

测试结果：启动 `service` 失败，并抛出异常，如下：

```
   java.lang.IllegalStateException: Not allowed to start service Intent { cmp=rango.tool.androidtool/.service.TestService }: app is in background uid UidRecord{d72eb15 u0a116 LAST bg:+4m58s931ms idle change: procs:1 seq(0, SmtFlags:00,0)}
        at android.app.ContextImpl.startServiceCommon(ContextImpl.java:1540)
        at android.app.ContextImpl.startService(ContextImpl.java:1496)
        at android.content.ContextWrapper.startService(ContextWrapper.java:650)
        at rango.tool.androidtool.experiments.activity.ServiceActivity$1.run(ServiceActivity.java:63)
        at android.os.Handler.handleCallback(Handler.java:790)
        at android.os.Handler.dispatchMessage(Handler.java:99)
        at android.os.Looper.loop(Looper.java:167)
        at android.app.ActivityThread.main(ActivityThread.java:7145)
        at java.lang.reflect.Method.invoke(Native Method)
        at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438)
```

**结论：**

`8.0` 及其以上，当应用退到后台一定时间之后（可能是5分钟左右），系统不允许后台应用创建后台 `service`，即不允许调用 `startService()` 方法启动 `service`，否则会报 `crash`，如上所述。

####解决方案

因此，`Android 8.0` 引入了一种全新的方法 `Context#startForegroundService()`，当应用处于后台时，调用此方法启动一个前台 `service`，当应用处于前台时，就无所谓了。

调用 `startForegroundService()` 后，必须要在 **`5秒`** 之内调用 `startForeground()` 方法，把 `service` 变成前台 `service`，否则系统将会停止该 `service` 并发生 `ANR`。

`startForeground()` 最好是放在 `onStartCommand()` 方法中，这是因为连续多次调用 `startService()` 方法，`onCreate()` 只有在创建的时候才会调用，而 `onStartCommand()` 每次都会调用；有时候在 `onStartCommand()` 中调用 `startFroeground()` 可能会晚，即此时已超过了 **`5秒`**，则可以同时在 `onCreate()` 和 `onStartCommand()` 方法中调用 `startForeground()` 方法。

**`IntentService` 也因此受到了限制，可以用 `JobIntentService` 来代替。**