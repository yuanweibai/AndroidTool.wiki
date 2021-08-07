## View 绘制原理

###一、Activity 中 View 视图的关系

![](images/view_activity.png)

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


![](images/view绘制原理.jpg)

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

**一般分为6步：（如果有必要就会执行）**

- 第一步：绘制背景，drawBackground(canvas)
- 第二步：保存 canvas#layer，即离屏缓存，canvas.getSaveCount();
- 第三步：onDraw() 方法，真正绘制View的内容，此方法一般是在非 ViewGroup 的 View 中实现，如：TextView、ImageView，而ViewGroup 的子类中一般不实现，LinearLayout 只是画了分割线；
- 第四步：dispatchDraw()，绘制子View，一般是 ViewGroup 及其子类实现该方法，而非 ViewGroup 的子类一般不实现此方法。
- 第五步：绘制边缘效果及恢复缓存，restore layers
- 第六步：onDrawForeground(canvas)，绘制一些前景效果，滚动条等；

第二步和第五步都执行或者都不执行。

###`ViewRootImpl` 什么时候创建的？

`ViewRootImpl` 是在 `Activity#onResume()` 之后创建的。

以 `Activity` 为例，如下：

![](images/ViewRootImpl的创建.jpg)

如上图所示，在 `Activity#onResume()` 方法之后，调用 `WindowManager#addView()` 一直到 `WindowManagerGlobal#addView()` 方法中创建了 `ViewRootImpl` 对象，并调用其 `setView()` 方法，此方法就会走到 `doTraversal()` 方法，开始绘制 `View`。

`doTraversal()` 方法中会调用 `preformTraversals()` 方法。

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

MeasureSpec 封装了父布局对子元素的布局要求：模式和大小； MeasureSpec把一个由32位组成的 int 型分成两部分：前两位代表模式，后30位代表大小；`View#onMeasure(int widthMeasureSpec, int heightMeasureSpec)` 此方法中就是两个 MeasureSpec，分别代表宽和高。

**模式(model)：**

####1. MeasureSpec.UNSPECIFIED:

未指定的，`View` 可以得到自己想要的大小；

####2. MeasureSpec.EXACTLY:

精准的，固定int值 或者 match_parent  就是这种模式；

####3. MeasureSpec.AT_MOST:

至多，；wrap_content 就是这种模式。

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

**如何决定一个 `View` 的大小的？如下：**

```
/**
 * Does the hard part of measureChildren: figuring out the MeasureSpec to
 * pass to a particular child. This method figures out the right MeasureSp
 * for one dimension (height or width) of one child view.
 *
 * The goal is to combine information from our MeasureSpec with the
 * LayoutParams of the child to get the best possible results. For example
 * if the this view knows its size (because its MeasureSpec has a mode of
 * EXACTLY), and the child has indicated in its LayoutParams that it wants
 * to be the same size as the parent, the parent should ask the child to
 * layout given an exact size.
 *
 * @param spec 父布局的宽或者高的 measureSpec
 * @param padding The padding of this view for the current dimension and
 *        margins, if applicable
 * @param childDimension How big the child wants to be in the current
 *        dimension
 * @return a MeasureSpec integer for the child
 */
public static int getChildMeasureSpec(int spec, int padding, int childDimension) {
    int specMode = MeasureSpec.getMode(spec);
    int specSize = MeasureSpec.getSize(spec);
    int size = Math.max(0, specSize - padding);
    int resultSize = 0;
    int resultMode = 0;
    switch (specMode) {
    // Parent has imposed an exact size on us
    case MeasureSpec.EXACTLY:
        if (childDimension >= 0) {
            resultSize = childDimension;
            resultMode = MeasureSpec.EXACTLY;
        } else if (childDimension == LayoutParams.MATCH_PARENT) {
            // Child wants to be our size. So be it.
            resultSize = size;
            resultMode = MeasureSpec.EXACTLY;
        } else if (childDimension == LayoutParams.WRAP_CONTENT) {
            // Child wants to determine its own size. It can't be
            // bigger than us.
            resultSize = size;
            resultMode = MeasureSpec.AT_MOST;
        }
        break;
    // Parent has imposed a maximum size on us
    case MeasureSpec.AT_MOST:
        if (childDimension >= 0) {
            // Child wants a specific size... so be it
            resultSize = childDimension;
            resultMode = MeasureSpec.EXACTLY;
        } else if (childDimension == LayoutParams.MATCH_PARENT) {
            // Child wants to be our size, but our size is not fixed.
            // Constrain child to not be bigger than us.
            resultSize = size;
            resultMode = MeasureSpec.AT_MOST;
        } else if (childDimension == LayoutParams.WRAP_CONTENT) {
            // Child wants to determine its own size. It can't be
            // bigger than us.
            resultSize = size;
            resultMode = MeasureSpec.AT_MOST;
        }
        break;
    // Parent asked to see how big we want to be
    case MeasureSpec.UNSPECIFIED:
        if (childDimension >= 0) {
            // Child wants a specific size... let him have it
            resultSize = childDimension;
            resultMode = MeasureSpec.EXACTLY;
        } else if (childDimension == LayoutParams.MATCH_PARENT) {
            // Child wants to be our size... find out how big it should
            // be
            resultSize = View.sUseZeroUnspecifiedMeasureSpec ? 0 : size;
            resultMode = MeasureSpec.UNSPECIFIED;
        } else if (childDimension == LayoutParams.WRAP_CONTENT) {
            // Child wants to determine its own size.... find out how
            // big it should be
            resultSize = View.sUseZeroUnspecifiedMeasureSpec ? 0 : size;
            resultMode = MeasureSpec.UNSPECIFIED;
        }
        break;
    }
    //noinspection ResourceType
    return MeasureSpec.makeMeasureSpec(resultSize, resultMode);
}
```

这是 `ViewGroup` 中的一个静态方法，参数注释中都有解释。其中 `padding` 并不是设置的 `padding`，真正的值是父布局不能使用的尺寸，即 `padding` 和 `margin` 以及已经使用了尺寸之和：

```
// 这些都是父布局的 padding 和 margin 以及已经使用了尺寸之和，
padding = mPaddingLeft + mPaddingRight + lp.leftMargin + lp.rightMargin+ widthUsed;
```

`resultSize` 代表是子 `View` 的宽或者高的具体值，`resultMode` 代表的是子 `View` 的宽或高的模式。

具体请看代码，**代码已经写的很清楚了**。

上述方法中的局部变量 `size` 是父布局剩余可用的尺寸。

当被指定为 `MeasureSpec.UNSPECIFIED` 时，`resultSize` 是跟手机版本有关系的，即由 `View.sUseZeroUnspecifiedMeasureSpec` 决定的，`sUseZeroUnspecifiedMeasureSpec` 是一个静态变量，是在 `View` 的构造方法中赋值的，如下：

```
sUseZeroUnspecifiedMeasureSpec = targetSdkVersion < Build.VERSION_CODES.M;
```

**因此**当 `api` < 23 时，`resultSize` 等于 0；否则 `resultSize` 等于 `size`，即父布局剩余的尺寸。

**`MeasureSpec.UNSPECIFIED` 的应用：**

在日常定制 `View` 时，确实很少会专门针对这个模式去做特殊处理，大多数情况下，都会把它当成`MeasureSpec.AT_MOST` 一样看待，就比如最最常用的 `TextView`，它在测量时也是不会区分`UNSPECIFIED` 和 `AT_MOST` 的。

不过，虽说这个模式比较少直接接触到，但很多场景下，我们已经在不知不觉中用上了，比如 `RecyclerView` 的 `Item`，如果 `Item` 的宽/高是 `wrap_content` 且列表可滚动的话，那么Item的宽/高的测量模式就会是 `UNSPECIFIED` 。还有就是 `NestedScrollView` 和 `ScrollView`，因为它们都是扩展自 `FrameLayout`，所以它们的子 `View` 会测量两次，第一次测量时，子 `View` 的 `heightMeasureSpec` 的模式是写死为 `UNSPECIFIED` 的。

我们在自定义ViewGroup过程中，如果允许子 `View` 的尺寸比 `ViewGroup` 大的话，在测量子 `View` 时就可以把 `Mode` 指定为 `UNSPECIFIED`。

**一个 `View` 是怎么决定自己的大小的？**

根据父布局传入的宽和高的 `MeasureSpec` 在根据自己的 `onMeasure` 方法，共同决定的。

###六、自定义view

自定义view 的四个构造函数的区别：

- View(Context context): 用于在代码中 new View(Context) 来创建 View 对象；
- View(Context context, AttributeSet attrs): 当自定义View在 xml 布局文件中使用时，会调用这个构造方法；
- View(Context context, AttributeSet attrs,int defStyle): 这可以自定义一些默认属性，如 Button:

```
public Button(Context context, AttributeSet attrs) {
    this(context, attrs, com.android.internal.R.attr.buttonStyle);
}
```

- View(Context context,AttributeSet attrs,int defStyle,int defStyleRes): 也是可以自定义一些其他属性，等等；

在一个自定义 View 在 xml 布局文件中使用时，加载完该布局，会调用该自定义View 的 onFinishInflate() 方法；因此我们通过 findViewById 时，需要在 onFinishInflate() 方法中执行；在构造方法中是获取不到的，findViewById 就会得到一个空对象。

通过构造方法 new 一个自定义View，且在此构造方法中通过 LayoutInflater 加载一个布局时，在 LayoutInflater.from(context).inflate(...) 之后就可以通过 findViewById 获取 View 对象了；这种通过构造方法直接创建的View 是不会调用 onFinishInflate() 方法的。
                   
###七、xml 布局文件是如何加载的？

![](images/View添加到Activity的流程.jpg)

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

###九、异常情况下，View 状态的保存与恢复

```

/**
 * Hook allowing a view to generate a representation of its internal state
 * that can later be used to create a new instance with that same state.
 * This state should only contain information that is not persistent or can
 * not be reconstructed later. For example, you will never store your
 * current position on screen because that will be computed again when a
 * new instance of the view is placed in its view hierarchy.
 * <p>
 * Some examples of things you may store here: the current cursor position
 * in a text view (but usually not the text itself since that is stored in a
 * content provider or other persistent storage), the currently selected
 * item in a list view.
 *
 * @return Returns a Parcelable object containing the view's current dynamic
 *         state, or null if there is nothing interesting to save.
 * @see #onRestoreInstanceState(Parcelable)
 * @see #saveHierarchyState(SparseArray)
 * @see #dispatchSaveInstanceState(SparseArray)
 * @see #setSaveEnabled(boolean)
 */
@CallSuper
@Nullable protected Parcelable onSaveInstanceState() {
}


/**
 * Hook allowing a view to re-apply a representation of its internal state that had previousl
 * been generated by {@link #onSaveInstanceState}. This function will never be called with a
 * null state.
 *
 * @param state The frozen state that had previously been returned by
 *        {@link #onSaveInstanceState}.
 *
 * @see #onSaveInstanceState()
 * @see #restoreHierarchyState(android.util.SparseArray)
 * @see #dispatchRestoreInstanceState(android.util.SparseArray)
 */
@CallSuper
protected void onRestoreInstanceState(Parcelable state) {
}
```

`View` 提供了 `onSaveInstanceState()` 和 `onRestoreInstanceState()` 方法来保存和恢复数据，自定义 `View` 的时候可以重写这两个方法来保存与恢复 `View` 的状态。

`View` 的状态保存是从 `Activity#onSaveInstanceState()` 方法开始的，有兴趣的可以看看 `PhoneWindow#saveHierarchyState()` 方法的实现。