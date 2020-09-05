## AndroidStudio 配置

###一、调整 `AndroidStudio` 的内存大小

####1. 找到 `studio.vmoptions` 文件，路径如下：

```
/Users/yuanwei.bai/Library/Preferences/AndroidStudio4.0/studio.vmoptions 
```

####2. 修改 `studio.vmoptions` 中内容，如下：

```
-Xms1024m
-Xmx4096m
-XX:ReservedCodeCacheSize=1024m
-XX:+UseCompressedOops
```

