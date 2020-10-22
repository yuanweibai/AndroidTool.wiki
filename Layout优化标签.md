##Layout 优化标签

###一、merge

merge 标签可以减少一层布局，同时 merge 下的属性是没有作用的，如一个自定义 LinearLayout， 需要在用到这个自定义LinearLayout的时候，重新设置其android:orientation属性、宽、高等，其他的自定义view也是一样的。
      
merge 必须用于一个布局的跟布局中，不然就会报错；
 
merge 嵌套在include的布局中，那 merge 的根View就是 include 的外层 ViewGroup。

merge 必须依附一个父布局，用 `LayoutInflate#inflate()` 加载的时候 `attachToRoot` 参数必须是 `true`。

###二、include

include是用于布局的复用；

include标签可以制定id和layout_....属性，且会覆盖掉其layout所指的布局的根布局中对应的属性；

在include标签下可以指定一个布局layout;

如果include中layout属性所指定的布局中的根布局用的是merge，则其layout属性所指定布局的根布局就是include标签外层的直接 ViewGroup，即把 merge 标签下的 View 直接放在 include 标签外层的直接 ViewGroup 下；如果 merge 标签下是空的，则会在 include 标签外层的直接 ViewGroup 中添加一个 ViewGroup，此 ViewGroup 跟直接 ViewGroup 是一样的。

如果include中layout属性所指定的布局中的根布局用的是merge，则 include 中指定的 layout_xxx 属性都失效了。

include 下只能定义 `layout_...` 开头的属性和 `id` 属性，其他属性不可以定义，如 `background` 属性。

layout_width 和 layout_height 必须是一起定义或者一起没有。

###三、viewStub

ViewStub是一个轻量级的view，可以做延迟加载；

ViewStub中可以设置id、layout_.....、inflateId属性；

id就是ViewStub的id;

layout_…. 属性会覆盖掉指定布局中的根据布局的对应属性；

inflatedId 是指定布局的根布局的id, 如果指定布局中本来就有id,就会被inflatedId覆盖掉；如果 `inflatedId` 与指定布局的根布局的 `id` 不一致，`Android Studio` 就会**报红**，但是可以编译运行。**推荐在指定布局中定义根布局的 `id`，不要使用 `inflatedId`。**

要想通过 `findViewById` 来获取 `ViewStub` 对应的 `View`，必须得等到 `viewStub.inflate()` 或者 `viewStub.setVisible(View.VISIBLE)` 之后才能 `findViewById()`，且不能通过 `viewStub.findViewById()` 来获取，在 `Activity` 中直接 `findViewById()` 就可以了。

ViewStub 中必须要有 `layout_width` 和 `layout_height` 属性。

ViewStub中不能使用merge，会报错的；merge 必须依附一个父布局的。

ViewStub只能被inflate()一次，否则就会报错，之后ViewStub就会被移除，被指定的布局所替代。

ViewStub 也可以通过 `setVisible(View.VISIBLE)` 来代替 `inflate()`，且可以多次调用，也可以调用 `setVisible(View.GONE)` 来隐藏该 View。
   
###四、Space

space 感觉就是占空间用的。`draw()` 方法是空的。

```
    /**
     * Draw nothing.
     *
     * @param canvas an unused parameter.
     */
    @Override
    public void draw(Canvas canvas) {
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        setMeasuredDimension(
                getDefaultSize2(getSuggestedMinimumWidth(), widthMeasureSpec),
                getDefaultSize2(getSuggestedMinimumHeight(), heightMeasureSpec));
    }
```