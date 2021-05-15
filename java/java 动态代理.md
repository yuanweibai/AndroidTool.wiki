## Java 静态代理与动态代理

[参考](https://juejin.im/post/5ad3e6b36fb9a028ba1fee6a)

采用静态代理和动态代理的优点：

1. 可以隐藏委托类的实现；
2. 可以实现客户与委托类之间的解耦，如果客户有新的需求，可以更改代理类就行，不用更改委托类。

###一、静态代理

静态代理就是代理类与委托类都已经存在了，且继承同一个基类，或者实现同一接口，但是会把委托类的引用传给代理类；这样代理类在调用方法时，实际上是调用委托类的方法。如下：

```
/**
 * 委托类和代理类都实现了Sell接口
 */
public interface Sell { 
    void sell(); 
    void add(); 
} 
```

**委托类的定义：**

```
/**
 * 小商贩
 */
public class Vendor implements Sell { 
    public void sell() { 
        System.out.println("sell somthing"); 
    } 
    
    public void add() { 
        System,out.println("add somthing");
    }
} 
```

**代理类的定义：**

```
/**
 * 商贩代理
 */
public class VendorAgent implements Sell {
    private Sell vendor;
    
    public BusinessAgent(Sell vendor){
        this.vendor = vendor;
    }

    public void sell() { 
        vendor.sell();
    } 
    
    public void add() {
        vendor.add();
    }
} 
```

**使用：**

```
public class Main { 
    public static void main(String[] args) {
        //创建委托类
        Vendor vendor = new Vendor();
       
        //创建代理类
        VendorAgent agent = new VendorAgent(vendor);
 
        //通过代理类对象调用代理类方法，实际上调用的都是委托类的方法
        agent.sell(); 
        agent.add(); 
    }
} 
```

上述就是静态代理的实现。一个委托类可以有多个代理类，即多个客户。

**新需求：**

假如客户1需要增加一个过滤功能，只卖货给大学生，就可以修改客户1的代理类，从而不会影响其他客户；

```
/**
 * 客户1的商贩代理
 */
public class VendorAgent implements Sell {
    private Sell vendor;
    
    public BusinessAgent(Sell vendor){
        this.vendor = vendor;
    }

    public void sell() { 
        if(isCollegeStudent()){
            vendor.sell();
        }
    }
    
    public void add() {
        vendor.add();
    }
    
    private boolean isCollegeStudent(){
       //......
    }
} 
```

这就体现出优点二了：**可以实现客户与委托类之间的解耦，如果客户有新的需求，可以更改代理类就行，不用更改委托类。**

###二、动态代理

代理类是在程序运行时创建的代理方式被称为**动态代理**。

相比于静态代理，动态代理的优势在于可以很方便的对代理类的函数进行统一处理；而静态代理就要修改代理类的每个函数。

**InvocationHandler接口**

```
/**
 * 调用处理程序
 */
public interface InvocationHandler { 
   
    /**
     * proxy: 代理类对象
     * method: 被代理的方法
     * args: 这个方法中的参数
     */
    Object invoke(Object proxy, Method method, Object[] args); 
}
```

在动态代理中，需要实现 `InvocationHandler` 接口，方法调用都是通过 `InvocationHandler#invoke()` 方法传递给代理类的。

```
public class DynamicProxy implements InvocationHandler { 
    //obj为委托类对象; 
    private Object obj; 
 
    public DynamicProxy(Object obj) {
        this.obj = obj;
    } 
 
    @Override 
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable { 
        System.out.println("before"); 
        Object result = method.invoke(obj, args); 
        System.out.println("after"); 
        return result; 
    }
}
```

**Proxy: 代理类生成器**

`Proxy#newProxyInstance(ClassLoader loader,Class[] interface,InvocationHandler hander)` 此方法可以返回一个代理类的实例对象，通过此代理类对象调用委托类的方法。

此方法是一个静态方法。

`loader`：代表类加载器，通常就是通过委托类的 `class.getClassLoader()` 获取；

`interface`: 代表委托类实现的接口的 `class` 数组；

`handler`: 实现 `InvocationHandler` 的类，最后所有方法调用都会走到此对象的 `invoke()` 方法中。


**使用**

```
public class Main { 
    public static void main(String[] args) {
        //创建中介类实例 
        DynamicProxy inter = new DynamicProxy(new Vendor()); 

        //获取代理类实例sell 
        Sell sell = (Sell)(Proxy.newProxyInstance(Sell.class.getClassLoader(), new Class[] {Sell.class}, inter)); 
 
        //通过代理类对象调用代理类方法，实际上会转到 DynamicProxy#invoke() 方法调用 
        sell.sell(); 
        sell.add(); 
    }
} 
```

上述就是动态代理的使用。

`InvocationHandler` 可以不用传入委托类，正真的处理方法可以交给 `InvocationHandler#invoke()` 方法去处理，可以通过判断 `method` 作出不同的处理。

**网络框架`OkHttp` 的实现中就是利用了动态代理**

###三、代理模式

代理模式最大的特点就是代理类和实际业务类实现同一个接口（或继承同一父类），代理对象持有一个实际对象的引用，外部调用时操作的是代理对象，而在代理对象的内部实现中又会去调用实际对象的操作。

