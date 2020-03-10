## Java 集合类

###一、java 集合类的基本概念

java集合类用于保存数据，也叫容器类；

**java集合类主要划分为两个概念：**

#####1. Collection:  

collection 又有很多实现类（collection是一个接口）：

* list: 必须保持元素的特定顺序；
* set: 不能有重复元素；
* queue: 一个队列，先进先出的顺序；

#####2. Map

 一组成对的“键值对”对象；
                           
###二、java 集合类架构层次关系
            
####2.1 Interface Iterable: 迭代器接口

Collection 的父接口，实现此接口的对象都具有 `foreach` 可遍历性；

Iterable 接口只有一个方法：`iterator()`;除了 `foreach` 遍历方法外，还可以用 `iterator()`遍历。
                   
**Collection:**

collection 是最基本的集合接口，用以提供规范定义，不能被实例化，但是有很多实现类：

####2.1.1 Set:

Set也是一个接口；
特性：不能有重复元素；
Set 中判断两个元素是否相等，是通过equals()方法来判断的，具体的实现类有具体的判断方法，不仅仅是equals();
                          
#####2.1.1.1 HashSet

HashSet 是Set的实现类，适用 `HASH` 算法来存储集合中的元素，具有良好的存取和查找性能;

HashSet中的元素是无序的；查询快,增删慢。 (底层其实就是Map) 。 **存放的引用类型需重写`hashCode()` 和 `equals()`方法**

**HashSet判断两个元素相等的条件：**

1. equals() 方法返回true;
2. hashCode()方法的返回值相等；（hashCode()方法是Object类中的方法）

hashCode()方法的作用：在HashSet中，通过元素的hashCode()值来确定该元素在HashSet中的存储位置；
#####2.1.1.1.1 LinkedHashSet   

LinkedHashSet 是HashSet的子类；

LinkedHashSet和 HashSet 的区别：LinkedHashSet是使用链表维护元素的次序，有序的,存放顺序和取出顺序一致。

**优点：**由于 LinkedHashSet 是采用链表来维护元素的次序，所以遍历时，具有很好的性能；

**缺点：**由于要维护元素的插入顺序，所以性能上略低于HashSet;
                           
#####2.1.1.2 SortedSet

sortedSet也是一个接口，主要用于排序操作；

#####2.1.1.2.1 TreeSet

TreeSet是SortedSet的实现类，可以确保集合中的元素处于排序状态；

TreeSet中的元素必须实现Comparable接口；

TreeSet判断两个元素相等的条件：

通过 TreeSet 中元素的compareTo()方法来比较，如果返回0，则表示两个元素相等；

**网上说，TreeSet中两个元素的比较，还跟equals()有关，可是通过实验，似乎并没有关系。**

TreeSet 支持两种排序方式：

 1. 自然排序（即默认排序）：TreeSet会调用其元素的compareTo()方法来比较元素之间的大小关系，然后按照升序排序；
 2. 定制排序：
    
    定制排序可以通过Comparator接口来实现,如：
    
    ```
    TreeSet set = new TreeSet(new Comparator() {
         @Override  
         public int compare(Object o1, Object o2) {
             int a = (int) o1;
             int b = (int) o2;
             return a < b ? -1 : a > b ? 1 : 0;
         }
    });
    set.add(1);
    set.add(4);
    set.add(2);
    set.add(0);
    System.out.println(set); //结果：［4，2，1，0］降序
    ```
  
  
#####2.1.1.3、EnumSet

EnumSet是一个枚举类的集合类，其中的元素是有序的；
EnumSet是以枚举值在枚举类中定义的顺序来决定集合中的顺序；

####2.1.2 List 

List是一个有序、可重复的集合; 

List是一个线性表接口，ArrayList是基于数组的线性表，LinkedList是基于链的线性表；

List默认按元素的添加顺序设置元素的索引，从而可以通过索引来找到对应的元素；

#####2.1.2.1 ArrayList 

ArrayList是基于数组实现的List类，它封装了一个动态增长的、可再分配的Object[]数组；

ArrayList是非线程安全的；

#####2.1.2.2 Vector

Vector和ArrayList的用法几乎是一样的；

Vector是线程安全的；

#####2.1.2.2.1 Stack

Stack是Vector的子类，用于模拟栈这种数据结构（LIFO, 后进先出）；
                                              
#####2.1.2.3 LinkedList

LinkedList实现了 `List<E>` 接口和 `Deque<E>` 接口，所以可以根据索引随机访问集合中的元素，也可以当作队列操作，而且是双端队列，也可以当作是栈来处理；

LinkedList是通过链表来实现的；
                         
####2.1.3 Queue

queue用于模拟“对列”这种数据结构（FIFO,先进先出）。

#####2.1.3.1、PriorityQueue

PriorityQueue不是一个标准的队列结构，PriorityQueue中元素的顺序不是按照插入的顺序，而是重新排序的；

PriorityQueue中的元素必须实现Comparable接口；排序方式：跟TreeSet一样，有两种方式：

#####1. 自然排序：

自然排序就是根据PriorityQueue中元素实现的Comparable接口中的compareTo()方法来比较两个元素的大小，从而决定元素在队列中的顺序；

#####2、定制排序：

定制排序跟TreeSet的定制排序的实现方法是一样的，同样在构造器中实现Comparator接口来确定如何比较两个元素的大小；
                              
####2.1.3.2、Deque

Deque 是一个双端队列，可以在两端添加、删除元素，所以 Deque 既可以当作队列来使用，也可以当作栈来使用；

#####2.1.3.2.1 ArrayDeque

ArrayDeque是一个基于数组的双端队列，跟ArrayList类似，底层也是通过一个动态的、可重分配的Object[]数组来存储元素的；(当队列中的元素超过该队列的容量时，系统会在底层重新分配一个Object[]数组来存储集合元素)

#####2.1.3.2.2 LinkedList

LinkedList是通过一个链表实现的，前面已经讨论过这个了。

####2.1.3.3 并发队列ConcurrentLinkedQueue 和阻塞队列LinkedBlockingQueue

**并行和并发区别：**

1. 并行是指两者同时执行一件事，比如赛跑，两个人都在不停的往前跑；
2. 并发是指资源有限的情况下，两者交替轮流使用资源，比如一段路(单核CPU资源)同时只能过一个人，A走一段后，让给B，B用完继续给A ，交替使用，目的是提高效率

**LinkedBlockingQueue：**

由于 `LinkedBlockingQueue` 实现是线程安全的，实现了先进先出等特性，是作为生产者消费者的首选，LinkedBlockingQueue 可以指定容量，也可以不指定，不指定的话，默认最大是`Integer.MAX_VALUE`，其中主要用到 `put` 和 `take` 方法，`put` 方法在队列满的时候会阻塞直到有队列成员被消费，`take` 方法在队列空的时候会阻塞，直到有队列成员被放进来。

**ConcurrentLinkedQueue:**

`ConcurrentLinkedQueue` 是 `Queue` 的一个安全实现．Queue中元素按FIFO原则进行排序．采用CAS操作，来保证元素的一致性。

                    
**总结：**

1. 数组是以一块连续的内存来保存所有的数组元素，所以数组在随机访问方面性能最好；从而以数组实现的集合，在随机访问方面，性能最好；
2. 内部以链表实现的集合，在执行插入、删除时有很好的性能；
3. 进行迭代操作时，以链表实现的集合要比数组实现的集合，性能要好；

**iterator实现遍历:**

Collection实现了Iterable接口，从而可以通过iterator()方法来实现遍历；

常用方法：

1. boolean hasNext(): 是否还有下一个未遍历过的元素；
2. Object next(): 返回集合中下一个元素；
3. void remove(): 删除集合中上一次next()返回的元素；

**foreach实现遍历:**

就是通过for循环来遍历；

除此之外，List还有一个自己的ListIterator， 也可以用来遍历，而且可以反向迭代。


####2.2 Map

Map是保存具有映射关系的数据；

Map集合中保存两组值: key 和 value;

Map是一个接口；

Map中Key集的存储方式跟Set的存储方式完全相同，即key不能重复；

Map中Value集的存储方式跟List非常类似，即可以重复；
                    
#####2.2.1  HashMap

HashMap不能保证元素的顺序；

HashMap 是线程不安全的；

HashMap中判断两个key相等的条件：

1. 通过比较key的equals()方法，true - 相等；
2. key的hashCode()方法返回值相等；

#####2.2.2 LinkedHashMap
 
LinkedHashMap 是通过一个双向链表来维护key-value对的次序；保证了遍历的时候，输出的顺序和输入的顺序一致；

#####2.2.3 ConcurrentHashMap

采用分段锁把元素分为N个Segement，然后分段加锁，每个segement类似与HashTable。分段锁的机制比HashTable效率高很多。

可以理解为把一个大的Map拆分成N个小的HashTable，根据key.hashCode()来决定把key放到哪个HashTable中。在ConcurrentHashMap中，就是把Map分成了N个Segment，put和get的时候，都是现根据key.hashCode()算出放到哪个Segment中,初始化为长度为16的数组。

ConcurrentHashMap允许多个修改操作并发进行，其关键在于使用了分段锁技术。它使用了多个锁来控制对hash表的不同部分进行的修改。ConcurrentHashMap内部使用段(Segment)来表示这些不同的部分，每个段其实就是一个小的hashTable，它们有自己的锁。只要多个修改操作发生在不同的段上，它们就可以并发进行。

有些方法需要跨段，比如size()和containsValue()，它们可能需要锁定整个表而而不仅仅是某个段，这需要按顺序锁定所有段，操作完毕后，又按顺序释放所有段的锁。这里“按顺序”是很重要的，否则极有可能出现死锁。

#####2.2.4  Hashtable

Hashtable是线程安全的，每个方法都是synchronized同步的。synchronized是针对整张Hash表的，即每次锁住整张表让线程独占.

#####2.2.5 SortedMap（自动排序的map）

SortedMap也是一个接口，其实现类：TreeMap。

TreeMap 也是跟TreeSet一样，是一个红黑树的数据结构；

TreeMap 是根据key来排序的；其中比较两个元素的条件跟TreeSet的比较条件是一样的；

TreeMap的主要功能，就是可以自动排序，同样也有两种排序方式：自然排序、定制排序；这跟TreeSet是一样的；

#####2.2.6  WeakHashMap

WeakHashMap跟HashMap的用法是一样的，只有一个区别：**HashMap中的key保留对实际对象的强引用，而WeakHashMap中的key只保留了对实际对象的弱引用；**

这就意味着，只要HashMap不被销毁，那HashMap中key所引用的对象就不会被gc回收；而WeakHashMap就不一样了，只要gc扫过该内存区域，就会把key所对应的实际对象回收，那WeakHashMap中的key-value对也就自动删除了；
            
#####2.2.7  IdentifyHashMap

IdentifyHashMap跟HashMap基本上是一样的，也是只有一个区别：**key 的判断条件不同。**

HashMap中判断两个key是否相等，有两个条件：

1. equals()返回true；
2. hashCode()方法值一样；

IdentifyHashMap中判断两个key是否相等的条件：

1. 通过key1 == key2 来判断，即指向同一个对象；

#####2.2.8 EnumMap

 枚举类的map;
 
###三、 继承关系网

![dd](images/java_集合类.png)

**备注：**

1. 红色－是一个接口；
2. 蓝色－是一个抽象类；
3. 黑色－是一个实现类；
