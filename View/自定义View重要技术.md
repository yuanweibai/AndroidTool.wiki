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











