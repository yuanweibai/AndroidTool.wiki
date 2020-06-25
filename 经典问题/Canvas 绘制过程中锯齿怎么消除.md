##Canvas 绘制过程中锯齿的解决思路

锯齿主要是与 `Canvas` 和 `Paint` 有关系，因此，下述代码只展示与 `Canvas` 和 `Paint` 相关的代码。

###一、直接继承 `View` 类，重写 `onDraw()`
####1.  绘制图片

```
public class DrawView extends View {
    private Bitmap bitmap;
    private Paint bitmapPaint;
    private RectF rectF;

    public void init() {
        bitmapPaint = new Paint();
//        bitmapPaint.setFilterBitmap(true);
//        bitmapPaint.setAntiAlias(true);

    }

    @Override
    protected void onDraw(Canvas canvas) {
        canvas.drawBitmap(bitmap, null, rectF, bitmapPaint);
    }
}
```

结果很完美，图片上没有锯齿，如下：

![](images/have_no_anti_alias.png)

上述代码中都没有调用 `Paint#setAntiAlias(true)` 和 `Paint#setFilterbitmap(true)` 这两个方法，这两个方法就是用于消除锯齿的。**所以绘制图片的时候，调不调用这两个方法无所谓，都没有锯齿。**

####2. 绘制 `Path`

```
public class DrawView extends View {
    private Paint paint;

    public void init() {
        paint = new Paint();
//        paint.setAntiAlias(true);
        paint.setColor(Color.BLACK);
        paint.setStyle(Paint.Style.STROKE);
        paint.setStrokeWidth(40);
 
    }

 
    @Override
    protected void onDraw(Canvas canvas) {
        Path path = new Path();
        path.moveTo(300,600);
        path.lineTo(300,1000);

        RectF oval = new RectF(500, 200, 800, 800);
        path.addArc(oval, 0, 180);

        path.arcTo(oval, 0, 90);
        RectF oval2 = new RectF(500, 800, 900, 1200);
        path.arcTo(oval2, 90, 180);

        canvas.drawPath(path,paint);
    }
}
```

**结果：**

![](images/path_have_anti_alias.png)

1. 可以看到，单独的那根直线是没有锯齿的，即利用 `Path#lineTo()` 方法绘制出来的直线没有锯齿；
2. 带曲线的 `Path` 锯齿很明显。

上述例子是没有调用 `Paint#setAntiAlias(true)` 的。

**当调用 `paint.setAntiAlias(true)` 的结果：**

![](images/path_have_no_anti_alias.png)

1. 单独的直线是没有问题的，仍然没有锯齿；
2. 带曲线的 `Path` 锯齿是有点儿，但是很弱，几乎看不到。

因此 `Paint#setAntiAlias(true)` 对 `Path` 是管用的，可以防止锯齿。

`Paint#setFilterBitmap(true)` 是针对图片的，对 `Path` 不管用。

###二、继承 `SurfaceView` 类，利用 `Canvas` 来绘制

####2.1 绘制图片

```
public class DrawImageView extends SurfaceView implements SurfaceHolder.Callback2 {
    private Bitmap bitmap;
    private Paint bitmapPaint;
    private RectF rectF;

    private SurfaceHolder holder;
    
    private Paint clearPaint;

    public void init() {
        bitmapPaint = new Paint();
//        bitmapPaint.setFilterBitmap(true);
//        bitmapPaint.setAntiAlias(true);
        bitmapPaint.setStyle(Paint.Style.FILL);


        Context context = ToolApplication.getContext();
        Resources resources = context.getResources();
        bitmap = BitmapFactory.decodeResource(resources, R.drawable.pig_sty_icon);

        rectF = new RectF();
        rectF.left = ScreenUtils.dp2px(60);
        rectF.top = ScreenUtils.dp2px(200);
        rectF.right = rectF.left + bitmap.getWidth();
        rectF.bottom = rectF.top + bitmap.getHeight();
        
        clearPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
        clearPaint.setXfermode(new PorterDuffXfermode(PorterDuff.Mode.CLEAR));
    }

    public DrawImageView(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);

        holder = getHolder();
        holder.addCallback(this);
        holder.setFormat(PixelFormat.TRANSPARENT);

        setZOrderOnTop(true);

        init();
    }

    private Runnable runnable = new Runnable() {
        @Override
        public void run() {
            Canvas canvas = holder.lockCanvas();
            
            // 此行代码可以解决图片锯齿的问题
            // canvas.drawPaint(clearPaint);
            drawBitmap(canvas);
            holder.unlockCanvasAndPost(canvas);
            
            //导致锯齿的主要原因
            Worker.postWorker(this);
        }
    };

    @Override
    public void surfaceCreated(SurfaceHolder hg) {
        Worker.postWorker(runnable);

    }

    protected void drawBitmap(Canvas canvas) {
        canvas.drawBitmap(bitmap, null, rectF, bitmapPaint);
    }
}
```

上述代码的结果：

![](images/have_anti_alias.png)

**很明显，有锯齿。**

上述代码是在 `surfaceCreated()` 回调中绘制图片，并抛到一个字线程中去绘制，且绘制完之后，立马又抛到子线程又再次绘制，如此一直循环，即此 `SurfaceView` 在一遍一遍的绘制同一个 `Bitmap`。

**经实验所得：**`SurfaceView` 不管是在主线程中还是子线程中绘制图片，如果是一直循环绘制同一个不变的 `Bitmap`，就会导致此 `Bitmap` 有锯齿。

**解决方案：**

我们保证不变的 `Bitmap` 只绘制一次，即在 `runnable` 中去掉 `Worker.postWorker(this)`，结果如下：

![](images/have_no_anti_alias.png)


####但是在某些场景下，一个不变的 `Bitmap` 就得一直循环的绘制，此时该如何解决？

从上面的解决方案中得出一个结论，只要 `Canvas` 上有一个 `Bitmap` 就不会有锯齿，所以在画 `Bitmap` 之前，把上次画的 `Bitmap` 清除掉就可以了。

**解决方案：**上述代码中定义了一个 `clearPaint`，只要在绘制之前执行 `canvas.drawPaint(clearPaint)` 就可以了，就不会有锯齿。

**备注：**

```
bitmapPaint.setFilterBitmap(true);
bitmapPaint.setAntiAlias(true);
```
此二者并不能解决绘制图片有锯齿的问题。


####2.2 绘制 `Path`

```
public class DrawImageView extends SurfaceView implements SurfaceHolder.Callback2 {
    private Paint paint;
    private RectF rectF;

    private SurfaceHolder holder;

    public void init() {
        paint = new Paint();
//        paint.setAntiAlias(true);
        paint.setColor(Color.BLACK);
        paint.setStyle(Paint.Style.STROKE);
        paint.setStrokeWidth(40);

    }

    public DrawImageView(Context context, @Nullable AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);

        holder = getHolder();
        holder.addCallback(this);
        holder.setFormat(PixelFormat.TRANSPARENT);

        setZOrderOnTop(true);

        init();
    }

    @Override
    public void surfaceCreated(SurfaceHolder holder) {
        Canvas canvas = holder.lockCanvas();
        drawSomthing(canvas);
        holder.unlockCanvasAndPost(canvas);
    }

    protected void drawSomthing(Canvas canvas) {
        Path path = new Path();
        path.moveTo(300, 600);
        path.lineTo(300, 1000);

        RectF oval = new RectF(500, 200, 800, 800);
        path.addArc(oval, 0, 180);

        path.arcTo(oval, 0, 90);
        RectF oval2 = new RectF(500, 800, 900, 1200);
        path.arcTo(oval2, 90, 180);

        canvas.drawPath(path, bitmapPaint);
    }
}
```

这跟直接继承 `View` 是一样的道理，`Paint#setAntiAlias(true)` 可以消除锯齿。