## 知识小点
#### Q1: 自定义 `View` 的 `onFinishInflate()` 方法啥时候调用？

A1: 假如，你自定义一个 `View` 叫 `MyView`，路径是 `com.test.view.MyView`，此 `View` 是继承 `LinearLayout`，定义的布局文件是 `my_view.xml`，里面内容是：

```
   <com.test.view.MyView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">
        <xxxx />
   </com.test.view.MyView>
```
当你在使用的时候，如下：

```
MyView mv = (MyView)View.inflate (context,R.layout.my_view,null);
```

当加载完成xml布局后，就会执行 `MyView#onFinishInflate()` 方法。

---

#### Q2: Android studio 无法查看源码，该怎么办？

A2: 检查 `~/Library/Preferences/AndroidStudioXXX/options/jdk.table.xml` 文件，找到源码相应版本的 `jdk` 节点：

```
<jdk version="2">
      <name value="Android API 28 Platform" />
      <type value="Android SDK" />
      <version value="java version &quot;1.8.0_152-release&quot;" />
      <homePath value="$USER_HOME$/Library/Android/sdk" />
      <roots>
        ...
        <sourcePath>
            <root type="composite">
                <root url="file://$USER_HOME$/Library/Android/sdk/sources/android-28" type="simple" />
            </root>
        </sourcePath>
      </roots>
      <additional jdk="1.8" sdk="android-28" />
    </jdk>
```

然后找到 `sourcePath` 节点，把 `url` 对应的路径写成对应的源码路径就可以了。

---

#### Q3: 如何设置可滚动的 TextView?

A3: 滚动是由两个属性和一个 `MovementMethod` 对象控制的：

1. `android:scrollbars`
2. `android:fadeScrollbars`
3. 在代码中给 `TextView` 设置 `MovementMethod`:
```
textView.setMovementMethod(ScrollingMovementMethod.getInstance());
```

滚动条是一张图片，此图片是一张 `.9` 图，防止拉伸的时候图片变形，**滚动条的长度是由文字的多少控制的，** 图片由如下属性控制：

1. 滚动的图片：`android:scrollbarThumbVertical`
2. 滚动轨道的图片：`android:scrollbarTrackVertical`

完整的例子：

 ```
 <TextView
     android:id="@+id/text_view"
     android:layout_width="match_parent"
     android:layout_height="83dp"
     android:textColor="@color/white"
     android:textSize="20sp"
     android:scrollbars="vertical"
     android:scrollbarThumbVertical="@drawable/thumb_image"
     android:fadeScrollbars="false"
     android:scrollbarTrackVertical="@drawable/track_image"
     />
 ```
     
```
TextView textView = findViewById(R.id.text_view);
textView.setMovementMethod(ScrollingMovementMethod.getInstance());
```

---

####4: 使用Notification注意事项
1. 通过`NotificationCompat.Builder#setContent(RemoteView view)`设置通知栏的`View`时，**不能用我们自定义的`View`，如：`com.rango.example.MyView`；必须使用原生`View`，如：`TextView`等**。
2. 当通知栏`View`中有按钮，如果此按钮的点击事件的`PendingIntent`跟`NotificationCompat.Builder#setContentIntent()`的`PendingIntent`都去一个地方，假如跳转到同一个`Activity`，则它们的`RequestCode`必须是不一样的，否则按钮的点击事件无效。

---

####5、setPivotX()、setPivotY()
通过`setPivotX()`、`setPivotY()`可以设置`View`的旋转和缩放中心，默认`View`的旋转和缩放中心是此`View`的**中心点**。

**这两个方法对应坐标的原点是该`View`的左上角**，因此计算`setPivotX()`、`setPivotY()`对应的值时，应以该`View`的左上角的坐标为原点（0，0）进行计算。

---
####6、MotionEvent#getX()、getY()、getRawX()、getRawY()
1. `getRawX()`、`getRawY()`是**以屏幕的左上角为原点计算的**，即无论是否全屏，是否有状态栏，都是**以屏幕的左上角为原点计算的**。
2. `getX()`、`getY()`是相对于**触摸区域（即当前`View`）**左上角的绝对坐标（x,y），即此坐标会随着`View`的移动而变化，**此坐标包含了此`View`的`translationX`、`translationY`**

备注：因此当我们使用`getX()`、`getY()`计算位移来移动`View`时，就会发生`View`抖动的现象，因为`View`移动的过程中，它的左上角的坐标也在变。

---

####7、android:includeFontPadding
`TextView`会默认在上下留白一定的距离，左右默认没有留白，我们可以用`TextView`的属性:`android:includeFontPadding="false"`来去除上下的留白，默认是`true`。

备注：此属性可能会导致中文顶部被切掉一部分；

---


