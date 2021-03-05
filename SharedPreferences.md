##SharedPreferences

[反思｜官方也无力回天？Android SharedPreferences的设计与实现](https://juejin.cn/post/6884505736836022280)

[微信：MMKV](https://github.com/Tencent/MMKV/wiki/android_benchmark_cn)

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
2.   当文件过大，且在主线程中读取数据时，容易导致主线程卡死，发生 **`ANR`**。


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

**总结：**

1. `putXXX()` 都是把键值对临时保存到另一个 `HashMap` 中，此时并不会更新内存中的键值对，更不会更新 `xml` 文件；
2. 只有调用 `commit()` 或者 `apply()` 才会更新内存中保存的键值对，以及 `xml` 文件，且 `commit()` 是同步的，`apply()` 是异步的；
3. 每次更新 `xml` 文件，都是把之前的文件改个名，作为备份文件，然后重新创建对应的 `xml` 文件，并写入所有键值对；因此每次更新都是全量更新，当键值对过多，就会导致更新文件慢。

**缺点：**

1. `commit()` 是同步方法，当键值对过多，会导致写入文件过慢，卡死当前线程，造成 `ANR`；
2. `apply()`


