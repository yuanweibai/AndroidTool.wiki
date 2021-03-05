## Android 发生 ANR 场景解析

[说说Android中的ANR](https://droidyue.com/blog/2015/07/18/anr-in-android/)

[理解Android ANR的触发原理](http://gityuan.com/2016/07/02/android-anr/)

**发生 ANR 的场景：**

1. InputDispatching Timeout：主线程卡住，导致输入事件（按键或者触摸）5秒之内没有响应，就会导致 ANR；
2. Service Timeout：比如前台 Service 在20秒内未执行完成，就会导致 ANR；
3. BroadcastQueue Timeout：这是广播队列超时，如 前台广播在10秒内未执行完，就会发生 ANR；
4. ContentProvider Timeout：ContentProvider 在10秒内未执行完，就会发生 ANR。

**ANR 分类：**

1. 前台 ANR: 就是会有一个 ANR 弹窗；
2. 后台 ANR: 没有任何弹窗，但是界面已经没有任何响应了，当再次点击或者触摸就会发生前台 ANR。

触发 ANR 的过程可以类比为：**埋炸弹、拆炸弹或者炸弹爆炸；**

###一、InputDispatching Timeout

[Input系统—ANR原理分析](http://gityuan.com/2017/01/01/input-anr/)

这是指按键或者触摸事件5秒内没有响应，这一般就是由于主线程卡住，导致后续的输入事件没办法响应。

**触发方法：**

1. 首先要导致主线程卡死；
2. 主动按键或者触摸输入事件，此时输入事件5秒内没反应就会 ANR。不一定是5秒，可能会10秒。

**解决方案：**

不要在主线程中执行耗时任务，防止主线程被卡死。

**总结：**

当发生ANR时 system log 中会出现以下信息, 并且 TAG=WindowManager:

```
Input event dispatching timed out xxx. Reason: + reason

其中xxx取值:

窗口类型: sending to windowState.mAttrs.getTitle()
应用类型: sending to application appWindowToken.stringName
其他类型: 则为空.


至于Reason主要有以下类型:

无窗口, 有应用：Waiting because no window has focus but there is a focused application that may eventually add a window when it finishes starting up.
窗口暂停: Waiting because the [targetType] window is paused.
窗口未连接: Waiting because the [targetType] window’s input channel is not registered with the input dispatcher. The window may be in the process of being removed.
窗口连接已死亡：Waiting because the [targetType] window’s input connection is [Connection.Status]. The window may be in the process of being removed.
窗口连接已满：Waiting because the [targetType] window’s input channel is full. Outbound queue length: [outboundQueue长度]. Wait queue length: [waitQueue长度].
按键事件，输出队列或事件等待队列不为空：Waiting to send key event because the [targetType] window has not finished processing all of the input events that were previously delivered to it. Outbound queue length: [outboundQueue长度]. Wait queue length: [waitQueue长度].
非按键事件，事件等待队列不为空且头事件分发超时500ms：Waiting to send non-key event because the [targetType] window has not finished processing certain input events that were delivered to it over 500ms ago. Wait queue length: [waitQueue长度]. Wait queue head age: [等待时长].
```

###二、Service Timeout

**埋炸弹：**

```
ActiveServices.java

void scheduleServiceTimeoutLocked(ProcessRecord proc) {
    if (proc.executingServices.size() == 0 || proc.thread == null) {
        return;
    }
    long now = SystemClock.uptimeMillis();
    Message msg = mAm.mHandler.obtainMessage(
            ActivityManagerService.SERVICE_TIMEOUT_MSG);
    msg.obj = proc;
    
    //当超时后仍没有remove该SERVICE_TIMEOUT_MSG消息，则执行service Timeout流程，
    mAm.mHandler.sendMessageAtTime(msg,
        proc.execServicesFg ? (now+SERVICE_TIMEOUT) : (now+ SERVICE_BACKGROUND_TIMEOUT));
}
```

Service 在启动过程中会走到 ActiveServices#realStartServiceLocked() 方法，此方法中会调用 ActiveServices#scheduleServiceTimeoutLocked() 方法，此方法中就会**埋炸弹**，发送延迟任务，如果此任务未被移除，就会发生 ANR。

proc.execServicesFg 代表是否在**前台**执行此 Service，**此值怎么赋值，没有搞清楚**。如果是 true，则20秒后发生ANR，如果是 false，则200秒后发生 ANR，经过测试，一般都是 20秒后就发生 ANR了。

**拆炸弹或者炸弹爆炸：**

```
ActivityThread.java

private void handleCreateService(CreateServiceData data) {
        ...
        java.lang.ClassLoader cl = packageInfo.getClassLoader();
        Service service = (Service) cl.loadClass(data.info.name).newInstance();
        ...
        try {
            //创建ContextImpl对象
            ContextImpl context = ContextImpl.createAppContext(this, packageInfo);
            context.setOuterContext(service);
            //创建Application对象
            Application app = packageInfo.makeApplication(false, mInstrumentation);
            service.attach(context, this, data.info.name, data.token, app,
                    ActivityManagerNative.getDefault());
                    
            //调用服务onCreate()方法 
            service.onCreate();
            
            //拆除炸弹引线
            ActivityManagerNative.getDefault().serviceDoneExecuting(
                    data.token, SERVICE_DONE_EXECUTING_ANON, 0, 0);
        } catch (Exception e) {
            ...
        }
    }
```

如上所示，主要在 Service#onCreate() 方法，如果此方法执行时间过长，就会导致无法拆除炸弹，最终炸弹就爆炸了，导致了 ANR；如果 Service#onCreate() 执行很快，及时拆除了炸弹，就不会导致 ANR。


**总结：**

Service#onCreate() 是导致 Service Timeout 的主要方法，如果此方法耗时就有可能导致 ANR。

ANR log 信息：

```
2020-10-22 11:12:00.396 1215-1230/? E/ActivityManager: ANR in rango.tool.androidtool:other
    PID: 2410
    Reason: executing service rango.tool.androidtool/.service.TestService. srcode :7d22beb
    Load: 0.0 / 0.0 / 0.0
    CPU usage from 5279ms to 5341ms later (2020-10-22 11:12:00.311 to 2020-10-22 11:12:00.372) with 101% awake:
      103% 1215/system_server: 0% user + 103% kernel / faults: 4 minor
      28% 769/surfaceflinger: 28% user + 0% kernel / faults: 2 minor
    17% TOTAL: 4.2% user + 12% kernel
    CPU usage from 110ms to 611ms later (2020-10-22 11:11:55.142 to 2020-10-22 11:11:55.642):
      49% 1215/system_server: 7.4% user + 42% kernel / faults: 1130 minor
        49% 1230/ActivityManager: 7.4% user + 42% kernel
      15% 1673/com.android.systemui: 7.6% user + 7.6% kernel
        12% 1991/RenderThread: 7.6% user + 5.1% kernel
        2.5% 1673/ndroid.systemui: 2.5% user + 0% kernel
      11% 734/android.hardware.graphics.composer@2.1-service: 2.2% user + 9% kernel
        9% 21992/HwBinder:734_3: 2.2% user + 6.7% kernel
      11% 769/surfaceflinger: 4.5% user + 6.8% kernel
        6.8% 769/surfaceflinger: 4.5% user + 2.2% kernel
        2.2% 1002/Binder:769_1: 2.2% user + 0% kernel
        2.2% 1164/POSIX timer 0: 2.2% user + 0% kernel
        2.2% 1165/EventThread: 0% user + 2.2% kernel
      3.9% 61/rcuop/6: 0% user + 3.9% kernel
      2% 242/kgsl_worker_thr: 0% user + 2% kernel
      2.1% 493/crtc_commit:115: 0% user + 2.1% kernel
      2.2% 739/android.hardware.sensors@1.0-service: 2.2% user + 0% kernel
      3% 13146/com.tencent.mm:appbrand0: 3% user + 0% kernel / faults: 1 minor
      3.4% 23972/com.eg.android.AlipayGphone: 0% user + 3.4% kernel
      3.7% 30602/kworker/u16:2: 0% user + 3.7% kernel
      3.7% 30806/com.tencent.mm:toolsmp: 3.7% user + 0% kernel
        3.7% 30915/Chrome_InProcRe: 3.7% user + 0% kernel
    15% TOTAL: 5.5% user + 8.6% kernel + 0.5% irq + 0.5% softirq
```

**触发方法：**

在要启动的 Service 的 onCreate() 方法中，执行一个耗时任务，如下：

```
@Override
public void onCreate() {
    super.onCreate();
    Log.e(TAG, "onCreate()");
    while (true) {
        Log.e(TAG, "onCreate() sleep......");
        try {
            Thread.sleep(1000);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```
一般情况下20秒就发生 ANR了，但是也可能是 200秒 后发生 ANR，这取决于 ProcessRecord#execServicesFg 变量；true 表示在前台执行此 Service，那就是20秒，反之，则是200秒。

###三、BroadcastQueue Timeout

广播分为前台广播和后台广播，前台广播超时是10秒，后台广播超时是60秒。

```
BroadcastQueue.java

final void processNextBroadcast(boolean fromMsg) {
    synchronized(mService) {
        ...
        //part 2: 处理当前有序广播
        do {
            r = mOrderedBroadcasts.get(0);
            //获取所有该广播所有的接收者
            int numReceivers = (r.receivers != null) ? r.receivers.size() : 0;
            if (mService.mProcessesReady && r.dispatchTime > 0) {
                long now = SystemClock.uptimeMillis();
                if ((numReceivers > 0) &&
                        (now > r.dispatchTime + (2*mTimeoutPeriod*numReceivers))) {
                    //当广播处理时间超时，则强制结束这条广播【见小节3.3.2】
                    broadcastTimeoutLocked(false);
                    ...
                }
            }
            if (r.receivers == null || r.nextReceiver >= numReceivers
                    || r.resultAbort || forceReceive) {
                if (r.resultTo != null) {
                    //处理广播消息消息
                    performReceiveLocked(r.callerApp, r.resultTo,
                        new Intent(r.intent), r.resultCode,
                        r.resultData, r.resultExtras, false, false, r.userId);
                    r.resultTo = null;
                }
                //拆炸弹
                cancelBroadcastTimeoutLocked();
            }
        } while (r == null);
        ...

        //part 3: 获取下条有序广播
        r.receiverTime = SystemClock.uptimeMillis();
        if (!mPendingBroadcastTimeoutMessage) {
            long timeoutTime = r.receiverTime + mTimeoutPeriod;
            //埋炸弹
            setBroadcastTimeoutLocked(timeoutTime);
        }
        ...
    }
}
```

从上述代码可知，setBroadcastTimeoutLocked() 方法埋下了炸弹；performRecevieLocked() 就是去处理消息，即主要就是 BroadcastReceiver#onReceive() 方法，如果此方法耗时，就可能导致无法拆除炸弹，最终炸弹就爆炸了。


**总结：**

BroadcastReceiver 发生 ANR 后，输出的 log 信息如下：

```
2020-10-22 14:19:10.980 1215-1230/? W/BroadcastQueue: Receiver during timeout of BroadcastRecord{31187fc u0 com.example.normal.receiver} : ResolveInfo{4ed27e8 rango.tool.androidtool/.receiver.TestBroadcastReceiver m=0x108000}

2020-10-22 14:19:16.558 1215-1230/? E/ActivityManager: ANR in rango.tool.androidtool
    PID: 29013
    Reason: Broadcast of Intent { act=com.example.normal.receiver flg=0x10000010 pkg=rango.tool.androidtool cmp=rango.tool.androidtool/.receiver.TestBroadcastReceiver }
    Load: 0.0 / 0.0 / 0.0
    CPU usage from 5511ms to 5557ms later (2020-10-22 14:19:16.492 to 2020-10-22 14:19:16.538):
      95% 1215/system_server: 0% user + 95% kernel / faults: 5 minor
      43% 769/surfaceflinger: 43% user + 0% kernel
    16% TOTAL: 5.5% user + 11% kernel
    CPU usage from 72ms to 571ms later (2020-10-22 14:19:11.053 to 2020-10-22 14:19:11.552):
      88% 1215/system_server: 35% user + 52% kernel / faults: 1260 minor
        52% 1230/ActivityManager: 23% user + 28% kernel
        35% 1228/android.bg: 14% user + 21% kernel
      17% 1673/com.android.systemui: 9.7% user + 7.3% kernel
        12% 1991/RenderThread: 7.3% user + 4.8% kernel
        2.4% 1673/ndroid.systemui: 2.4% user + 0% kernel
      11% 769/surfaceflinger: 8.9% user + 2.2% kernel
        4.4% 769/surfaceflinger: 4.4% user + 0% kernel
        4.4% 1002/Binder:769_1: 2.2% user + 2.2% kernel
        2.2% 1165/EventThread: 2.2% user + 0% kernel
      8.8% 734/android.hardware.graphics.composer@2.1-service: 4.4% user + 4.4% kernel
        8.8% 1133/HwBinder:734_2: 6.6% user + 2.2% kernel
      2% 69/rcuop/7: 0% user + 2% kernel
      2% 242/kgsl_worker_thr: 0% user + 2% kernel
      2.1% 493/crtc_commit:115: 0% user + 2.1% kernel
      2.8% 17945/kworker/u16:21: 0% user + 2.8% kernel
      2.8% 18117/com.tencent.mm: 2.8% user + 0% kernel
      2.9% 20971/com.tencent.mobileqq: 2.9% user + 0% kernel
    20% TOTAL: 9.5% user + 9.3% kernel + 1% irq + 0.2% softirq
```

**触发方法：**

在 BroadcastReceiver#onReceiver() 执行一个耗时任务，如下：

```
@Override
public void onReceive(Context context, Intent intent) {
    Log.e(TAG, "onReceive......");
    while (true) {
        Log.e(TAG, "onReceive sleep......");
        try {
            Thread.sleep(1000);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

这样就会导致 ANR，实测：如果是前台广播，15秒发生ANR；如果是后台广播，60秒发生 ANR。

**备注：**

通过静态注册的广播超时会受到 SharedPreferences 的影响，相关代码如下：

```
public final void finish() {
    if (mType == TYPE_COMPONENT) {
        final IActivityManager mgr = ActivityManager.getService();
        if (QueuedWork.hasPendingWork()) {
            //当SP有未同步到磁盘的工作，则需等待其完成，才告知系统已完成该广播
            QueuedWork.queue(new Runnable() {
                public void run() {
                    sendFinished(mgr);
                }
            }, false);
        } else {
            sendFinished(mgr);
        }
    } else if (mOrderedHint && mType != TYPE_UNREGISTERED) {
        final IActivityManager mgr = ActivityManager.getService();
        sendFinished(mgr);
    }
}
```
看注释，因此如果是 BroadcastReceiver 发生了 ANR，则需要考虑 SharedPreferences 的问题。

###四、ContentProvider Timeout

ContentProvider Timeout 跟 Service、BroadcastQueue完全不同，**它是跟进程启动过程相关，与 ContentProvider#onCreate() 的执行时长没有关系，但是 ContentProvider#onCreate() 耗时的话，必然会导致其他问题，如 InputDispatching Timeout、启动过慢等。**

**埋炸弹：**

```
ActivityManagerService.java

private final boolean attachApplicationLocked(IApplicationThread thread, int pid) {
    ...
    //系统处于ready状态或者该app为FLAG_PERSISTENT进程则为true
    boolean normalMode = mProcessesReady || isAllowedWhileBooting(app.info);
    List<ProviderInfo> providers = normalMode ? generateApplicationProvidersLocked(app) : null;

    //app进程存在正在启动中的provider,则超时10s后发送CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG消息，埋炸弹
    if (providers != null && checkAppInLaunchingProvidersLocked(app)) {
        Message msg = mHandler.obtainMessage(CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG);
        msg.obj = app;
        mHandler.sendMessageDelayed(msg, CONTENT_PROVIDER_PUBLISH_TIMEOUT);
    }
    
    thread.bindApplication(...);
    ...
}
```

**拆炸弹：**

```
ActivityThread.java

private void installContentProviders(
        Context context, List<ProviderInfo> providers) {
    final ArrayList<ContentProviderHolder> results = new ArrayList<>();
    for (ProviderInfo cpi : providers) {
        // 创建 ContentProvider，并调用 ContentProvider#attachInfo() -> onCreate()
        ContentProviderHolder cph = installProvider(context, null, cpi,
                false /*noisy*/, true /*noReleaseNeeded*/, true /*stable*/);
        if (cph != null) {
            cph.noReleaseNeeded = true;
            results.add(cph);
        }
    }
    try {
    
        // 拆炸弹
        ActivityManager.getService().publishContentProviders(getApplicationThread(), results);
    } catch (RemoteException ex) {
        throw ex.rethrowFromSystemServer();
    }
}

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

ActivityManagerService.java 

public final void publishContentProviders(IApplicationThread caller, List<ContentProviderHolder> providers) {
                   // ........
                   
                   // 移除消息，拆炸弹
                    if (wasInLaunchingProviders) {
                        mHandler.removeMessages(CONTENT_PROVIDER_PUBLISH_TIMEOUT_MSG, r);
                    }
                    //........
         
        }
    }
```
如果没有走到拆炸弹，就会爆炸，导致 ANR。

**疑问：**

通过源码分析，埋炸弹 -> 创建 ContentProvider，并调用其 onCreate() 方法 -> 拆炸弹；因此如果 ContentProvider#onCreate() 方法耗时的话，应该会导致 ANR，但是经过测试，并没有发生 ANR，只是卡在了启动过程中。

**总结：**

`ContentProvider` 的 ANR 与启动过程相关，经过测试，与 ContentProvider#onCreate() 的耗时没有关系，此处存在疑问，按照源码分析来看，应该要有关系的。

`ContentProvider` 相关的 ANR 较少。

###五、总结

1. InputDispatching ANR：主要原因是主线程耗时，卡死等；
2. Service ANR：主要是 Service#onCreate() 方法耗时；
3. BroadcastReceiver ANR：主要是 BroadcastReceiver#onReceive() 方法耗时；
4. ContentProvider ANR：跟启动过程相关，但是经过测试，跟 ContentProvider#onCreate() 耗时没有关系（此处存在疑问）。

##获取 ANR 信息

[记一次ANR文件的导出](https://blog.csdn.net/denglusha737/article/details/86706909)

当手机发生 ANR 后，会在手机的 `data/anr` 文件夹中生成 `txt` 文件，其中的就是发生 ANR 的 log 信息，此文件的名字可能是 `trace.txt`，也可能是 `anr_2020-10-28-17-29-51-750`，如下：

```
➜  ~ adb shell
HWHMA:/ $ cd data/anr
HWHMA:/data/anr $ ls
anr_2020-10-28-15-29-39-473 anr_2020-10-28-17-28-12-601 anr_2020-10-28-17-29-14-758 dumptrace_TVSlDE trace_01 trace_03 
anr_2020-10-28-17-27-48-264 anr_2020-10-28-17-28-55-149 anr_2020-10-28-17-29-51-750 trace_00         trace_02 trace_04 
HWHMA:/data/anr $ 
```

`anr_2020-10-28-17-29-14-758` 的命名规则是根据日期+时间命名的。

**导出 ANR log 信息的方法：**

####1. 老式导出法：

```
➜  ~ adb pull data/anr/anr_2020-10-28-17-29-14-758
adb: error: failed to copy 'data/anr/anr_2020-10-28-17-29-14-758' to './anr_2020-10-28-17-29-14-758': remote open failed: Permission denied
```

如上所示，有时候能成功，有时候就失败了，提示 `Permission denied`。

如果发生了上述错误，试试方法二。

####2. 新式导出法：

```
➜  ~ adb bugreport
/data/user_de/0/com.android.shell/files/bugreports/bugreport-HMA-AL00-HUAWEIHMA-AL00-2020-10-29-17-08-42.zip: 1 file pulled, 0 skipped. 35.5 MB/s (7823215 bytes in 0.210s)
Bug report copied to /Users/yuanwei.bai/bugreport-HMA-AL00-HUAWEIHMA-AL00-2020-10-29-17-08-42.zip
➜  ~ 
```

此方法就会在当前目录下，生成一个 `bugreport-HMA-AL00-HUAWEIHMA-AL00-2020-10-29-17-08-42.zip` 压缩包，解压后，如下：

![](images/anr/anr_file.png)

`anr_2020-10-28-17-29-51-750` 都是 txt 文件，此时就能查看 ANR log 信息了。

**备注：**

在某些机型上，发生 ANR 后，通过 `adb bugreport` 得到的文件中可能并没有获取到  `data/anr` 下的所有文件，只获取到了较早的文件，其他文件可以等一段时间（一般很长）后才能获取到。


## ANR log信息举例

**点击事件引起的 ANR：**

```
suspend all histogram:	Sum: 14.335ms 99% C.I. 0.324us-330.879us Avg: 12.294us Max: 2330us
DALVIK THREADS (38):
"main" prio=5 tid=1 Runnable
  | group="main" sCount=0 dsCount=0 flags=0 obj=0x732de720 self=0x7703ac2a00
  | sysTid=15944 nice=-10 cgrp=default sched=0/0 handle=0x77887649b0
  | state=R schedstat=( 20843340484 189933036 2286 ) utm=2062 stm=22 core=4 HZ=100
  | stack=0x7ff11b9000-0x7ff11bb000 stackSize=8MB
  | held mutexes= "mutator lock"(shared held)
  at rango.tool.androidtool.experiments.activity.AnrActivity.lambda$onCreate$0(AnrActivity.java:18)
  at rango.tool.androidtool.experiments.activity.-$$Lambda$AnrActivity$kM8EyMVN9nBptb7Q33tqZYCiYYE.onClick(lambda:-1)
  at android.view.View.performClick(View.java:6436)
  at android.view.View$PerformClick.run(View.java:25390)
  at android.os.Handler.handleCallback(Handler.java:790)
  at android.os.Handler.dispatchMessage(Handler.java:99)
  at android.os.Looper.loop(Looper.java:167)
  at android.app.ActivityThread.main(ActivityThread.java:7145)
  at java.lang.reflect.Method.invoke(Native method)
  at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438)
  at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:820)
```

**Service 引起的 ANR：**

```
"main" prio=5 tid=1 Sleeping
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x732de720 self=0x7703ac2a00
  | sysTid=2410 nice=0 cgrp=default sched=0/0 handle=0x77887649b0
  | state=S schedstat=( 312526781 41501879 354 ) utm=21 stm=10 core=2 HZ=100
  | stack=0x7ff11b9000-0x7ff11bb000 stackSize=8MB
  | held mutexes=
  at java.lang.Thread.sleep(Native method)
  - sleeping on <0x00484db1> (a java.lang.Object)
  at java.lang.Thread.sleep(Thread.java:373)
  - locked <0x00484db1> (a java.lang.Object)
  at java.lang.Thread.sleep(Thread.java:314)
  at rango.tool.androidtool.service.TestService.onCreate(TestService.java:63)
  at android.app.ActivityThread.handleCreateService(ActivityThread.java:3825)
  at android.app.ActivityThread.-wrap5(ActivityThread.java:-1)
  at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1876)
  at android.os.Handler.dispatchMessage(Handler.java:106)
  at android.os.Looper.loop(Looper.java:167)
  at android.app.ActivityThread.main(ActivityThread.java:7145)
  at java.lang.reflect.Method.invoke(Native method)
  at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438)
  at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:820)
```

**BroadcastReceiver 引起的 ANR：**

```
"main" prio=5 tid=1 Sleeping
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x732de720 self=0x7703ac2a00
  | sysTid=29013 nice=-10 cgrp=default sched=0/0 handle=0x77887649b0
  | state=S schedstat=( 1800185996 207518475 1867 ) utm=163 stm=17 core=0 HZ=100
  | stack=0x7ff11b9000-0x7ff11bb000 stackSize=8MB
  | held mutexes=
  at java.lang.Thread.sleep(Native method)
  - sleeping on <0x0ca0a298> (a java.lang.Object)
  at java.lang.Thread.sleep(Thread.java:373)
  - locked <0x0ca0a298> (a java.lang.Object)
  at java.lang.Thread.sleep(Thread.java:314)
  at rango.tool.androidtool.receiver.TestBroadcastReceiver.onReceive(TestBroadcastReceiver.java:29)
  at android.app.ActivityThread.handleReceiver(ActivityThread.java:3672)
  at android.app.ActivityThread.-wrap18(ActivityThread.java:-1)
  at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1871)
  at android.os.Handler.dispatchMessage(Handler.java:106)
  at android.os.Looper.loop(Looper.java:167)
  at android.app.ActivityThread.main(ActivityThread.java:7145)
  at java.lang.reflect.Method.invoke(Native method)
  at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438)
  at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:820)
```

**`ContentProvider` 没有找到触发 ANR 的方法。**


## 常见的ANR

### SharedPre