## 类加载机制

[重学系列---类加载机制（Java&Android ）](https://juejin.cn/post/6910524131407003656/)


### 双亲委派机制

![](images/java_parents.jpg)

如图所示，类加载器共有四种：

  1. 根类加载器（BootStrapClassLoader）
  2. 扩展类加载器（ExtClassLoader）
  3. 应用类加载器（AppClassLoader）
  4. 自定义类加载器（CustomClassLoader）

加载一个类的时候，从下往上检查，有没有加载过，有就获取，没有就继续向上检查，直到根类加载器，如果根类加载器都没有加载过，则向下检查是否能加载，根类加载器如果不能加载此类，就交给扩展类加载器，直到自定义类加载器。