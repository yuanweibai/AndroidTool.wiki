## View 绘制原理

###一、Activity 中 View 视图的关系

![](images/views/view_activity.png)

TitleActionBar是手机的通知栏，ContentView才是我们设置的布局View；

在 `PhoneWindow#setContentView()` 方法中会通过 `PhoneWindow#installDecor()-> generateDecor(-1)` 方法来初始化 `DecorView`；`DecorView` 是`FrameLayout` 的子类。

`ContentView` 是通过 `PhoneWindow#generateLayout()` 方法初始化的，在此方法中会根据不同的条件选取不同的布局文件，如 [R.layout.screen_simple](https://www.androidos.net.cn/android/9.0.0_r8/xref/frameworks/base/core/res/res/layout/screen_simple.xml):

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    android:orientation="vertical">
    <ViewStub android:id="@+id/action_mode_bar_stub"
              android:inflatedId="@+id/action_mode_bar"
              android:layout="@layout/action_mode_bar"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:theme="?attr/actionBarTheme" />
    <FrameLayout
         android:id="@android:id/content"
         android:layout_width="match_parent"
         android:layout_height="match_parent"
         android:foregroundInsidePadding="false"
         android:foregroundGravity="fill_horizontal|top"
         android:foreground="?android:attr/windowContentOverlay" />
</LinearLayout>
```

`ContentView` 就是 `id = @android:id/content` 的 `FrameLayout`。

所以最后一个 `Activity` 最简单的布局层级是：

```
-FrameLayout
----LinearLayout
-------View // 状态栏View
-------FrameLayout // id = @android:id/content
----------ViewGroup // 这歌才是自己定义布局的根View
```
     
**备注：**

1. Window是一个抽象类，PhoneWindow继承了抽象类Window。

###二、View的绘制分为三步： measure 、layout、draw


![](images/views/view绘制原理.jpg)

####2.1 measure

大体流程，请看上图；

measure的具体流程，要看对应的View中的onMeasure()方法是怎么写的，LinearLayout、RelativeLayout、TextView等View的onMeasure()方法的实现都是不一样的；但是它们最后都是要经过setMeasuredDimension() -> setMeasuredDimensionRaw() 方法给view的成员变量：mMeasuredWidth、mMeasuredHeight赋值，到此measure就结束了。

在ViewGroup中定义很多measureChildren()、measureChild()、measureChildWithMargins()等方法来测量子元素的宽高（这些方法都是在onMeasure()方法中调用），且这些方法最终还是调用了child.measure()方法，即view.measure()方法；

一个View的宽高有父布局的MeasureSpec以及自身的MeasureSpec、padding、margin等决定的;

measure(int,int) 方法是两个参数，分别是measureSpecWidth、measureSpecHeight;

measure之后，就可以利用getMeasuredWidth()、getMeasuredHeight()方法来获取View的宽高，但是获取的可能不准确，因为在layout()方法中是可以改变view的宽高；

####2.2 layout

layout的具体流程，还是要看具体的View是怎么处理onLayout()方法的，ViewGroup继承View，并重写了起layout()方法，并把layout()方法设置为final型的，就不能被ViewGroup的子类重写了，且重写了onLayout()方法，并把onLayout()设置为abstract方法，即抽象方法，其子类必须重写此方法；而View的layout()方法不是final类型的，View的onLayout()方法也不是abstract类型的；
              
在ViewGroup的子类中，其实现的onLayout()方法最后还是调用了child.layout()方法，child是一个View，从而又去调用child的onLayout()方法，依次类推，最后把所有的view都定位成功；

layout之后，就可以利用getWidth()、getHeight()方法来获取View的宽高了，此时的宽高是准确的；

####2.3 draw

View的draw(Canvas)方法中分为6步：

1. Draw the background 对View的背景进行绘制，drawBackground(canvas) -> background.draw(canvas) //background是一个Drawable对象

2. If necessary, save the canvas' layers to prepare for fading

3. Draw view's content 对View的内容进行绘制；onDraw(canvas) //此方法是空的，在其具体的子View中实现，如：LinearLayout、TextView

4. Draw children 对当前View的所有子View进行绘制，如果没有则跳过；dispatchDraw(canvas) //此方法在View中也是空实现，主要是在其子类ViewGroup中实现,用于绘制其子View，此方法最后还是调用了child.draw()方法，即View.draw()方法；

5. If necessary, draw the fading edges and restore layers 

6. Draw decorations (scrollbars for instance) 对View的滚动条进行绘制；onDrawForeground(canvas) -> onDrawScrollBars(canvas)

**备注：**

Q：为什么View的绘制从ViewRootImpl的performTraversals()方法开始的？？？

A：请看如下流程图：

![](images/views/View绘制原理前传.png)

如上图所示，我们在Activity中调用setContentView()方法后，就会一路走到ViewRootImpl的performTraversals()方法，从而开始View的绘制。

###三、View的invalidate()方法与postInvalidate()方法     

####1. invalidate()

invalidate()方法只能在UI线程中使用，其他线程请使用postInvalidate()方法；

invalidate()方法只对可见的view才有效，且回调view的onDraw()方法；

invalidate()流程：此流程跟上述的setContentView() -> performTraversals()的流程的一部分；
>invalidate() -> invalidateInternal() -> ViewGroup.invalidateChild() -> ViewGroup.invalidateChildInParent() -> ViewRootImpl.scheduleTraversals()


这时候又开始走view绘制的逻辑，意思就是invalidate()方法会一直向父布局调用，直到ViewRootImpl，然后重新开始走view的绘制逻辑；
                  
invalidate() 系列方法会请求重绘view树，在过程中遇到其他view，如果view的大小没有发生变化，就不会重新绘制，只绘制调用了invalidate()方法的view;
 
invalidate()的作用：
>invalidate()方法会触发ViewRootImpl中的performDraw()方法，即invalidate()方法调用后，不会走measure、layout，只会走draw，且只对调用了invalidate()方法的view进行draw;

####2、postInvalidate()

postInvalidate()方法可以用在子线程中，这是因为postInvalidate()方法是利用handler机制的，把消息发送到UI线程的消息队列中，最后调用的还是invalidate()方法；

###四、View的requestLayout()方法

View的requestLayout()方法调用流程：

>view.requestLayout() -> mParent.requestLayout() -> ViewRootImpl.scheduleTraversals() -> ViewRootImpl.performTraversals()

最终都会走到 ViewRootImpl.performTraversals() 方法。

mParent是一个ViewParent的实例对象，即ViewRootImpl的实例对象，因为ViewRootImpl实现了ViewParent接口。

**requestLayout()方法的作用：**

requestLayout()会触发ViewRootImpl中的performMeasure()、performLayout() 两个方法，即重新measure、layout，但是不会draw；当然在其过程中，如果需要draw的时候，就去调用invalidate()方法，重新绘制。

**requestLayout() 与 invalidate()方法的区别：**

requestLayout() 只会触发measure、layout，而invalidate()方法只会触发draw。

**如果一个View需要重新测量、定位、绘制，就先调用requestLayout()然后调用invalidate()。**

###五、MeasureSpec

MeasureSpec 是 View 的一个静态内部类。

MeasureSpec 封装了父布局对子元素的布局要求：模式和大小； MeasureSpec是一个int型，由32位组成，前两位代表模式，后30位代表大小；`View#onMeasure(int widthMeasureSpec, int heightMeasureSpec)` 此方法中就是两个 MeasureSpec，分别代表宽和高。

**模式(model)：**

####1. MeasureSpec.UNSPECIFIED:

未指定的，即父布局没有给子元素任何布局要求，子元素可以得到自己想要的大小；

####2. MeasureSpec.EXACTLY:

精准的，即父布局指定了子元素的确切大小，子元素将被限定在父布局指定的边界内而忽略它本身大小；固定int值 或者 match_parent  就是这种模式；

####3. MeasureSpec.AT_MOST:

至多，即子元素有个最大值，如果子元素小于此最大值，则按照子元素的大小来显示，否则就按最大值来显示而忽略子元素本身的大小；wrap_content 就是这种模式。

**大小(size)：**

int 值；具体的数值。

**如何获取MeasureSpec的模式与大小?**

```
int measureSpecWidth = ……;
int mode = MeasureSpec.getMode(measureSpecWidth);
int size = MeasureSpec.getSize(measureSpecWidth);
```

**如何定义一个MeasureSpec?**

```
int measureSpecWidth = MeasureSpec.makeMeasureSpec(size,mode); // size 是大小，mode 是模式；
```

###六、自定义view

自定义view 的四个构造函数的区别：

1、View(Context context) 用于在代码中创建一个view; 

2、View(Context context, @Nullable AttributeSet attrs)：

当inflate 一个xml文件时，通过此构造函数来初始化一个view；

3、View(Context context, @Nullable AttributeSet attrs, int defStyleAttr): 
                   
###七、xml 布局文件是如何加载的？

![](images/views/View添加到Activity的流程.jpg)

所有的布局文件都是通过 `LayoutInflater` 加载的，并把子 `View` 添加到外层 `ViewGroup` 中。


###八、View#post(Runnable) 与 Handler#post(Runnable)

**View#post(Runnable)**

```
public boolean post(Runnable action) {
    final AttachInfo attachInfo = mAttachInfo;
    if (attachInfo != null) {
        return attachInfo.mHandler.post(action);
    }
    // Postpone the runnable until we know on which thread it needs to run.
    // Assume that the runnable will be successfully placed after attach.
    getRunQueue().post(action);
    return true;
}
```

由上述代码可知，当 `attachInfo` 不等于空的时候，会通过 `attachInfo.mHandler` 发送到消息队列，`mHandler` 是一个 `Handler` 对象，也是发送到主线程的**消息队列**。

当 `attachInfo` 等于空的时候，会保存在一个 `HandlerActionQueue` 的对象中，当调用 `View#dispatchAttachedToWindow()` 方法时，会调用 `HandlerActionQueue#executeActions(Handler)` 来把保存下来的 `Runnable` 通过 `Handler` 发送到主线程的消息队列中。`View#dispatchAttachedToWindow()` 方法中给 `mAttachInfo` 赋了值，此后，`View#post(Runnable)` 都会把 `Runnable` 通过 `mAttachInfo#mHandler` 发送到主线程的消息队列中。

`View#dispatchAttachedToWindow()` 方法是在 `ViewRootImpl#performTraversals()` 方法中调用的；`ViewRootImpl#performTraversals()` 方法中处理了 `View` 的绘制，这也是一个消息，所以 `HandlerActionQueue` 中的 `Runnable` 是在此消息之后执行的。


**Handler#post(Runnable)**

`Handler#post(Runnable)` 是把 `Runnable` 发送到 `Handler` 指向的消息队列中。