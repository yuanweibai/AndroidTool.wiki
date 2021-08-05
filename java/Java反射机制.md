## Java 反射机制

[Java反射全解析（使用、原理、问题、在Android中的应用）](https://www.jianshu.com/p/ab8812342658)

[大家都说 Java 反射效率低，你知道原因在哪里么](https://juejin.cn/post/6844903965725818887)

###获取 Class 对象

```
//1、根据类路径获取类对象
try {
    Class clz = Class.forName("com.example.testapplication.reflection.User");
} catch (ClassNotFoundException e) {
    e.printStackTrace();
}

//2、直接获取
Class clz = User.class;

//3、对象的getclass方法
Class clz = new User().getClass();
```

###类的构造函数

#### 1. 获取类的所有构造函数

```
Class clz = User.class;
//获取所有构造函数（不包括私有构造方法）
Constructor[] constructors1 = clz.getConstructors();
//获取所有构造函数（包括私有构造方法）
Constructor[] constructors2 = clz.getDeclaredConstructors();
```

#### 2. 获取类的单个构造方法

```
 try {
        //获取无参构造函数
        Constructor constructor1 = clz.getConstructor();

        //获取参数为String的构造函数
        Constructor constructor2 =clz.getConstructor(String.class);

        //获取参数为int,String的构造函数
        Class[] params = {int.class,String.class};
        Constructor constructor3 =clz.getDeclaredConstructor(params);
    } catch (NoSuchMethodException e) {
        e.printStackTrace();
    }
```

#### 3. 构造一个实例对象

**调用Class对象的newInstance方法:**

```
Object user = clz.newInstance();
```

这个方法只能调用无参构造函数，也就是Class对象的newInstance方法不能传入参数。

**调用Constructor对象的newInstance方法:**

```
Class[] params = {int.class,String.class}; // 两个参数的构造方法
Constructor constructor3 =clz.getDeclaredConstructor(params);
constructor3.setAccessible(true);
constructor3.newInstance(22,"Bob");
```

这里要注意下，虽然getDeclaredConstructor能获取私有构造方法，但是如果要调用这个私有方法，需要设置setAccessible(true)方法，否则会报错。

###属性、方法

**私有的属性、方法、构造方法：**

在使用的时候都得调用：setAccessible(true);
获取的时候都得调用: getDeclaredXXX()，如：getDeclaredField()、getDeclaredMethod()、getDeclaredConstructor()


**属性：**

```
Field nameField = cl.getDeclaredField("name")
Field nameField = cl.getField("name")

nameField.setAccessibile(true)
nameField.set(user,"bob") // user 是对应的实例对象
```

如果是一个静态的变量，获取的时候传 `null` 就行，如下：

```
// 获取到当前的ActivityThread对象
Class<?> activityThreadClass = Class.forName("android.app.ActivityThread");
Field currentActivityThreadField = activityThreadClass.getDeclaredField("sCurrentActivityThread");
currentActivityThreadField.setAccessible(true);
Object currentActivityThread = currentActivityThreadField.get(null);
```

**方法：**

```
//获取getName方法
Method method1 = clz.getDeclaredMethod("getName");
//获取setName方法,带参数
Method method2 = clz.getDeclaredMethod("setName", String.class);
//获取getage方法
Method method3 = clz.getMethod("getAge");


method1.setAccessible(true);
Object name = method1.invoke(user);

method2.setAccessible(true);
method2.invoke(user, "xixi");

Object age = method3.invoke(user);
```

### 插件化

Hook 技术又叫做钩子函数，在系统没有调用该函数之前，钩子程序就先捕获该消息，钩子函数先得到控制权，这时钩子函数既可以加工处理（改变）该函数的执行行为，还可以强制结束消息的传递。

在插件化中，我们需要找到可以hook的点，然后进行一些插件的工作，比如替换 Activity，替换 mH 等等。这其中就用到大量反射的知识，这里以替换mH为例：

```
// 获取到当前的ActivityThread对象
Class<?> activityThreadClass = Class.forName("android.app.ActivityThread");
Field currentActivityThreadField = activityThreadClass.getDeclaredField("sCurrentActivityThread");
currentActivityThreadField.setAccessible(true);
Object currentActivityThread = currentActivityThreadField.get(null);

//获取这个对象的mH
Field mHField = activityThreadClass.getDeclaredField("mH");
mHField.setAccessible(true);
Handler mH = (Handler) mHField.get(currentActivityThread);


//替换mh为我们自己的HandlerCallback
Field mCallBackField = Handler.class.getDeclaredField("mCallback");
mCallBackField.setAccessible(true);
mCallBackField.set(mH, new MyActivityThreadHandlerCallback(mH));

```
 
### 注解

我们可以发现很多库都会用到注解，而获取注解的过程也会有反射的过程，比如获取Activity中所有变量的注解：

```
public void getAnnotation(Activity activity){
    Class clazz = activity.getClass();
    //获得activity中的所有变量
    Field[] fields = clazz.getDeclaredFields();
    for (Field field : fields) {
        field.setAccessible(true);
        //获取变量上加的注解
        MyAnnotation test = field.getAnnotation(MyAnnotation.class);
        //...
    }
}
```
 
### 反射可以修改 final 类型的成员变量吗？

先修改一个 Student 类的对象，如下：
 
```
private final Student student = new Student();
```

修改：

```
field1 = clz.getDeclaredField("student");
field1.setAccessible(true);
field1.set(user, new Student());
```

打印：

```
修改前com.example.studynote.reflection.Student@77459877
修改后com.example.studynote.reflection.Student@72ea2f77
```

**这就说明 final 类型的 `student` 被修改了。**

在看一个 String 对象：

```
private final String name = "Bob";
```

修改：

```
User user = new User();
Class clz = User.class;
Field field1 = null;
try{
    field1=clz.getDeclaredField("name");
    field1.setAccessible(true);
    field1.set(user,"xixi");
    System.out.println(user.getName());
}catch(NoSuchFieldException e){
    e.printStackTrace();
}catch(IllegalAccessException e){
    e.printStackTrace();
}
```

打印：

结果仍然是 `Bob`。

**final 类型的 String 没有被更改。**

**本质：**其实 `String` 也是被更改了，但是由于  JVM 的**内联优化**，导致 `user.getName()` 直接就返回了 `Bob`，如下：

```
public String getName(){
   return "Bob";
}
```

简单修改下代码，如下：

```
field1=clz.getDeclaredField("name");
field1.setAccessible(true);
field1.set(user,"xixi");
System.out.println(field1.get(user));
```

上述代码就是直接获取变量 name 的值，因此输出的是：`xixi`。

#### 总结：

`final` 类型的变量也可以被修改，但是基本数据类型和 `String` 类型是经过 **内联优化** 的，导致用到该 final 变量的地方，都直接写成对应的值了。因此需要获取该 final 变量的值，我们需要通过 `field.get(object)` 方法去获取。

### 反射获取static静态变量

我们知道，静态变量是在类的实例化之前就进行了初始化（类的初始化阶段），所以静态变量是跟着类本身走的，跟具体的对象无关，所以我们获取变量就不需要传入对象，直接传入null即可：

```
public class User {
    public static String name;
}


field2 = clz.getDeclaredField("name");
field2.setAccessible(true);
//获取静态变量
Object getname=field2.get(null);
System.out.println("修改前"+getname);

//修改静态变量
field2.set(null, "xixi");
System.out.println("修改后"+User.name);
```

**如上述代码：**

- field.get(null) 可以获取静态变量。
- field.set(null,object) 可以修改静态变量。

### 反射的缺点

虽然反射很好用，增加了程序的灵活性，但是也有他的缺点：

- 性能问题：由于用到动态类型（运行时才检查类型），所以反射的效率比较低。但是对程序的影响比较小，除非对性能要求比较高。所以需要在两者之间平衡。
- 不够安全：由于可以执行一些私有的属性和方法，所以可能会带来安全问题。
- 不易读写：

### 提升反射效率

1. 缓存重复用到的对象
2. setAccessible(true)：setAccessible(true)方法会关闭安全检查，这个安全检查其实也是耗时的。

### 反射原理

`native` 层的知识了。

###  反射慢的原因

1. Method#invoke 方法会对参数做封装和解封操作
2. 需要检查方法可见性
3. 需要校验参数
4. 反射方法难以内联
5. JIT 无法优化

### 如何防止反射实例化单例对象

**单例对象的实现：**

```
public class PersonManager {
    private PersonManager() {
    }

    private static class ClassHolder {
        private static final PersonManager INSTANCE = new PersonManager();
    }

    public static PersonManager getInstance() {
        return ClassHolder.INSTANCE;
    }
}
```

**反射创建单例对象：**

```
public static void main(String[] args) {
    try {
        Class cl = Class.forName("com.rango.wanjava.PersonManager");
        Constructor constructor = cl.getDeclaredConstructor();
        constructor.setAccessible(true);
        Object obj1 = constructor.newInstance();
        Object obj2 = constructor.newInstance();
        if (obj1 == obj2){
            System.out.println("obj1 与 obj2 是同一个对象");
        }else {
            System.out.println("obj1 与 obj2 不是同一个对象");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

输出结果：

```
> Task :wanJava:Main.main()
obj1 与 obj2 不是同一个对象
```

因此我们通过反射创建出了两个 PersonManager 的实例对象。

**防止反射创建单例对象：**

```
public class PersonManager {

    private PersonManager() {
        if (ClassHolder.INSTANCE != null){
            throw new RuntimeException("Not allow create more PersonManager object!!!");
        }
    }

    private static class ClassHolder {
        private static final PersonManager INSTANCE = new PersonManager();
    }

    public static PersonManager getInstance() {
        return ClassHolder.INSTANCE;
    }
}
```

方法就是在构造方法中判断自己的单例对象不为空的话，就抛出异常。第一次调用构造函数时，自己的单例对象还是 null。
