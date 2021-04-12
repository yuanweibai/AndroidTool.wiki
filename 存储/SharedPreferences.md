##SharedPreferences

[反思｜官方也无力回天？Android SharedPreferences的设计与实现](https://juejin.cn/post/6884505736836022280)

[剖析 SharedPreference apply 引起的 ANR 问题](https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247484387&idx=1&sn=e3c8d6ef52520c51b5e07306d9750e70&scene=21#wechat_redirect)

###一、概述

`SharePreferences` 是**轻量级的存储类**，用来保存 `App` 的各种信息。

本质是以**键值对（`key-value`）**的形式保存数据到 `xml` 文件中的，其保存路径是 `/data/data/{packageName}/shared_prefs`；文件名是 `Context#getSharedPreferences(String name, @PreferencesMode int mode)` 中的 `name`，在加上后缀 `.xml`，即 `{name}.xml`。

相关代码如下：`ContextImpl.java`

```
public File getSharedPreferencesPath(String name) {
        return makeFilename(getPreferencesDir(), name + ".xml");
}

private File getPreferencesDir() {
        synchronized (mSync) {
            if (mPreferencesDir == null) {
                mPreferencesDir = new File(getDataDir(), "shared_prefs");
            }
            return ensurePrivateDirExists(mPreferencesDir);
        }
}
```

###二、读操作

在构造 `SharedPreferences` 对象的时候，就会把该文件中所有的数据读到内存中，保存到一个 `Map` 中；之后每次读取都从内存中读取，速度更快。

相关代码如下：`SharedPreferencesImpl.java`

```
 SharedPreferencesImpl(File file, int mode) {
        mFile = file;
        mBackupFile = makeBackupFile(file);
        mMap = null;
        startLoadFromDisk();
    }

    private void startLoadFromDisk() {
        synchronized (mLock) {
            mLoaded = false;
        }
        new Thread("SharedPreferencesImpl-load") {
            public void run() {
                loadFromDisk();
            }
        }.start();
    }
```

`loadFromDisk()` 就是从文件中读取数据，保存到内存中（`Map`）。

上述代码很清楚，就是在构造方法中调用 `startLoadFromDisk()`，此方法中开启一个线程去把文件中的数据读到内存中，保存到一个 `Map` 对象。

#### getXXX() 方法

以  `getString()` 举例，代码如下：

```
@Override
@Nullable
public String getString(String key, @Nullable String defValue) {
    synchronized (mLock) {
        awaitLoadedLocked();
        String v = (String)mMap.get(key);
        return v != null ? v : defValue;
    }
}

@GuardedBy("mLock")
private void awaitLoadedLocked() {
    if (!mLoaded) {
        // Raise an explicit StrictMode onReadFromDisk for this
        // thread, since the real read will be in a different
        // thread and otherwise ignored by StrictMode.
        BlockGuard.getThreadPolicy().onReadFromDisk();
    }
    while (!mLoaded) {
        try {
            mLock.wait();
        } catch (InterruptedException unused) {
        }
    }
    if (mThrowable != null) {
        throw new IllegalStateException(mThrowable);
    }
}
```

在读数据的时候，首先会检查是否已经把 `xml` 文件中的内容读到内存中了，如果没有就会开启一个 `while` 循环一直等待，且利用 `mLock.wait()` 方法把当前线程（**一般是主线程**）挂起，直到全部数据都读到内存中，才会唤醒当前线程。

**优点：**

避免了笨重的 `I/O` 操作，一次把文件中所有数据读到内存中，之后读取数据从内存中读取，速度更快。

**缺点：**

1. 当文件太大时，读取慢，且内存占用过大，有可能导致 `OOM`；
2. 当文件过大，且在主线程中读取数据时，容易导致主线程卡死，发生 **`ANR`**。


**思考：**

**内存缓存机制**是一种 **空间换时间**的方式，有效的避免了短时间内频繁的 `I/O` 操作对性能产生的影响；我们可以通过良好的代码规范，避免文件过大，从而避免了内存占用过大，以及避免主线程卡死，即 `ANR`。

###写操作

```
sharedPreferences.edit().putString(key, value).commit();
```

或

```
sharedPreferences.edit().putString(key, value).apply();
```

如上所述，写操作有上述两种方法，**疑问：**

1. `edit()` 是干啥的？为什么要这样设计？为什么不是 `sharedPreferences.putString(key, value)` 呢？
2. `commit()` 与 `apply()` 有什么区别？

设计者希望在复杂的业务中，有时候一次操作可能需要更新多个键值对，这样的话，与其多次更新文件，倒不如把这些操作**合并在一起，一次写操作**，同时更新多个键值对，以达到性能的优化。

因此设计了 `Editor` 类，如下：

```
public final class EditorImpl implements Editor {
    private final Object mEditorLock = new Object();
    @GuardedBy("mEditorLock")
    private final Map<String, Object> mModified = new HashMap<>();
    
    @Override
    public Editor putString(String key, @Nullable String value) {
        synchronized (mEditorLock) {
            mModified.put(key, value);
            return this;
        }
    }
  }
```

`Editor` 是一个接口，就定义在 `SharedPreferences` 接口中。

可以看到有一个 `mModified` 对象，此对象是一个 `HashMap`，用于临时保存更新的内容，可以在 `putString()` 方法，只是更改了 `mModified` 对象，并没有更新到 `mMap` 对象（**此对象就是内存中所有的键值对**），以及本地文件中。

更新到 `mMap` 和本地文件的操作是 `commit()` 和 `apply()` 方法，如下：

`EditorImpl.java`

```
public boolean commit() {
    MemoryCommitResult mcr = commitToMemory();
    SharedPreferencesImpl.this.enqueueDiskWrite(
            mcr, null /* sync write on this thread okay */);
    notifyListeners(mcr);
    return mcr.writeToDiskResult;
}

public void apply() {
    final MemoryCommitResult mcr = commitToMemory();
    final Runnable awaitCommit = new Runnable() {
        @Override
        public void run() {
            try {
                mcr.writtenToDiskLatch.await();
            } catch (InterruptedException ignored) {
            }
        }
    };
    QueuedWork.addFinisher(awaitCommit);
    Runnable postWriteRunnable = new Runnable() {
        @Override
        public void run() {
            awaitCommit.run();
            QueuedWork.removeFinisher(awaitCommit);
        }
    };
    SharedPreferencesImpl.this.enqueueDiskWrite(mcr, postWriteRunnable);
    notifyListeners(mcr);
}
```

`commit()` 和 `apply()` 都会先调用 `commitToMemory()` 方法，`commitToMemory()` 方法就是先把 `mModified` 对象中临时保存的键值对复制到 `mMap`（**所有键值对保存的对象**） 中。

`SharedPreferencesImpl#enqueueDiskWrite(final MemoryCommitResult mcr,final Runnable postWriteRunnable)` 方法就是把内存中的所有键值对写入对应的 `xml` 文件中，**把之前的文件改个名，作为备份文件，然后重新创建对应的 `xml` 文件，并写入键值对；**当 `postWriteRunnable` 不是 `null` 时，就是异步操作的，否则就是同步的。因此 `commit()` 时同步的，`apply()` 是异步的。

如果是异步的，`enqueueDiskWrite()` 方法最终会调用 `QueuedWork.queue(Runnable work, boolean shouldDelay)` 方法。

**`QueuedWork`** 作用：

`QueuedWork` 就是一个工具类，内部启动了一个 `HandlerThread`，用于执行耗时操作；每次执行 `queue()` 方法时，会把任务放在一个 `LinkedList` 中，并发送一个消息，开始执行任务。

**写操作的流程：**

1. 先临时保存到一个 `HashMap` 中；
2. 调用 `commit()` 或者 `apply()` 方法后，先更新内存中保存的 `mMap` 对象（**所有键值对保存的对象**），然后才更新 `xml` 文件；
3. 更新 `xml` 文件时，`commit()` 方法是同步的，`apply()` 方法是异步的；
4.  异步操作是通过 `QueuedWork` 实现的，其内部封装了一个 `HandlerThread`。

**注意：**

`commit()` 有时并不是同步的，主要跟 `mDiskWritesInFlight` 对象有关，具体没细看。


**总结：**

1. `putXXX()` 都是把键值对临时保存到另一个 `HashMap` 中，此时并不会更新内存中的键值对，更不会更新 `xml` 文件；
2. 只有调用 `commit()` 或者 `apply()` 才会更新内存中保存的键值对，以及 `xml` 文件，且 `commit()` 是同步的，`apply()` 是异步的；
3. 每次更新 `xml` 文件，都是把之前的文件改个名，作为备份文件，然后重新创建对应的 `xml` 文件，并写入所有键值对；因此每次更新都是全量更新，当键值对过多，就会导致更新文件慢。

**缺点：**

1. `commit()` 是同步方法，当键值对过多，会导致写入文件过慢，卡死当前线程，造成 `ANR`；

###SharedPreferences 是如何保证线程安全的

首先 `SharedPreferences` 肯定是线程安全的，这是毫无疑问的。

`SharedPreferences` 是通过**三把锁**来保证线程安全。

####第一把锁：mLock

```
private final Object mLock = new Object();

// 通过注解标记持有的是哪把锁
@GuardedBy("mLock")
private Map<String, Object> mMap;
```

对于**读操作**而言，我们知道是从内存（**`mMap`**）中直接读取的，为了保证线程安全，我们需要一把锁，如下：

```
@Override
@Nullable
public String getString(String key, @Nullable String defValue) {
    synchronized (mLock) {
        awaitLoadedLocked();
        String v = (String)mMap.get(key);
        return v != null ? v : defValue;
    }
}
```

1. 上面分析过，`awaitLoadedLocked()` 方法就是检查是否已经把 `xml` 文件中的内容加载到内存中了，如果没有就一直等待。这是保证了本地 `xml` 文件已全部加载到内存了。
2. 每次 `commit()` 或者 `apply()` 的时候，都会先更新内存（**`mMap`**）中的键值对，且更新的时候会加锁（**`mLock`**），从而保证了更新时的数据正确。

####第二把锁：mEditorLock

```
 public final class EditorImpl implements Editor {
        private final Object mEditorLock = new Object();

        @GuardedBy("mEditorLock")
        private final Map<String, Object> mModified = new HashMap<>();
 }
```

对于**写操作**，我们知道是先临时保存在 `mModified` 内存中，然后再调用 `commit()` 或者 `apply()` 才保存到 `mMap` 内存中，并更新 `xml` 文件。

因此我们需要一把锁来保证 `mModified` 的线程安全，即 `mEditorLock`。

**疑问：**`mModified` 和 `mMap` 为什么不用同一把锁，而分成了两个锁？

1. 这样设计的原因是，在 `commit()` 或者 `apply()` 之前， `getXXX()` 和 `putXXX()` 理应是没有冲突的，即在 `putXXX()` 和 `commit()/apply()` 之间不能调用 `getXXX()`，特指是相同 `key` 的 `putXXX()` 和 `getXXX()`。
2. 即使使用**同一把锁**，也不能解决问题，`putXXX()` 都是保存到临时内存 `mModified` 中，而不是 `mMap` 中；必须调用 `commit()/apply()` 才能更新到 `mMap` 中。

####第三把锁：mWritingToDiskLock

```
private final Object mWritingToDiskLock = new Object();
  
private void enqueueDiskWrite(final MemoryCommitResult mcr,
                                  final Runnable postWriteRunnable) {
        .......
        final Runnable writeToDiskRunnable = new Runnable() {
                @Override
                public void run() {
                    synchronized (mWritingToDiskLock) {
                        writeToFile(mcr, isFromSyncCommit);
                    }
                }
            };
         .........
}
```
这把锁是用于更新 `xml` 文件时用的，因为更新 `xml` 文件有可能是异步操作，`commit()` 是同步的，`apply()` 是异步的。

**总结：**

有以上**三把锁**就能保证 `SharedPreferences` 是线程安全的。

###摆脱不掉的 ANR

**`commit()` 造成的 `ANR`:**

`commit()` 方法是同步的，是更新 `xml` 文件，且是全量更新，如果内容过多，就会导致当前线程卡住，很容易造成 ANR；而 `apply()` 的设计就是为了解决此问题，做成异步的了，避免当前线程被卡死。

而 `apply()` 真的可以避免 `ANR` 吗？

#### `SharedPrefreences` 造成的 `ANR`

上面分析写操作可得，执行异步操作时，是通过 `QueuedWork` 实现的，内部又通过 `HandlerThread` 实现的，每次有任务都会保存在一个 `LinkedList` 中，并发送消息，开始执行任务。

**重点：**

当 `Activity#onPause()/onStop()`、`Service` 停止或者启动的时候、程序 `Sleep` 的时候，会调用一个 `QueuedWork.waitToFinish()` 方法，具体调用的代码在 `ActivityThread.java` 中，如下：

```
private void handleSleeping(IBinder token, boolean sleeping) {
    if (sleeping) {
        // Make sure any pending writes are now committed.
        if (!r.isPreHoneycomb()) {
            QueuedWork.waitToFinish();
        }
    }  
}

private void handleServiceArgs(ServiceArgsData data) {
    Service s = mServices.get(data.token);
    if (s != null) {
        QueuedWork.waitToFinish();
    }
}

private void handleStopService(IBinder token) {
    Service s = mServices.remove(token);
    if (s != null) {
        QueuedWork.waitToFinish();
    }
}

@Override
public void handlePauseActivity(IBinder token, boolean finished, boolean userLeaving,
                                int configChanges, PendingTransactionActions pendingActions, String reason) {
    ActivityClientRecord r = mActivities.get(token);
    if (r != null) {
        // Make sure any pending writes are now committed.
        if (r.isPreHoneycomb()) {
            QueuedWork.waitToFinish();
        }
    }
}

@Override
public void handleStopActivity(IBinder token, boolean show, int configChanges,
                               PendingTransactionActions pendingActions, boolean finalStateRequest, String reason) {
    final ActivityClientRecord r = mActivities.get(token);
    // Make sure any pending writes are now committed.
    if (!r.isPreHoneycomb()) {
        QueuedWork.waitToFinish();
    }
}
```

**`QueuedWork.waitToFinish()` 方法的作用：**

```
/**
 * Trigger queued work to be processed immediately. The queued work is processed on a separate
 * thread asynchronous. While doing that run and process all finishers on this thread. The
 * finishers can be implemented in a way to check weather the queued work is finished.
 *
 * Is called from the Activity base class's onPause(), after BroadcastReceiver's onReceive,
 * after Service command handling, etc. (so async work is never lost)
 */
public static void waitToFinish() {
    long startTime = System.currentTimeMillis();
    boolean hadMessages = false;
    Handler handler = getHandler();
    
    //1. 有可能等待 sLock 锁，导致 ANR
    synchronized (sLock) {
        if (handler.hasMessages(QueuedWorkHandler.MSG_RUN)) {
            // Delayed work will be processed at processPendingWork() below
            handler.removeMessages(QueuedWorkHandler.MSG_RUN);
            if (DEBUG) {
                hadMessages = true;
                Log.d(LOG_TAG, "waiting");
            }
        }
        // We should not delay any work as this might delay the finishers
        sCanDelay = false;
    }
    StrictMode.ThreadPolicy oldPolicy = StrictMode.allowThreadDiskWrites();
    try {
       
        //2. 在当前线程执行任务，有可能把当前线程卡死
        processPendingWork();
    } finally {
        StrictMode.setThreadPolicy(oldPolicy);
    }
    try {
        //3. sFinishers 任务过多，也可能导致当前线程卡死
        while (true) {
            Runnable finisher;
            synchronized (sLock) {
                finisher = sFinishers.poll();
            }
            if (finisher == null) {
                break;
            }
            finisher.run();
        }
    } finally {
        sCanDelay = true;
    }
}
```

`waitToFinish()` 是直接运行在当前线程的，且其中有一处等待锁，两处耗时任务，如下：

1. `synchronized (sLock)`:  等待 `sLock` 锁，有可能等待时间过长，导致 `ANR`；
2. `processPendingWork()`：`SharedPreferences` 的更新 `xml` 文件的任务都在这个方法中执行的，这些任务大部分都是 `I/O` 操作，执行时间久，在主线程中执行，很容易导致主线程卡死，发生 `ANR`；
3. ` while (true)`:  这是一个循环，且取决于 `sFinishers` 的 `size`，如果 `sFinishers` 中的任务很多，且耗时，也容易导致 `ANR`。

**总结：**

当 `SharedPreferences` 一直没有完成更新任务，此时刚好 `Activity#onPause()/onStop()` 了，就会导致 `QueuedWork.waitToFinish()` 方法耗时，这样就容易导致 `ANR`。

**解决方案：**

当然也有解决此 `ANR` 的方案，那就是通过反射的方式清空 `QueuedWork` 中的任务队列。具体方案请看 [剖析 SharedPreference apply 引起的 ANR 问题](https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247484387&idx=1&sn=e3c8d6ef52520c51b5e07306d9750e70&scene=21#wechat_redirect)。

**ANR 举例：**

![](images/ANR_sharedPreferences.png)

可以看到在 `ActivityThread#handleSleeping()` 中调用了 `QueuedWork.waitToFinish()` 方法，导致主线程就会一直等待，当此时发生触摸事件，就很容易导致 `ANR`。

###SharedPreferences 是否可以跨进程

```
/* <p><em>Note: This class does not support use across multiple processes.</em>
 *
 * @see Context#getSharedPreferences
 */
public interface SharedPreferences {
}
```

注释很清楚了，`SharedPreferences` 并不支持跨进程，需要自己实现。

我们可以利用 `ContentProvider` 轻松实现。

###文件损坏 & 备份机制

`SharedPreferences` 每次更新 `xml` 文件时，都会把之前的 `xml` 文件重新命名，作为备份文件；当更新文件成功，则删除备份文件；当发生异常导致失败，进程再次启动时，若发现有备份文件，则将源文件删除，且将备份文件重命名为源文件。

```
// 从磁盘初始化加载时执行
private void loadFromDisk() {
    synchronized (mLock) {
        if (mBackupFile.exists()) {
            mFile.delete();
            mBackupFile.renameTo(mFile);
        }
    }
}
```

###小结

设计 `SharedPreferences` 的目的就是为了解决**轻量级**的存储，对于复杂且数据量大的存储需要选择其他途径，如数据库。

`SharedPreferences` 存在如此多的问题，我们可以采用微信提供的方案：[微信：MMKV](https://github.com/Tencent/MMKV/wiki/android_benchmark_cn)
