## Java 泛型

[一文带你看懂java 泛型，史上最全面的泛型教学啦](https://zhuanlan.zhihu.com/p/98850829)

### 泛型是什么

泛型，即**参数化类型**。

泛型的本质是为了参数化类型，将类型参数化传递。也就是把类型明确的工作推迟到创建对象或者调用方法的时候才去明确类型。

泛型只存在与编译期；这是因为泛型的擦除概念。

`Object<数据类型>` 这里面的**数据类型**只能是**引用类型**不能是基本类型，如下：

```
Object<Integer>   // 正确
Object<int>         // 错误
```

**为什么泛型里面数据类型不能是基本类型？**

这是因为虚拟机在编译时会把带泛型的转换成 `Object` 类型，而基本类型不属于 `Object` 类型，因此泛型中的数据类型不能是基本类型。

**为什么使用泛型？**

- 在编译的时候就可以检查类型安全，提前发现错误。如下：

```
List list = new ArrayList();
list.add("1"); 
list.add(1);
int i = (int)list.get(0);
```
上述代码运行后就会报错，**类型转换的错误，string 无法强转成 int。**

加上泛型之后的代码：

```
List<String> list = new ArrayList();
list.add("1"); 
list.add(1); // 编译器，这一行代码就会报错，提示应该添加 String 类型的元素。这就能更早的发现问题
```

- 提高代码的复用率

### 泛型的使用

泛型有三种使用场景：

- 泛型接口：`public interface ITest<T>{}`
- 泛型类：`public class Test<T>{}`
- 泛型方法：`public <T> void test(T t){}` 或者 `public <T,E,V> void test(T t,E e,V v){}`

#### 泛型接口的使用

```
public interface ITest<T>{
    T getValue();
}

// 如果实现接口时不传入数据类型的话，需要将泛型声明写在类中，否则会报错。
public class TestImpl<T> implements ITest<T>{
        
        @Override
        public T getValue(){
           return null; // null 是任意类型
        }
}

// 直接指定类型
public class TestImpl implements ITest<String>{
        
        @Override
        public String getValue(){
           return "value"; 
        }
}
```

#### 泛型类的使用

```
public class Test<T>{
    T value;
    public Test(T value){
        this.value = value;
    }
}

//如果不知道泛型类型的话，默认是 Object 类型
Test test = new Test("hello");

//如果指定了类型，就必须是对应类型，否则就会报错；且必须是引用类型，不能是基本类型
Test<Integer> test = new Test<>(45);
```

#### 泛型方法的使用

```
public <T,V> void test(T value, V key){
   
}

public <T,V> T test(V value){

}

//可变参数的使用，此方法中不一定是同一种类型，可以是不同钟类型，如：test(33,"name",323,"age")
public <T> void test(T... args){

}
```

### 泛型通配符

我们可以利用**通配符**来限定数据类型。

#### 无边界通配符：？

```
 public static void main(String []args){
      List<Integer> list = new ArrayList<>();
      list.add(1);
      List<String> stringList = new ArrayList<>();
      stringList.add("h");

      getList(stringList);
      getList(list);
  }
 //无论传入什么List都会被接收
 public static List getList(List<?> list){
        return list;
  }
```

**?** 是无边界通配符。

无边界通配符的 List<?> 的 add(..) 方法 有限制，只能 add(null)。如下：

```
List<?> list = new ArrayList<>();
list.add(3); // 编译时报错
Object o = new Object();
list.add(o);  //编译报错

list.add(null);  // 不会报错
```
这是因为无边界通配符是不知道类型的，所以当 add 特定类型的对象时会报错，而 `null` 可以作为任意类型，因此就不会报错。

无边界通配符的 List<?> 的 get() 方法只能用 Object 来接收，否则编译期就会报错。如下：

```
 //无论传入什么List都会被接收
 public static List getList(List<?> list){
        String value = list.get(0); // 编译期报错
        Object value = list.get(0); // 编译正常，可以在把 value 强转成对应的类型
        return list;
  }
```

不能 add，也不能 get。

#### 上边界通配符：extends

```
 public static void main(String[] args) {
       List<Integer> list = new ArrayList<>();
       list.add(1);
       getList(list); // 编译正常
       
       List<String> strings = new ArrayList<>();
       strings.add("hello");
       getList(strings);//编译期报错，String 类型不是 Number 的子类
   }

 public static List getList(List<? extends Number> list) {
         return list;
 }
```

**extends** 是上边界通配符。

上边界通配符的 List 的 add 方法也是有限制，跟无边界通配符一样。如下：

```
List<? extends Integer> list = new ArrayList<>();
list.add(Integer.value(4)); // 编译时报错
list.add(null); // 正常编译
```

上边界通配符的 List 的 get 方法可以获取**上边界类型**的数据，如下：

```
List<? extends Number> list = new ArrayList<>();

Integer value = list.get(0); // 编译失败
Number value = list.get(0); // 正常编译
Object value = list.get(0);  // 正常编译
```

上边界通配符不能 add，但是能 get，且只能是上边界类型。

#### 下边界通配符：super

```
 public static void main(String[] args) {
       List<Number> numList = new ArrayList<>();
       getList(numList);  // 正常编译，这是因为 Number 是 Integer 的父类
       
       List<String> strList = new ArrayList<>();
       getList(strList); // 编译出错，这是因为 String 不是 Integer 的父类。
   }

 public static List getList(List<? super Integer> list) {
          return list;
 }
```

下边界通配符的 List 是可以 add，但是只能 add 下边界类型，如下：

```
List<? super BaseAdDialogFragment> list = new ArrayList<>();

list.add(new DialogFragment()); // 编译报错，DialogFragment 虽然是 BaseAdDialogFragment 的父类，但是不能直接添加。
list.add(new BaseAdDialogFragment()); // 正常编译，只能 add 下边界类型
```

下边界通配符的 List 只能用 Object 来接收，如下：

```
List<? super BaseAdDialogFragment> list = new ArrayList<>();
Object value = list.get(0); // 正常编译
BaseAdDialogFragment value = list.get(0); // 编译失败
```

只能 add，不能get。


