View绘制原理

DecorView 是 FrameLayout 的子类
一个 Activity 至少有三层：FrameLayout(DecorView) -> LinearLayout -> FrameLayout

ViewRootImpl#performTraversals()

ViewRootImpl 是在 Activity#onResume() 之后才创建的。即 Activity#onResume() 之后 View 才显示出来。

measure

MeasureSpec 是一个 View 的静态内部类，它描述宽和高，它可以构造出一个 32 位的int型，前两位代表模式 mode，后30位代表大小 size：

模式分为三种：

1. MeasureSpec.EXACTLY: 具体值或者 match_parent
2. MeasureSpec.AT_MOST: 最多，wrap_content
3. MeasureSpec.UNSPECIFIED: 未指定的


一个 View 的模式是跟父布局相关的，当父布局的模式是 EXACTLY，那该 View 就准守以上规则；当父布局是 AT_MOST 时，则当 View 是 match_parent时，模式就是 AT_MOST, 其他一样；当父布局是 UNSPECIFIED 时，则当 VIEW 是 match_parent 或者 wrap_content 时，该 View 都是 UNSPECIFIED，且 size 在 api 23及其以上是 剩余大小，以下就是0了。

一个 View 的大小是跟父布局的  MeasureSpec 与 自身属性及测量有关。

Layout

Draw

一般分为6步：（如果有必要就会执行）

第一步：绘制背景，drawBackground(canvas)
第二步：保存 canvas#layer，即离屏缓存，canvas.getSaveCount();
第三步：onDraw() 方法，真正绘制View的内容，此方法一般是在非 ViewGroup 的 View 中实现，如：TextView、ImageView，而ViewGroup 的子类中一般不实现，LinearLayout 只是画了分割线；
第四步：dispatchDraw()，绘制子View，一般是 ViewGroup 及其子类实现该方法，而非 ViewGroup 的子类一般不实现此方法。
第五步：绘制边缘效果及恢复缓存，restore layers
第六步：onDrawForeground(canvas)，绘制一些前景效果，滚动条等；

第二步和第五步都执行或者都不执行。

postInvalidate() 是利用 handler 把绘制的消息发送到 UI 线程，在调用 invalidate() 方法绘制 View.

View 四个构造函数的区别：


View.post() 和 handler.post() 的区别：

View.post() 会保证在 dispatchAttachToWindow() 方法之后执行，而 handler.post() 就立即添加到线程的队列中执行。


自定义 View 的重要技能

View 是在 onDraw() 方法中绘制，ViewGroup 是在 dispatchDraw() 方法中绘制子View，onDraw() 也会绘制一些东西，如 LinearLayout 的分割线

Canvas.drawXXX() ……

Paint.Style: STROKE —— 空心，画线，FILL —— 填充，FILL_AND_STROKE —— 即画线又填充

Paint.setShader(): 

Shader 着色器，是用于绘制颜色的，我们经常使用它的子类,如：LinearGradient，线性渐变；BitmapShader，图片着色器，即图片画在画布上。

Shader还可以通过 Shader#setLocalMatrix() 方法进行缩放、平移等操作。

ComposeShader: 混合着色器，可以把两个 Shader 按照某种规则混合起来使用。混合模式：PorterDuff.Mode。

使用 ComposeShader 时，必须关闭硬件加速，在 View 的构造方法中，设置 setLayerType(LAYER_TYPE_SOFTWARE, null) 才能看到 ComposeShader 的效果。

Paint#setXfermode()

Xfermode 指的是你要绘制的内容（SRC）与 Canvas 上目标位置的内容（DST）如何混合；一般使用其子类：PorterDuffXfermode，其内部也是要传一个 PorterDuff.Mode

要使用 Xfermode 就得关闭硬件加速，使用离屏缓存，即setLayerType(LAYER_TYPE_SOFTWARE，null) 或者 canvas.saveLayer() 等
 
Paint#setMaskFilter(): 可以在绘制内容上方添加效果，如模糊效果。

Paint#setShaderLayer(): 在绘制的内容下增加一层阴影

绘制 Path 时，如果感觉卡卡的，就可以关闭硬件加速：setLayerType(LAYER_TYPE_SOFTWARE，null) 

ViewGroup 及其子类为了提高效率，在没有设置背景的情况下，只会调用 dispatchDraw() 方法，可以在构造方法中调用：setWillNotDraw(false) 方法关闭此优化。

Matrix 位置变化，平移、缩放、旋转，preXXX()和postXXX() 的意义就是pre是先执行的，post 是后执行的

Canvas#drawText(String text,float x,float y,Paint paint) 方法中 y 代表的是基准线而不是顶部的坐标。


