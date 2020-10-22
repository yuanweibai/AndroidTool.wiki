## BroadcastReceiver

###一、简介 

BroadcastReceiver是四大组件之一，BroadcastReceiver中就只有一个onReceive(Context context, Intent intent)方法，主要用于接收消息。

在发送消息的时候，是通过BroadcastReceiver注册时的action值来查找对应的BroadcastReceiver的；不同的BroadcastReceiver可以添加相同的action，所以在消息发出去后，接收消息的BroadcastReceiver不止一个。

onReceive()是在当前进程的主线程中执行的，所以不能执行耗时的任务；

###二、使用方法

定义一个类，直接继承BroadcastReceiver，重写其onReceive(Context context,Intent intent)方法即可；在使用之前需要注册。

###三、BroadcastReceiver的注册方式

####1、静态注册：

静态注册是指直接在AndroidManifest.xml文件中注册，注册时需要为其添加action，action的值是自己定义的字符串，未来发送消息的时候，就是通过此action来查找对应的BroadcastReceiver的；

静态注册的BroadcastReceiver是不可以手动注销的，但是也不需要手动注销，**因为每接收一次消息，都会新建一个BroadcastReceiver，**当onReceive()方法执行完后，此BroadcastReceiver的实例对象就处于不活跃的状态，随时都可能被系统回收；

####2、动态注册：

动态注册是指在自己需要的时候注册，不需要的时候，就注销此BroadcastReceiver，如：

```
IntentFilter filter = new IntentFilter();
filter.addAction(“myAction”);

BroadcastReceiver myReceiver = new MyReceiver(); // MyReceiver继承BroadcastReceiver
context.registerReceiver(myReceiver,filter);
```

注销BroadcastReceiver: 

```
context.unRegisterReceiver(myReceiver);
```
                         
**动态注册的BroadcastReceiver 的生命周期相对要长，取决于什么时候注销此BroadcastReceiver。**

###四、广播的发送方式

所有的广播都是通过 `Action` 来发送的，我们通过构造一个 `Intent` 来携带此 `Action`。`Action` 是注册的时候定好的。

####4.1 Context#sendBroadcast(Intent intent)

最普通的发送广播的方式，`Intent` 携带了必须的 `Action`，同时还可以携带一些需要传递的数据。

####4.2 Context#sendBroadcast(Intent intent, String receiverPermission) 

带权限的发送，需要接收方的应用具备 `receiverPermission` 权限才可以接收，接收方的应用需要通过 `<uses-permission>` 标签来声明权限。该权限可以是系统定义好的权限，也可以是自定义的权限。

####4.3 Context#sendOrderedBroadcast(Intent intent,String receiverPermission) 

发送有序广播，需要接收方的应用具备 `receiverPermission` 权限才可以接收，接收方的应用需要通过 `<uses-permission>` 标签来声明权限。该权限可以是系统定义好的权限，也可以是自定义的权限。

`receiverPermission` 等于 `null`，代表不需要任何权限。

###五、生命周期

####5.1 静态注册的BroadcastReceiver

其生命周期跟onReceive(Context context, Intent intent)方法的执行时间有关；

当接收到消息时，创建具有此action的BroadcastReceiver的实例对象，开始执行onReceive()方法，当onReceive()方法执行完后，此实例对象就处于不活跃的状态，随时都有可能被系统gc回收；**当有新的消息来时，就又会创建一个新的BroadcastReceiver 的实例对象。**

因此当一个进程中只有一个BroadcastReceiver组件时，当该BroadcastReceiver的onReceive()方法执行完后，该BroadcastReceiver对象就可能被回收，此时该进程也就可能被回收了；

####5.2 静态注册的BroadcastReceiver可能导致的问题

#####1. 非静态的成员变量永远都是初始值

由于每次接收到消息，都是新建一个BroadcastReceiver的实例对象，所以其非静态的成员变量都是初始值。

#####2. 非静态的成员变量可能导致内存溢出（OOM）

如：有个Handler的成员变量handler，然后初始化放在onReceive()方法中，

```
HandlerThread handlerThread = new HandlerThread();
handlerThread.start();
handler = new Handler(handlerThread.getLooper());
```

此时必然会引起内存溢出，这是因为HandlerThread是一个不会主动死掉的线程，其中有个Looper，陷入了死循环，一直去消息队列中取消息，这就导致这个线程不会主动死掉，那就不会被系统回收了，那这样每接收一次消息，就会创建一个BroadcastReceiver的实例对象，就会创建一个handler，就会创建一个不会死的线程HandlerThread，那内存早晚都会溢出，抛出OOM异常；

**解决方法：**

把成员变量定义成静态的，把静态成员变量的初始化操作放在静态代码块中；这样就只有一块内存来保存静态成员变量了；
   
#####3、如果在onReceive()方法中执行异步操作，可能没有执行完，该进程就被杀掉了

在onReceive()方法中执行异步操作时，当onReceive()方法执行完，即此BroadcastReceiver的实例对象不活跃了，随时可能被系统回收，但此异步操作还在执行，那如果此时该进程中没有活跃的组件了，那系统就可能回收此进程，那这样的话，异步操作的任务就完成不了了；

**解决方法：目前不推荐使用 Service了，android 8.0 以上 Service 必须是前台 Service**

用service来代替异步操作，且用MyApplication.getApplicationContext().startService()方法来启动一个service，记得要用全局context，还要记得不要用bindService()（猜想：因为没有时机去unBindService()，不是的吧？，context.startService（）之后，若context退出时，service还在继续运行，直到调用了stopService(),而context.bindService（）之后，Context若退出，系统会自动调用unbindService（））；也可以用IntentService来代替Service;

####5.3 动态注册的BroadcastReceiver

动态注册的BroadcastReceiver在不需要的时候，必须手动注销掉，即其生命周期就是从注册到注销。

动态注册的BroadcastReceiver接收消息时，不会去新建BroadcastReceiver的实例对象，因为在注册的时候，已经创建好了；所以每次接收消息都是同一个对象。

###六、广播种类

我们发送一条广播，但是广播的接收器有可能不止一个，只有具有对应的action的广播接收器都可以接受此广播；

####6.1 普通广播

context.sendBroadcast(Intent intent)，此方法用于发送普通广播；

普通广播就是完全异步的，发出去后，如果有多个接收器的话，并不能保证那个接收器先接收到此广播；

优点： 就是效率高，完全异步，onReceive()方法中怎么处理消息都不会影响到其他广播器；

猜想：BroadcastReceiver接收消息的顺序跟BroadcastReceiver的注册顺序有一定的关系
 
实验证明：似乎并不是异步的，第一个注册的BroadcastReceiver的onReceive()方法中，延迟20秒，如果是异步的，那其他的BroadcastReceiver应该接收到广播了，但是事实上并没有接收到，只有当20秒后，第一个BroadcastReceiver的onReceive()方法执行完后，下一个BroadcastReceiver才接收到广播；

####6.2 有序广播

有序广播指的是接收广播的广播器有一定的顺序，且当一个广播器处理完之后，才会传给下一个广播；

使用方法：

context.sendOrderedBroadcast(Intent intent, String receiverPermission)；
context.sendOrderedBroadcast(Intent intent,String receiverPermission, …….);

receiverPermission代表的是接收此广播的应用所必须要有的权限；此权限为**一般权限**，只需要在 AndroidManifest.xml 中定义并声明就可以了。

如果不需要权限的话，可以把receiverPermission 设置为null；代表所有的应用都可以收到此广播。

如果需要的话，就需要自定义权限，如：

```
<permission
   android:name="com.example.baiyuanwei.broadcast.dd"
   android:label="@string/app_name"
   android:permissionGroup="@string/app_name"
   android:protectionLevel="normal"></permission>
```
                                             
**声明此权限：**

```
<uses-permission android:name="com.example.baiyuanwei.broadcast.dd"></uses-permission>
```

备注：不需要在<receiver></receiver>标签中声明android:permission的；     

**决定其顺序的因素有两个：优先级（priority）、注册顺序**

#####1. 优先级（priority）：
如： 

```
 <receiver android:name=".FirstBroadcastReceiver">
      <intent-filter android:priority="5">
          <action android:name="com.my_broadcast"></action>
      </intent-filter>
 </receive>
```

上述代码中的android:priority=“5”代表此BroadcastReceiver的优先级为5，值越大，优先级越高，优先级的范围：-1000 ~ 1000;

#####2、注册顺序：

在优先级相等的情况下，越先注册，越先接收到广播；
 
**接收顺序主要是由优先级决定的，优先级越高，越先接收；当优先级相等时，则由注册顺序决定，先注册者先接收。**
                     
**特点：**

1. 有序广播是同步的，即一个广播器处理完，才会传给下一个广播器；
2. 接收有序广播的广播器可以终止广播的传输，即在onReceive()方法中调用abortBroadcast()方法，就可以终止广播的传输了；普通广播如果调用abortBroadcast()会抛出异常，但是不影响其他广播器；
3. 广播接收器可以通过setResultExtras(Bundle bundle)方法来给后续的广播接收器传递消息，后续的广播接收器是通过getResultExtras(boolean makeMap)来获取消息的（makeMap 传false就可以）；后续的广播接收器指的不是下一个，指的是后续所有的广播接收器；

**缺点：** 效率低

####6.3 粘性广播

粘性广播指的是当发出一个粘性广播时，如果没有注册接收此广播的广播接收器，那此粘性广播并不会消失，会一直在消息队列中等待接收它的广播接收器，当接收此广播的广播接收器注册了，就会把此粘性广播发给广播接收器；

**使用方法：**

```
context.sendStickyBroadcast(Intent intent);
```
**权限：**

使用粘性广播必须声明权限：`android.Manifest.permission.BROADCAST_STICKY`；

**备注：**粘性广播似乎过时了；

**总结：**

一般来说，当广播接收器中的onReceive()方法执行时间超过10秒，系统在资源不足时，有可能将其结束掉，或不让其执行；但是粘性广播没有这个限制，粘性广播的intent会一直保持到广播结束；但是一般也不可能让onReceive()方法执行10秒，那这属于耗时操作了，这就需要放到子线程去做了。

###七、前/后台广播

[Broadcast之前/后台广播队列](https://juejin.im/post/6844903737803472903)

ActivityManagerService 中有两个广播队列：mFgBroadcastQueue 和 mBgBroadcastQueue。他们都是 BroadcastQueue 的实例，只不过是初始化的参数不一致。如下：

```
//ActivityManagerService.java
static final int BROADCAST_FG_TIMEOUT = 10 * 1000;
static final int BROADCAST_BG_TIMEOUT = 60 * 1000;

public ActivityManagerService(Context systemContext){
    //...
    mFgBroadcastQueue = new BroadcastQueue(this, 
                                    mHandler,
                                    "foreground",
                                    BROADCAST_FG_TIMEOUT,
                                    false);
    mBgBroadcastQueue = new BroadcastQueue(this,
                                    mHandler,
                                    "background",
                                    BROADCAST_BG_TIMEOUT,
                                    true);
    //...
}
```

针对不同的 Intent，ActivityManagerService 会选用不同的广播序列，相关的逻辑在 broadcastQueueForIntent 方法中，如下：

```
//ActivityManagerService.java
BroadcastQueue broadcastQueueForIntent(Intent intent) {
    final boolean isFg = (intent.getFlags() & Intent.FLAG_RECEIVER_FOREGROUND) != 0;
    //...
    return (isFg) ? mFgBroadcastQueue : mBgBroadcastQueue;
}
```

就是判断 Intent 是否包含 `FLAG_RECEIVER_FOREGROUND` 标志，如果是，就放在前台广播队列，即前台广播；否则就放在后台广播队列，即后台广播。

Intent 默认是不带 `FLAG_RECEIVER_FOREGROUND` 标志的，即默认都是后台广播。

**前台广播的优点：**

1. 接收者将被允许以前台优先级运行；
2. 更短的时间间隔。

**发送一个前台广播的例子：**

```
Intent intent = new Intent(ACTION);
intent.setPackage(getPackageName());
intent.addFlags(Intent.FLAG_RECEIVER_FOREGROUND);
sendBroadcast(intent);
```

###八、通过权限限制广播

您可以通过权限将广播限定到拥有特定权限的一组应用。您可以对广播的发送器或接收器施加限制。

####8.1 带权限的发送

当您调用 sendBroadcast(Intent, String) 或 sendOrderedBroadcast(Intent, String, BroadcastReceiver, Handler, int, String, Bundle) 时，可以指定权限参数。接收器若要接收此广播，则必须通过其清单中的 标记请求该权限（如果存在危险，则会被授予该权限）。例如，以下代码会发送广播：

```
sendBroadcast(new Intent("com.example.NOTIFY"), Manifest.permission.SEND_SMS);
```

要接收此广播，接收方应用必须请求如下权限：

```
<uses-permission android:name="android.permission.SEND_SMS"/>
```

您可以指定现有的系统权限（如 SEND_SMS），也可以使用 <permission> 元素定义自定义权限。

注意：自定义权限将在安装应用时注册。定义自定义权限的应用必须在使用自定义权限的应用之前安装。

####8.2 带权限的接收

如果您在注册广播接收器时指定了权限参数（通过 `registerReceiver(BroadcastReceiver, IntentFilter, String, Handler)` 或清单中的 `<receiver>` 标记指定），则广播方必须通过其清单中的 `<uses-permission>` 标记请求该权限（如果存在危险，则会被授予该权限），才能向该接收器发送 `Intent`。

例如，假设您的接收方应用具有如下所示的清单声明的接收器：

```
<receiver android:name=".MyBroadcastReceiver"
          android:permission="android.permission.SEND_SMS">
          <intent-filter>
              <action android:name="android.intent.action.AIRPLANE_MODE"/>
          </intent-filter>
</receiver>
```

那么，发送方应用必须请求如下权限，才能向这些接收器发送广播：

```
<uses-permission android:name="android.permission.SEND_SMS"/>
```

## Android 8.0 对 BroadcastReceiver 的限制

###一、简介

[Android 8.0 对 BroadcastReceiver 限制的官方文档](https://developer.android.com/about/versions/oreo/background)

[隐式广播例外情况](https://developer.android.com/guide/components/broadcast-exceptions)

当把 `targetSdkVersion` 设置成 **`26`** 时，`Android 8.0` 及其以上的机子就会对 `BroadcastReceiver` 进行限制，如下：

**无法只通过 `action` 来发送广播。即无法发送隐式广播，除非有签名权限或者添加 `Component`。而且大多数的系统广播无法接收到了，能接收到的广播请看上述【隐式广播例外情况】。**

此限制仅针对**静态注册**的广播，**动态注册**的广播不受任何影响。

静态注册的广播：

```
<receiver android:name=".receiver.TestBroadcastReceiver">
    <intent-filter>
        <action android:name="com.example.normal.receiver" />
    </intent-filter>
</receiver>
```

###二、添加 `Component`

**普通的发送广播的方式：**

```
Intent intent = new Intent("com.example.normal.receiver");
intent.putExtra("extra", "AndroidTool");
sendBroadcast(intent);
```
此方式在 `Android 8.0` 及其以上是无法发送广播的。

**带有 `Component` 的发送广播的方式：**

```
Intent intent = new Intent("com.example.normal.receiver");
intent.setComponent(new ComponentName(BroadcastActivity.this, TestBroadcastReceiver.class));
intent.putExtra("extra", "AndroidTool");
sendBroadcast(intent);
```

此方式就是构造一个 `ComponentName` 对象，来指定具体的 `BroadcastReceiver`，然后让此 `Intent` 对象携带此 `ComponentName` 对象，就能明确的指定是哪个 `BroadcastReceiver` 了，就可以发送广播了，也不会打扰其它应用。

此方式是可以在 `Android 8.0` 及其以上发送广播的。

###三、添加 `PackageName`


**带有 `PackageName` 的发送广播的方式：**

```
Intent intent = new Intent("com.example.normal.receiver");
intent.setPackage(getPackageName());
intent.putExtra("extra", "AndroidTool");
sendBroadcast(intent);
```

`PackageName` 指的就是该应用的包名，并不是 `BroadcastReceiver` 的路径。

`PackageName` 可以通过 `Context#getPackageName()` 来获取。

此 `PackageName` 不能随便写，必须是指定的应用包名，系统将会通过此包名去寻找对应的 `BroadcastReceiver`。

此方式是可以在 `Android 8.0` 及其以上发送广播的。


###四、添加签名权限

####4.1 定义签名权限

```
<permission
    android:name="android.tool.permission.TEST_BROADCAST_RECEIVER"
    android:protectionLevel="signature" />
```

必须是**签名权限（`signature`）**，其他类型的权限不管用。

####4.2 声明签名权限

在 `AndroidManifest.xml` 中的 `Application` 节点的外层，添加如下代码：

```
<uses-permission android:name="android.tool.permission.TEST_BROADCAST_RECEIVER" />
```

就跟其他权限一样的注册方式，用 `<uses-permission>` 来声明，而不是在 `<receiver>` 节点下声明。

####4.3 发送带有权限的广播

```
Intent intent = new Intent("com.example.normal.receiver");
intent.putExtra("keeeeeeee", 90);
sendBroadcast(intent, "android.tool.permission.TEST_BROADCAST_RECEIVER");
```

`Context` 提供了 `sendBroadcast(Intent intent, String receiverPermission) ` 方法，当具有 `receiverPermission` 权限的应用才能接收到此广播。

####总结

发送广播的时候，需要利用 `sendBroadcast(Intent intent, String receiverPermission) ` 方法，`receiverPermission` 就是接收该广播的应用必须具有的权限，也就是自定义的**签名权限**，且需要在 `AndroidManifest.xml` 中，利用 `<uses-permission>` 来声明，且必须是**签名权限**，其他权限都不行。

###五、非法手段

[参考](https://www.jianshu.com/p/5283ebc225d5?utm_source=oschina-app)

[BroadcastQueue.java](https://www.androidos.net.cn/android/9.0.0_r8/xref//frameworks/base/services/core/java/com/android/server/am/BroadcastQueue.java)

`Android 8`及其以上隐式广播被限制后，我们发现会输出以下 `log`:（记得要在 `logcat` 右上角选择**`no Filters`**）

```
 W/BroadcastQueue: Background execution not allowed: receiving Intent ....
```

因此就可以断定，广播是在 `BroadcastQueue` 中被拦截的。

有关 `BroadcastReceiver` 的限制是在 `BroadcastQueue.java` 中写的，我查看的是 `Android 9` 的源码，主要是在 `BroadcastQueue#processNextBroadcastLocked()` 方法中判断的，主要相关代码如下：

```
if (!skip) {
    final int allowed = mService.getAppStartModeLocked(
            info.activityInfo.applicationInfo.uid, info.activityInfo.packageName,
            info.activityInfo.applicationInfo.targetSdkVersion, -1, true, false, false);
    if (allowed != ActivityManager.APP_START_MODE_NORMAL) {
        // We won't allow this receiver to be launched if the app has been
        // completely disabled from launches, or it was not explicitly sent
        // to it and the app is in a state that should not receive it
        // (depending on how getAppStartModeLocked has determined that).
        if (allowed == ActivityManager.APP_START_MODE_DISABLED) {
            Slog.w(TAG, "Background execution disabled: receiving "
                    + r.intent + " to "
                    + component.flattenToShortString());
            skip = true;
        } else if (((r.intent.getFlags()&Intent.FLAG_RECEIVER_EXCLUDE_BACKGROUND) != 0)
                || (r.intent.getComponent() == null
                    && r.intent.getPackage() == null
                    && ((r.intent.getFlags()
                            & Intent.FLAG_RECEIVER_INCLUDE_BACKGROUND) == 0)
                    && !isSignaturePerm(r.requiredPermissions))) {
            mService.addBackgroundCheckViolationLocked(r.intent.getAction(),
                    component.getPackageName());
            Slog.w(TAG, "Background execution not allowed: receiving "
                    + r.intent + " to "
                    + component.flattenToShortString());
            skip = true;
        }
    }
}
```
变量 `r` 是一个 `BroadcastReceiver` 对象，`skip` 代表是否发送 `r`，当 `skip == true`，则不发送，跳过；当 `skip == false` 时，发送 `r`。

在上述代码中中提到了一个 `Intent.FLAG_RECEIVER_EXCLUDE_BACKGROUND`，此标志位代表该广播不会向后台应用发送，**则对应的有一个 `Intent.FLAG_RECEIVER_INCLUDE_BACKGROUND` 标志位**，只要有该标志位，就会向后台应用发送该广播，具体解释如下：

```
    /**
     * If set, the broadcast will always go to manifest receivers in background (cached
     * or not running) apps, regardless of whether that would be done by default.  By
     * default they will only receive broadcasts if the broadcast has specified an
     * explicit component or package name.
     *
     * NOTE: dumpstate uses this flag numerically, so when its value is changed
     * the broadcast code there must also be changed to match.
     *
     * @hide
     */
    public static final int FLAG_RECEIVER_INCLUDE_BACKGROUND = 0x01000000;
    /**
     * If set, the broadcast will never go to manifest receivers in background (cached
     * or not running) apps, regardless of whether that would be done by default.  By
     * default they will receive broadcasts if the broadcast has specified an
     * explicit component or package name.
     * @hide
     */
    public static final int FLAG_RECEIVER_EXCLUDE_BACKGROUND = 0x00800000;
```

####5.1 分析上述代码

```
r.intent.getFlags()&Intent.FLAG_RECEIVER_EXCLUDE_BACKGROUND) != 0
```
由于我们不会主动添加 `Intent.FLAG_RECEIVER_EXCLUDE_BACKGROUND`，因此 `r.intent.getFlags()&Intent.FLAG_RECEIVER_EXCLUDE_BACKGROUND)` 的结果是 **`0`**，因此此判断语句一直是 **`false`**。因此决定此广播是否发出去在后面的判断中，因为此语句与后面的判断语句是 **或** 的关系。

####5.2 分析上述代码

```
r.intent.getComponent() == null
```
只要 `r.intent.getComponent()` 不等于 `null`，`skip` 就不会等于 `true`了，则此广播就会发出去，因此就有了 **通过添加 `Component` 的方法来成功的发送广播。**

####5.3 分析上述代码

```
r.intent.getPackage() == null
```
只要 `r.intent.getPackage()` 不等于 `null`，`skip` 就不会等于 `true` 了，则此广播就会发出去，因此就有了**通过添加 `PackageName` 的方法来成功的发送广播。**

此 `PackageName` 不能随便写，必须是指定的应用包名，系统将会通过此包名去寻找对应的 `BroadcastReceiver`。

####5.4 分析上述代码

```
!isSignaturePerm(r.requiredPermissions)
```

只要是签名权限，`skip` 就不等于 `true` 了。

`r.requiredPermission` 就是通过 `sendBroadcast(Intent intent, String receiverPermission)` 发送的广播中的 `receiverPermission`，且此 `receiverPermission` 必须是**签名权限**，才可以发送该广播。

真正的权限判断也在 `BroadcastQueue#processNextBroadcastLocked()`，且在上述判断代码之前，如下：

```
if (!skip && info.activityInfo.applicationInfo.uid != Process.SYSTEM_UID &&
         r.requiredPermissions != null && r.requiredPermissions.length > 0) {
         for (int i = 0; i < r.requiredPermissions.length; i++) {
             String requiredPermission = r.requiredPermissions[i];
             try {
                 perm = AppGlobals.getPackageManager().
                         checkPermission(requiredPermission,
                                 info.activityInfo.applicationInfo.packageName,
                                 UserHandle
                                         .getUserId(info.activityInfo.applicationInfo.uid));
             } catch (RemoteException e) {
                 perm = PackageManager.PERMISSION_DENIED;
             }
             if (perm != PackageManager.PERMISSION_GRANTED) {
                 Slog.w(TAG, "Permission Denial: receiving "
                         + r.intent + " to "
                         + component.flattenToShortString()
                         + " requires " + requiredPermission
                         + " due to sender " + r.callerPackage
                         + " (uid " + r.callingUid + ")");
                 skip = true;
                 break;
             }
             int appOp = AppOpsManager.permissionToOpCode(requiredPermission);
             if (appOp != AppOpsManager.OP_NONE && appOp != r.appOp
                     && mService.mAppOpsService.noteOperation(appOp,
                     info.activityInfo.applicationInfo.uid, info.activityInfo.packageName)
                     != AppOpsManager.MODE_ALLOWED) {
                 Slog.w(TAG, "Appop Denial: receiving "
                         + r.intent + " to "
                         + component.flattenToShortString()
                         + " requires appop " + AppOpsManager.permissionToOp(
                         requiredPermission)
                         + " due to sender " + r.callerPackage
                         + " (uid " + r.callingUid + ")");
                 skip = true;
                 break;
             }
         }
     }
```

**因此我们就可以通过添加签名权限的方法来成功的发送广播。**

####5.5 分析上述代码----(非法手段)

```
(r.intent.getFlags()&Intent.FLAG_RECEIVER_INCLUDE_BACKGROUND) == 0
```

 因此我们只需要对 `Intent` 对象添加 `FLAG_RECEIVER_INCLUDE_BACKGROUND` 就不会导致 `skip == true`，但是由于 `Intent.FLAG_RECEIVER_INCLUDE_BACKGROUND` 是被隐藏的，我们无法调用，但是我们知道 `FLAG_RECEIVER_INCLUDE_BACKGROUND = 0x01000000`；所以我们就直接写值，如下：
 
 ```
 Intent intent = new Intent(ACTION);
 intent.putExtra("extra", "AndroidTool");
 intent.addFlags(0x01000000);
 sendBroadcast(intent);
 ```
因此该广播就可以在 `Android 8.0` 及其以上发送了。

此方式不安全，万一哪天系统把 `FLAG_RECEIVER_INCLUDE_BACKGROUND` 改成其他值，就不管用了，所以不推荐用。

