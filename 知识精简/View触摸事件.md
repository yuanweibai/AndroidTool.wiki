View 触摸事件

1. 入口：Activity#dispatchTouchEvent() 方法
2. 根View（ViewGroup）#dispatchTouchEvent() 方法
3. 检查是否需要拦截此事件：onInterceptTouchEvent() 方法；
4. 如果不拦截，根 View 就会遍历其子View，寻找被点击的子View，找到之后就会调用该View的dispatchTouchEvent() 方法；
5. 如果拦截了，则就会调用 super.dispatchTouchEvent() 方法，即 View#dispatchTouchEvent() 方法；
6. 在 View#dispatchTouchEvent() 方法中，会先判断有没有 OnTouchListener，如果有，则先执行 OnTouchListener；当 OnTouchListener 中的 onTouch() 方法返回 true，则表示事件已经被消费了，即终止该事件传递。如果返回 false，则继续向下走。如果没有 OnTouchListener，也继续向下走；
7. 此时就会进入 View的 onTouchEvent() 方法，该方法可以被重写；此方法接收到 ACTION_UP 事件时，会去判断有没有 OnClickListener，如果有，则执行点击事件。
8. View#onTouchEvent() 方法返回 true，则此事件被消费，否则此事件会向外层 ViewGroup 传递。



一个事件包含 ACTION_DOWN、ACTION_MOVE、ACTION_UP 等；


onTouchEvent() 方法中 ACTION_DOWN 返回 true，就代表此事件被该View消费了，则后续的 ACTION_MOVE、ACTION_UP  都可以接收到；返回 false 的话，后面的事件都接收不到了。

ACTION_MOVE、ACTION_UP 的返回结果不影响此事件的消费情况。

onInterceptTouchEvent() 方法用于外层ViewGroup拦截事件的，它可以接收到 return true 之前所有的事件，之后的事件就接收不到了。

getParent().requestDisallowInterceptTouchEvent(true) 禁止父类拦截事件。



嵌套滚动的实现

涉及到四个类：

NestedScrollingChild
NestedScrollingChildHelper

child 需要注意的是：

1. 需调用 setNestedScrollingEnable(true) 来开启嵌套滚动；
2. 并在处理触摸事件时，在 ACTION_DOWN 时调用 startNestedScroll() 方法，在 ACTION_MOVE 时，调用 dispatchNestedPreScroll() 方法，先让外层布局处理触摸事件。


NestedScrollingParent
NestedScrollingParentHelper

parent 需要注意的是：

1. onStartNestedScroll() 方法返回 true，来开启嵌套滚动；
2. 在 onNestedPreScroll() 方法中处理触摸事件，并记录已经消费的距离，保存在 consumed 数组中；






