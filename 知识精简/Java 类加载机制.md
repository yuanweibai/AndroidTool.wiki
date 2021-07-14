Java 类加载机制

JVM 内存结构：方法区、堆、程序计数器、本地方法栈、Java 方法栈

类加载器（从上到下）：他们可不是父类和子类的关系，他们都是继承 ClassLoader 的

1. 根类加载器：BootStrapClassLoader
2. 扩展类加载器：ExtClassLoader, 继承 URLClassLoader extends SecureClassLoader extends ClassLoader
3. 应用类加载器：AppClassLoader, 继承 URLClassLoader extends SecureClassLoader extends ClassLoader
4. 自定义类加载器：CustomClassLoader, 这需要自己去继承 ClassLoader，或者其子类

双亲委派机制：

从下到上，检测该类有没有被加载过，如果已经加载了，就直接获取、使用；如果没有，则继续向上检查，直到根类加载器，如果根类加载器也没有加载过该类，则开始从上到下判断类加载器是否可以加载该类，根类加载器不能，就交给扩展类加载器，直到自定义类加载器，终会有一款类加载器能够加载该类的。


Android 类加载机制

ClassLoader 是一个抽象类，具体实现类如下：

1. `BootClassLoader`: 用于加载 Android Framework 层的 class；
2. `BaseDexClassLoader`: Android 程序类加载器，可以加载指定的 dex、jar、zip、apk 中的classxx.dex 文件；
3. `PathClassLoader`: 可以加载指定的 dex、jar、zip、apk 中的classxx.dex 文件；
4. `DexClassLoader`: 可以加载指定的 dex、jar、zip、apk 中的classxx.dex 文件；

`PathClassLoader` 和 `DexClassLoader` 都是 `BaseDexClassLoader` 的子类；此二者在 Android 8.0 及以后就没什么区别了。

每次创建一个 ClassLoader 都会传入另一个 ClassLoader，这就实现了双亲委派机制。

