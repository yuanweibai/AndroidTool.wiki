##HashMap原理
###一、存储结构（哈希表）
![哈希表](images/hashMap.png)

如上图所示，是有数组和链表共同构成。

**数组变量:**

```
transient Node<K,V>[] table;
```

`Node<K,V>`类中包含了哈希值、key、value、next：

```
 static class Node<K,V> implements Map.Entry<K,V> {
        final int hash;
        final K key;
        V value;
        Node<K,V> next;
        
        ......
}
```

###二、put(K,V)方法实现
1. 通过`K`的哈希值，即hashCode()，找到数组下标(取余%)：index = (table.length-1) & hashCode;
2. 如果table[index] == null，则table[index] = new Node<hash,key,value,null>
3. 如果table[index] != null，就开始遍历当前链表，hashCode相等，且key也相等，就覆盖value，直到最后一个元素，给此元素的next = new Node<hash,key,value,null>

###三、get(K)方法实现
1. 通过`K`的hashCode找到数组下标，即找到对应的链表；
2. 遍历此链表，找到hashCode相等，且key也相等（equals方法）的Node，并返回其value；

###四、HashMap的初始化

####容量值（capacity）

`table`初始化容量的大小是**2的次幂**（**大于等于capacity的最小次幂**）

####加载因子（loadFactor）

loadFactor指的是此数组填满程度的最大比例，记最大个数是`A = loadFactor * capacity`，当`HashMap.size()>A`时，`table`(即数组)的容量会扩大到2倍，同时`A`也会扩大到2倍。

**备注：**

1. HashMap不是线程安全的，HashMap扩容时，在多线程的环境下，存在条件竞争的问题，因此在多线程下，用ConcurrentHashMap和HashTable代替HashMap。
2. 默认capacity = 1<<4 = 16，loadFactor = 0.75；
3. HashMap也是有最大容量的，MAX_CAPACITY = 1<<30；
 
###五、备注
1. HashMap中允许key和value都为null，**null的hashCode = 0**
2. HashMap是用链表来解决**碰撞**的
3. 不可变的，final修饰的class的对象适合做HashMap的key，因为不可重写其方法，如`String.class`、`Integer.class`等
4. HashMap中应尽量减少其**碰撞**，即当两个key eqauls为false时，hashCode应尽可能不等；

###六、HashTable
1. HashTable 基于 Dictionary 类，而 HashMap 是基于 AbstractMap。
2. HashMap 的 key 和 value 都允许为 null，而 Hashtable 的 key 和 value 都不允许为 null，否则抛出异常；
3. Hashtable 方法是同步，而HashMap则不是；

###七、ConcurrentHashMap 
1. ConcurrentHashMap是高并发的，性能要比HashTable高；
