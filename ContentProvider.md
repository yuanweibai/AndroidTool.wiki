##ContentProvider

[参考](http://blog.csdn.net/u011240877/article/details/72848608)

###一、简介

ContentProvider是四大组件之一，其作用就是对外提供数据；此处的“对外” 可以是进程内、也可以是进程之间，即一个应用可以通过ContentProvider获取另一个应用内的数据。

每个contentProvider都有多个对应的uri，我们可以利用ContentResolver通过这些uri来获取ContentProvider提供的数据。

####1.1 `ContentProvider` 的作用

1. **封装：**对数据封装，提供统一的接口，使用者完全不需要明白这些数据是存在 `DB` 、`SharedPreferences` 、文件、还是去网络中获取；更改的时候，只要接口不变，也不会影响使用者。
2. **提供一种跨进程共享的方式：**`ContentProvider` 是由系统创建和管理的，我们只管利用 `ContentResolver` 访问 `ContentProvider` 中的数据就可以了，尤其在进程间通信是很方便的。
3. **更好的数据访问权限管理：**`ContentProvider` 可以对数据进行权限设置，不同的 `uri` 可以具有不同的权限，也可以整体设置读写权限，也可以分别设置读写权限。

**如果是在同一个进程就没有必要使用 `ContentProvider` 了。**

####1.2 `ContentResolver` 的作用

`ContentResolver` 是访问 `ContentProvider` 唯一入口，可以

###二、ContentProvider的使用

```
public class OtherProcessProvider extends ContentProvider {

    private static final String TAG = OtherProcessProvider.class.getSimpleName();

    public static final String AUTHORITIES = "rango.tool.androidtool.provider.OtherProcessProvider";

    private String mValue = "OtherProcess";

    public static Uri createRemoteConfigContentUri() {
        return Uri.parse("content://" + AUTHORITIES);
    }

    @Override
    public boolean onCreate() {
        Log.e(TAG, "onCreate(), process: " + android.os.Process.myPid());
        return true;
    }

    @Nullable @Override public Cursor query(@NonNull Uri uri, @Nullable String[] projection, @Nullable String selection, @Nullable String[] selectionArgs, @Nullable String sortOrder) {
        return null;
    }

    @Nullable @Override public String getType(@NonNull Uri uri) {
        return null;
    }

    @Nullable @Override public Uri insert(@NonNull Uri uri, @Nullable ContentValues values) {
        return null;
    }

    @Override public int delete(@NonNull Uri uri, @Nullable String selection, @Nullable String[] selectionArgs) {
        return 0;
    }

    @Override public int update(@NonNull Uri uri, @Nullable ContentValues values, @Nullable String selection, @Nullable String[] selectionArgs) {
        return 0;
    }

    @Nullable
    @Override
    public Bundle call(@NonNull String method, @Nullable String arg, @Nullable Bundle extras) {
        Log.e(TAG, "call: method = " + method + ", extras = " + extras);
        Bundle bundle = new Bundle();
        switch (method) {
            case "rango_r":
                bundle.putString("rango_read", mValue);
                return bundle;
            case "rango_w":
                mValue = extras.getString("rango_write");
                return bundle;
            default:
                return bundle;
        }
    }
}
```

####2.1 继承ContentProvider，并实现其方法（增删改查）

`ContentProvider` 使用 `URI` 标识要操作的数据，`URI` 主要包括两部分：

1. `authority`：该 `ContentProivder` 的标识；
2. `path`：指向表的路径。

大部分时候并不需要 `path`。`authority` 需要在注册的时候指明。

内容 `URI` 的统一形式：

```
content://authority/path
```

`ContentResolver` 是通过 `URI` 的方式访问 `ContentProvider` 的。

通过 `ContentResolver` 方法访问 `ContentProvider` 时，系统会通过 `URI` 的 `authority` 部分找到对应的 `ContentProivder` 的，在 `ContentProivder` 中通过 `path` 找到对应的表，然后进行操作。
                            
onCreate()：此方法中可以做一些数据库的初始化；

insert()、delete()、update()、query()这些方法的实现，都是跟数据库的增删改查的实现逻辑一致；注意query()的返回值是cursor;
 
**重要信息：**（从主进程的主线程中访问 `ContentProvider`）

- 当 `ContentProvider` 注册在主进程中时，主进程启动的时候，就会创建该 `ContentProvider`，即调用 `ContentProvider#onCreate()` 方法，且 `ContentProvider` 中的所有方法都是默认在**【主线程】**中执行的，要注意如果是耗时任务需开启新的线程执行。
- 当 `ContentProvider` 注册在其他进程中时，主进程启动的时候，并不会创建该 `ContentProvider`；只有当 `ContentProvider` 所在的进程创建的时候或者访问该 `ContentProvider` 的时候才会创建该 `ContentProvider`，即调用 `ContentProvider#onCreate()` 方法，且 `onCreate()` 是在该进程的**【主线程】**中执行的，但是 `query()` 、`insert()`、`delete()`、`update()`、`call()` 方法是在**【子线程】**中执行的，且是 `Binder` 子线程（系统为了进程间通信，创建的线程）。

**总结：**（经实现所得）

1. `ContentProvider` 和调用者在同一进程时，`ContentProvider#onCreate()`方法是在主线程中调用的；但是`ContentProvider` 中的其他方法（`query()`、`insert()`、`update()`、`delete()`、`call()`）和调用者是在同一线程中，调用者在主线程，这些方法就在主线程中调用；调用者在子线程，这些方法就在子线程中调用。
2. `ContentProvider` 和调用者不在同一进程时，`ContentProvider#onCreate()` 方法运行在自身所在进程的主线程中，其他方法（`query()`、`insert()`、`update()`、`delete()`、`call()`）运行在自身进程的 `Binder` 子线程中（系统为了进程间通信，创建的 `Binder` 线程）。

**多个进程同时访问同一个 `ContentProvider`:**

`ContentProvider` 默认是不支持多线程同步的，需要自己手动设置，如下：

```
@Nullable
@Override
public synchronized Bundle call(@NonNull String method, @Nullable String arg, @Nullable Bundle extras) {
    count++;
    Bundle bundle = new Bundle();
    bundle.putInt("rango_int", count);
    return bundle;
}
```

利用 `synchronized` 关键字或者其他同步的方法。
                        
####2.2 在AndroidManifest.xml中注册此Provider, 并加读写权限     

[path 权限参考](https://developer.android.com/guide/topics/manifest/path-permission-element)

```
<provider
    android:name=".provider.OtherProcessProvider"
    android:authorities="rango.tool.androidtool.provider.OtherProcessProvider"
    android:exported="true" // 暴露给其他应用
    android:permission="top.shixinzhang.permission.READ_CONTENT" // 设置读写权限
    android:process=":other"
    android:readPermission="top.shixinzhang.permission.READ_CONTENT" // 读权限
    android:writePermission="top.shixinzhang.permission.READ_CONTENT" // 写权限
    android:grantUriPermissions="true"  // 使用传递权限的方法，一般设置为 false
    android:multiprocess="true" // 默认是false，代表此 ContentProvider 是单例的，如果是 true，则会创建多个 ContentProvider 实例，一个进程对应一个 ContentProvider 实例。
    >
    <path-permission // 单独设置单个表的权限
        android:path="string"
        android:pathPattern="string"
        android:pathPrefix="string"
        android:permission="string"
        android:readPermission="string"
        android:writePermission="string" />
</provider>
```

上述是对各个属性的解释。

`path-permission` 可以见参考。

**`android:multiprocess` 属性：**

- `android:multiprocess` 默认是 `false`，`android:process` 属性无所谓：`ContentProvider` 就是单例的，所有进程访问的都是同一个 `ContentProvider` 实例，此时需要注意多线程同步处理，需要手动处理，如：加 `synchronized` 关键字。
- `android:multiprocess="true"`，`android:process` 属性无所谓：`ContentProvider` 会为每个调用者的进程创建一个实例对象，且此 `ContentProvider` 实例对象就存在于调用者的进程中。

一般的注册方式：

```
<provider
    android:name=".provider.OtherProcessProvider"
    android:authorities="rango.tool.androidtool.provider.OtherProcessProvider"
    android:process=":other" />
```

####补充：

`android:multiprocess` 属性很关键，它决定了是否需要为每个调用该 ContentProvider 的进程创建一个 ContentProvider 实例对象。

**`multiprocess = true` 的情况下：一个应用可能存在多个该 ContentProvider 实例对象**

系统就会给每个调用该 ContentProvider 的进程创建一个 ContentProvider 的实例对象，这就相当于调用者和该 ContentProvider 在同一个进程中。

如果该 ContentProvider 在该进程中已经创建了，则直接调用对应的方法；否则先创建该 ContentProvider 对象，再调用对应方法。

此时的 android:process 的作用就是当 process 指定的进程启动时，会先创建该 ContentProvider 对象，当在该进程中调用该 ContentProvider 时，就不需要创建了，直接调用对应方法即可。

**`multiprocess = false` 的情况下：这是默认情况，一个应用只有一个该 ContentProvider 的实例对象**

系统只会创建一个 ContentProvider 实例对象，且就在 process 指定的进程中。

调用时，会检查 ContentProvider 所在的进程有没有启动，如果已经启动了，则该 ContentProvider 就被创建了，则直接调用方法；否则先启动该进程，并创建该 ContentProvider，再调用方法。

**实验所得：**

ContentProvider#onCreate() 不管什么情况，只在自身实例对象所在进程的主线程中调用。

ContentProvider#query()、insert()、update()、delete()、call() 等方法，当调用者和该 ContentProvider 实例对象在同一个进程时，调用者在哪个线程调用，这些方法就在哪个线程中执行，即同一线程中执行；当调用者和该 ContentProvider 实例对象不在同一个进程时，不管调用者在哪个线程调用，这些方法都在该 ContentProvider 对象所在进程的子线程中执行。

因此我们要做好多线程同步的问题，在需要同步的方法上加 synchronized 关键字。

####2.3 利用ContentResolver来访问ContentProvider提供的数据

如 `call()` 方法使用：

```
 Bundle bundle = getContentResolver().call(OtherProcessProvider.createRemoteConfigContentUri(), "rango_r", null, null);
 if (bundle != null) {
     String value = bundle.getString("rango_read");
     Toast.makeText(ProviderTestActivity.this, value, Toast.LENGTH_LONG).show();
 }
```
                 
获取ContentResolver的方法：通过 context.getContentResolver() 方法来获取ContentResolver;

然后就可以利用此ContentResolver和uri 来对对应的数据库增删改查了。

此ContentResolver可以在其他进程中获取，并增删改查，也可以就在同一个进程中增删改查。

###三、监听ContentProvider中的数据变化

```
public class OtherContentObserver extends ContentObserver {

    public OtherContentObserver(Handler handler) {
        super(handler);
    }

    @Override
    public void onChange(boolean selfChange) {
        super.onChange(selfChange);
    }

    @Override
    public void onChange(boolean selfChange, Uri uri) {
        super.onChange(selfChange, uri);
    }
}
```

####3.1 定义一个类，并继承ContentObserver

构造方法: handler是外部传进来的，必须要传的，只需要new  Handler（）就行，不需要实现其 handleMessage()方法；

onChange()：此方法就是当数据变化时，此方法会被调用，此时可以写下你自己的处理逻辑等；

####3.2 ContentResolver注册此Observer
         
```
context.getContentResolver().registerContentObserver(uri,true,new OtherContentObserver(new Handler()));
```        

参数解释：

- uri: 需要监听的ContentProvider所对应的uri（包括ContentProvider中所对应的表）；
- true: 一个boolean型，notifyForDescendants;
- ContentObserver: 就是我们刚刚定义的ContentObserver，这才是正真监听数据变化的，并在onChange()方法中做出处理；

####3.3 当ContentProvider中数据变化时，通知ContentResolver

在增、删、改等数据变化时，通知ContentResolver：

```
getContext().getContentResolver().notifyChange(uri, null);
```

###四、ContentProvider的应用         

ContentProvider可以用做进程间通信。

ContentProvider当用做进程间通信时，只能对数据增删改查，而且还要有数据库的配合。

备注：我们可以只把ContentProvider当作是通信的一种方式,查询必须返回Cursor，所以需要SQLite配合，但是insert()操作可以当作是其他进程传入此进程的数据，就不一定要插入数据库了，你可以实现自己想要的逻辑，其他的类似；

**`ContentProvider#call()`** 方法是经常用的一个方法，可以通过 `Bundle` 传递数据，同时此方法也返回一个 `Bundle` 对象，得到想要的数据。

###五、ContentProvider与Application的启动顺序

![hhh](images/ContentProviderAndApplication.jpg)

如上图所示，首先创建`Application`并调用其`attachBaseContext(Context context)`方法，我们可以通过重写此方法来获取`Context`对象，然后再创建所有的`ContentProvider`，并调用其`onCreate()`方法，最后再调用`Application#onCreate()`方法。

上述流程只限制在主进程中，如果 `ContentProvider` 注册在其他进程中，则主进程启动的时候并不会创建其他进程的 `ContentProvider`，只有当 `ContentProvider` 所在的进程启动的时候才会创建，或者访问此 `ContentProvider` 的时候才会创建。

**总结：**

- `ContentProvider` 是在**【所在进程】**启动的时候创建的，且先调用 `ContentProvider#onCreate()` 方法再调用 `Application#onCreate()` 方法；
- 当 `ContentProvider` 在子进程中且该子进程并未启动时，访问该 `ContentProvider`，会先创建该子进程、创建 `ContentProvider`，然后在访问该 `ContentProvider`。

###六、ContentProvider 是如何实现通信的

[Android系统匿名共享内存](https://blog.csdn.net/luoshengyang/article/details/6651971)

![](images/ContentProvider/android_匿名共享内存机制.jpg)

一个应用进程有 16 个 Binder 线程去和远程服务进行交互，而每个线程可占用的缓存空间是 128KB 这样，超过会报异常。

`ContentResolver` 虽然是通过 `Binder` 进程间通信机制打通了应用程序之间共享数据的通道，但 `ContentProvider` 组件在不同应用程序之间传输数据是基于匿名共享内存机制来实现的。

###七、ContentProviderOperation 批量操作

可以利用 `ContentProviderOperation` 批量操作 `ContentProvider`，这样做的目的是可以提供性能。

**`ContentProviderOperation` 的使用：**

```
ArrayList<ContentProviderOperation> operationList = new ArrayList<>();
operationList.add(ContentProviderOperation
        .newInsert(OtherProcessProvider.createRemoteConfigContentUri())
        .withYieldAllowed(true)
        .build());
operationList.add(ContentProviderOperation
        .newAssertQuery(OtherProcessProvider.createRemoteConfigContentUri())
        .withYieldAllowed(true)
        .build());
try {
    getContentResolver().applyBatch(OtherProcessProvider.AUTHORITIES, operationList);
}catch (Exception ignore){
} 
```

`ContentProviderOperation` 是采用 `Builder` 的构建方式的，具体方法可以查看源码。

大概是这么用，目前还没用过。

###八、其他

**Q1:**  可以在 `ContentProvider#onCreate()` 方法中直接利用 `ContentResolver` 访问 `ContentProvider` 吗？无论该 `ContentProvider` 在哪个进程。


```
@Override
public boolean onCreate() {
    Log.e(TAG, "onCreate(), process: " + android.os.Process.myPid());
    Bundle bundle = ToolApplication.getContext().getContentResolver().call(OtherProcessProvider.createRemoteConfigContentUri(), "rango_r", null, null);
    return true;
}
```

**A1:** 不能。

如果强行在 `ContentProvider#onCreate()` 方法中利用 `ContentResolver` 访问 `ContentProvider`，则会导致 `onCreate()` 一直调用，知道发生 `StackOverflowError` 错误，如下：

```
2020-05-09 15:50:09.311 23860-23860/? E/OtherProcessProvider: onCreate(), process: 23860
2020-05-09 15:50:09.369 23860-23860/? E/OtherProcessProvider: onCreate(), process: 23860
2020-05-09 15:50:09.370 23860-23860/? E/OtherProcessProvider: onCreate(), process: 23860
2020-05-09 15:50:09.379 23860-23860/? E/OtherProcessProvider: onCreate(), process: 23860
2020-05-09 15:50:09.380 23860-23860/? E/OtherProcessProvider: onCreate(), process: 23860

......

2020-05-09 15:50:11.451 23860-23860/rango.tool.androidtool:other E/AndroidRuntime: FATAL EXCEPTION: main
    Process: rango.tool.androidtool:other, PID: 23860
    java.lang.StackOverflowError: stack size 8MB
        at android.content.ContentProvider.<init>(ContentProvider.java:128)
        at rango.tool.androidtool.provider.OtherProcessProvider.<init>(OtherProcessProvider.java:15)
        at java.lang.Class.newInstance(Native Method)
        at android.app.ActivityThread.installProvider(ActivityThread.java:6856)
        at android.app.ActivityThread.acquireProvider(ActivityThread.java:6469)
```

**猜测：** 当在 `ContentProvider#onCreate()` 方法中利用 `ContentResolver` 访问 `ContentProvider` 时，系统认为该 `ContentProvider` 不存在，所以就会再次创建一个 `ContentProvider` 实例，因此就会一直创建该 `ContentProvider` 的实例，直到栈溢出。

**解决方案：**

```
@Override
public boolean onCreate() {
    Log.e(TAG, "onCreate(), process: " + android.os.Process.myPid());
    new Handler().post(new Runnable() {
        @Override
        public void run() {
            Bundle bundle = ToolApplication.getContext().getContentResolver().call(OtherProcessProvider.createRemoteConfigContentUri(), "rango_r", null, null);
        }
    });
    return true;
}
```

如上所示，利用 `Handler` 把访问 `ContentProvider` 的操作放在主线程的消息队列的末尾。主要是为了保证上一个 `ContentProvider` 实例创建完成。

