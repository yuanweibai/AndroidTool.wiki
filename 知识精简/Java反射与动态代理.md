Java 反射 + 动态代理

获取 Class 的方法：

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

私有的属性、方法、构造方法: 

在使用的时候都得调用：setAccessible(true);
获取的时候都得调用: getDeclaredXXX()，如：getDeclaredField()、getDeclaredMethod()、getDeclaredConstructor()

属性：

Field nameField = cl.getField("name")

nameField.setAccessibile(true)
nameField.set(user,"bob") // user 是对应的实例对象

构造方法：

Class[] params = {int.class,String.class}; // 两个参数的构造方法
Constructor constructor3 =clz.getDeclaredConstructor(params);
constructor3.setAccessible(true)
constructor3.newInstance(22,"Bob");

方法：

Method method2 = clz.getDeclaredMethod("setName", String.class);
method2.setAccessible(true);
method2.invoke(user, "xixi");

反射也是可以修改 final 类型的变量，但是基本数据类型和String 会 JVM 的内联优化。

动态代理：

在运行时生成代理类。

代理类：Proxy

Proxy.newProxyInstance(Activity.class.getClassLoader(), new Class[]{Activity.class}, new InvocationHandler() {
    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        return method.invoke(args);
    }
});

第一个参数是 ClassLoader

第二个参数是 委托类（父类、接口）的 class 集合

第三个参数：InvocationHandler#invoke() 方法是真正处理逻辑的。


注解：

也是用到了反射，field.getAnnotation(MyAnnotation.class);



