##Android 性能分析
###一、Android 手机自带工具
####1. GPU 过度绘制（OverDraw）
Android 按如下方法为界面元素设置颜色，以便确定过度绘制的次数：
![OverDraw](images/OverDraw.png)

* 真色彩：没有过度绘制，整个`Window`只有一层绘制;
* 蓝色：过度绘制一层，总共两层；
* 绿色：过度绘制两层，总共三层；
* 浅红色：过度绘制三层，总共四层；
* 深红色：过度绘制四层或着更多，总共五层或着更多。

####2. GPU 呈现分析模式

![GpuProfile](images/GpuProfile.png)

各种颜色代表的意义：

![GpuProfileResult](images/GpuProfileResult.png)

**参考：**[官方文档](https://developer.android.com/studio/profile/inspect-gpu-rendering#debug_overdraw) 