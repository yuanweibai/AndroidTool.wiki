## Android ANR 解析

[参考-1](https://droidyue.com/blog/2015/07/18/anr-in-android/)

[参考-2](https://juejin.im/post/58e5bd6dda2f60005fea525c)


###一、获取 ANR 信息

[记一次ANR文件的导出](https://blog.csdn.net/denglusha737/article/details/86706909)

当手机发生 ANR 后，会在手机的 `data/anr` 文件夹中生成 `txt` 文件，其中的就是发生 ANR 的 log 信息，此文件的名字可能是 `trace.txt`，也可能是 `anr_2020-10-28-17-29-51-750`，如下：

```
➜  ~ adb shell
HWHMA:/ $ cd data/anr
HWHMA:/data/anr $ ls
anr_2020-10-28-15-29-39-473 anr_2020-10-28-17-28-12-601 anr_2020-10-28-17-29-14-758 dumptrace_TVSlDE trace_01 trace_03 
anr_2020-10-28-17-27-48-264 anr_2020-10-28-17-28-55-149 anr_2020-10-28-17-29-51-750 trace_00         trace_02 trace_04 
HWHMA:/data/anr $ 
```

**导出 ANR log 信息的方法：**

####1. 老式导出法：

```
➜  ~ adb pull data/anr/anr_2020-10-28-17-29-14-758
adb: error: failed to copy 'data/anr/anr_2020-10-28-17-29-14-758' to './anr_2020-10-28-17-29-14-758': remote open failed: Permission denied
```

如上所示，有时候能成功，有时候就失败了，提示 `Permission denied`。

如果发生了上述错误，试试方法二。

####2. 新式导出法：

```
➜  ~ adb bugreport
/data/user_de/0/com.android.shell/files/bugreports/bugreport-HMA-AL00-HUAWEIHMA-AL00-2020-10-29-17-08-42.zip: 1 file pulled, 0 skipped. 35.5 MB/s (7823215 bytes in 0.210s)
Bug report copied to /Users/yuanwei.bai/bugreport-HMA-AL00-HUAWEIHMA-AL00-2020-10-29-17-08-42.zip
➜  ~ 
```

此方法就会在当前目录下，生成一个 `bugreport-HMA-AL00-HUAWEIHMA-AL00-2020-10-29-17-08-42.zip` 压缩包，解压后，如下：

![](images/anr/anr_file.png)

`anr_2020-10-28-17-29-51-750` 都是 txt 文件，此时就能查看 ANR log 信息了。

