## 类加载机制

[重学系列---类加载机制（Java&Android ）](https://juejin.cn/post/6910524131407003656/)

###Java 类加载机制

![](images/java_parents.jpg)

类加载器（从上到下）：他们可不是父类和子类的关系，他们都是继承 ClassLoader 的

1. 根类加载器：BootStrapClassLoader
2. 扩展类加载器：ExtClassLoader, 继承 URLClassLoader extends SecureClassLoader extends ClassLoader
3. 应用类加载器：AppClassLoader, 继承 URLClassLoader extends SecureClassLoader extends ClassLoader
4. 自定义类加载器：CustomClassLoader, 这需要自己去继承 ClassLoader，或者其子类

####双亲委派机制：

加载一个类的时候，从下往上检查，有没有加载过，有就获取，没有就继续向上检查，直到根类加载器，如果根类加载器都没有加载过，则向下检查是否能加载，根类加载器如果不能加载此类，就交给扩展类加载器，直到自定义类加载器。

### Android 类加载机制

在 Android 中，类加载器有两类：`BootClassLoader` 和 `BaseDexClassLoader`, 基于 `BaseDexClassLoader` 又衍生出 `DexClassLoader` 和 `PathClassLoader`

**类的继承关系图：**
![](images/classloader.png)

`ClassLoader` 是一个抽象类，具体实现类如下：

1. `BootClassLoader`: 用于加载 Android Framework 层的 class；
2. `BaseDexClassLoader`: Android 程序类加载器，可以加载指定的 dex、jar、zip、apk 中的classxx.dex 文件；
3. `PathClassLoader`: 可以加载指定的 dex、jar、zip、apk 中的classxx.dex 文件；
4. `DexClassLoader`: 可以加载指定的 dex、jar、zip、apk 中的classxx.dex 文件；

`PathClassLoader` 和 `DexClassLoader` 都是 `BaseDexClassLoader` 的子类；此二者在 Android 8.0 及以后就没什么区别了。

#### 双亲委派机制

先看一下 `ClassLoader` 的构造器，如下：

```
   protected ClassLoader(ClassLoader parent) {
        this(checkCreateClassLoader(), parent);
   }
   
   protected ClassLoader() {
    this(checkCreateClassLoader(), getSystemClassLoader());
   }
   
   private ClassLoader(Void unused, ClassLoader parent) {
     //......
   }
```
可以发现 `ClassLoader` 的构造器会传入另一个 `ClassLoader`，命名为 `parent`，这就是双亲委派机制的来源。

当去加载一个类的时候，先判断当前 `ClassLoader` 有没有加载过该类，如果有就获取并使用，否则就判断 `parent`，以此类推，直到最上面的 `ClassLoader`，一般就是 `BootClassLoader`（系统类加载器）；如果系统类加载器都没有加载过该类，就开始判断系统类加载器能否加载该类，如果可以就加载并使用，否则向下判断，直到找到可以加载该类的类加载器。

#### 双亲委派机制的优点：

1. 防止同一个类被重复加载，保证逻辑唯一。
2. 核心 class 不会被篡改，保证数据安全；


#### dex 如何转成 class 的？

先看 `BaseDexClassLoader` 的构造方法：

```
public BaseDexClassLoader(String dexPath,
            String librarySearchPath, ClassLoader parent, ClassLoader[] sharedLibraryLoaders,
            boolean isTrusted) {
        super(parent);
        // Setup shared libraries before creating the path list. ART relies on the class loader
        // hierarchy being finalized before loading dex files.
        this.sharedLibraryLoaders = sharedLibraryLoaders == null
                ? null
                : Arrays.copyOf(sharedLibraryLoaders, sharedLibraryLoaders.length);
        this.pathList = new DexPathList(this, dexPath, librarySearchPath, null, isTrusted);
        // Run background verification after having set 'pathList'.
        this.pathList.maybeRunBackgroundVerification(this);
        reportClassLoaderChain();
    }
```

其中有一行 `this.pathList = new DexPathList(this, dexPath, librarySearchPath, null, isTrusted);`, `pathList` 是一个 `DexPathList` 对象，其中有该 Dex 中所有的 class。

再看 `BaseDexClassLoader` 是如何找 class 的，如下：

```
@Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
         
        Class c = pathList.findClass(name, suppressedExceptions);
        if (c == null) {
              //.....
        }
        return c;
    }
```

找 class 的时候就是从 pathList 对象中找。












