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



