##SurfaceView

### SurfaceView 的一些相关问题

####1. SurfaceView 会不会执行 `onDraw()` 方法

**答案：** 不会；

**原因：**

```
public SurfaceView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
    super(context, attrs, defStyleAttr, defStyleRes);
    mRenderNode.requestPositionUpdates(this);
    
    //导致不会走 onDraw() 方法
    setWillNotDraw(true);
}
```

####2. `setZOrderOnTop(true)` 方法的作用

会导致 `SurfaceView` 中绘制的东西都在其他 `View` 之上，且背景透明。

如果是不设置，或者 `setZOrderOnTop(false)` 就会导致 `SurfaceView` 绘制一层黑色的背景，如下：

```
/**
 * mSubLayer 默认是 APPLICATION_MEDIA_SUBLAYER == -2
 */
public void setZOrderOnTop(boolean onTop) {
     if (onTop) {
        // APPLICATION_PANEL_SUBLAYER == 1
        mSubLayer = APPLICATION_PANEL_SUBLAYER;
     } else {
        // APPLICATION_MEDIA_SUBLAYER == -2
        mSubLayer = APPLICATION_MEDIA_SUBLAYER;
     }
}

private boolean isAboveParent() {
    return mSubLayer >= 0;
}

@Override
public void draw(Canvas canvas) {
    if (mDrawFinished && !isAboveParent()) {
        // draw() is not called when SKIP_DRAW is set
        if ((mPrivateFlags & PFLAG_SKIP_DRAW) == 0) {
            // punch a whole in the view-hierarchy below us
            canvas.drawColor(0, PorterDuff.Mode.CLEAR);
        }
    }
    super.draw(canvas);
}
@Override
protected void dispatchDraw(Canvas canvas) {
    if (mDrawFinished && !isAboveParent()) {
        // draw() is not called when SKIP_DRAW is set
        if ((mPrivateFlags & PFLAG_SKIP_DRAW) == PFLAG_SKIP_DRAW) {
            // punch a whole in the view-hierarchy below us
            canvas.drawColor(0, PorterDuff.Mode.CLEAR);
        }
    }
    super.dispatchDraw(canvas);
}
```

##问题

####1. SurfaceView 上面添加一个 View 的子类，如：ConstaintLayout，代码如下：

```
public class TestView extends ConstraintLayout {

    public TestView(Context context) {
        this(context, null);
    }

    public TestView(Context context, @Nullable AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public TestView(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        setLayerType(LAYER_TYPE_HARDWARE, null);
    }

    @Override
    public void dispatchDraw(Canvas canvas) {
        canvas.drawColor(getResources().getColor(R.color.pig_guide_bg_color));
        super.dispatchDraw(canvas);
    }
}
```

可结果，顶部会有一个小间隙，如图：

![](images/surface_view_q_1.png)

**只要让 `TestView` 继承 `View` 就不会有问题，这是为什么呢？**

###二、Canvas 绘制图片，清除锯齿的方法：

？？？？


###三、如果不设置 setZOrderOnTop(true)，SurfaceView 就会有一个黑色的背景，这是为什么？

SurfaceView 自己画的