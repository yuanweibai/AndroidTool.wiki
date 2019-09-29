## Android 保活方案

[2018年Android的保活方案效果统计](https://segmentfault.com/a/1190000016558795)

[Android后台保活方案的真实运行效果](http://www.52im.net/thread-2176-1-1.html)

[参考](https://blog.csdn.net/andrexpert/article/details/53485360)

查看进程信息的方法（只有在root过的机子上执行）：

1. `adb shell ps`: 查看进程信息，可以通过 `grep` 来过滤；
2. `adb shell cat /proc/23349/oom_adj` 来查看进程的 `oom_adj` 值，`23349` 是某进程 `id`;



----
----


1. 采用双进程保活时，需要保证两个进程的优先级不一样（尽可能大），否则系统杀死进程时，会将优先级差不多的一起杀死。
2. 系统根据 `oom_adj` 值来杀死进程，`oom_adj` 值越低、进程优先级越高，越不容易被系统杀死；
3. 利用前台 `Service` 来降低 `oom_adj` 值，从而使该进程不容易被杀死，但是对于 `api>=18` 的机子上，`startForeground` 需要弹出一个可见通知，如果觉的不爽，可以开启一个新的 `Service` 来移除这个可见通知，具体做法就是覆盖该通知（`notification_id`），然后立即移除该通知（`stopForeground(true)`），并销毁该`Service`（`stopSelf()`）。（6.0 以及 6.0 以下是可以的，6.0 以上就修复了此漏洞）


**添加Manifest文件属性值为android:persistent="true":**

app.persistent = true不仅仅标志着此apk不能轻易的被kill掉，亦或在被kill掉后能够自动restart，并且还涉及到了进程的优先级。将被设置为CORE_SERVER_ADJ，此值为-12，而核心进程init的值为-16。当前正在前台运行的进程的值为0。如果应用能设置这个属性，那就真的可以做到保活，因为他真的可以杀不死，像系统的keyguard进程，media进程，且这些进程的adj都是负数，代表了前台activity黑屏了他们也不会死。但是这个属性需要系统shareuid，然后编译不过，因为需要系统签名！

因此，要弄这个属性需获取两个关键的信息： 

1. 在apk的AndroidManifest.xml文件中设置android:persistent=true 
2. 此apk需要放入到system/app目录下，成为一个systemapp

最主要的是让程序成为系统程序，这个可以做到吗？如果你技术过硬是可以尝试下的！首先弄个自动root的apk，加壳放到程序中，然后程序运行的时候，自动运行自动root的apk，获取root权限，然后在native层中，使用命令的方式把程序移到system/app目录下，成为系统程序！

       
