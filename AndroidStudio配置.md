## AndroidStudio 配置

###一、调整 `AndroidStudio` 的内存大小

首先打开 `Android Studio` 的内存大小显示，可以实时观察内存的占用情况，如下：

![](images/android_studio_memory.png)

**打开方法：**

`AndroidStudio` -> `Preferences...` -> `Appearance` -> `Window Options` -> `Show memory indicator`


####1. 找到 `studio.vmoptions` 文件，路径如下：

```
/Users/yuanwei.bai/Library/Preferences/AndroidStudio4.0/studio.vmoptions 
```

如果发现没有此文件，请设置一下 `Memory Settings`，设置方法如下：

`AndroidStudio` -> `Preferences...` -> `System Settings` -> `Memory Settings`

####2. 修改 `studio.vmoptions` 中内容，如下：

```
-Xms1024m
-Xmx4096m
-XX:ReservedCodeCacheSize=1024m
-XX:+UseCompressedOops
```

