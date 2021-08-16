#自定义View重要技术

[HenCoder View绘制](https://hencoder.com/tag/hui-zhi/)

**绘制时机：**

1. `View` 是在 `onDraw()` 方法中绘制；
2. `ViewGroup` 是在 `dispatchDraw()` 方法中绘制子 `View` 的。


**自定义绘制知识的四个级别：**

1. `Canvas#drawXXX()` 与 `Paint` 的简单使用；
2. `Paint` 的完全攻略：拐角形状、双线性过滤、特效；
3. `Canvas` 对绘制的辅助：范围裁剪、几何变换；
4. 使用不同的绘制方法来控制绘制顺序。

## Canvas、Paint、Path 等相关方法解释


**Canvas:**

####1. Canvas.drawPoint(float x, float y, Paint paint) 画点

```
paint.setStrokeWidth(20);
paint.setStrokeCap(Paint.Cap.ROUND);
canvas.drawPoint(50, 50, paint);
```

####2. Canvas.drawArc(RectF oval, float startAngle, float sweepAngle, boolean useCenter,Paint paint)、Path.arcTo()、Path.addArc()

这是画圆弧或者扇形，其原理就是在其定义的矩形中，画一个最大的椭圆，然后在此椭圆上取一段作为圆弧或者扇形。

`startLAngle` 是代表起始角度，在一个椭圆中，**`3点钟方向`代表的是 0度**、`6点钟`是90度、`9点钟` 是180度，`12点钟` 是270度。

`sweepAngle` 是划过的角度，不是终点。如 `startAngle` 等于90，`sweepAngle` 等于30，则代表的是从90度到120度的圆弧。

####3. Canvas.drawBitmap(Bitmap bitmap,Rect src,RectF dst,Paint paint)

绘制图片，参数解释：

1. `bitmap`: 要绘制的图片
2. `src`: 是一个 `Rect` 对象，代表图片中需要绘制的区域，这样我们就可以挑选图片中的一部分绘制，以该图片的左上角为原点。
3. `dst`: 是一个 `RectF` 对象，代表此图片在画布上的绘制区域，以当前画布（`View`）的左上角为原点；且会根据 `dst` 的区域大小，自动缩放图片，相当于 `FitXY`；
4. `paint`: 画笔

**Paint:**

####1. Paint.setStyle(Paint.Style style)

`Paint.Style` 有三个值：

1. `STROKE`: 画线模式，空心、不填充；
2. `FILL`: 填充模式；
3. `FILL_AND_STROKE`: 即画线又填充；如果画一个圆，则其半径等于 **`radius+strokeWidth`**，`strokeWidth` 是线的宽度。

####2. Paint.setStrokeWidth(float width)

设置线的宽度。默认是 0，单位是像素。

如果不设置，即默认，会画出宽度为 1像素的线条，且固定为 1像素，就算通过几何变换放大，也是1像素。

####3. Paint.setTextSize(float textSize)

是设置文字大小的，用于 `Canvas.drawText()` 的时候。

####4. Paint.setShader(Shader shader)

`Shader` 是着色器，也是用于绘制颜色的。

我们并不直接使用 `Shader`，而是使用它的子类：

- `LinearGradient`: 线性渐变，点到点；
- `RadialGradient`: 辐射渐变，以某个点为圆心，`radius`为半径进行辐射；
- `SweepGradient`: 扫描渐变；
- `BitmapShader`: 图片着色器，即把图片画在画布上；
- `ComposeShader`: 混合着色器，即把两个 `Shader` 混合起来使用

**`BitmapShader`：**

可以制作圆形 `Bitmap`，带圆角的 `Bitmap`，以及各种形状的都可以。

```
val bitmap = BitmapFactory.decodeResource(resources, R.drawable.guide_profile_icon)
val bitmapShader = BitmapShader(bitmap, Shader.TileMode.CLAMP, Shader.TileMode.CLAMP)
val scaleX = 400f / bitmap.width
val scaleY = 400f / bitmap.height
val scale = if (scaleX > scaleY) {
    scaleX
} else {
    scaleY
}
//并不是从该 View 的左上角开始画的
val dx: Float = (400 - bitmap.width * scale) / 2f
val dy: Float = (400 - bitmap.height * scale) / 2f + 800f
val matrix = Matrix()
matrix.setScale(scale, scale)
matrix.postTranslate(dx, dy)
bitmapShader.setLocalMatrix(matrix)

bitmapPaint.shader = bitmapShader

override fun onDraw(canvas: Canvas?) {
   ......
   canvas?.drawCircle(200f, 900f, 200f, bitmapPaint)
}

```

1. `BitmapShader` 默认是从该 `View` 的左上角开始绘制，因此如果我们绘制的内容并不是从该 `View` 的左上角开始，那我们可以通过 `BitmapShader#setLocalMatrix()` 进行平移和缩放；
2. 一般是需要缩放图片的，否则就按照特定模式填充剩余空间。

**`ComposeShader`：**

混合着色器，两个 `Shader` 一起使用。

```
// 硬件加速不支持两个相同的 shader，因此必须关掉硬件加速，才能看到 ComposeShader 的效果
composeShader = ComposeShader(bitmapShader, otherBitmapShader, PorterDuff.Mode.SRC_OVER)
setLayerType(LAYER_TYPE_SOFTWARE, null)
bitmapPaint.shader = composeShader
```

1. 硬件加速是不支持两个相同的 `shader` 混合的，因此这种情况，必须关闭硬件加速 `setLayerType(LAYER_TYPE_SOFTWARE, null)`，才能看到 `ComposeShader` 的效果。
2. 混合模式是 `PorterDuff.Mode`，第一个 `Shader` 是 `SRC`，第二个 `Shader` 是 `DST`，模式共有 17 个，具体参考[官方文档](https://developer.android.com/reference/android/graphics/PorterDuff.Mode.html)。

####5. Paint.setColorFilter(ColorFilter colorFilter)

颜色过滤，并不直接使用 `ColorFilter`，而是使用它的三个子类：

1. `LightingColorFilter`: 模拟简单的光照效果；
2. `PorterDuffColorFilter`:
3. `ColorMatrixColorFilter`:

####6. Paint.setXfermode(Xfermode xfermode)

`Xfermode` 其实就是 `Transfer Mode`。

`Xfermode` 指的就是你要绘制的内容（`SRC`）和 `Canvas` 目标位置的内容（`DST`）该如何混合。

简单来说，`SRC` 内容是**后绘制的内容**，`DST` 内容是**先绘制的内容**，即先绘制 `DST`，后绘制 `SRC`。

**要注意的点：**

1. 必须使用**离屏缓存**，否则就会出现空白或者黑色等奇怪现象；
2. 要控制好 `SRC` 图片的透明区域，`SRC` 图片覆盖不到的地方，就不会混合，即显示 `DST` 的内容。如下：

![](images/xfermode-transparent.jpeg)

**离屏缓存：**

- `View#setLayerType()`

   `setLayerType()` 是把整个 `View` 都绘制到离屏缓存中，即把整个 `Canvas` 上的内容当作 `DST`。`setLayerType(LAYER_TYPE_SOFTWARE, null)` 是使用 `Bitmap` 缓存；`setLayerType(LAYER_TYPE_HARDWARE, null)` 是使用 `GPU` 缓存。

- `Canvas#saveLayer()`

   `saveLayer()` 是做短时的离屏缓存，可以通过 `restore()` 或者 `restoreToCount()` 来恢复。`saveLayer()` 并不是把整个画布上的内容缓存起来，它是把调用此方法之后绘制的内容缓存起来。**因此我们使用 `xfermode` 混合内容时，就可以挑取我们想要混合的内容。**
   
**具体使用：**

```
......

val saved = canvas?.saveLayer(null, null, Canvas.ALL_SAVE_FLAG)
canvas?.drawBitmap(bitmap, rect, xfermodeRectF, xfermodePaint)
xfermodePaint.xfermode = xfermode
canvas?.drawBitmap(otherBitmap, null, xfermodeRectF, xfermodePaint)
xfermodePaint.xfermode = null
canvas?.restoreToCount(saved!!)

......

```

####7. Paint.setStrokeCap(Paint.Cap cap)

设置线条端点的形状，`Paint.Cap` 有三个值：

1. `BUTT`: 平头，默认值；
2. `ROUND`: 圆头；
3. `SQUARE`: 方头。

####8. Paint.setStrokeJoin(Paint.Join join)

设置拐角的形状，`Paint.Join` 有三个值：

1. `MITER`: 尖角
2. `ROUND`: 圆角
3. `BEVEL`: 平角

![](images/stroke_join.jpeg)

####9. Paint.setStrokeMiter(float miter)

这是对 `setStrokeJoin()` 的补充，当设置 `setStrokeJoin(Paint.Join.MITER)` 时，控制尖角的长度，以防万一过长。

####10. Paint.setDither(boolean dither)

设置抖动。主要用于在**低色彩深度**的情况下，使得图片看起来更顺畅。

但是如今的图片的色彩深度都是**32位的 `ARGB_8888`**，效果已经足够好了，因此此方法如今作用不大，除非你自建低色彩深度（`ARGB_4444`、`RGB_565`）的 `Bitmap`。

####11. Paint.setFilterBitmap(boolean filter)

设置是否使用**双线性过滤**来绘制 `Bitmap`。

图像在放大绘制的时候，默认使用的是最近邻插值过滤，这种算法简单，但会出现马赛克现象；而如果开启了双线性过滤，就可以让结果图像显得更加平滑。

![](images/filter_bitmap.jpeg)

####12. Paint.setPathEffect(PathEffect effect)

使用 `PathEffect` 来给图形的轮廓设置效果。对 `Canvas` 所有的图形绘制有效，也就是 `drawLine()`、 `drawCircle()`、 `drawPath()` 这些方法。

`PathEffect` 也有很多子类来实现具体的效果。

####13. Paint.setShadowLayer(float radius, float dx, float dy, @ColorInt int shadowColor)

在绘制的内容下加一层阴影。

![](images/shadow_layer.jpeg)

效果就是上面这样。方法的参数里， `radius` 是阴影的模糊范围； `dx dy` 是阴影的偏移量； `shadowColor` 是阴影的颜色。

如果要清除阴影层，使用 `clearShadowLayer()`。

**注意：**

在硬件加速开启的情况下， `setShadowLayer()` 只支持文字的绘制，文字之外的绘制必须关闭硬件加速才能正常绘制阴影。

如果 `shadowColor` 是半透明的，阴影的透明度就使用 `shadowColor` 自己的透明度；而如果 `shadowColor` 是不透明的，阴影的透明度就使用 `paint` 的透明度。

####14. Paint.setMaskFilter(MaskFilter maskFilter)

`setMaskFilter()` 是添加在绘制层上方的附加效果，`setColorFilter()` 是对每个像素进行过滤。

`MaskFilter` 有两个子类：

1. `BlurMaskFilter`: 模糊效果；
2. `EmbossMaskFilter`: 浮雕效果。


**`BlurMaskFilter`:**

它的构造方法 `BlurMaskFilter(float radius, BlurMaskFilter.Blur style)` 中， `radius` 参数是模糊的范围， `style` 是模糊的类型。一共有四种：

- `NORMAL`: 内外都模糊绘制
- `SOLID`: 内部正常绘制，外部模糊
- `INNER`: 内部模糊，外部不绘制
- `OUTER`: 内部不绘制，外部模糊（什么鬼？）

```
paint.setMaskFilter(new BlurMaskFilter(50, BlurMaskFilter.Blur.NORMAL));
...
canvas.drawBitmap(bitmap, 100, 100, paint);
```

![](images/mask_filter.jpeg)

**EmbossMaskFilter:**

它的构造方法 `EmbossMaskFilter(float[] direction, float ambient, float specular, float blurRadius)` 的参数里， `direction` 是一个 3 个元素的数组，指定了光源的方向； `ambient` 是环境光的强度，数值范围是 0 到 1； `specular` 是炫光的系数； `blurRadius` 是应用光线的范围。

```
paint.setMaskFilter(new EmbossMaskFilter(new float[]{0, 1, 1}, 0.2f, 8, 10));
...
canvas.drawBitmap(bitmap, 100, 100, paint);
```
![](images/emboss_mask_filter.jpeg)

####15. Paint#getFillPath(Path src,Path dst)

`src` 是原 `Path` ，而 `dst` 就是实际 `Path` 的保存位置。

实际 `Path` 就是加上线条宽度、`PathEffect` 之后的 `Path`。

####16. Paint#getTextPath(String text, int start, int end, float x, float y, Path path) 

获取文字的 `Path`。

文字的绘制，虽然是使用 `Canvas.drawText()` 方法，但其实在下层，文字信息全是被转化成图形，对图形进行绘制的。


**Path:**

`Path` 可以绘制任何自己想要的图形，利用 `Canvas.drawPath()` 就可绘制。

####1. Path.close()

代表封闭当前图形，即连接起点和终点。

####2. Path.setFillType(Path.FillType type)

此 `FillType` 是用来设置图形相交时的填充算法。

**在设置 `FillType` 之前，记得要调用 `Path.reset()` 方法，否则就出现奇怪的现象。**

![](images/PathCircle.jpeg)

有四个值：

1. `EVEN_ODD`：奇偶原则，即从平面中任意一点向任意方向画一条射线，这条射线与图形相交的次数，如果是奇数，则是图形内部，需要填充；否则就不填充。（与线的方向没有关系）
2. `WINDING`：非零环绕数原则，默认值。它要图形中的所有线条都有绘制方向。具体解释请看参考。
3. `INVERSE_EVEN_ODD`：是 `EVEN_ODD` 的反色版本。
4. `INVERSE_WINDING`：是 `WINDING` 的反色版本。

## Canvas、Paint 和 Path 的简单使用

**`Canvas` 的一些常用方法：**

- Canvas#drawCircle()：画圆
- Canvas#drawBitmap()：画图片
- Canvas#drawRect()：画矩形
- Canvas#drawRountRect(): 画圆角矩形
- Canvas#drawArc(): 画扇形或者弧形
- Canvas#drawPath(): 根据 Path 绘制
- Canvas#drawColor()/Canvas#drawARGB(): 画一层颜色
- Canvas#drawPoint(): 画点
- Canvas#drawOval(): 画椭圆
- Canvas#drawLine(): 画线
- Canvas#drawText(): 画文字
- Canvas#drawXXX(): 画.....

**`Paint` 的一些常用方法：**

- Paint#setAntiAlias(): 设置抗锯齿
- Paint#setStyle(): 设置绘制模式
- Paint#setColor(): 设置颜色
- Paint#setStrokeWidth(): 设置线条宽度
- Paint#setTextSize(): 设置字体大小


**`Path` 的一些常用方法：**

- Path#addCircle(): 添加一个圆
- Path#addOval(): 添加一个椭圆
- Path#addArc(): 添加一个扇形或者弧形
- Path#addRect(): 添加一个矩形
- Path#addRoundRect(): 添加一个圆角矩形
- Path#addPath(): 添加另一个 Path
- Path#lineTo()/rLineTo(): 画直线，rLineTo() 是相对坐标
- Path#quadTo()/cubicTo(): 画贝塞尔曲线
- Path#moveTo(): 移动到目标位置
- Path#close(): 封闭当前 Path，相当于 lineTo()
- Path#reset(): 重置 Path
- Path#setFillType(): 设置填充模式


##设置颜色

`Canvas` 绘制的内容，有三层对颜色的处理：

1. 基本颜色设置；
2. 颜色过来：ColorFilter
3. 颜色混合：Xfermode

####一、基本颜色设置

**`Canvas` 绘制颜色的方法：**

1. Canvas#drawColor()
2. Canvas#drawARGB()
3. Canvas#drawBitmap(): 绘制图片其实也是在画布上绘制各种颜色

**`Paint` 设置颜色的方法：**

1. Paint#setColor()
2. Paint#setARGB()
3. Paint#setShader(): LinearGradient(线性渐变)、BitmapShader(相当于绘制图片)、**ComposeShader(混合着色器，可以使两张图片以不同的方法混合)**

####二、颜色过滤

Paint#setColorFilter(ColorFilter filter)

ColorFilter 有三个子类，有简单的光照效果（LightingColorFilter）等等。

####三、颜色混合：Xfermode

使用混合颜色的地方有三处：

1. Paint#setXfermode(): 给 Paint 设置混合模式
2. ComposeShader: 用于 Paint#setShader()，决定两个相同 Shader 之前的混合模式
3. PorterDuffColorFilter: 指定绘制内容与一种颜色的混合方式

要注意**离屏缓存**和**控制好透明区域**。

##设置线条形状

共有4个方法：

1. Paint#setStrokeWidth(float width): 设置线条的宽度；默认情况下，线条宽度为0，但是会绘制出一像素的线条，只是这种情况下，不参与几何变换；
2. Paint#setStrokeCap(Paint.Cap cap): 设置线头的形状：平头（BUTT）、圆头（ROUND）、方头（SQUARE）。默认为 BUTT；
3. Paint#setStrokeJoin(): 设置拐角的形状：尖角（MITER）、平角（BEVEL）、圆角(ROUND)，默认是 MITER；
4. Paint#setStrokeMiter(float miter): 这是对 setStrokeJoin() 的一个补充，用于设置**尖角型拐角**的延长线的最大值。
5. Paint#setPathEffect(PathEffect effect): 主要是用来给图片绘制轮廓效果，虚线等。PathEffect 有很多子类。

##色彩优化

1. Paint#setDither(boolean dither): 设置图像的抖动；
2. Paint#setFilterBitmap(boolean filter): 是否使用双线性过滤来绘制 Bitmap

以上两个方法都不怎么用了，在目前的硬件基础上此二者已经没有太大的作用了。

##添加绘制效果

1. Paint#setShadowLayer(): 在绘制的内容下面加一层阴影；
2. Paint#setMaskFilter(MaskFilter filter): 可以添加模糊效果、浮雕效果，但是在锤子手机上不起作用

##绘制文字

####1. Canvas#drawText(String text,float x,float y,Paint paint)

- text: 要绘制的文字；
- x: 代表最左边的位置，也就是起始点，但是会与第一个文字有一点点距离，这是因为文字之间会自动留出一部分空隙；
- y: 代表的是文字的**基准线**，并不是最顶部的位置。

####2. Canvas#drawTextOnPath(String text,Path path,float hOffset,float vOffset,Paint paint)

沿着一条 Path 来绘制文字。

- hOffset: 水平偏移量
- vOffset: 竖直偏移量

####3. StaticLayout

这不是 ViewGroup，这是 android.text.Layout 的直接子类。

StaticLayout 专门用于绘制文字的，**作用是支持换行。**

直接利用 Canvas#drawText() 绘制文字是不支持换行的，如文字过长不会自动换行，字符串中有换行符 `\n` 也不会换行。而 StaticLayout 完美的解决了这些问题。

**StaticLayout(CharSequence source, TextPaint paint, int width, Layout.Alignment align, float spacingmult, float spacingadd, boolean includepad)：**

- source: 要绘制的文字
- paint: 画笔
- width: 文字区域的宽度，达到这个宽度就会自动换行
- align: 文字的对齐方式
- spacingmult: 行间距的倍数，通常写 1 就可以了
- spacingadd: 行间距的额外增加值，通常写 0 就可以了
- includepad: 是否在文字上下添加额外的空间，来避免某些过高的字符超出边界

**StaticLayout#getHeight(): 可以获取到此字符串绘制后的高度。**

```
staticLayout = StaticLayout(text, textPaint, ScreenUtils.getScreenWidthPx() - 300, Layout.Alignment.ALIGN_CENTER, 1f, 0f, true)

//字符串绘制后的高度
val height = staticLayout?.height

......

canvas?.save()
canvas?.translate(0f, 800f)
staticLayout?.draw(canvas)
canvas?.restore()

```

####4. Paint 对文字绘制的辅助

1. Paint#setTextSize(): 文字大小，单位**像素**
2. Paint#setTypeface(Typeface typeface): 设置字体
3. Paint#setFakeBoldText(boolean fakeBoldText): 是否使用**伪粗体**，表现也是粗体
4. Paint#setStrikeThruText(boolean strikeThruText): 是否加删除线
5. Paint#setUnderLine(boolean underlineText): 是否加下划线
6. Paint#setTextSkewX(float skewX): 设置文字的倾斜度
7. Paint#setTextScaleX(float scaleX): 设置文字横向缩放，没有纵向缩放
8. Paint#setLetterSpacing(float letterSpacing): 设置字符间距，默认是0
9. Paint#setTextAlign(Paint.Align align): 设置文字的对齐方式：LEFT、CENTER、RIGHT，默认是 LEFT
10. Paint#setTextLocale(Locale locale): 设置绘制时所使用的 Locale，就是以哪个地区的语言来绘制

####5. 测量文字的尺寸

1. Paint#getFontSpacing(): 得到推荐的行距，**一般情况下都用此方法获取文字的高**；
2. Paint#getFontMetrics(): 得到一个 FontMetrics 对象，此对象中有很多变量，代表不同的位置，也可以计算出行距；
3. StaticLayout#getHeight(): 获取文字的高，包括多行；
4. Paint#getTextBounds(String text,int start,int end,Rect bounds): 此方法会把绘制后的文字**显示范围**写在 **bounds** 对象中，但是此范围是显示范围，即刚好把文字包住，其实文字边缘有一点点空隙，**bounds** 不包含此空隙；
5. Paint#measureText(String text): 测量文字的**占用宽度**，包含文字空隙，并返回；
6. Paint#getTextWidths(String text,float[] widths): 获取字符串中每个字符的宽度；
7. Paint#breakText(): 指定宽度上限，返回可绘制的字符个数；

####6. 光标相关

1. Paint#getRunAdvance(): 给出一段文字，计算出光标的 x 坐标；
2. Paint#getOffsetForAdvance(): 给出一个位置的像素值，计算出文字中最接近这个位置的字符偏移量（即第几个字符最接近这个坐标）；
3. Paint#hasGlyph(String text): 判断 text 是不是一个单独的字形，如下：

![](images/text_glyph.jpeg)

## Cavas 范围裁剪

1. Canvas#clipRect(): 根据 Rect 裁剪；
2. Canvas#clipPath(): 根据 Path 裁剪；

代码如下：

```
 canvas?.save()
 canvas?.clipRect(100, 600, 400, 800)
 canvas?.drawBitmap(bitmap, 100f, 600f, bPaint)
 canvas?.restore()
 
 
 canvas?.save()
 clipPath.reset()
 clipPath.moveTo(100f, 850f)
 clipPath.addCircle(400f, 1150f, 300f, Path.Direction.CCW)
 canvas?.clipPath(clipPath)
 canvas?.drawBitmap(bitmap, 100f, 850f, bPaint)
 canvas?.restore()
```

一定要调用 Canvas#save() 与 Canvas#restore() 方法。

## 几何变换

###一、使用 Canvas 做几何变换

1. Canvas#translate(float x,float y): 平移
2. Canvas#rotate(float degrees,float px,float py): 旋转，px 和 py 是轴心
3. Canvas#scale(float sx,float sy,float px,float py): 缩放，sx 和 sy 是缩放比例，px 和 py 是缩放中心
4. Canvas#skew(float sx,float sy): 错切，sx 和 sy 是错切系数

**注意：**

1. 使用 Canvas 做几何变换，一定要调用 Canvas#save() 和 Canvas#restore() 方法；
2. 上面提到的轴心，都是相对于 Canvas 左上角的坐标。

###二、使用 Matrix 做几何变换

**Matrix 做常见变换的方式：**

1. 创建 Matrix 对象；
2. 调用 Matrix 的 pre/postTranslate/Rotate/Scale/Skew() 方法来设置几何变换；
3. 使用 Canvas#setMatrix(matrix) 或 Canvas#concat(matrix) 来把几何变换应用到 Canvas；setMatrix() 方法不同版本表现可能不一样，尽可能用 concat() 方法。

```
myMatrix.reset()
myMatrix.setRotate(40f, 100f + bitmap.width / 2f, 850 + bitmap.height / 2f)

canvas?.save()
canvas?.concat(myMatrix)
canvas?.drawBitmap(bitmap, 100f, 850f, bPaint)
canvas?.restore()
```

还可以这样：

```
myMatrix.reset()
myMatrix.setRotate(40f, bitmap.width / 2f, bitmap.height / 2f)
myMatrix.postTranslate(100f, 850f)

canvas?.save()
canvas?.drawBitmap(bitmap, myMatrix, bPaint)
canvas?.restore()
```

**注意：**

1. Matrix 可以单独设置给 Canvas，此时 Matrix 相关方法的轴心坐标是相对于 Canvas 的，如：Canvas#concat(matrix)；
2. Matrix 也可以在绘制的时候作为参数传进去，如：Canvas#drawBitmap(bitmap,matrix,paint)，此时 Matrix 相关方法的轴心坐标是相对于 Bitmap 左上角的。

**pre 和 post 的区别：**

矩阵的乘法是不满足交换率的。pre 相当于右乘，post 相当于左乘，而在图形学变换中，右边的矩阵是先执行，因此 pre 也很明确，就是先执行的意思。

如：

```
matrix.reset()
matrix.setScale(1.1f,1.1f) // A
matrix.postTranslate(100f,300f) //B
matrix.preTranslate(-100f,-300f) //C 
matrix.preRotate(40) //D
```

上述的变换直译过来就是：在执行A之后执行B，在执行 A+B 之前执行 C，在执行 A+B+C 之前执行 D。因此执行顺序就是 D->C->A-B。

**自定义 Matrix 几何变换：**

Matrix#setPolyToPoly()

###三、使用 Camera 做三维变换

Camera 的三维变换有三类：旋转、平移、移动相机。如下：

```
private val camera = Camera()

......

 canvas?.save()
 
 camera.save()
 camera.rotateX(10f)
 
 canvas?.translate(100 + bitmap.width / 2f, 400 + bitmap.height / 2f)
 
 camera.applyToCanvas(canvas)
 
 canvas?.translate(-100 - bitmap.width / 2f, -400 - bitmap.height / 2f)
 
 camera.restore()
 
 canvas?.drawBitmap(bitmap, 100f, 400f, bPaint)
 canvas?.restore()
```

Camera 和 Canvas 一样也需要保存和恢复状态才能正常绘制，即 Camera#save() 和 Camera#restore()

Camera#setLocation(x,y,z) 这是设置虚拟相机的位置，单位是**英寸**。

##View 绘制过程

![](images/draw_ways.jpeg)

上图很明确了，左右一一对应，绘制顺序从上到下，都是 View 中的方法。

**1. 绘制背景：View#drawBackground()**

这是通过 View#drawBackground() 方法绘制的，此方法是私有的，不能重写；平时我们通过在 xml 文件中设置 `android:background="#ffffff"` 或者 `View#setBackgroundXXX()` 等方法设置背景，其实最终都会在 View#drawBackground() 方法中绘制在 Canvas 上。

**2. 绘制 View 主体：View#onDraw()**

就是绘制 View 自身。可以重写此方法。

**3. 绘制子 View: View#dispathDraw()**

dispatchDraw() 方法只有在 ViewGroup 及其子类中才会重写此方法。主要用于绘制子View。

**4. 绘制边缘渐变和滑动条以及绘制前景：View#onDrawForeground()**

滑动条可通过xml中的 `android:scrollbarXXX` 系列属性或者 Java 代码 `View#setXXXScrollbarXXX()` 等系列方法来设置。

前景可以通过 xml 中的 `android:foreground` 属性或者 Java 代码中的 `View#setForeground()` 方法来设置。

上述这些方法最终都会在 View#onDrawForeground() 方法中绘制的。

View#onDrawForeground() 方法是 API-23 才加入的，且可以重写此方法。


###绘制方法的总调度：View#draw()

View#draw() 方法是绘制的入口，所有的绘制都是在此方法中执行的。

EditText 的默认背景如下：

![](images/edit_text_default_bg.jpeg)

如果我想给背景加个颜色，直接在 xml 中设置背景，如下：

```
<EditText
    ...
    android:background="#66BB6A" />
```

![](images/edit_text_color_bg.jpeg)

可以看到，底部线条没了，我们只是想加个背景色，且线条要保留，那该怎么办？

这种时候，我们就要在绘制背景之前绘制一个颜色，由于 View#drawBackground() 不能被重写，所以我们只能重写 View#draw() 方法了，如下：

```
public AppEditText extends EditText {
    ...
    
    public void draw(Canvas canvas) {
        canvas.drawColor(Color.parseColor("#66BB6A")); // 涂上绿色
        
        super.draw(canvas);
    }
}
```
这样我们就在背景下又加了个颜色，结果如下：

![](images/edit_text_bg.jpeg)

**总结：**

View#draw() 是所有绘制的入口，我们可以重写此方法，在绘制之前做一些事，在绘制之后也可做一些事。

###注意

####1. ViewGroup 以外的 View 在绘制过程中，在 draw() 方法依次调用 drawBackground()、onDraw()、dispatchDraw()、onDrawForeground() 方法；

####2. ViewGroup 及其子类为了提高效率，在没有设置背景（setBackgroundXXX()或者在xml中通过 background 属性设置）的情况下，只会调用 dispatchDraw() 方法。

在 View 类中有这样的一段代码，如下：

```
boolean draw(Canvas canvas, ViewGroup parent, long drawingTime) {
   ......
   
   // Fast path for layouts with no backgrounds
   if ((mPrivateFlags & PFLAG_SKIP_DRAW) == PFLAG_SKIP_DRAW) {
       mPrivateFlags &= ~PFLAG_DIRTY_MASK;
       dispatchDraw(canvas);
   } else {
       draw(canvas);
   }
   
   ......
}
```

注释已经说的很明确了，当 ViewGroup 没有背景时，为了提高效率，直接走 dispatchDraw() 方法；如果有背景，则按正常流程走 draw() 方法，然后依次执行 drawBackground()、onDraw()、dispatchDraw()、onDrawForeground() 方法。

**如何使 ViewGroup 按照正常流程从 draw() 方法开始绘制呢？方法如下：**

1. 给该 ViewGroup 设置背景：setBackgroundXXX()或者在xml中通过 background 属性设置;
2. 在该 ViewGroup 的构造方法中调用 setWillNotDraw(false)，will not draw 就是要不要跳过 draw() 方法，false 代表不跳过，即按照正常流程，从 draw() 方法开始绘制。
3. 如果需要写一些绘制代码，优先考虑放在 onDraw() 方法中，因为 Android 有一些相关优化，在不需要重绘的情况，自动跳过 onDraw() 方法来提高效率。

## 硬件加速

[Android硬件加速原理与实现简介](https://tech.meituan.com/2017/01/19/hardware-accelerate.html)

[Android 硬件加速](https://www.codenong.com/cs105834124/)


硬件加速就是使用 GPU 来执行所有的绘制操作。

**软件绘制与硬件加速绘制流程如下：**

![](images/hardware_software.png)

####软件绘制模式

1. 遍历 View 树，标志脏区；
2. 直接绘制脏区涉及的 View。

调用 `View#invalidate()` 方法后，遍历整个 View 树，计算出需要重绘的View（脏区）。

**缺点：**

没必要的绘制，假如 invalidate() 时，发现一个按钮所在区域为脏区，且该按钮有透明区域，遍历 View 树的过程中，就会把该脏区重叠的多数 View 都绘制了。这些 View 可能并没有发生改变，也不需要绘制。

####硬件加速绘制模式

1. 遍历 View 树，记录和更新 DisplayList；
2. 使用 GPU 来绘制 DisplayList。

硬件加速绘制模式也是通过 View#invalidate() 流程来记录和更新 DisplayList 的，没有失效的 View 就不会被重新添加到 DisplayList 中了。

硬件加速是通过 View#updateDisplayListIfDirty() 方法来完成绘制的。 RenderNode 对象起到关键的作用。

###硬件加速开关

总共有4个级别，如下：

**Application级别：**

在 AndroidManifest.xml 中的 application 节点下设置，如下：

```
<application android:hardwareAccelerated="true" ...>
```

此级别可以控制整个应用程序开启或者关闭硬件加速。

**Activity级别：**

如果不想使整个应用都开启硬件加速，那就在 Activity 级别开启就行，也是在 AndroidManifest.xml 中设置；如下：

```
 <activity 
      ...
      android:hardwareAccelerated="true" />
```

只控制该 Activity 开启硬件加速；

也可以在开启整个应用的硬件加速后，在某个 Activity 中关闭硬件加速。

**Window 级别：**

也可以在 Window 级别开启硬件加速，**只能开启，不能关闭**，如下：

```
window().setFlags(WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED,
                WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED);
```

可以应用在某些 dialog 中。

**View 级别：**

 View 级别设置的硬件加速作用于 Canvas，所以可以通过 `Canvas#isHardwareAccelerated()` 来判断是否开启硬件加速；如下：
 
 ```
View#setLayerType(View.LAYER_TYPE_HARDWARE,null); // 开启硬件加速
View#setLayerType(View.LAYER_TYPE_SOFTWARE,null); // 关闭硬件加速
 ```
 
 通过此方法设置的硬件加速，只影响 Canvas，并不影响 View，即不影响 `View#isHardwareAccelerated()` 的值。
 
 如果该 `Canvas` 本来就已经开启了硬件加速，此时调用 `setLayerType(LAYER_TYPE_SOFTWARE,null)` 可以关闭硬件加速，此时 `Canvas#isHardwareAccelerated()` 是 `false`；此时在调用 `setLayerType(LAYER_TYPE_HARDWARE,null)` 会再次开启已经加速，此时  `Canvas#isHardwareAccelerated()` 是 `true`。
 
 如果该 `Canvas` 本来就没有开启硬件加速，则此时调用 `setLayerType(LAYER_TYPE_HARDWARE,null)` 是无法开启硬件加速的。
 
###判断是否开启硬件加速

总共就提供了两种方法。

**`View#isHardwareAccelerated()`:**

此方法其实是判断该 View 所属的 Window 是否开启了硬件加速。因此该方法只能在 View 添加到 Window 后才能判断，否则就返回 false。

在 `Activity#onCreate()` 直接调用此方法，必然是返回 false 的，此时 View 还没有添加到 Window 上。

具体判断方法如下：

```
view.post(new Runnable() {
    @Override
    public void run() {
        Log.e("view", "isHardwareAccelerated - " + view.isHardwareAccelerated());
    }
});
```

利用 `View#post()` 方法保证在添加到 Window 后才去判断是否开启硬件加速。

只要 Window 级别开启了硬件加速，`View#isHardwareAccelerated()` 就是 true；Activity 级别会影响 Window 级别，Application 级别会影响整个应用。

`View#setLayerType()` 方法并不会影响到 `View#isHardwareAccelerated()` 方法的值。

**`Canvas#isHardwareAccelerated()`:**

View 级别的设置硬件加速会影响到 `Canvas#isHardwareAccelerated()` 的值。

此方法一般用在 `View#onDraw()` 方法中，此时 View 已经添加到 Window 上了。

只有当该 `Canvas` 本来就开启硬件加速，此时调用 `View#setLayerType()` 才会影响到此方法的值；否则就不会影响。

###不支持硬件加速的操作

[不支持硬件加速的操作](https://developer.android.com/guide/topics/graphics/hardware-accel#unsupported)

这些不支持硬件加速的操作都是在不同的 api 才开始支持的。

**常见的不支持硬件加速的操作：** 

1. 使用 `Paint#xfermode` 的时候，不能开启硬件加速；
2. 使用 ComposeShader 的时候，不能开启硬件加速；

###硬件加速优点

开启硬件加速可以使动画更快、更平滑；但是开启硬件加速会占用更多内存资源，因此当动画播放完，我们可以关闭硬件加速。如下：

```
view.setLayerType(View.LAYER_TYPE_HARDWARE, null);
ObjectAnimator animator = ObjectAnimator.ofFloat(view, "rotationY", 180);
animator.addListener(new AnimatorListenerAdapter() {
    @Override
    public void onAnimationEnd(Animator animation) {
        view.setLayerType(View.LAYER_TYPE_NONE, null);
    }
});
animator.start();
```

### `Canvas#save()`、`Canavs#saveLayer()`、`Canvas#restore()`、`Canvas#restoreToCount()`

#### `save()` 方法

`save()` 次数必须要**大于等于** `restore()` 次数，否则就会抛出异常。一般来说 `save()` 和 `restore()` 方法时成对出现的。

`save()` 方法是把当前 canvas 的状态（matrix、clip等）保存到一个私有栈中，并返回一个 Int 值，代表此状态的一个标志，方便之后利用 `restoreToCount()` 恢复到此状态。

`save` 方法调用后，可以继续调用 `translate()`、`concat()`等方法；当调用 `restore()` 或者 `restoreToCount()` 方法之后，`Canvas` 就会恢复到 `save()` 时的状态（matrix、clip、平移、旋转等）。

`restore()` 就会恢复到上一次 `save()` 的状态，而 `restoreToCount(int saveCount)` 可以返回到指定的 `save()` 时的状态。

#### `saveLayer()` 方法

![](images/canvas_save_layer.png)

`saveLayer()` 方法类似 `save()` 方法，但是它会创建一个 `offscreen bitmap`，即离屏缓存，称为 `Layer`；因此 `saveLayer()` 方法会比较耗资源，影响性能。

`saveLayer()` 可以做一些重叠动画（如淡入淡出等）、地图（多个地图层）等。

默认情况下 `Canvas` 只有一个 `Layer`，可以通过 `saveLayer` 创建多个 `Layer`，调用 `saveLayer` 方法之后，后续绘制的内容就会在新的 `Layer` 上绘制，如下代码：

```
@Override
protected void onDraw(Canvas canvas) {
	saveCount = canvas.saveLayer(rect, paint);
	canvas.drawColor(Color.RED);
	canvas.drawBitmap(bm, 200, 200, paint);
	canvas.restore();
	
	canvas.drawBitmap(bm, 400, 400, paint);
}
```

上述代码是先创建了一个 `Layer` 绘制了红色和一张图片，然后通过 `restore()` 方法恢复到之前的 `Layer`，再画一张图。

`Paint#xfermode` 跟 `Canvas#saveLayer()` 是没有关系的。

`Paint#xfermode` 是 `Canvas#draw(...,paint)` 此内容与之前的内容混合。即带 paint 参数的 `Canvas#draw()` 绘制内容与之前绘制的内容按照 `Paint#xfermode` 规则混合。

#### `save()` 与 `saveLayer()` 对比

1. `saveLayer()` 是新的图层，而 `save()` 只是保存当前 `Canvas` 的状态，并不是新的图层；
2. `saveLayer()` 由于是新的图层，所以更耗资源，需谨慎使用。
3. `saveLayer()` 可以指定区域。

###备注

1. 绘制 Path 时，可能会卡卡的，此时考虑关闭硬件加速试试（`setLayerType(LAYER_TYPE_SOFTWARE, null)`），尤其是有贝塞尔曲线的时候。


##View 使用建议

1. 减少应用程序中 View 对象的数量；
2. 避免过度绘制，减少布局文件的层级；
3. 不要在绘制方法（onDraw()）中创建对象，paint 和 path 是经常就在 onDraw() 方法中创建了，要避免这种情况；
4. 对于复杂形状，如果感觉卡卡的，就关闭硬件加速试试；
5. 要小心使用关于 alpha 的方法，alpha 变化时，会消耗更多的内存资源，此时可以开启硬件加速，或者重写 onSetAlpha() 方法，使其返回 true，试试；
6. 尽量少使用 `Canvas#saveLayer()` 方法。
 











