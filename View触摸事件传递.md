##View 触摸事件传递

![](images/views/View的事件分发机制.jpg)


###一、如何判断view事件是否被当前view消费？

根据当前view的dispatchTouchEvent()方法的返回值：

- true: 表示此事件已被当前view消费；
- false: 表示此事件没有被当前view消费，应传给当前view的外层view；
                   
**决定事件被消费的因素有如下两点：**

####1. onTouch()的返回值

- true: 表示此事件已经被当前view消费了，且事件到此结束；
- false: 这时决定不了事件是否被消费，要看onTouchEvent()方法；

####2. onTouchEvent()方法的返回值

- true: 此事件已经被消费了，事件到此结束；
- false: 此事件没有被消费，传递给外层view的onTouchEvent()方法；

**影响onTouchEvent()方法返回值的因素**

####1. view的clickable属性，即android:clickable=“true/false”: (没有重写onTouchEvent()方法的前提下)

- true: 代表此view可点击的，即此view的onTouchEvent()方法一定返回true，那此事件肯定被消费了，事件到此结束；
- false: 代表此view不可点击，即此view的onTouchEvent()方法一定返回false，那此事件肯定没有被消费，就传给外层view的onTouchEvent()方法了；

**备注：**当重写view的onTouchEvent()方法时，clickable属性不起作用，具体看onTouchEvent()方法的返回值；
                                      
####2、当给view.setOnClickListener()的时候，此view的clickable属性自动设为true了。

###三、view事件包括很多种

touch事件具有层级传递性，如：ACTION_DOWN、ACTION_MOVE、ACTION_UP等等，这些事件是按照一定的顺序来执行的，**只有当上一个事件返回true的情况下，才能接收到下一个事件**;

返回true:  此处的返回true指的是当前view的dispatchTouchEvent()方法返回true，即此事件被当前view消费；
                   
**应用场景：**

####1. View.setOnTouchListener()

```
View.setOnTouchListener(new OnTouchListener(){
     public boolean onTouch(View view,MotionEvent event){
          //对各种事件处理：ACTION_DOWN、ACTION_MOVE、ACTION_UP
          return false;
     }
}
```

onTouch()方法的返回值的作用：

- true：就不会去调用此view的onTouchEvent()方法，从而就不会走到onClick()方法，即代表已经消费了此事件，dispatchTouchEvent()方法返回true;
- false：就会去走onTouchEvent()方法，最终dispatchTouchEvent()的返回值是由onTouchEvent()方法决定的；

**备注：**onTouch()方法的返回值不会影响到onTouch()方法中的touch事件的层级传递;

####2. 重写View的onTouchEvent()方法

此方法中处理touch事件是，当ACTION_DOWN事件返回false的时候，以后的事件ACTION_MOVE、ACTION_UP此view是接收不到的；但是ACTOIN_MOVE事件返回false，ACTION_UP事件是可以接收到的，这是为什么呢？？？

**猜想：**用户点击：down -> move… -> up这个过程是一个事件，而down、move、up只是这个事件的某个时刻，及当down时刻返回false的情况，就代表此事件当前view不会去处理，即后面的move 、up时刻自然就不会有了，当down时刻返回true的情况，就代表此事件将会被当前view所消费，就不会管move、up时刻的返回值了，那move、up时刻自然就会有了；

**当所点击的控件没有消费点击事件时，此事件会上传给外层的view，即调用外层view的onTouchEvent()方法。**

**Q：**当view没有消费事件时，是怎么把事件传递到外层view的onTouchEvent()方法的？

**A：**在ViewGroup中会维护一个变量：mFirstTouchTarget，当view没有消费此事件时，mFirstTouchTarget==null，这样就会在ViewGroup中的dispatchTouchEvent()方法中调用ViewGroup.dispatchTransformedTouchEvent(…,child,...)方法，且child参数变量为null，那这样的话，调用的就是super.dispatchTouchEvent()了，那就相当于调ViewGroup的onTouchEvent()方法了；

###四、view事件的拦截
             
####4.1 外部拦截法

view事件的拦截指的是在viewGroup中的onInterceptTouchEvent()方法返回true，代表此ViewGroup要消费此事件，不给它的子View传递了，而在此ViewGroup的onTouch()方法或者onTouchEvent()方法中处理此次事件。

拦截流程：其实这跟事件往外层view传递的流程差不多：

>onInterceptTouchEvent()方法返回true，这会导致不会走addTouchTarget()方法，从而就不会给ViewGroup的成员变量mFirstTouchTarget（TouchTarget类型）赋值，即mFirstTouchTarget == null，这样话就在dispatchTouchEvent()方法中走到了dispatchTransformedTouchEvent(…,null,…),此处的null，指的是child变量是空的，那这样的话，就到super.dispatchTouchEvent()方法了.........(后面请看上面流程图)；

最后此次事件在ViewGroup的onTouch()方法或者onTouchEvent()方法中处理；

我们可以在onInterceptTouchEvent()方法中拦截每一个touch事件：ACTION_DOWN、ACTION_MOVE、ACTION_UP等；

**注意：**

DOWN、MOVE 、UP 事件是依次发生的，如果拦截了前面的，后面也就被拦截了；如，拦截了DOWN，那MOVE、UP也就被拦截了；没有拦截DOWN，但是把MOVE拦截了，那UP也就被拦截了；

####4.2 内部拦截法

getParent().requestDisallowInterceptTouchEvent(true)，禁止父类拦截事件；此方法优先级更高。

getParent() 其实获取的就是该 View 的外层ViewGroup，requestDisallowInterceptTouchEvent() 的方法实现：

```
  @Override
    public void requestDisallowInterceptTouchEvent(boolean disallowIntercept) {

        if (disallowIntercept == ((mGroupFlags & FLAG_DISALLOW_INTERCEPT) != 0)) {
            // We're already in this state, assume our ancestors are too
            return;
        }

        if (disallowIntercept) {
            mGroupFlags |= FLAG_DISALLOW_INTERCEPT;
        } else {
            mGroupFlags &= ~FLAG_DISALLOW_INTERCEPT;
        }

        // Pass it up to our parent
        if (mParent != null) {
            mParent.requestDisallowInterceptTouchEvent(disallowIntercept);
        }
    }
```

在ViweGroup#dispatchTouchEvent() 方法中时先判断 `mGroupFlags` 标志位，然后才有可能调用 `onInterceptTouchEvent()` 方法。