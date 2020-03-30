##Context

![](images/Context.png)

###一、Context是什么？

上下文、环境.

`Android` 应用模型是基于组件的应用设计模式，而组件的运行要有一个完整的Android工程环境，所以这些组件并不能直接 `new` 出一个对象，而是要有它们各自的上下文环境，而这个环境就是 `Context`;

###二、Context层级关系        
          
`Context` 是一个抽象类，由 `android` 系统所执行；它描述了一个应用程序环境的信息（上下文）。

`Context` 有两个实现类：`ContextImpl` 和 `ContextWrapper`。

####1. ContextImpl

[源码](https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/app/ContextImpl.java)

`ContextImpl` 是抽象类 `Context` 的具体实现类，实现了 `Context` 中的所有函数方法，程序中调用的所有 `Context` 方法，都是来自于此类；
      
####2. ContextWrapper:

[源码](https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/content/ContextWrapper.java)

`ContextWrapper` 是一个包装类，在其构造方法中传入一个真正的 `Context` 实现类的引用，即`ContextImpl` 对象，而且 `ContextWrapper` 提供了 `attachBaseContext(Context base)` 方法来传入真正的 `Context` 对象，即 `ContextImpl` ；调用 `ContextWrapper` 中的方法都会转向其所包含的真正的 `Context` 对象的方法；

####2.1 ContextThemeWrapper

`ContextThemeWrapper` 是 `ContextWrapper` 的子类，另外加了有关主题（`theme`）的相关接口；四大组件中只有 `Activity` 继承了此类，所以 `Activity` 可以设置主题；
  
**四大组件与Context的关系：**

1. `Activity`：继承 `ContextThemeWrapper`，所以可以设置相关主题 `style`;
2. `Service`：继承 `ContextWrapper`，因为 `service` 没有界面的，不需要相关主题设置，所以就继承了 `ContextWrapper`;
3. `BroadcastReceiver`：跟 `Context` 没有关系，它自己就是一个抽象类，其中的 `Context` 是由外部传进去的；
4. `ContentProvider`：跟Context也是没有关系的，它自己也是一个抽象类，其中的Context也是由外部传进去的；
     
**Application与Context的关系：**

Application是继承ContextWrapper的；

疑问：但是Application可以设置theme啊，这时为什么？？？

###三、各种Context的作用域

####1. dialog的显示

`android` 系统中，并不允许 `activity` 和n`dialog` 凭空出现，一个 `activity` 启动必须建立在另一个 `activity` 的基础上，以此形成返回栈，或者可以启动一个新的栈；而 `dialog` 必须在一个 `activity` 上面弹出（除非是 `System Alert` 类型的 `dialog`），因此这就限制了，必须使用`Activity` 类型的 `Context`;
        
####2. 启动activity: startActivity()

启动一个 `activity`,如果是标准模式：`standard`，那如果是 `Application` 类型的 `Context` 去启动此 `activity`，就会报错；原因就是非 `activity` 类型的 `Context` 并没有所谓的任务栈，所以待启动的 `activity` 就找不到栈，因此就报错了；

**解决方法：**

为待启动的 `activity` 指定 `FLAG_ACTIVITY_NEW_TASK` 标志位，这样启动的时候，就会去新建一个任务栈；service也是跟application一样的道理，所以不推荐这样用。
           
####3. 加载界面：layout inflate

在 Application 和service中去layout inflate 也是合法的，但是会使用系统默认的主题样式，那你自定的主题样式就使用不了了，所有不推荐使用Application和service；
           
总结：凡是跟UI相关的，尽可能使用activity作为context来处理；但是要注意context的引用，防止内存泄漏；

###四、如何获取Context?

####1. View.getContext()

此方法返回的对象是此view所处的activity对象。

####2. Activity.this

此方法就是activity的实例对象。

####3. activity.getApplicationContext()

获取当前activity所处应用进程的context对象，即application对象；如果可以用此application类的context对象，则优先考虑使用此context对象，因为application是生命周期最长的了，跟进程的生命周期一致，这样就不会发生内存泄漏。
           
####4. ContextWrapper.getBaseContext():

此方法并不常用；

###五、getApplication()和getApplicationContext()的区别

经过实验证明，两个方法获取的值是一样的，即它们指向同一个对象。

getApplication()获取的是Application实例对象，而application本身就是Context对象；

getApplicationContext()获取的就是application的实例对象；

**两者区别：**

两者的作用域不同，且getApplicationContext()的作用域大于getApplication()的；

getApplication()只能在Activity或者Service中使用，在其他地方就不能调用了，如BroadcastReceiver中就不能调用了，但是getApplicationContext()方法就可以调用；

###六、Context引起的内存泄漏

内存泄漏的原因：长生命周期的变量引用了短生命周期的context(如activity)。

####6.1 单例模式：

```
public class Singleton {
    private static Singleton instance;
    private Context mContext;  

    private Singleton(Context context) {
           this.mContext = context;
    }

    public static Singleton getInstance(Context context) {
        if (instance == null) {
             instance = new Singleton(context);
        }
        return instance;
     }
 }
```
                   
单例模式中的instance是一个静态变量，它的生命周期几乎跟application的生命周期一样，所以这时候传入的context，如果是activity的实例对象，当activity销毁的时候，由于有一个生命周期长的静态变量在引用这个activity, 所以这个activity对象不能及时的被gc回收，这就造成了内存泄漏；

**解决方法：**

单例模式如果要依赖context，那就把application的实例对象传进去。

####6.2 静态变量间接引用

```
public class MainActivity extends Activity {
    private static Drawable mDrawable;

    @Override
    protected void onCreate(Bundle saveInstanceState) {
       super.onCreate(saveInstanceState);
       setContentView(R.layout.activity_main);
       ImageView iv = new ImageView(this);
       mDrawable = getResources().getDrawable(R.drawable.ic_launcher);
       iv.setImageDrawable(mDrawable);
     }
}
```

如上述代码中的mDrawable是一个静态变量，imageView引用了mDrawable, 而且imageView也引用了this，即MainActivity的实例，从而mDrawable间接引用MainActivity，同理，这就导致了内存泄漏；

**解决方法：**

把mDrawable定义成非静态变量。

####6.3总结

context的内存泄漏的原因就是生命周期长的变量引用了生命周期短的context (如：activity)；

**解决方法：**

生命周期长的变量（如，静态变量）需要依赖context的时候，就依赖application类型的context；

###七、正确使用Context

1. 不要让生命周期长于activity的对象持有activity的引用；
2. 如果application的context能搞定的情况下，并且生命周期长的对象，优先使用application的context;
3. 尽量不要在Activity中使用非静态内部类，因为非静态内部类会隐式地持有外部类实例的引用；可以使用静态内部类，如果需要外部类的实例对象，就以弱引用的方式传入一个外部类的实例对象。

**`Context` 强转成 `Activity`的方法：**

```
   public static Activity contextToActivitySafely(Context context) {
        if (context == null) {
            return null;
        } else if (context instanceof Activity) {
            return (Activity) context;
        } else if (context instanceof ContextThemeWrapper) {
            return (Activity) (((ContextThemeWrapper) context).getBaseContext());
        } else if (context instanceof android.support.v7.view.ContextThemeWrapper) {
            return (Activity) (((android.support.v7.view.ContextThemeWrapper) context).getBaseContext());
        } else if (context instanceof android.support.v7.widget.TintContextWrapper) {
            return (Activity) (((android.support.v7.widget.TintContextWrapper) context).getBaseContext());
        } else {
            return null;
        }
    }
```