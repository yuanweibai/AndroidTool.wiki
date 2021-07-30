## Android 线程

[剖析Android中进程与线程调度之nice](https://droidyue.com/blog/2015/09/05/android-process-and-thread-schedule-nice/)

[正确的异步姿势](https://www.jianshu.com/p/5f99f0e51118)

[Android线程与线程池](https://juejin.im/entry/593109e72f301e005830cd76)

**目录：**

1. 线程调度：优先级 `nice`与分组 `cgroups`；
2. 线程关键字 `volatile`，以及 `java` 并发过程中的三个特征：原子性、有序性、可见性；
3. `ThreadLocal` 线程内部存储类，本质是通过当前线程 `Thread` 对象，获取到当前线程的 `ThreadLocalMap` 对象，数据就保存在这个对象中；
4. 线程的启动方式：`Thread`、`FuntureTask与Callabe`、`HandlerThread`、`IntentService`、`AsyncTask` 还有线程池；
5. 停止一个线程的最佳方法是让它执行完毕，没有办法确保立即停止一个正在运行的线程，但是你可以舍弃此线程的执行结果；
6. `Object#wait()与notify()` 、`Thread#join()/yield()/activeCount()/sleep()/interrupt()`、`Condition#await()/signal()`等方法；
7. 锁机制：`synchronized` 关键字，`ReentrantLock` 类；

###一、概述

线程是 `Android` 中最小的调度单位，每个进程都会有一个主线程和若干个子线程，主线程主要用于更新UI等任务，子线程是为了不让主线程阻塞，从而去执行一些耗时的任务。

线程的生命周期直接被进程所影响，进程死、线程死。

*每个新起的线程会至少消耗64KB的内存。*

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

只更改线程优先级不足以避免 `UI线程` 被卡的风险，当存在 `100` 个优先级低的线程和一个 `UI线程` 时，那此时这 `100` 个优先级低的线程获得 `CPU` 调用的机会和 `UI线程` 获得 `CPU` 调用的机会就差不多了，假如 `100` 个不够，还可以 `1000`、`10000` 个，总之是有办法让 `UI线程` 卡的。

`android` 系统为了解决上述问题，把线程进行分组，其中两个组非常重要，如下：

1. `default group`: `UI线程` 就被分在这个组中，即线程优先级为 `Process.THREAD_PRIORITY_DEFAULT` 的线程被归为此组；
2. `background group`: 线程优先级为 `Process.THREAD_PRIORITY_BACKGROUND` 的线程被归为此组；包括后台进程中的线程也会被归为此组，此时忽略该线程的优先级。

当 `default group` 组中的线程工作时，`background group` 组中的线程获得 `CPU` 调用的机会只有 `5% ~ 10%`，从而保证了 `default group` 组中的线程能够获得足够的 `CPU` 调用时间，即保证了 `UI线程` 能够获得足够的 `CPU` 调用时间。

进程的属性变化也会影响到线程的调度，当一个 `app` 进入后台，该 `app` 所属的整个线程都将进入 `background group`，以确保前台进程获得尽可能多的 `CPU` 资源。

###三、线程关键字

####1. volatile

[volatile关键字](https://juejin.im/post/5a2b53b7f265da432a7b821c)

####1.1 volatile 的特性

被 `volatile` 修饰的变量具有如下两个特性：

1. 保证了不同的线程对该变量操作的内存可见性；
2. 禁止指令重排序；

####1.2 Java 并发过程中的三个特征

先聊聊 `Java` 的内存模型，如下：

![](images/Thread/java_cache_model.jpg)

`Java` 规定所有的变量都存在**主存**中，每个线程又包含了自己的工作内存，所有的线程操作都是以工作内存为主，操作前从主存中读取数据，操作后将数据同步到主存中。

**主存可以认为是堆内存，工作内存可以认为是栈内存。**

此内存模型因为工作内存的存在，会加快操作速度，但是也带来了问题，如下：

```
i = i+1;
```

`i` 的初始值为0，如果一个线程执行上述操作，执行结果为1；那如果是两个线程执行上述操作，结果是1还是2呢？

**第一种情况：**

```
线程1：从主存中读取 i，此时 i=0；
      执行操作 i+1；
      执行赋值操作，此时 i=1；
线程2：从主存中读取 i，此时由于线程1还没有将 i 写回主存，所以此时 i=0；
      执行操作 i+1，此时 i=1；
线程1：将 i 写回主存，此时主存中 i=1；
线程2：执行赋值操作，此时 i=1；
      将 i 写回主存，此时主存中 i 已经是 1 了，再次赋值 1。
```
**第二种情况：**

```
线程1：从主存中读取 i，此时 i=0；
      执行操作 i+1；
      执行赋值操作，此时 i=1；
      将 i 写回主存，此时主存中 i=1；
线程2：从主存中读取 i，此时由于线程1已经执行完，所以此时 i=1；
      执行操作 i+1，此时 i=2；
      执行赋值操作，此时 i=2；
      将 i 写回主存，此时主存中 i=2；
```

针对上述的问题，`Java` 在并发过程中需要保证三个特性：**原子性、可见性、有序性**；



####1.2.1 原子性（Atomicity）

原子性操作就是指这些操作是不可中断的，要么一次执行完，要么就不执行。

**`Java` 中规定对基本数据类型的读取和赋值操作是原子性操作；**

由于 `long` 与 `double` 的长度是8个字节，即64位，因此在32位的虚拟机上，得分成两步进行读取与赋值，64位的虚拟机上就可以一次读取与赋值，因此，**在32位的虚拟机上，对 `long` 与 `double` 的读取与赋值是非原子性操作，而在64位的虚拟机上，是原子性操作。**

*对字符串的操作是否是原子性操作？*

```
int i = 2;
int j = i;
i++;
i = i + 1；
```
如上述代码所示，

* `i = 2` 是 `int` 类型的赋值操作，肯定是原子性操作；
* `j = i` 是先读取 `i` 的值，然后在赋值给 `j`，分两步走，所以这不是原子性操作；
* `i++` 与 `i = i+1` 是等效的，先读取 `i` 的值，在加1，然后在赋值给 `i`，分三步走，所以也不是原子性操作。

对于非原子性操作，我们可以通过 `synchronized` 与 `ReentrantLock` 锁的机制来保证原子性。

####1.2.2 可见性（Visibility）

可见性就是指一个变量被多个线程操作时，每个线程都能取到这个变量的最新值。

`Java` 就是利用 `volatile` 来保证变量的可见性的；当一个变量被 `volatile` 修饰时，那么对它的修改会立刻刷新到主存中，并通知其他线程该变量刷新了，需要重新读取。

可以通过 `synchronized` 或者 `ReentrantLock` 也可以保证可见性，但是锁的机制开销也大，`volatile` 相对来说，开销较小。

####1.2.3 有序性（Ordering）

`Java` 允许编译器和处理器在**不改变执行结果的前提下，对指令进行重排序；**目的是让程序执行的更快；如下代码：

```
int a = 0;
boolean flag = false;

public void write() {
    a = 2;                  //1
    flag = true;            //2
}

public void multiply() {
    if (flag) {             //3
        int result = a * a; //4
    }
    
}
```
假如有两个线程执行上述代码，线程1先执行 `write()` 方法，紧跟着线程2执行 `multiply()` 方法，最后 `result` 的值是多少呢？

编译器和处理器可能对指令进行重排序，如在线程1中，由于 `write()` 方法中，两条语句调换顺序不会改变线程1的执行结果，因此语句1和语句2可能调换顺序，假如4条语句的执行前后顺序是 `1->2->3->4`，那结果 `result = 4`，如果执行顺序是 `2->3->4->1`，那结果 `result = 0`

如果用 `volatile` 修饰 `flag` 对象，那当执行到语句2时，语句2之前的代码都已经执行完了，即语句2不会排到语句1之前了，禁止指令重排序，从而确保程序的有序性；

**其实变量 `a` 也应该是被 `volatile` 修饰的，否则无法保证 `a` 可见性。**

再比如利用双重检查的单例模式，如下：

```
private static LockerManager instance;
private LockerManager() {
}
public static LockerManager getInstance() {
    if (instance == null) {
        synchronized (LockerManager.class) {
            if (instance == null) {
                instance = new LockerManager();
            }
        }
    }
    return instance;
}
```
上述的单例模式很可能会获得一个未初始化的单例对象，这是因为指令重排序的原因；

首先 `instance = new LockerManager()` 这条语句会编译出三条指令，如下：

1. 为对象分配空间；
2. 初始化对象；
3. 将 `instance` 变量指向刚刚分配的内存地址；

由于步骤 2、3交换不会导致单线程下的执行结果，因此执行顺序可能是 `1->3->2`，假如按此执行顺序，刚执行完步骤 3，另一个线程就去获取该单例对象，当执行第一个判空时，发现不是空的，就直接返回该对象，其实这时该对象只是有了内存地址，但是还没有初始化呢；

解决上述问题，也是用 `volatile` 修饰 `instance` 对象，这样就禁止了有关 `instance` 的指令重排，避免出现非空但是未初始化的对象。

单例模式出现的问题，也可以通过自己设置一个标示位来判断是否已经初始化。

####1.3 volatile 能不能保证原子性

答案是**不能**； 

`volatile` 只能保证单个 `volatile` 变量的读与写是原子性的；但是对于类似于 `i++` 这种复合操作就不能保证了，如下：

```
public class Main {

    public volatile int result = 0;

    public void increase() {
        result++;
    }

    public static void main(String[] args) {

        final Main main = new Main();
        for(int i=0;i<100;i++){
            new Thread(){
                public void run() {
                    for(int j=0;j<100;j++)
                        main.increase();
                };
            }.start();
        }

        while(Thread.activeCount()>2)  //保证前面的线程都执行完，2代表程序中至少有两个线程是活着的
            Thread.yield(); //使当前线程由运行态变为可执行态，cpu 从众多可执行态的线程中随机挑选一个运行
        System.out.println(main.result);
    }
}
```
最后输出的结果一定是 `10000`吗？**不一定**。有时候会小于 `10000`，这是因为 `result++` 是一个复合操作，先读 `result` 的值，再执行加1，再写会内存；

假如线程1先读了 `result` 的值，为10，此时被阻塞了，那线程2此时去读取 `result` 的值，也为10，因为线程1没有对 `result` 进行修改；那当两个线程执行完后，就是 `11`，而不是 `12`。

要想保证原子性，我们可以用 `synchronized` 与 `ReentrantLock` 来保证，也可以使用并发包下的**原子类**，如：`AtomicInteger`。

####1.4 volatile 底层的实现机制

如果把加入 `volatile` 关键字的代码和未加入 `volatile` 关键字的代码都生成汇编代码，会发现加入`volatile` 关键字的代码会多出一个 `lock` 前缀指令。

`lock` 前缀指令相当于一个内存屏障，内存屏障提供了以下三个功能：

1. 它确保指令重排序时不会把其后面的指令排到内存屏障之前的位置，也不会把前面的指令排到内存屏障的后面；即在执行到内存屏障这句指令时，在它前面的操作已经全部完成；
2. 它会强制将对缓存的修改操作立即写入主存；
3. 如果是写操作，它会导致其他CPU中对应的缓存行无效，从而重新去主存中读取。

####1.5 volatile 的应用

1. 如状态量的标记，如上面提供的例子中，`flag` 需标记为 `volatile`的，且变量 `a` 也应该是 `volatile` 的；
2. 单例模式的实现，典型的双重检查，需要将 `intance` 声明为 `volatile` 的，防止出现**未初始化的单例对象**。


####2. ThreadLocal

`ThreadLocal` 是一个线程内部的数据存储类，即在 `A` 线程存储的数据，只有在 `A` 线程中才能获取到该数据。

`ThreadLocal` 是一个泛型类。

一般来说，当某些数据以线程为作用域且不同的线程具有不同的数据副本时，就可以考虑采用 `ThreadLocal`，如：

>在 `Looper` 就有个 `ThreadLocal` 对象，此对象是一个静态变量，此对象用于保存 `Looper` 对象，而每个线程都有各自的 `Looper` 对象。

####2.1 基本用法

**创建：** 一般为静态变量，方便在各个线程中调用，否则还得把此 `ThreadLocal` 对象传入各个线程。

```
public static final ThreadLocal<Looper> sThreadLocal = new ThreadLocal<Looper>();
```

**存储：**

```
sThreadLocal.set(new Looper(true));
```

**获取：**

```
sThreadLocal.get();
```

####2.2 原理分析

**set()方法：**

```
  public void set(T value) {
        Thread t = Thread.currentThread();
        ThreadLocalMap map = getMap(t);
        if (map != null)
            map.set(this, value);
        else
            createMap(t, value);
    }
```

可以看出先获取当前线程的对象 `Thread`，然后通过 `Thread` 对象获取到一个 `ThreadLocalMap` 对象，然后把数据存放在此 `ThreadLocalMap` 对象中，每个 `Thread` 对象都会有一个 `ThreadLocalMap` 对象。

`ThreadLocalMap` 对象是 `ThreadLocal` 类中的一个静态内部类；`ThreadLocalMap` 是类似于 `Map`，但不是 `Map`；它也有 `key` 与 `value`，`key` 就是 `ThreadLocal` 对象，`value` 就是需要保存的值；它内部有一个 `Entry[]` 数组，`Entry` 的定义如下：

```
static class Entry extends WeakReference<ThreadLocal<?>> {
    /** The value associated with this ThreadLocal. */
    Object value;
    Entry(ThreadLocal<?> k, Object v) {
        super(k);
        value = v;
    }
}
```
`Entry` 是一个弱引用类，它保存了 `ThreadLocal` 对象以及要保存的数据；

在调用 `ThreadLocalMap#set()` 方法时，会遍历一遍 `Entry[]` 数组，如果此 `ThreadLocal` 对象存过了，那只修改 `value` 值就可以了，否则就创建一个 `Entry` 对象，并保存起来。

**get()方法：**

```
public T get() {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) {
            @SuppressWarnings("unchecked")
            T result = (T)e.value;
            return result;
        }
    }
    return setInitialValue();
}
``` 

同理，也是先获取到当前线程的对象 `Thread`，然后通过此 `Thread` 对象，获取 `ThreadLocalMap` 对象，然后再通过 `ThreadLocalMap` 对象根据当前 `ThreadLocal` 对象获取 `Entry` 对象，如果获取到的 `Entry` 对象不为空，则返回其 `value` 值，如果为空，则代表没有保存过数据，就把默认值保存给此 `ThreadLocal` 对象，并返回默认值。

我们也可以重写 `ThreadLocal#initialValue()` 方法，来返回我们想要的默认值。

####2.3 总结

`ThreadLocal` 是在线程内存取数据，每个线程都有自己独立的存储结构。

`ThreadLocal` 的本质就是利用 `Thread` 的成员变量 `ThreadLocalMap` 来存储数据的；`ThreadLocalMap` 是定义在 `ThreadLocal` 中的一个静态内部类，其利用一个 `Entry[]` 数组来保存数据，`Entry` 是继承 `WeakReference<ThreadLocal<?>>` 的一个弱引用的静态内部类。

####3. AtomicBoolean、AtomicInteger等原子类型的基本数据类型

这些基本数据类型的原子类主要是利用 `volatile` 来保证可见性、有序性（禁止指令重排序），利用 `sun.misc.Unsafe` 来保证原子性，如 `AtomicInteger#getAndIncrement` 来代替 `i++` 等。


###四、启动线程的方式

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

`AsyncTask` 的线程优先级是 `Process.THREAD_PRIORITY_BACKGROUND`，优先级比较 `UI 线程` 的低，且不能更改此优先级。

####5. 线程池（ThreadPoolExecutor）

线程池的作用：

1. 复用线程池中的线程，避免频繁地创建和销毁线程带来的性能消耗；
2. 有效控制线程的最大并发数量，防止线程过大导致抢占资源造成系统阻塞；
3. 可以对线程做一些统一的管理。

`ThreadPoolExecutor` 类是对线程池的具体实现，它实现了 `ExecutorService` 接口，`ExecutorService` 也继承了 `Executor` 接口；

`ThreadPoolExecutor` 是通过构造方法来配置线程池的参数，有多个构造函数，以其中一个为例，代码如下：

```
public ThreadPoolExecutor(int corePoolSize,
                          int maximumPoolSize,
                          long keepAliveTime,
                          TimeUnit unit,
                          BlockingQueue<Runnable> workQueue,
                          ThreadFactory threadFactory,
                          RejectedExecutionHandler handler) {
    if (corePoolSize < 0 ||
        maximumPoolSize <= 0 ||
        maximumPoolSize < corePoolSize ||
        keepAliveTime < 0)
        throw new IllegalArgumentException();
    if (workQueue == null || threadFactory == null || handler == null)
        throw new NullPointerException();
    this.acc = System.getSecurityManager() == null ?
            null :
            AccessController.getContext();
    this.corePoolSize = corePoolSize;
    this.maximumPoolSize = maximumPoolSize;
    this.workQueue = workQueue;
    this.keepAliveTime = unit.toNanos(keepAliveTime);
    this.threadFactory = threadFactory;
    this.handler = handler;
}
```
1. `corePoolSize`： 线程池核心线程的数量，不能小于零，即使线程池中没有任务，核心线程也会存活，这样就避免了创建和销毁线程所带来的性能消耗，且非核心线程空闲时也会存活一段时间（`keepAliveTime`），也避免了创建和销毁线程所带来的性能消耗。
2. `maximumPoolSize`: 线程池中的最大线程数，必须大于零且必须大于等于 `corePoolSize`，否则抛出 `IllegalArgumentException` 异常；此数量包括核心线程与非核心线程，非核心线程空闲时会存活一段时间（`keepAliveTime`），不会一直存活；
3. `keepAliveTime`: 指线程空闲时存活的最长时间，不能小于零，**等于零，就代表任务执行完立马销毁；**非核心线程空闲的时间超过 `keepAliveTime` 就会被销毁；**当调用 `ThreadPoolExecutor#allowCoreThreadTimeOut(true)`后，核心线程空闲时也就有了最长存活时间，即核心线程空闲的时间超过 `keepAliveTime` 就会被销毁，此时 `keepAliveTime` 不能等于零，否则就会抛出异常。**
4. `unit`: 超时时间的单位，如 `TimeUnit.SECONDS`；
5. `workQueue`: 线程池中的任务队列，我们提交的任务（没有执行的）都在这个队列中；
6. `threadfactory`: 用于创建线程的，可以自定义线程 `name`；`ThreadPoolExecutor` 也有默认的 `ThreadFactory`，可以通过 `Executors.defaultThreadFactory()` 获取；
7. `handler`: 当任务队列（`workQueue`）已满，且线程池中线程的数量达到上限（`maximumPoolSize`），那此时如果再来任务，就会被线程池拒绝执行，则会通过 `RejectExecutionhandler#rejectedExecution()` 去处理，如：你可以抛出异常；`ThreadPoolExecutor` 中默认的 `RejectedExecutionHandler` 就是通过抛出异常来处理拒绝的任务，此时应用由于崩溃而停止。

**线程池主要 `api`:**

1. `execute(Runnable command)`: 执行任务的方法，无返回值，
2. `submit(Runnable task)`: 执行任务，可以得到一个 `Future` 类型的返回值，通过此对象可以尝试取消任务，也可以通过 `Future#get()` 方法得到任务执行结果。
3. `shutDown()`: 停止接收外部的任务，执行完队列中以及正在执行的任务，然后才停止；
4. `shutDownNow()`: 停止接收外部的任务，忽略队列中的任务，并尝试中断正在执行的任务（有可能），中断了的话，就结束了，未中断则等正在执行的任务执行完，就结束了。

---

**任务队列 `workQueue`：**

该任务队列是一个阻塞队列，必须实现 `BlockingQueue` 接口；

任务队列是存放已提交但还未执行的任务；只有当线程池中核心线程的数量达到上限时，才会把提交的任务存放到任务队列中。

此队列是可以设置一个上限的，即最大存储量，当任务队列已满且线程池中的线程数量已达到最大数量（`maximumPoolSize`），那此时再提交的任务就会拒绝，同时交给 `RejectedExecutionHandler` 去处理。

如果此队列不设置上限，那此队列就不会存满，那就不会去创建非核心线程，也不会拒绝任务。

----

**常见的阻塞队列：**

阻塞队列都必须实现 `BlockingQueue` 接口；

#####1. `LinkedBlockingDeque`

基于链表的阻塞队列。

#####2. `ArrayBlockingQueue`:

基于数组的有界阻塞队列。

#####3. `SynchronousQueue`: 

`SynchronousQueue` 是一个没有数据存储空间的阻塞队列，从而也没有容量的概念了，它维护的是一组线程，如果一个生产者线程对其执行了插入操作 `put`，则必须等待消费者的线程来执行移除操作 `take`，否则就会一直阻塞；即 `SynchronousQueue` 的 `put` 和 `take` 一一对应，如果发生 `put`，就必须等待 `take` 之后，才能第二次 `put`。

**核心 `api`:**

```
take() & put() // 这是阻塞的，会阻塞线程
poll() & offer() // 这是非阻塞的，立即返回结果，当操作不成功的时候，会返回 false，否则返回 true
```

**特点：**

1. 无数据存储空间，从而也没有容量的概念，它维护的是一组线程；
2. `SynchronousQueue` 的 `put` 和 `take` 一一对应，如果发生 `put`，`put` 线程就会阻塞，必须等待 `take` 之后，才能再次 `put`；
3. 采用无锁算法（`cas & spin`），性能更好；

**应用：**

线程池 `CachedThreadPool` 就应用了此阻塞队列，此线程池用的是 `poll() & offer()`组合，如果发现 `offer()` 没有成功，就会去创建线程，再去执行任务。

----

**核心线程的创建：**

核心线程只有在用到的情况下，才去创建，即如果需要创建的线程数量是3，核心线程的数量是5，那此时线程池中就有3个线程。核心线程默认是一旦创建，就不会销毁，直到程序被销毁；如果调用了`ThreadPoolExecutor#allowCoreThreadTimeOut(true)`，则核心线程空闲时间超过 `keepAliveTime` 就会被销毁。

----

**什么情况下会创建非核心线程：**

创建非核心线程得同时满足以下三个条件：

1. 线程池中的最大线程数大于核心线程数，即 `maximumPoolSize > corePoolSize`
2. 核心线程不够用，即核心线程的数量达到上限 `corePoolSize`；
2. 线程池中的任务队列已满，即 `workQueue` 已存满；

只要同时达到以上三个条件，就会去创建非核心线程。

---

**什么情况下拒绝任务：**

线程池同时达到如下两个条件就会拒绝任务：

1. 任务队列已满；
2. 线程池中的线程数量达到最大线程数（`maximumPoolSize`)；

只要同时达到以上两个条件，线程池就会拒绝任务，且同时交给 `RejectedExecutionHandler` 去处理。

---

**当核心线程数为零的情况：**

如果任务队列能够存储所有任务，则只会创建一个非核心线程按队列顺序执行任务；

如果任务队列存满了，则就会创建 `x` 个非核心线程去执行任务，**`x = 当前任务总数 - 队列总存储量`**，且 `x` 不能超过线程池最大线程数，如果超过，则交由 `RejectedExecutionHandler` 来处理。

`SynchronousQueue` 队列是没有数据存储空间的，可以理解为来一个就必须处理一个，因此只要是 `SynchronousQueue` 队列，来一个任务就必须执行，如果有空闲线程就立即执行，如果没有，就创建新的线程去执行。

---

**`ThreadFactory` 的最佳实现：**

```
public class NamedThreadFactory implements ThreadFactory {
    private final ThreadFactory mDefaultThreadFactory;
    private final String mBaseName;
    private final AtomicInteger mCount = new AtomicInteger(0);

    public NamedThreadFactory(final String baseName) {
        mDefaultThreadFactory = Executors.defaultThreadFactory();
        mBaseName = baseName;
    }

    @Override
    public Thread newThread(final Runnable runnable) {
        final Thread thread = mDefaultThreadFactory.newThread(runnable);
        thread.setName(mBaseName + "-" + mCount.getAndIncrement());
        return thread;
    }
}
```
此类利用 `Executors.defaultThreadFactory()` 来创建线程，只是重新修改了下线程的名字。

---

####1. 线程池的分类

`Android` 帮我们实现了四种线程池；方便我们直接使用。

####1.1 FixedThreadPool

通过 `Executors.newFixedThreadPool(int nThreads)` 方法创建；

**特点：**

1. 核心线程数量与线程池最大线程数量都是 `nThreads`，因此没有非核心线程；
2. 任务队列没有上限，使用 `LinkedBlockingQueue` 队列；
3. 核心线程一旦创建，就不会销毁，即没有空闲时超时机制。

####1.2 CachedThreadPool

通过 `Executors.newCachedThreadPool()` 方法创建；

**特点：**

1. 无核心线程，都是非核心线程，且可以创建无限多的非核心线程；
2. 这些非核心线程空闲时的存活时长为 `60秒`；
3. 使用 `SynchronousQueue` 队列，因此来一个任务，就会执行此任务，如果没有空闲线程，就会创建新的线程去执行。

**备注：**

`SynchronousQueue` 是实现 `CachedThreadPool` 线程池的关键。

####1.3 ScheduledThreadPool

通过 `Executors.newScheduledThreadPool(int corePoolSize)` 方法创建；

**特点：**

1. 核心线程数为 `corePoolSize`，总线程数无限大，且核心线程一旦创建，就不会销毁；
2. 非核心线程的空闲存活时间为零，即一旦空闲，就会被销毁；
3. 队列使用 `DelayedWorkQueue`，此队列就是专门为 `ScheduledThreadPool` 设计的，为了能够执行延迟任务；

**独有的 `api`:**

1. `schedule((Runnable command,long delay,TimeUnit unit)`: 执行延迟任务。
2. ......

####1.4 SingleThreadExecutor

通过 `Executors.newSingleThreadExecutor()` 方法创建；

**特点：**

1. 只有一个核心线程，线程池最大线程数量也为1，因此整个线程池只有一个核心线程，且此核心线程一旦创建，就不会销毁；
2. 队列使用 `LinkedBlockingQueue`，且容量无限；

**由于此线程池只有一个线程，且队列容量无限，因此可以让任务按队列顺序执行，先到先执行，后到等着。**

###五、停止线程的方式

停止一个线程的最佳方法是让它执行完毕，没有办法确保立即停止一个正在运行的线程，但是你可以舍弃此线程的执行结果。  

1. 以 `Thread` 的方式开启的线程，如果 `run` 方法中有一个循环逻辑，那就可以在此循环中加入检测逻辑，可以用 `Thread#isInterrupted()` 或者 `Thread.interrupted()` 方法来判断此线程是否已中断，外部可以调用 `Thread#interrupt()` 方法使得中断标示位为 `true`，当下次循环的时候，发现 `isInterrupted()` 为 `true`，就可以跳出循坏，终止线程了。如果线程正在阻塞，那调用 `interrupt()` 方法就会立即停止线程，并抛出 `InterruptedException` 异常。

2. `HandlerThread` 可以调用 `quit()` 和 `quitSafely()` 来停止线程。
3. `IntentService` 当消息队列中没有消息了，就会自动停止线程，并销毁 `Service`。
4. `AsyncTask` 的 `cancel()` 方法也不能正真的取消任务，只是设置了标示位，可以在 `doInBackground()` 方法中去判断；除此之外，如果传入的参数为 `true` ，则调用 `Thread#interrupt()` 方法试图取消任务，只有在阻塞中的任务才会被取消。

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
5. `wait()`、`notify()`、`notifyAll()` 这三个方法必须在**synchronized 修饰的非静态方法或者代码块**中调用，且必须是**对象锁**，如：`synchronized(lock){......}`；否则会抛出 `java.lang.IllegalMonitorStateException: object not locked by thread before wait()`。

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

**每个 `Thread` 对象只能调用一次 `start()` 方法。**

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

`Thread` 提供了 `setDaemon()` 方法来设置该线程为守护线程，也可以通过 `isDaemon()` 方法来判断该线程是否是守护线程；

`Thread` 默认是用户线程；

常见的守护线程**如垃圾回收线程**；

当所有的用户线程执行完毕，`JVM` 就会终止；因此创建守护线程需要注意，因为守护线程可能执行到一半，`JVM` 就终止了，因为此时所有的用户线程已执行完毕。

####2.10 Thread.activeCount()

此方法是一个静态方法，返回的是当前线程所在的线程组以及该线程组的子线程组中的活跃的线程数；

####2.11 Therad#stop()

此方法用作停止线程，但是此方法已经被废弃了，因为 `stop` 方法不安全。

####3. Condition#await()、signal()

`Condition` 是一个接口，实现类是在 `AbstractQueuedSynchronizer` 类中的内部类 `ConditionObject`。

一般都是通过 `ReentrantLock#newCondition()` 方法得到一个 `Condition` 的实例对象。

`Condition#await()、signal()` 与 `Object#wait()、notify()` 的作用基本相似；

`Condition` 是与 `ReentrantLock` 配合，而 `Object#wait()、notify()` 与 `synchronized` 配合；由于 `ReentrantLock` 加锁之后，需要手动 `unlock()` ，因此 `ReentrantLock` 不能与 `Object#wait()、notifiy()` 配合使用。

在 `Condition` 的实现类 `ConditionObject` 中实现了一个队列的数据结构，用于保存挂起的线程，相关方法如下：

1. `await()`: 如果当前线程已经被中断了，就立即抛出 `InterruptedException` 异常，否则，将当前线程挂起，加入队列中，并主动释放 `ReentrantLock` 锁；
2. `awaitUninterruptibly()`: 跟 `await()` 方法唯一的区别就是不会检测当前线程是否被中断，即不会抛出异常；
3. `awaitNanos(long nanosTimeout)`: 等待 `nanosTimeout` 纳秒后自动唤醒；
4. `await(long time, TimeUnit unit)`: 等待 `time` 时间后自动唤醒；
5. `awaitUntil(Date deadline)`: 一直等到 `deadline` 时间后，自动唤醒；
6. `signal()`: 唤醒队首的线程；
7. `singalAll()`: 唤醒队列中所有的线程；

###六、线程同步（锁机制）

锁机制是为了保证多线程编程中的**原子性**，保证**一段代码**一次性执行完，而不是针对单个对象的，而且只对上了锁的代码块起作用。

`Java` 提供了两种锁机制：

1. `synchronized` 关键字
2. `ReentrantLock` 类

####6.1 synchronized 关键字

`synchronized` 锁分为**对象锁**与**类锁**；

####6.1.1 对象锁

**对象锁的实现方式：**

#####1. 修饰非静态方法：

```
public synchronized void increaseMoney(int num) {
    ......
}
```
#####2. 修饰代码块：

```
 public void increaseMoney(int num) {
     ......
     synchronized(this){ //this代表的该类的实例对象，或者 MyClass.this，即当前该类的实例对象；切记：
         ......                             
     } 
     ......                      
 }
```

```
 private final Object LOCK = new Object();
 public void increaseMoney(int num) {
     ......
     synchronized(LOCK){
         ......                             
     } 
     ......                      
 }
```

`this`、`MyClass.this`、`LOCK` 仅仅是作为一个锁对象，类似于一把钥匙，一个锁对象就相当于一把钥匙，那个代码块拿到了对的钥匙就可以先执行了。

**当一个对象作为锁对象后，并不会影响到该对象自身的行为，即该对象的方法并不会就自动上锁了。**

**使用场景：** 如果多个线程操作同一个实例对象的方法时，那对于该对象中上了锁的方法或者代码块同时只能有一个线程去访问，其他**后来的线程**处于阻塞状态，直到锁被释放了；而普通方法或者代码块（没有锁的方法或者代码块）不受影响，可以同时被多个线程操作。

**作用域：** 只作用于该对象上了锁的方法和代码块。

####6.1.2 类锁

**类锁跟对象锁的唯一区别：**

类锁能锁住该类的所有的实例对象的上了锁的方法或者代码块，而对象锁只能锁着自身上了锁的方法或者代码块。

**类锁的实现方式：**

#####1. 修饰静态方法：

```
public synchronized static void increaseMoney(int num) {
    ......
}
```

#####2. 修饰代码块：

```
public class Rango{

    public void increaseMoney(int num) {
         ......
         synchronized(Rango.class){
              ......                             
         } 
         ......                      
     }
}
```

如果有多个 `Rango` 对象，则同一时刻只能有一个线程、一个对象去访问该类的上了类锁的方法或者代码块。

**使用场景：** 如使用双检测的方式实现单例模式，会用到类锁；只有上了锁的方法或者代码块才会被锁住，其他方法可以被多个线程同时访问；

**作用域：** 作用该类的所有实例对象，即如该类有多个实例对象，且被多个线程调用不同的实例对象，则同一时刻只能有一个线程、一个对象去访问其上了类锁的方法或者代码块。

####6.1.3 修饰代码块的好处

如果一个方法中所有的代码都需要上锁，则可以修饰方法；但如果是只有一小部分代码需要上锁，那我们只需要给这部分代码上锁即可，那其他代码就不受锁的限制，可以被多个线程访问；**即上了锁的代码块前面的代码不受锁的限制，但是上了锁的代码块后面的代码仍然要等待上了锁的代码块执行完才能执行。**

####6.1.4 备注

1. 等待 `synchronized` 锁的线程是不能被 `interrupt` 的。
2. 类锁包含对象锁所有的功能，即对象锁能锁住的行为，类锁也是可以的。

####6.2 ReentrantLock 

[ReentrantLock的使用](https://www.jianshu.com/p/155260c8af6c)

[ReentrantLock的实现原理](https://juejin.im/post/5ce91cedf265da1bca51b78a)

[ReentrantLock公平锁与非公平锁](https://blog.csdn.net/lsgqjh/article/details/63685058)

`ReentrantLock` 是一个类，用法简单，是基于 `AQS(AbstractQueuedSynchronizer)` 实现的。

`ReentrantLock` 支持**可重入**、**可中断**、**可超时**、**公平锁与非公平锁**；

####6.2.1 可重入

可重入锁指的是在同一个线程中，可重复可递归调用的锁，在外层使用锁之后，在内层仍然可以使用锁，且不发生死锁（前提得是同一个对象或者 `class`）；`ReentrantLock` 和 `synchronized` 都是可重入锁；

**可重入锁的最大作用就是避免死锁。**

以`synchronized`为例，两个`synchronized` 方法嵌套调用，如下：

```
public class Main implements Runnable {

    int i = 0;
    public synchronized void increase() {
        i++;
        print();
        System.out.println("end......");
    }
    public synchronized void print() {
        i++;
        System.out.println("i = " + i);
    }
    @Override
    public void run() {
        increase();
    }

    public static void main(String[] args) {

        Main main = new Main();
        main.run();
    }
}
```
**结果：**

```
i = 2
end......
```
程序运行结束，且没有发生死锁，说明 `synchronized` 是可重入锁。

以 `ReentrantLock` 为例，也是两个使用 `ReentrantLock` 的方法嵌套调用，如下：

```
public class Main implements Runnable {

    private ReentrantLock lock = new ReentrantLock();
    int i = 0;

    public void increase() {
        lock.lock();
        try {
            i++;
            print();
        } finally {
            lock.unlock();
        }
        System.out.println("end......");
    }

    public void print() {
        lock.lock();
        try {
            i++;
            System.out.println("i = " + i);
        } finally {
            lock.unlock();
        }
    }

    @Override
    public void run() {
        increase();
    }

    public static void main(String[] args) {
        Main main = new Main();
        main.run();
    }
}
```

**结果：**

```
i = 2
end......
```
程序运行结束，且没有发生死锁，说明 `ReentrantLock` 是可重入锁。

**可重入锁的应用：**

1. 两个加锁的方法嵌套调用，如上述例子；
2. 重写父类**上了锁**的方法，并调用父类的方法，如下：

```
public class Widget{
    public synchronized void doSomething(){
        ........
    }
}

public class LoggingWidget extends Widget{
    public synchronized void doSomething(){
        super.doSomething();
    }
}
```

**不可重入锁**

```
public class UnReentrantLock {

    private AtomicReference<Thread> owner = new AtomicReference<>();
    public void lock() {
        Thread current = Thread.currentThread();
        for (; ; ) {
            // 如果 owner.get() == null，则执行 owner.set(current)，并返回true，否则返回false;
            if (owner.compareAndSet(null, current)) {
                return;
            }
            System.out.println("lock.........");
        }
    }

    public void unlock() {
        Thread current = Thread.currentThread();
        owner.compareAndSet(current, null);
    }
}

public class Main implements Runnable {

    private UnReentrantLock lock = new UnReentrantLock();
    int i = 0;

    public void increase() {
        lock.lock();
        try {
            i++;
            print();
        } finally {
            lock.unlock();
        }

        System.out.println("end......");
    }

    public void print() {
        lock.lock();
        try {
            i++;
            System.out.println("i = " + i);
        } finally {
            lock.unlock();
        }
    }

    @Override
    public void run() {
        increase();
    }

    public static void main(String[] args) {
        Main main = new Main();
        main.run();
    }
}
```
`UnReentrantLock` 是自己定义的不可重入锁，**切记上述代码是运行在同一个线程中的，**上述代码执行结果如下：

```
......
lock.........
lock.........
lock.........
......
```
从结果看，当前线程一直在自旋，即发生了死锁。这是因为在 `print()` 方法中再次调用 `lock.lock()` 方法时，`owner.compareAndSet(null, current)` 一直返回的是 `false`，这是因为当第一次调用 `lock.lock()` 方法时，已经把 `owner` 的值设置为 `current` 了；因此 `for` 循环一直循环，没法终止，这就导致了死锁。**因此 `UnReentrantLock` 是不可重入锁。**

**对上述不可重入锁 `UnReentrantLock` 进行简单的改进，即可变为可重入锁，如下：**

```
public class UnReentrantLock {

    private AtomicReference<Thread> owner = new AtomicReference<>();
    private int state = 0;

    public void lock() {
        Thread current = Thread.currentThread();
        if (current == owner.get()) {
            state++;
            return;
        }
        for (; ; ) {
            if (owner.compareAndSet(null, current)) {
                return;
            }
            System.out.println("lock.........");
        }
    }

    public void unlock() {
        Thread current = Thread.currentThread();
        if (current == owner.get()) {
            if (state != 0) {
                state--;
            } else {
                owner.compareAndSet(current, null);
            }
        }
    }
}
```
在每次执行 `lock` 操作时，判断当前锁的持有者是否是当前线程，如果是，则 `state` 加1，否则继续判断；`unlock()` 操作也是，得先去判断 `state` 变量是否为0； 这样就实现了**可重入锁。**

**`ReentrantLock` 实现可重入锁的思路也是这样的，采用计数器。（可查看源码）**

####6.2.2 可中断

与 `synchronized` 不同，`ReentrantLock` 是可以中断的，`synchronized` 一旦尝试获取锁，就会一直等待，直到获取到锁。

只有当使用 `ReentrantLock#lockInterruptibly()` 或者 `ReentrantLock#tryLock(long timeout,TimeUnit unit)` 方法时，且该线程 `threadA` 阻塞时，此时在其他线程中调用 `threadA.interrupt()` 方法，就可以中断 `threadA` 线程，同时抛出 `InterruptedException` 异常，我们捕获到异常就可以自己处理了。

####6.2.3 可超时

`ReentrantLock` 可以设置等待时间，即当发生阻塞时，最长等待多长时间。

* `tryLock()`：立即返回结果，如果获得了锁，返回 `true`，否则就返回 `false`，不会等待，即不会阻塞；
* `tryLock(long timeout,TimeUnit unit)`: 如果发生阻塞，则最长等待 `timeout` 这么长的时间，`unit` 是时间的单位，超时后还没有获得锁，就立即返回 `false`，超时之前获得锁成功后，返回 `true`，如果超时之前被中断了，就抛出 `InterruptedException` 异常，**即 `tryLock(...)` 方法时可中断的**。

####6.2.4 公平锁与非公平锁

公平锁的概念就是先到先得，后来的排好队，依次获取锁；反之，就是非公平锁。

`ReentrantLock` 是基于 `AbstractQueuedSynchronizer`（队列同步器） 实现的；在 `ReentrantLock` 中有一内部类 `Sync`，`Sync` 继承 `AbstractQueuedSynchronizer`，公平锁与非公平锁都对应一个内部类，且都继承 `Sync`，分别为 `FairSync` 与 `NonfairSync`。`ReentrantLock` 默认是创建一个非公平锁。

**`AbstractQueuedSynchronizer#acquire()` 方法：**

```
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();
}
```
此方法做了两件事：

1. 尝试获取锁，公平锁与非公平锁的`tryAcquire()` 方法是不同的；
2. 如果获取锁失败就加入到队列中。

公平锁与非公平锁的 `unlock()` 都是一样的，都是调用 `AbstractQueuedSynchronizer#release()` 方法：

```
 public final boolean release(int arg) {
        if (tryRelease(arg)) {
            Node h = head;
            if (h != null && h.waitStatus != 0)
                unparkSuccessor(h);
            return true;
        }
        return false;
    }
```

**公平锁与非公平锁的区别主要在于 `lock()` 方法。**

####6.2.4.1 非公平锁的 lock() 方法

```
static final class NonfairSync extends Sync {
    final void lock() {
        // 本质就是给 state 变量赋值，内部是通过反射的机制获取到 state 变量的
        // 此方法是判断 state 是否等于0，如果等于0，就赋值1，并返回 true；否则返回false
        if (compareAndSetState(0, 1))
            setExclusiveOwnerThread(Thread.currentThread());
        else
            acquire(1);
    }
    protected final boolean tryAcquire(int acquires) {
        return nonfairTryAcquire(acquires);
    }
}
```

**`Sync#nonfairTryAcquire()` 方法：**

```
final boolean nonfairTryAcquire(int acquires) {
    final Thread current = Thread.currentThread();
    int c = getState();
    if (c == 0) {
        if (compareAndSetState(0, acquires)) {
            setExclusiveOwnerThread(current);
            return true;
        }
    }
    else if (current == getExclusiveOwnerThread()) {
        int nextc = c + acquires;
        if (nextc < 0) // overflow
            throw new Error("Maximum lock count exceeded");
        setState(nextc);
        return true;
    }
    return false;
}
```
可以看到，在 `NonfairSync` 中重写了 `lock()` 方法与 `tryAcquire()` 方法；

**`lock()` 方法的逻辑：**

1. 判断锁是否被线程获取，没有，就立即获取锁，并保存当前线程，否则调用 `acquire(1)` 方法；
2. `acquire()` 方法会先调用 `tryAcquire()` 方法，`tryAcquire()` 方法又调用了 `nofairTryAcquire()` 方法；
3. `nofairTryAcquire()` 方法中首先判断 `state` 否是等于0，不等于0代表锁已经被线程获取了，如果等于0，就利用 `compareAndSetState()` 方法再次判断并赋值，如果锁没有被获取，就立即获取锁，并保存当前线程，并返回 `true`；如果 `state` 不等于0，就判断获取锁的线程是否是当前线程，是，则 `state` 加1（重入锁的实现机制），否则返回 `false`；
4. 如果 `nonfairTryAcquire()` 返回 `false`，就代表该线程没有获取到锁，则需要加入等待队列，返回 `true`，就代表成功获取锁，不需要加入队列。

####6.2.4.2 公平锁的 lock() 方法

```
static final class FairSync extends Sync {
    private static final long serialVersionUID = -3000897897090466540L;
    final void lock() {
        acquire(1);
    }
    /**
     * Fair version of tryAcquire.  Don't grant access unless
     * recursive call or no waiters or is first.
     */
    protected final boolean tryAcquire(int acquires) {
        final Thread current = Thread.currentThread();
        int c = getState();
        if (c == 0) {
            if (!hasQueuedPredecessors() &&
                compareAndSetState(0, acquires)) {
                setExclusiveOwnerThread(current);
                return true;
            }
        }
        else if (current == getExclusiveOwnerThread()) {
            int nextc = c + acquires;
            if (nextc < 0)
                throw new Error("Maximum lock count exceeded");
            setState(nextc);
            return true;
        }
        return false;
    }
}
```

**`AbstractQueuedSynchronizer#hasQueuedPredecessors()` 方法：**

```
public final boolean hasQueuedPredecessors() {

    Node t = tail; // Read fields in reverse initialization order
    Node h = head;
    Node s;
    return h != t &&
        ((s = h.next) == null || s.thread != Thread.currentThread());
}
```

**`lock()` 方法的逻辑：**

1. 直接调用 `acquire()` 方法，`acquire()` 方法又会调用 `tryAcquire()` 方法；
2. `FairSync` 重写了 `tryAcquire()` 方法，首先判断锁是否被线程获取了，即 `state` 是否等于0，如果等于0，代表没有还没有上锁，紧接着利用 `hasQueuedPredecessors()` 判断队列中是否有线程等待，如果已经有线程等待了，就返回 `false`，并加入队列；如果队列中没有线程等待，就利用 `compareAndSetState()` 方法再次判断并赋值，如果锁没有被获取，就立即获取锁，并保存当前线程，并返回 `true`；如果 `state` 不等于0，就判断获取锁的线程是否是当前线程，是，则 `state` 加1（重入锁的实现机制），并返回 `true`；否则返回 `false`；
3. `tryAcquire()` 返回 `false`，就代表没有得到锁，需要添加到队列中，否则就代表已经得到锁了。


**总结：**

非公平锁的不公平主要体现在 `lock()` 的时候，新的线程 `lock()` 时，不管队列中是否有线程等待，都是尝试去获取锁，此时如果刚好锁被释放了，那新的线程就会得到锁，不会被加入到队列中，因此不公平；而公平锁就不一样，当新的线程 `lock()` 时，会先检查队列中是否已经有线程再等待了，如果有，就会加入到队尾等待，如果没有，才会去尝试获取锁。

**公平锁不是绝对公平的：**

在 `FairSync#tryAcquire()` 方法中，假如此时没有任何一个线程获得锁，且队列中也没有线程等待，线程 `A` 来了，一路畅通无阻，来到了 `tryAcquire()` 方法，执行到了 `hasQueuedPredecessors()` 方法，并执行完了此方法，返回 `false`，恰巧线程 `B` 此时也来了，且 `cpu` 时间片轮到了线程 `B`，由于此时线程 `A` 还没有获得锁，所以线程 `B` 一路畅通无阻，也来到了 `hasQueuedPredecessors()` 方法，也返回了 `false`，如果此时线程 `B` 继续执行，当执行完 `compareAndSetState()` 方法后，`state` 被置为1了，不等于0，那此时线程 `B` 得到锁了，同时 `cpu` 时间片轮转到了线程 `A`，线程 `A` 开始执行，发现 `compareAndSetState()` 方法返回 `false`，那只能加入队列等待了。

明明是线程 `A` 先到，为何线程 `B` 先执行了呢，所以**公平锁不是绝对公平的。**

####6.2.5 Condition的使用

`ReentrantLock` 与 `Condition` 配合使用，就相当于 `synchronized` 与 `Object#wait()、nofify()` 一样，可以灵活控制线程。如下是一个生产者消费者的例子：

```
public class Product {
    private static final int MAX = 10;
    private volatile int count = 0;

    private ReentrantLock lock = new ReentrantLock();
    private Condition fullCondition = lock.newCondition();
    private Condition emptyCondition = lock.newCondition();

    public void put() {
        lock.lock();
        try {
            if (count == MAX) {
                System.out.println("生产： 我已经生产满了，你快点消费啊！！！");
                fullCondition.await();
            }
            count++;
            emptyCondition.signalAll();
            System.out.println("生产：count = " + count);
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            lock.unlock();
        }
    }

    public void take() {
        lock.lock();
        try {
            if (count == 0) {
                System.out.println("消费: 没有产品了，请快点生产，我等你！！！");
                emptyCondition.await();
            }
            count--;
            System.out.println("消费： count = " + count);
            fullCondition.signalAll();
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        } finally {
            lock.unlock();
        }
    }
}
```

####6.3 synchronized 关键字与 ReentrantLock 对比

**共同点：**

1. 都是重入锁；

**不同点：**

1. `ReentrantLock` 有公平锁和非公平锁，而 `synchronized` 只有非公平锁；
2. `ReentrantLock` 支持尝试获取锁（立即返回结果：`tryLock()`），而 `synchronized` 不支持；
3. `ReentrantLock` 支持超时（`tryLock(long time,TimeUnit unit)`），而 `synchronized` 不支持；
4. `ReentrantLock` 可相应中断（`lockInterruptibly()` 或者 `tryLock(long time,TimeUnit unit)`），而 `synchronized` 不支持；
5. `ReentrantLock` 与 `Condition` 配合，而 `synchronized` 与 `Object#wait()、notify()` 配合；  

###七、备注

1. 一个程序启动至少包含几个线程：Binder线程、java的守护线程（垃圾回收线程）
2. SurfaceView 可以在子线程中更新UI
3. 只要更新UI的动作发生在Activity#onResume()方法之前，就不会报错，即可以在onCreate()方法中新启一个线程更新UI，这是因为在 onResume()方法之前，系统不知道当前线程是主线程还是子线程。
4. 线程的优先级应该和该线程期望完成的工作量相反，工作量越多，线程优先级越低。


