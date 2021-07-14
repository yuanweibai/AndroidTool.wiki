JVM 与 GC，以及异常

内存结构：

1. 方法区：存放 class 文件，静态变量、常量
2. 堆：对象和数组
3. Java 方法区：存放 java 方法栈帧，局部变量，方法出口等信息
4. 本地方法区：存放 native 方法栈帧
5. 程序计数器：执行线程的地方

boolean 类型在单独使用的时候占用 4个字节，数组中使用时占用 1个字节。

识别垃圾算法：

1. 引用计数算法：无法处理循环引用这种情况，引用计数为0，则认为是垃圾对象。
2. 可达性分析法：从 gc root 开始，根 gc root 没有连接的都是垃圾对象。

gc 的作用在 堆和方法区

什么是 gc root: 由堆外指向堆内的引用，如下：

1. 静态变量
2. 线程
3. 局部变量
4. 形参

并非所有的以上对象都是 gc root。一部分吧

垃圾回收时会停止其他非垃圾回收线程的工作，因此应尽可能避免 gc。

垃圾回收的方式：

先标记后回收

标记阶段：利用可达性分析算法标记垃圾

回收算法：

1. 清除：直接清除，会造成内存碎片化，效率低；
2. 压缩：将所有存活对象压缩到内存的一端，将存活对象边界外的所有对象都清除；移动过程中需要暂停用户程序，GC 需要维护对象的应用关系。
3. 复制：将内存一分为二，每次只用其中一块，gc 时，将存活对象复制到未使用的那一块中，之后清除当前内存块，并交换两块的角色。内存的使用率低。

Java 堆结构：

总体分为老年代和年轻代，年轻代又分为 Eden 和 Survivor 区，Survivor 区由会被分为相等的两块内存。

Eden 满了，就会触发年轻代的回收。

年轻代：标记-复制算法
老年代：标记-压缩、清除算法

如下代码会崩溃吗？

Test t = null;
t.testMethod(); // 静态方法

不会，静态方法的调用不依赖对象是否被创建。null 可以被强制成任何类型。 
异常

Error 与 RuntimeException  都属于非检查异常，即不需要 try…catch, 如：NullPointerException。 而其他异常需要 try…catch，如：IOException。

可以利用 Thread.UncaughtExceptionHandler 来捕获异常，具体方法如下：

Thread.setDefaultUncaughtExceptionHandler(….); 这可以捕获所有线程的异常。

catch 住主线程，如下：

new Handler(Looper.getMainLooper()).postAtFrontOfQueue(new Runnable() {
    @SuppressWarnings("InfiniteLoopStatement")
    @Override
    public void run() {
        while (true) {
            try {
                // Inner loop
                Looper.loop();
            } catch (Throwable e) {
            }
        }
    }
});

有个死循环，主线程一旦发生崩溃，就会再次调用 Looper.loop() 方法，可以保证主线程不死。