##Java Object类

[参考](https://fangjian0423.github.io/2016/03/12/java-Object-method/)

###getClass()

###hashCode():  
1.  hashCode如果不等，则在哈希表必是两个数据；
2. hashCode相等，equals为true，则是一个数据，equals为false，则为两个数据；
3. equals为false，hashCode相等，则会影响HashMap的存储性能，即在get(K)时会增加碰撞的机率；
4. 因此如果重写了equals，也必须重写hashCode，使得equals为ture，hashCode相等，equals为false，hashCode不等；

###equals()

###clone()
1. 由于Object本身没有实现Cloneable接口，所以不重写clone方法并且进行调用的话会发生CloneNotSupportedException异常。

###toString()
1. className+hashCode

###notify():
1. 此对象必须被监视，否则会抛出IllegalMonitorStateException异常
2. 随机唤醒一个等待的线程;

###notifyAll():
1. 此对象必须被监视，否则会抛出IllegalMonitorStateException异常
2. 唤醒所有等待的线程;

###wait(long timeout) throws InterruptedException
1. 此对象必须被监视，否则会抛出IllegalMonitorStateException异常
2. 让当前线程等待，直到被唤醒(notify()或者notifyAll()，interrupt中断线程，超时自动唤醒，0是一直等待)
3. 与notify配合，实现生产者消费者例子

###wait(long timeout, int nanos) throws InterruptedException

###wait() throws InterruptedException

###finalize()
该方法的作用是实例被垃圾回收器回收的时候触发的操作，就好比 “死前的最后一波挣扎”。




