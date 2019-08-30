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

`HandlerThread#quit()` 会移除所有的消息，**包括延迟消息和非延迟消息**，然后等待正在执行的消息执行完后，停止线程；但是 `HandlerThread#quitSafely()` 方法会移除**所有的延迟消息**，把非延迟消息执行完后，然后才停止线程；此两个方法一旦调用，将不在接受新的消息。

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

####4.3 取消任务

`AsyncTask` 提供了 `cancel()` 来取消正在运行的任务，但是此方法并不管用，`cancel(boolean mayInterruptIfRunning)` 方法代码如下：

```
 public final boolean cancel(boolean mayInterruptIfRunning) {
     mCancelled.set(true);
     return mFuture.cancel(mayInterruptIfRunning);
 }

```

1. 设置 `mCancelled` 为 `true`，可以通过 `isCancelled()` 来获取，即如果可以的话（有一个循环逻辑），我们可以在 `doInBackground()` 方法中调用 `isCancelled()` 方法来检测此任务是否被取消，如果已取消，我们就可以跳出循环，终止任务了。
2. 如果参数 `mayInterruptIfRunning` 为 `true`，则调用 `Thread#interrupt()` 方法，试图去停止一个线程，如果该线程被阻塞了，那就可以停止，如果正在运行，那就不管用。

####4.4 AsyncTask 线程优先级

`AsyncTask` 的线程优先级是 `Process.THREAD_PRIORITY_BACKGROUND` 


###四、停止线程的方式

停止一个线程的最佳方法是让它执行完毕，没有办法确保立即停止一个正在运行的线程，但是你可以舍弃此线程的执行结果。  

1. 以 `Thread` 的方式开启的线程，如果 `run` 方法中有一个循环逻辑，那就可以在此循环中加入检测逻辑，可以用 `Thread#isInterrupted()` 或者 `Thread.interrupted()` 方法来判断此线程是否已中断，外部可以调用 `Thread#interrupt()` 方法使得中断标示位为 `true`，当下次循环的时候，发现 `isInterrupted()` 为 `true`，就可以跳出循坏，终止线程了。如果线程正在阻塞，那调用 `interrupt()` 方法就会立即停止线程，并抛出 `InterruptedException` 异常。

2. `HandlerThread` 可以调用 `quit()` 和 `quitSafely()` 来停止线程。
3. `IntentService` 当消息队列中没有消息了，就会自动停止线程，并销毁 `Service`。
4. 

####1. Object#wait()、notify()、notifyAll()

```
public class Main {

    public static void main(String[] args) {
        final Object lock = new Object();

        new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("thread A is waiting to get lock");
                synchronized (lock) {
                    try {
                        System.out.println("thread A get lock");
                        TimeUnit.SECONDS.sleep(1);
                        System.out.println("thread A do wait method");
                        lock.wait();
                        System.out.println("thread A wait end");
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        }).start();

        new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("thread B is waiting to get lock");
                synchronized (lock) {
                    System.out.println("thread B get lock");
                    try {
                        TimeUnit.SECONDS.sleep(5);
                        lock.notify();
                        System.out.println("thread B do notify method");
                        Thread.sleep(3000);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }

                    System.out.println("thread B end");
                }
            }
        }).start();
    }
}
```

如上代码，先定义了一个 `final` 修饰的 `Object` 对象 `lock`，**`lock` 对象维护了一个线程等待列表，只要调用 `lock.wait()`，就会把当前线程挂起且释放锁，并放到此线程等待列表中；**开启了两个线程来测试，结果如下：

```
thread A is waiting to get lock
thread A get lock
thread B is waiting to get lock
thread A do wait method
thread B get lock
thread B do notify method
thread B end
thread A wait end
```

由于 `thread A` 先调用了 `start()`，所以一般情况下`thread A` 先获得了锁，开始执行，紧接着 `thread B` 也开始运行了，发现 `lock` 对象上锁了，需要等待，那就只好等了，此时 `thread A` 不想执行了，调用了 `lock.wait()` 方法，把 `thread A` 线程挂起，放到对象 `lock` 的线程等待列表中，且释放锁，这时 `thread B` 发现 `lock` 对象的锁被释放了，赶快抢过来，自己锁上，此后 `thread B` 获得了 `lock` 对象的锁，开始运行，**某一时刻 `thread B` 线程中调用了 `lock.notify()` 方法，此时会随机唤醒 `lock` 对象的线程等待列表中的任一线程，但是必须要等到 `thread B` 线程执行完了，被唤醒的线程才开始继续执行；**由于此时列表中就只有一个 `thread A` 线程，所以 `thread A` 被唤醒，在 `thread B` 执行完之后，`thread A` 再开始继续执行。


**总结：**

1. `lock.wait()` 方法就是让当前线程挂起，放入到对象 `lock` 的线程等待列表中，并释放锁；
2. `lock.wait(long mills)` 方法就是让当前线程挂起 `mills` 毫秒，放入到对象 `lock` 的线程等待列表中，并释放锁；在 `mills` 毫秒之内如果调用了 `lock.notify()` 方法，此线程就有可能被唤醒（调用`notifyAll()` 方法肯定能唤醒此线程），并有可能执行（获得锁），如果没有调用 `notify()` 或者 `notifyAll()` 方法，就在 `mills` 毫秒后自动唤醒，并有可能执行(获得锁)；
3. `lock.notify()` 方法是随机唤醒对象 `lock` 的线程等待列表中的任一线程，并从列表中移除，但是必须等到当前线程执行完，被唤醒的线程才能开始继续执行，即从 `lock.wait()` 的下一行开始执行；
4. `lock.notifyAll()` 唤醒对象 `lock` 的线程等待列表中的所有线程，但是能不能得到 `lock` 对象的锁，就看运气了，先得到锁的线程先执行，其余的线程等待，直到获得锁。
5. `wait()`、`notify()`、`notifyAll()` 这三个方法必须在**同步代码块（synchronized）**中调用，且必须是**对象锁**，如：`synchronized(lock){......}`；否则会抛出 `java.lang.IllegalMonitorStateException: object not locked by thread before wait()`。

**在线程等待列表中的线程（调用wait()方法的线程），被唤醒的方式一般有如下三种：**

1. 调用 `notify()` 或者 `notifyAll()` 方法；
2. 线程被中断，即调用 `Thread#interrupt()` 方法，就会抛出 `InterruptedException` 异常；
3. 超时，即调用的 `wait(long mills)` 方法，超过了指定的阻塞时间。

####2. Thread 类提供的方法

####2.1 Thread.currentThread()

此方法是一个静态方法，获取当前线程，返回一个 `Thread` 对象；

####2.2 Thread.yield()

此方法也是一个静态方法，使当前线程从**运行状态变成可执行状态**；

`CPU` 会从众多的可执行状态的线程中去选择执行哪一个线程，只是每个线程被选中的概率不同而已。

`yield()` 的含义是让当前线程从运行状态变成可执行状态，然后 `CPU` 从这些可执行状态的线程中选一个线程去执行，当前线程有可能被选中，也有可能没有选中。

####2.3 Thread.sleep(long mills)

此方法也是一个静态方法，让当前线程阻塞 `mills` 毫秒。

####2.4 Thread#join()

此方法是非静态方法，**当前线程等待该线程运行完之后在开始运行；**

```
Thread thread = new Thread(new Runnable() {
    @Override
    public void run() {
        for (int i = 0; i < 40; i++) {
            try {
                Thread.sleep(100);
                Log.e(TAG, "子线程。。。。。");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
});
thread.start();
try {
    thread.join();
    Log.e(TAG, "主线程。。。。。");
} catch (InterruptedException e) {
    e.printStackTrace();
}
```
上述代码运行在主线程中，输出结果如下：

```
......
E/ThreadActivity: 子线程。。。。。
E/ThreadActivity: 子线程。。。。。
E/ThreadActivity: 子线程。。。。。
E/ThreadActivity: 子线程。。。。。
E/ThreadActivity: 子线程。。。。。
E/ThreadActivity: 主线程。。。。。

```

由此可以看出，在主线程中调用了 `thread.join()`，那主线程就等待 `thread` 线程运行完，然后主线程再开始运行。

####2.5 Thread#interrupt()、Thread#isInterrupted()、Thread.interrupted()

`interrupted()` 是静态方法，其余两个方法都是非静态方法；

`interrupt()` 有两层含义：

1. 把中断标示位置为 `true`，中断标示位可以通过 `isInterrupted()` 或 `interrupted()` 方法获取；
2. 中断正在阻塞的线程，并在中断的线程中抛出 `InterruptedException` 异常；

**阻塞一个线程的方法：** 假如此线程的对象引用是 `thread`

1. 在 `thread` 线程中调用 `Thread.sleep()`方法；
2. 在 `thread` 线程中调用 `otherThread.join()`，那 `thread` 线程就会阻塞，等待 `otherThread` 线程运行完，如果此时在启动 `thread` 线程中调用 `thread.interrupt()` 方法，那只会停止 `thread` 线程，并不会停止 `otherThread` 线程；
3. 利用 `Object#wait()` 方法，参考上述例子；
4. 	`IO` 阻塞；

`interrupted()` 方法是一个静态方法，**主要是测试当前线程是否已经中断，并清除中断标示位**。

假如一个线程已经被中断，即调用 `interrupt()` 方法，第一次调用 `interrupted()` 方法时，返回 `true`，第二次调用时，就返回 `false`了，这是因为第一次调用 `interrupted()` 方法时，已经把标示位置为 `false` 了；直到下次调用 `interrupt()` 方法后，`interrupted()` 方法才返回的是 `true`。

`isInterrupted()` 方法是一个非静态方法，**判断该线程是否被中断，不会清除标示位；**

**中断的线程无法重新运行，每个 `Thread` 对象只能调一次 `start()`方法。**

####2.6 Thread#start()

此方法是一个非静态方法，代码如下：

```
public synchronized void start() {
    
    if (threadStatus != 0 || started)
        throw new IllegalThreadStateException();
     
    group.add(this);
    started = false;
    try {
        nativeCreate(this, stackSize, daemon);
        started = true;
    } finally {
        .....
    }
}
```

可以看到一个标示位 `started`，线程一旦启动，就会将 `started` 置为 `true`，如果再次调用 `start()` 方法，就会抛出 `IllegalThreadStateException` 异常。

**每个 `Thread` 对象只能调用一个 `start()` 方法。**

####2.7 Thread#run()

此方法是一个非静态方法，代码如下：

```
public void run() {
    if (target != null) {
        target.run();
    }
}
```

仅仅是在当前线程中运行了 `run()` 方法，并没有开启一个新的线程。

####2.8 Thread#setPriority()

设置线程优先级，不推荐使用此方法，可以使用 `Process.setThreadPriority(int priority)` 方法，具体请看上文。

####2.9 Thread#setDaemon(boolen on) 、isDaemon()

`Java` 提供了两种类型的线程，如下：

1. 用户线程：`JVM` 在终止之前，会等待所有的用户线程执行完毕；
2. 守护线程：唯一的作用就是为用户线程提供服务，`JVM` 终止的时候不会关心守护线程；

`Thread` 提供了 `serDaemon()` 方法来设置该线程为守护线程，也可以通过 `isDaemon()` 方法来判断该线程是否是守护线程；

`Thread` 默认是用户线程；

常见的守护线程**如垃圾回收线程**；

当所有的用户线程执行完毕，`JVM` 就会终止；因此创建守护线程需要注意，因为守护线程可能执行到一半，`JVM` 就终止了，因为此时所有的用户线程已执行完毕。

####2.10 Therad#stop()

此方法用作停止线程，但是此方法已经被废弃了，因为 `stop` 方法不安全。





###五、线程同步（锁机制）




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

