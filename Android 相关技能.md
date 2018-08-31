## Android相关技能
#### 一. mac内存不够用，该怎么办？
解决方案：

1. 检查`Android sdk`目录下的`sources`文件夹，查看其中是不是有很多个版本的源码，目录：`/Users/yuanweibai/Library/Android/sdk/sources`
2. 检查隐藏文件`.gradle`文件夹的大小，主要是其中的`daemon`文件夹，可以将其清空，目录：`/Users/yuanweibai/.gradle/daemon`