##Fragment

###一、Fragment 的生命周期

![](images/Fragment_lifecycle.jpg)

####1.1 如果是在 `Activity#onCreate()` 方法中添加 `Fragment`，则生命周期如下：

**创建过程：**`A#onCreate()` -> `F#onAttach()` -> `F#onCreate()` -> `F#onCreateView()` -> `F#onActivityCreate()` -> `F#onStart()` -> `A#onStart()` -> `A#onResume()` -> `F#onResume()`

**销毁过程：**`F#onPause()` -> `A#onPause()` -> `F#onStop()` -> `A#onStop()` -> `F#onDestroyView()` -> `F#onDestroy()` -> `F#onDetach()` -> `A#onDestroy()`

####1.2 如果跳转到另一个Activity页

**跳转到 `A2`:** `F#onPause()` -> `A#onPause()` -> `A2#onCreate()` -> `A2#onStart()` -> `A2#onResume()` -> `F#onStop()` -> `A#onStop()`

**返回到 `A`:** `A2#onPause()` -> `A#onRestart()` -> `F#onStart()` -> `A#onStart()` -> `A#onResume()` -> `F#onResume()` -> `A2#onStop()` -> `A2#onDestroy()`

###二、知识点

####2.1 `FragmentTransaction#addToBackStack()` 的作用

`addToBackStack()` 方法使得此 `Fragment` 添加到回退栈中，点击 `back` 键会先销毁 `Fragment`，再次点击 `back` 键才会销毁 `Activity`。



###三、DialogFragment

展示一个 `DialogFragment` 时，不应该使用 `FragmentTransaction#addToBackStack()` 方法，此方法会造成内存泄漏。
 
##其他问题

[FragmentTransaction详解](https://www.jianshu.com/p/5761ee2d3ea1)