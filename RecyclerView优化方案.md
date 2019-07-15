##RecyclerView

[参考](https://mp.weixin.qq.com/s/Qey-3JDdKYG04mo9WeBZ2g)

###一、RecyclerView的预期功能


###二、RecyclerView的四级缓存

###三、RecyclerView的优化

####1. 降低`item`的布局层次

尽可能使用`ConstraintLayout`代替原有的`Layout`。

####2. 去除冗余的`setItemOnClick`事件

一般情况下，`click`事件是在`onBindViewHolder()`中绑定的，而`click`事件都会创建一个匿名内部类实现，`onBindViewHolder()`在`item`进入屏幕时调用（除去`cached`缓存的），这就会导致`RecyclerView`快速滑动时创建大量匿名内部类对象，**所以这是一种不可取的方法。**

**正确的做法：**

`ViewHolder`由于缓存机制的存在它创建的个数是一定的，所以和它绑定的`setItemOnClick`对象也是一定的。即在`onCreateViewHolder()`方法中实现`click`事件。

也可以通过`RecyclerView#addOnItemTouchListener()`实现`Click`事件。

####3. 复用pool缓存

这种只有在`RecyclerView`嵌套`RecyclerView`的情况下，此优化方式才有效。

####4. 保存嵌套`RecyclerView`的滑动状态

在`LayoutManager`中有`onRestoreInstanceState()`和`onSaveInstanceState()`方法，因此在对应的`LayoutManager`中重写这两个方法就行。

####5. 视情况设置ItemAnimator动画

在开启`item`动画的情况下会使`RecyclerView`额外处理很多的逻辑判断，所以在不需要`Item`动画的情况下，关闭`Item`动画，方法如下：

```
RecyclerView#setItemAnimator(null);
```

####6. 