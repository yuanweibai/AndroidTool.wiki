# Android 进程

[参考-1](https://blog.csdn.net/carson_ho/article/details/73560642)

[参考-2](https://juejin.im/post/5c444a67f265da612c5e29e1)

[参考-3](https://blog.csdn.net/universus/article/details/6211589)

## 进程

进程是系统进行资源分配和调度的一个独立单元，在 `Android` 中指的就是一个程序；但是一个程序可以有多个进程，且进程间互不干扰，相互独立。

###一、进程的分类

[Android 官方----进程和应用生命周期](https://developer.android.com/guide/components/activities/process-lifecycle?hl=zh-cn)

进程分为5个等级，在内存不足的情况下，`Android	` 会将等级低的进程关闭，为等级高的进程提供内存。
从等级高--->等级低分别为以下五种：
####1. 前台进程

用户当前操作所必需的进程，只要满足以下任一条件，即可视为前台进程：

* 与用户正在交互的 `Activity` 所在的进程，即已调用 `Acitivity#onResume()` 方法；
* 某个进程中的 `Service` 绑定到正在与用户交互的 `Activity`上，那该进程也为前台进程；
* 前台 `Service` 所在的进程，即该`Service` 已调用 `startForeground()`；
* 正在执行一个生命周期回调的 `Service` （`onCreate()` 、`onStart()` 、`onDestroy()`）所在的进程；
* 正在执行 `onReceive()` 方法的 `BroadcastReceiver` 所在的进程。

####2. 可见进程

没有任何前台组件，但是仍会影响用户在屏幕上所见的内容，只要满足以下任一条件，即可视为可见进程：

* 已调用 `onPause()` 方法但未调用 `onStop()` 方法的 `Activity` 所在的进程；
* 某个进程中的 `Service` 绑定到可见 `Activity` 上，那该进程也为可见进程。

####3. 服务进程

正在运行已使用 `startService()` 方法启动的服务且不属于前两种进程的进程。

####4. 后台进程

该进程中的 `Activity` 对用户不可见，即已调用 `onStop()` 方法，但未调用 `onDestroy()` 方法；此类型的进程随时可能被 `Android` 销毁掉，来给更高级别的进程提供内存。

####5. 空进程

不包含任何活动应用组件的进程；此进程唯一的目的就是用作缓存，以缩短启动进程的时间。

### 二、Android 进程的应用

一个程序可以有多个进程，**每次启动一个进程时都会走 `Application#onCreate()` 方法**，因此在 `Application#onCreate()` 方法中的初始化工作应在应该初始化的进程中初始化。

进程启动的时候，会先创建该进程中的 `ContentProvider`，并调用其 `onCreate()` 方法，然后在调用 `Application#onCreate()` 方法。

`Android` 四大组件都可以运行在单独的进程中，在 `AndroidManifest.xml` 文件注册时用 `android:process=":clean"` 就可以把此组件注册到单独的一个进程中，进程名字以冒号 `:` 开头，此进程为私有进程，进程的全名 包名+processName，如：`com.rango.androidtool:clean`。

以小写字母开头的进程为全局进程，私有进程和全局进程的区别在于其他应用的组件不能运行在私有进程中，而可以通过设置相同的配置运行在全局进程中，从而共享资源。

### 三、进程间通信

进程间通信主要考虑两点：

1. 安全性；
2. 传输效率；

通信方式：

1. 管道；
2. 共享内存；
3. `socket`通信
4. `Binder`通信

管道、共享内存、`socket`通信都是不安全的；

管道和`socket`通信采用的是缓存区的方式，首先将数据拷贝到内核开辟的缓存区中，然后再从内核缓存区拷贝到接收方缓存区，这样至少发生两次拷贝数据；

共享内存 虽然不需要拷贝，但是难以控制、不安全；

`Binder` 通信只需要一次拷贝，且更安全可靠。

利用 `Service` 、`BroadcastReceiver` 、`ContentProvider`可以实现进程间的通信，即将此两个组件注册在目标进程中就可以通信了，其本质也是通过`Binder`通信的。但是`Service` 、`BroadcastReceiver` 、`ContentProvider`都容易引发 `ANR`。

#### AIDL 实现进程间通信

`AIDL` 的本质就是利用 `Binder` 通信的，`AIDL` 的使用请查看 [参考](https://blog.csdn.net/u011240877/article/details/72825706)。

#### Messenger

`Messenger` 是基于 `AIDL` 和 `Handler` 实现的，相比于 `AIDL`，`Messenger` 不用编写 `AIDL` 代码了，系统已经帮我们编写好了。

[Messenger使用参考](https://blog.csdn.net/lmj623565791/article/details/47017485)

## Binder 实现机制

[参考-1](https://blog.csdn.net/carson_ho/article/details/73560642)

[参考-2](https://juejin.im/post/5c444a67f265da612c5e29e1)

[参考-3](https://blog.csdn.net/universus/article/details/6211589)

[参考-4](https://blog.csdn.net/u011240877/article/details/72801425)

###一、概述

`Binder` 是基于 `C/S` 的结构下的，当	`C` 进程与 `S` 进程建立通信后，`C` 进程会持有一个 `S` 进程的 `Binder` 引用，那 `C` 进程就可以与 `S` 进程通过此 `Binder`的引用来通信了。

这其中主要用到的是[内存映射](https://blog.csdn.net/carson_ho/article/details/87685001)的知识。


###二、原理

####1. 进程隔离

`Android` 将系统分为 **内核空间**、**用户空间**，目的是了保护自身（内核）的安全稳定性；

**内核空间:** 系统内核运行的空间，此空间中的进程间**内存数据是可以共享的**，本地数据（数据库、文件）当然也是可以共享的。

**用户空间:** 用户程序运行的空间，此空间中的进程间**内存数据是不可以共享的**，本地数据（数据库
、文件）是可以共享的；

####2. C/S 结构

`Binder` 是基于`C/S`的结构的，一个进程作为`Server`端，多个进程作为`Client`端，而 `Binder` 对象的实体是存在于 `Server`进程的，`Client` 进程通过与 `Server` 进程建立连接，获取到 `Binder` 的代理对象，即 `Binder`的引用，此时 `Client` 进程就可以通过此 `Binder` 引用调用 `Binder` 的方法来完成与 `Server` 进程的通信。

>面向对象思想的引入将进程间通信转化为通过对某个Binder对象的引用调用该对象的方法，而其独特之处在于Binder对象是一个可以跨进程引用的对象，它的实体位于一个进程中，而它的引用却遍布于系统的各个进程之中。最诱人的是，这个引用和java里引用一样既可以是强类型，也可以是弱类型，而且可以从一个进程传给其它进程，让大家都能访问同一Server，就象将一个对象或引用赋值给另一个引用一样。Binder模糊了进程边界，淡化了进程间通信过程，整个系统仿佛运行于同一个面向对象的程序之中。形形色色的Binder对象以及星罗棋布的引用仿佛粘接各个应用程序的胶水，这也是Binder在英文里的原意。
>

####3.通信模式

`Binder` 定义的四个角色：`Server`、`Client`、`ServiceManager` 和 `Binder`驱动；其中 `Binder` 驱动是运行在内核空间，其他三个是运行在用户空间；这四个角色和互联网类似：服务器、客户端、`ServiceManager` 是域名解析器、`Binder` 驱动是路由器。

`Binder` 驱动是负责进程之间 `Binder` 通信的建立，`Binder` 在进程之间的传递，数据包在进程之间传递与交互等一系列底层操作。

`ServiceManager` 的作用：

1. 保存已注册的 `server` 端的 `Binder` 引用；
2. 当 `Client` 端向 `ServiceManager` 发出请求时，根据数据包中的 `name` 返回对应的 `Binder` 引用，建立 `Client` 与 `Server` 之间的通信；

**疑问：** `ServiceManager` 也是在单独的一个进程中，那`ServiceManager`怎么与 `Client` 和 `Server` 进程通信呢？

**解答：** 首先 `ServiceManager` 和 其他进程也是采用 `Binder` 跨进程通信的，`ServiceManager` 作为 `Server` 端也是有自己的 `Binder` 实体对象的，只是这个 `Binder` 对象比较特殊，它没有名字，也不需要注册；这是因为当一个进程以 `BINDER_SET_CONTEXT_MGR` 命令的方式将自己注册为 `ServiceManager` 时，`Binder` 驱动自动为它创建 `Binder` 实体对象，且此`Binder` 对象固定为 `0`，其他进程（`Client`）就通过 `0` 找到 `ServiceManager` 的 `Binder` 对象的引用，此时就可以和 `ServiceManager` 通信了。

### 内存映射

`Binder` 通信过程中，数据就是通过内存映射传递的；

### 备注
 
1.  使用 `Binder` 实现进程间通信时，每次通信的数据不得超过或等于 `1M`；否则，系统就会报错，抛出异常：`TransactionTooLargeException`；