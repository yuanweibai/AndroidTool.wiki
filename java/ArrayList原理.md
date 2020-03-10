##ArrayList、LinkedList原理
###一、ArrayList
**存储结构：**ArrayList使用数组进行存储数据，拥有自动扩容机制，每次扩大到1.5倍，如果扩大到1.5倍还存不下，就直接扩大到需求值（如：调用addAll()方法）。

**初始化：**只是初始化数组。

```
transient Object[] elementData; 
```

####1、add(Object e)方法
1. 检查是否需要扩容
2. elementData[size++]=e //保存数据

####2、add(int index,Object e)方法
1. 检查index是否越界
2. 检查需要扩容，就扩容
3. 使用System.arraycopy()方法进行复制数组(有开销，向后移一位)
4. elementData[index] = e;

####3、addAll(Collection<? extends E> c)方法
1. 检查是否需要扩容
2. System.arraycopy()复制数组，在elementData后添加c.length个元素

####4、get(int index)方法
1. 判断是否越界
2. 返回elementData[index]数据

####5、remove(int index)方法
1. 检查index是否越界
2. 使用System.arraycopy()方法进行复制数组(有开销，向前移一位)
3. elementData[--size] = null;


###二、LinkedList
LinkedList是用**链表**来存储数据的，而且是双向链表；在LinkedList中定义了一个内部静态类Node，如下：

```
private static class Node<E> {
    E item;
    Node<E> next;
    Node<E> prev;

    Node(Node<E> prev, E element, Node<E> next) {
   		this.item = element;
   		this.next = next;
   		this.prev = prev;
    }
}
```
所有的数据都会构造成一个Node对象，且此对象保存上一个和下一个对象的引用，从而形成了双向链表。




























