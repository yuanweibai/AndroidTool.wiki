## Android 进程间通信 Binder

[参考-1](https://blog.csdn.net/carson_ho/article/details/73560642)

[参考-2](https://juejin.im/post/5c444a67f265da612c5e29e1)

###一、概述

`Binder` 是基于 `C/S` 的结构下的，当	`C` 进程与 `S` 进程建立通信后，`C` 进程会持有一个 `S` 进程的 `Binder` 引用，那 `C` 进程就可以与 `S` 进程通过此 `Binder`的引用来通信了。

这其中主要用到的是[内存映射](https://blog.csdn.net/carson_ho/article/details/87685001)的知识。

###二、进程间通信

进程间通信主要考虑两点：

1. 安全性；
2. 传输效率；

通信方式：

1. 管道；
2. 共享内存；
3. `socket`通信
4. `Binder`通信

管道、共享内存、`socket`通信都是不安全的；

管道采用的是缓存区的方式，首先将数据拷贝到内核开辟的缓存区中，然后再从内核缓存区拷贝到接收方缓存区，这样至少发生两次拷贝数据；

`socket` 通信
 
### 备注
 
1.  使用 `Binder` 实现进程间通信时，每次通信的数据不得超过或等于 `1M`；否则，系统就会报错，抛出异常：`TransactionTooLargeException`；