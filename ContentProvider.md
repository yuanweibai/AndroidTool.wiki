##ContentProvider

[参考](http://blog.csdn.net/u011240877/article/details/72848608)

###一、简介

ContentProvider是四大组件之一，其作用就是对外提供数据；此处的“对外” 可以是进程内、也可以是进程之间，即一个应用可以通过ContentProvider获取另一个应用内的数据。

每个contentProvider都有多个对应的uri，我们可以利用ContentResolver通过这些uri来获取ContentProvider提供的数据。

ContentProvider建立在数据库（SQLite）的基础上，其提供的数据都是保存在SQLite中的，所以只能对这些数据增删改查，即我们可以通过ContentResolver对这些数据进行增删改查。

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

如上述代码所示，方法解释：

authority: 就是provider在AndroidManifest.xml注册的时候的authority, ContentResolver就是通过authority找到ContentProvider的；
                            
onCreate()：此方法中可以做一些数据库的初始化；

insert()、delete()、update()、query()这些方法的实现，都是跟数据库的增删改查的实现逻辑一致；注意query()的返回值是cursor;

数据库中的值有改动时，需要通知ContentResolver: 

```
getContext().getContentResolver().notifyChange(uri, null);
```

                        
####2.2 在AndroidManifest.xml中注册此Provider, 并加读写权限                   
                     
主要是name和authorities，其他的可以根据需求自己加；

provider有自己的权限管理，如可以添加属性：android:permission = “….” ，而且权限也可以自己定义，可以根据需求来做；
             
添加读写权限，即添加操作数据库需要的权限；
                         
####2.3 利用ContentResolver来访问ContentProvider提供的数据
                 
获取ContentResolver的方法：通过context.getContentResolver()方法来获取ContentResolver;

然后就可以利用此ContentResolver和uri 来对对应的数据库增删改查了。

此ContentResolver可以在其他进程中获取，并增删改查，也可以就在同一个进程中增删改查。

###三、监听ContentProvider中的数据变化

####3.1 定义一个类，并继承ContentObserver

构造方法: handler是外部传进来的，必须要传的，只需要new  Handler（）就行，不需要实现其 handleMessage()方法；

onChange()：此方法就是当数据变化时，此方法会被调用，此时可以写下你自己的处理逻辑等；

####3.2 ContentResolver注册此Observer
         
```
context.getContentResolver().registerContentObserver(uri,true,new SocketContentObserver(new Handler()));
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

**疑问：**

有时候会遇到一些问题，貌似就是因为`Application#onCreate()`方法在`ContentProvider#onCreate()`之前执行所导致的？？？
