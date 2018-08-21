# CoordinatorLayout 源码浅析


## 例子
[布局文件]()

我的猜想：

![error_layout](images/CoordinatorLayout/error_layout.png)

真实的布局：

![xml布局](images/CoordinatorLayout/right_layout.png)
### 疑惑点：
1. `CoodinatorLayout` 是直接继承`ViewGroup`的，怎么实现`LinearLayout`排在`AppBarLayout`之下？
2. `CoordinatorLayout` 是如何处理触摸事件的？从而实现`AppBarLayout`和`RecyclerView` 的滚动。

## CorrdinatorLayout#onMeasure()
![onMeasure](images/CoordinatorLayout/Coordinator_onMeasure.png)
`AppBarLayout` 的`Behavior`: `AppBarLayout#Behaviro`

`LinearLayout` 的`Behavior`: `AppBarLayout#ScrollingViewBehavior`

`prepareChildren()`: 确定依赖关系，关键方法`Behavior#layoutDependsOn()`
#### AppBarLayout#Behavior#onMeasureChild()
```
 @Override
 public boolean onMeasureChild(CoordinatorLayout parent, AppBarLayout child,
                int parentWidthMeasureSpec, int widthUsed, int parentHeightMeasureSpec,
                int heightUsed) {
       final CoordinatorLayout.LayoutParams lp =
                    (CoordinatorLayout.LayoutParams) child.getLayoutParams();
       if (lp.height == CoordinatorLayout.LayoutParams.WRAP_CONTENT) {
                parent.onMeasureChild(child, parentWidthMeasureSpec, widthUsed,
                        MeasureSpec.makeMeasureSpec(0, MeasureSpec.UNSPECIFIED), heightUsed);
            return true;
       }

       // Let the parent handle it as normal
       return super.onMeasureChild(parent, child, parentWidthMeasureSpec, widthUsed,parentHeightMeasureSpec, heightUsed);
}
        
```
`super.onMeasureChild()` 中只有一行代码： `return false`.

**总结:** 此`onMeasureChild()`中什么都没做，最终调用`ViewGroup#measureChildWithMargins(View child,
            int parentWidthMeasureSpec, int widthUsed,
            int parentHeightMeasureSpec, int heightUsed)`测量`AppBarLayout`.
#### AppBarLayout#ScrollingViewBehavior#onMeasureChild()
[onMeasureChild()]()

**总结：** 此`onMeasureChild()`中重新计算了`parentHeightMeasureSpec`。

**结论：** `AppBarLayout`的高就是我们指定的高，`LinearLayout`的高根`View`的高是一样的。

## CoordinatorLayout#onLayout()
![onLayout](images/CoordinatorLayout/CoordinatorLayout_onLayout.png)

#### AppBarLayout#Behavior#onLayoutChild()
此方法中调用[CoordinatorLayout#layoutChild()]()方法，并初始化了`ViewOffsetHelper`, 用于移动此`View`。

#### AppBarLayout#ScrollingViewBehavior#onLayoutChild()
`ScrollingViewBehavior`是继承`HeaderScrollingViewBehavior`。

[HeaderScrollingViewBehavior#layoutChild()]()
#### 结论

![my_layout](images/CoordinatorLayout/my_layout.png)

`AppBarLayout`通过`CoordinatorLayout#layoutChild()`定位的，而`LinearLayout` 通过其`Behavior#layoutChild()`方法实现定位的，并排在`AppBarLayout`之下。

## 嵌套滚动

[MyCode]()
![NestedScrollingParent2](images/CoordinatorLayout/NestedScrollingParent2.png)
![NestedScrollingChild2](images/CoordinatorLayout/NestedScrollingChild2.png)
![NestedScroll](images/CoordinatorLayout/NestedScroll.png)

**总结**

1. `NestedScrollingChild2#setNestedScrollingEnable()`: 决定该view是否能够嵌套滚动，即是否把自己的`touchEvent`事件产生的位移传递给它的父`View`；
2. `NestedScrollingChild2#startNestedScroll()`: 保存实现了 `NestedScrollingParent2`接口的父类，并保存此父类的滚动的方向；
3. `NestedScrollingChild2#dispatchNestedPreScroll()`：把`TouchEvent`事件产生的位移先传递给嵌套它的父类，父类先消费，然后自己在消费。
4. `NestedScrollingParent2#onStartNestedScroll()`：决定自己是否可以滚动；
5. `NestedScrollingParent2#onNestedScrollAccepted()`: 保存滚动方向；
6. `NestedScrollingParent2#onNestedPreScroll()`: 处理滚动事件。

### CoordinatorLayout与RecyclerView之间的嵌套滚动
[Code]()

**区别**

1. 在`CoordinatorLayout#onStartNestedScroll()`中多调了`CoordinatorLayout#LayoutParams#setNestedScrollAccepted()`，其作用就是保存对应的子`View`是否可以滚动；
2. 在`RecyclerView#onTouchEvent()`中，`ACTION_UP` 时调用`stopNestedScroll()`, 用来处理`ACTION_UP`后的滑动；
3. `CoordinatorLayout#onChildViewsChanged()` ----->`onDependentViewChanged()`: 当所依赖的`View`移动时，该`View`也作出相应的移动，即当`AppBarLayout`移动时，`LinearLayout`作出相应的移动。


**`TouchEvent`产生的位移传递流程**

`RecyclerView`------->`CoordinatorLayout`-------->`AppBarLayout`
### CoordinatorLayout#Behavior

![Behavior](images/CoordinatorLayout/Behavior.png)

**作用**

1. 测量、定位；
2. 添加依赖条件等；
3. 处理嵌套滚动。
