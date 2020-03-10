## Crash 收集
### 一、RuntimeException: InputChannel is not initialized 或者 Could not read input channel file descriptors from parcel.
**原因分析：**

1. 文件打开太多，没有关闭；
2. `Intent`传递数据太大，超过1M会发生此异常；
3. RemoteView中添加的图片太大了，超过40K会报这个异常；

**具体案例:**

1. `SoundPool#load()`，应该事先preload好；
2. `TextView#append()`，此方法会开启一个`InputMethodManager`，因此不要调用此方法，用`StringBuilder`来代替；
3. `BitmapFactory#decodeResource()`，此方法会打开一个数据流，此时需要做好缓存，避免调用频繁。

**参考：**

1. [StackOverFlow](https://stackoverflow.com/questions/25132509/java-lang-runtimeexception-could-not-read-input-channel-file-descriptors-from-p)
2. [Android句柄泄漏](https://www.jianshu.com/p/93edd033a147)


###二、java.util.ConcurrentModificationException 

