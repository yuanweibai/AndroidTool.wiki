## Android 线程

[参考-1](https://droidyue.com/blog/2015/09/05/android-process-and-thread-schedule-nice/)

[参考-2](https://www.jianshu.com/p/5f99f0e51118)

1. Runnbale/Callable/Future/FutureTask等等
2. 四种线程池以及自定义线程池
3. 扩展线程：AsyncTask、HandlerThread、IntentService
4. ThreadLocal
5. 线程的生命周期直接被进程所影响，进程死、线程死
6. 每一个新启的线程会至少消耗64KB的内存
7. AsyncTask 的execute() 方法是串行执行任务的，executeOnExecutor()方法是并行执行的，cancel() 方法有可能会失败，需要检测其返回值来判断是否取消成功。
8. AsyncTask 有隐式的持有外部类对象的引用，有可能造成内存泄漏
9. AsyncTask 中的线程是Process.THREAD_PRIORITY_BACKGROUND的，对UI线程的影响较小。
10. 一个程序启动至少包含几个线程：Binder线程、java的守护线程、垃圾回收线程
11. SurfaceView 可以在子线程中更新UI
12. 只要更新UI的动作发生在Activity#onResume()方法之前，就不会报错，即可以在onCreate()方法中新启一个线程更新UI，这是因为在 onResume()方法之前，系统不知道当前线程是主线程还是子线程。
13. 线程的优先级应该和该线程期望完成的工作量相反，工作量越多，线程优先级越低。

###一、概述

线程是 `Android` 中最小的调度单位，每个进程都会有一个主线程和若干个子线程，主线程主要用于更新UI等任务，子线程是为了不让主线程阻塞，从而去执行一些耗时的任务。


###二、线程调度

`Android` 中线程调度是由 `CPU` 时间片轮转获得的，而根据线程优先级（`nice`）和 分组(`cgroups`)的不同，该线程获得 `CPU` 时间片的机率也不同。

`Android` 中线程的调度主要由两个因素决定的：`nice` 和 `cgroups`。

####1、nice

`Linux` 中使用 `nice` 来决定进程的优先级；而在 `Android` 中 `nice` 被用在线程优先级上，**`nice` 值越低 `(-20~19)`，优先级越高，获得 `CPU` 调用的机会就越高**；

`Android` 将线程优先级分为很多种，具体请看`android.os.Process`这个类中定义的线程优先级，但是最常用的两个优先级如下：

1. `THREAD_PRIORITY_DEFAULT`: `Android` 默认启动的线程就是该优先级，包括**UI线程也是该优先级**，`nice` 值为0；
2. `THREAD_PRIORITY_BACKGROUND`: 后台线程，获取 `CPU` 调用的机会很小，对UI线程的影响很小，耗时任务可以在此类线程中执行，`nice` 值为10。

####1.1 设置线程优先级的方法

设置线程优先级的方法有两种，如下：

1. `Process.setThreadPriority(int priority)`:

   `Process` 是在`android.os` 包下的，此方法的参数范围是 `-20 ~ 19`，在 `android.os.Process` 类中已经定义好了，如 `THREAD_PRIORITY_DEFAULT`；
   
   需要在 `run()` 方法中调用此方法，如下：
   
   ```
    new Thread(new Runnable() {
            @Override
            public void run() {
                Process.setThreadPriority(Process.THREAD_PRIORITY_BACKGROUND);
                //......
            }
        }).start();
   ```

2. `Thread#setPriority(int priority)`:

    此方法是 `Threasd` 类自己提供的，参数值是指提供了三个：
    
    ```
    /**
     * The minimum priority that a thread can have.
     */
    public final static int MIN_PRIORITY = 1;

    /**
     * The default priority that is assigned to a thread.
     */
    public final static int NORM_PRIORITY = 5;

    /**
     * The maximum priority that a thread can have.
     */
    public final static int MAX_PRIORITY = 10;
    ```
    `MIN_PRIORITY` 对应的是 `android.os.Process#THREAD_PRIORITY_LOWEST`，`nice` 值是 19；
    
    `NORM_PRIORITY` 对应的是 `android.os.Process#THREAD_PRIORITY_DEFAULT`，`nice` 值是 0；
    
    `MAX_PRIORITY` 对应的是 `android.os.Process#THREAD_PRIORITY_URGENT_DISPLAY`，`nice` 值是 -8；
    
    **不推荐使用此方法，`android.os.Process` 提供的优先级参数更多。**
    
以上两种方法是独立的，使用 `Thread#getPriority()` 获得的线程优先级始终是由 `Thread#setPriority()`设置的，通过 `Process.setThreadPriority()` 设置优先级，不会改变 `Thread#getPriority()` 的值。

因此分析 `anr trace` 应该注意区分两个优先级，如下 `anr` 日志：

```
"main" prio=5 tid=1 NATIVE
  | group="main" sCount=1 dsCount=0 obj=0x41690f18 self=0x4167e650
  | sysTid=1765 nice=-6 sched=0/0 cgrp=apps handle=1074196888
  | state=S schedstat=( 0 0 0 ) utm=5764 stm=3654 core=2
  #00  pc 00022624  /system/lib/libc.so (__futex_syscall3+8)
  #01  pc 0000f054  /system/lib/libc.so (__pthread_cond_timedwait_relative+48)
  #02  pc 0000f0b4  /system/lib/libc.so (__pthread_cond_timedwait+64)
```

**`prio` 代表的是通过 `Thread#setPriority()` 设置的优先级，`nice` 代表的是通过 `Process.setThreadPriority()`设置的优先级。**
    
####2、cgroups

只有线程优先级不足以避免 `UI线程` 被卡的风险，当存在 `100` 个优先级低的线程和一个 `UI线程` 时，那此时这 `100` 个优先级低的线程获得 `CPU` 调用的机会和 `UI线程` 获得 `CPU` 调用的机会就差不多了，假如 `100` 个不够，还可以 `1000`、`10000` 个，总之是有办法让 `UI线程` 卡的。

`android` 系统为了解决上述问题，把线程进行分组，其中两个组非常重要，如下：

1. `default group`: `UI线程` 就被分在这个组中，即线程优先级为 `Process#THREAD_PRIORITY_DEFAULT` 的线程被归为此组；
2. `background group`: 线程优先级为 `Process#THREAD_PRIORITY_BACKGROUND` 的线程被归为此组；包括后台进程中的线程也会被归为此组，此时忽略该线程的优先级。

当 `default group` 组中的线程工作时，`background group` 组中的线程获得 `CPU` 调用的机会只有 `5% ~ 10%`，从而保证了 `default group` 组中的线程能够获得足够的 `CPU` 调用时间，即保证了 `UI线程` 能够获得足够的 `CPU` 调用时间。

进程的属性变化也会影响到线程的调度，当一个 `app` 进入后台，该 `app` 所属的整个线程都将进入 `background group`，以确保前台进程获得尽可能多的 `CPU` 资源。

###三、线程关键字


###三、启动线程的方式

####1、new Thread 方式

```
new Thread() {
    @Override
    public void run() {
        //......
    }
}.start();                 
```

```
new Thread(new Runnable() {
    @Override
    public void run() {
        //......
    }
}).start();                   
```

```
new Thread(new FutureTask<String>(new Callable<String>() {
    @Override
    public String call() throws Exception {
        return null;
    }
})).start();                                                   
```

**缺点：**

1. 创建和销毁线程消耗性能较大；
2. **优先级与 `UI线程` 一致，抢占资源属于同一起跑线；**
3. 匿名内部类持有外部类的引用，有内存泄漏的风险；
4. 需要自己处理线程切换；
5. 缺乏统一管理线程；

**改进：**

降低线程的优先级，并将线程分给 `background group` 组，使得该线程获得 `CPU` 调用的机率最大为 `10%`；

```
new Thread(new Runnable() {
    @Override
    public void run() {
        Process.setThreadPriority(Process.THREAD_PRIORITY_BACKGROUND);
        //......
    }
}).start();                                                             
```

####1.1 FutureTask、Callable

[参考](https://juejin.im/post/5a7b2c8b6fb9a0633a70eb54)

`Callable` 与 `Runnable` 相比，`Callable` 有返回执行结果，而 `Runnable` 没有；`FutureTask` 实现了 `RunnableFuture` 接口，`RunnableFuture` 继承了 `Runnable` 和 `Future` 接口，而 `Future` 接口提供了取消任务和获取任务执行结果的方法，因此 `FutureTask` 对象具有取消任务、获取任务执行结果等功能。

####2、HandlerThread

`HandlerThread` 是结合 `Handler`机制和 `Thread`的特性，可以在子线程中按照队列的方式执行任务。

`HandlerThread` 是继承 `Thread` 的，在 `HandlerThread#run()` 初始化 `Looper` 的，且调用 `Looper.loop()` 方法开启队列查询；我们可以通过 `HandlerThread#getThreadHandler()` 方法获取 `Handler` 对象；通过 `HandlerThread#quit()` 获取 `HandlerThread#quitSafely()` 方法停止 `HandlerThread` 线程。

`HandlerThread#quit()` 会移除所有的消息，**包括延迟消息和非延迟消息**，然后立即停止；但是 `HandlerThread#quitSafely()` 方法会移除**所有的延迟消息**，把非延迟消息执行完后，然后才停止线程；此两个方法一旦调用，将不在接受新的消息。

线程的默认优先级是 `Process#THREAD_PRIORITY_DEFAULT`，与 `UI线程` 的优先级一样，因此可以考虑将线程优先级设置为 `Process#THREAD_PRIORITY_BACKGROUND`；可以通过 `HandlerThread` 的构造方法设置线程优先级。

**优点：**

1. 只有一个线程，避免重复的创建和销毁；
2. 任务是串行的，需要排队，不会存在线程安全的问题；

**缺点：**

`HandlerThread` 所创建的线程会一直存活，不会主动销毁，因此它会一直占用内存资源；

####3、IntentService

`IntentService` 是 `HandlerThread` 与 `Service` 的结合。需要继承 `IntentService`，实现其 `onHandleIntent` 方法，且必须通过 `startService()` 方法来启动该 `Service`，不能通过 `bindService()` 方法绑定。

**`Service#stopSelf(int startId)` 方法只有在 `startId` 是最新值的时候，才会真正销毁 `Service`，并调用 `onDestroy()` 方法；`stopSelf()` 或 `stopSelf(-1)` 就会直接销毁 `Service`，且调用 `onDestroy()` 方法。**

`IntentService` 中调用的 `stopSelf(int startId)` 方法，**这因为如此`IntentService` 才可以在一个生命周期内处理多个请求**。在上一个请求还没有处理完之前，发送下一个请求，这样 `onStartCommand()` 方法再次被调用，`startId` 更新，因此上一个请求中执行 `stopSelf(int startId)` 无效，`IntentService` 这就实现了在一个生命周期内处理多个请求。

**优点：**

1. 任务是串行的，需要排队，不会存在线程安全的问题；
2. 一个生命周期内可以执行多个请求，即当上一个请求还没有执行完时，发送下一个请求；当最后一个请求执行完时，还没有新的请求，就会销毁 `Service`，调用 `onDestroy()` 方法。

**缺点：**

线程的优先级默认是 `Process#THREAD_PRIORITY_DEFAULT`，与 `UI线程` 的优先级一样，且不能更改。

####4、AsyncTask

`AsyncTask` 不仅仅把耗时任务丢进子线程中执行，而且还提供了回调函数，当任务执行完，会把结果 `post` 到主线程中，还是监听任务进度，主要函数如下：

* `onPreExecute()`: 主线程中运行，之前任务前的准备；
* `doInBackground(...)`: 子线程中执行，执行正真的耗时任务；
* `onProgressUpdate()`: 主线程中运行，任务进度监听，需要 `publishProgress()` 方法配合，即可以在 `doInBackground()` 方法中利用 `publishProgress()` 方法传递任务进度； 
* `onPostExecute(...)`: 主线程中运行，将执行结果返回；

####4.1 `AsyncTask` 执行串行和并行两种方式

####4.1.1 `execute()`方法是以串行的方式执行任务

`AsyncTask` 内部实现了一个 `Executor`，如下：

```
private static class SerialExecutor implements Executor {
    final ArrayDeque<Runnable> mTasks = new ArrayDeque<Runnable>();
    Runnable mActive;
    public synchronized void execute(final Runnable r) {
        mTasks.offer(new Runnable() {
            public void run() {
                try {
                    r.run();
                } finally {
                    scheduleNext();
                }
            }
        });
        if (mActive == null) {
            scheduleNext();
        }
    }
    protected synchronized void scheduleNext() {
        if ((mActive = mTasks.poll()) != null) {
            THREAD_POOL_EXECUTOR.execute(mActive);
        }
    }
}
```

`SerialExecutor` 中用 `ArrayDeque` 把任务保存起来，而 `ArrayDeque` 是一个队列的数据结构，按照先后顺序来执行任务，但是最终还是交给了 `THREAD_POOL_EXECUTOR` 去处理。

####4.1.2 `executeOnExecutor()`是以并行的方式执行任务

`executeOnExecutor()` 方法需要传入一个 `Executor`，其实 `AsyncTask` 自己定义了一个 `Executor`，如下：

```
 public static final Executor THREAD_POOL_EXECUTOR;

 static {
        ThreadPoolExecutor threadPoolExecutor = new ThreadPoolExecutor(
                CORE_POOL_SIZE, MAXIMUM_POOL_SIZE, KEEP_ALIVE_SECONDS, TimeUnit.SECONDS,
                sPoolWorkQueue, sThreadFactory);
        threadPoolExecutor.allowCoreThreadTimeOut(true);
        THREAD_POOL_EXECUTOR = threadPoolExecutor;
 }
```
因此我们可以 `executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR,...)`。

####4.2 线程切换

`AsyncTask` 中定义了一个主线程的 `Handler`，如下：

```
private static Handler getMainHandler() {
   synchronized (AsyncTask.class) {
       if (sHandler == null) {
          sHandler = new InternalHandler(Looper.getMainLooper());
       }
       return sHandler;
   }
}
```
程序就可以利用此 `Handler` 来实现从子线程切换到主线程了。

####4.3 


###四、停止线程的方式

停止一个线程的最佳方法是让它执行完毕，没有办法确保立即停止一个正在运行的线程，但是你可以舍弃此线程的执行结果。

线程停止对程序来说很重要，否则很容易造成内存泄漏。以下介绍两种可行的停止线程的方式。

####1. 利用捕获 `InterruptedException` 异常的方法

此方法主要是利用线程在阻塞的情况下，调用 `Thread#interrupt()` 方法可以抛出 `InterruptedException` 异常；我们

**开启线程的代码：**

```
thread = new Thread(new Runnable() {
    @Override
    public void run() {
        try {
            while (true) {
                Thread.sleep(1);
                Log.e(TAG, "startThread: ---------");
            }
        } catch (InterruptedException e) {
            Log.e(TAG, "InterruptedException 线程停止 ");
            e.printStackTrace();
        }
    }
});
thread.start();
```

**停止线程的代码：**

```
thread.interrupt();
```

