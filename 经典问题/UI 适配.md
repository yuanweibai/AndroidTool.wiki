## UI 适配

###一、如何根据屏幕高度来调整 ScrollView 的高度？

**目标效果：**

ScrollView 在长屏手机上**刚好**显示其内容，短屏上缩小 ScrollView 的高，从而使得整个布局都能显示完全，且此时 ScrollView 可以滚动。如下图所示：

长屏手机：

![](images/long_screen_scroll_view.png)

ScrollView 就是图上白色的部分，即四个 Item View；此时 ScrollView 的高刚好等于此四个 Item View 的高，不管屏幕有多长，ScrollView 始终等于此四个 Item View 的高。

短屏手机：

![](images/short_screen_scroll_view.png)

此时，ScrollView 的高就小于其内容的高，即即四个 Item View 的高；这是为了留出空间来展示整个布局，否则布局就展示不下了。如果屏幕再往短，则 ScrollView 跟着缩小，使得整个布局可以展示完全。


**请问此时该如何适配？**

**适配方案如下：**

前提条件：ScrollView 是放在 ConstraintLayout 中的。

有两种适配方案：（只贴关键代码）

第一种：

```
<ScrollView
android:layout_height="wrap_content" // 根据内容展示大小
app:layout_constrainedHeight="true"   //  约束高度，使其不占用约束的空间，如 margin 等。
/>
```

第二种：

```
<ScrollView
android:layout_height="0dp" // 在 ConstraintLayout 中，0dp 代表 match_constraint，不会占用约束空间，如 margin等
app:layout_constraintHeight_default="wrap"  // 代表根据内容大小来设置高
/>
```

**ConstraintLayout 中 0dp 的意义：**

`ConstraintLayout` 不建议使用 `match_parent`，而是使用 0dp，也叫 `match_constraint`，设置成 0dp ，就不会占用约束空间，如 margin等。0dp 要与 `layout_constraintHeight_default` 或者 `layout_constraintWidth_default` 配合使用，`layout_constraintXXX_default` 有三个值：

1. spread: 默认值，设置成当前可以设置的最大值；
2. wrap: 根据内容设置大小，但不超过最大值；
3. percent: 代表当前 View 的大小根据父 View 的大小来设置，此时，还得搭配另一个属性 `layout_constraintXXX_percent` 一起使用，`layout_constraintXXX_percent` 属性代表当前 View 的大小占父 View 大小的比例。

**ConstraintLayout 中 `wrap_content` 的意义：**

ConstraintLayout 中使用 `wrap_content`，代表根据内容的大小来设置 View 的大小，但是此时如果不做其他处理，当内容过大时，会导致 View 的大小会超出此 View 的最大值，即会占用约束空间，如 margin；

为了解决上述问题，需要使用 `layout_constrainedWidth="true"` 或者 `layout_constrainedHeight="true"` 来约束该 View 的大小不超过最大值。
