##Android 属性动画的原理

[参考](https://www.jianshu.com/p/b0e7c92ecb43)

`Android`平台实现动画方式很多，常见的三种如下：

- 属性动画
- 补间动画
- 帧动画

目前常用的就是**属性动画**，当然我们还可以通过`View#scrollTo()`、`View#scrollBy()`、`View#layout()`等方法也可实现简单的动画。

也可使用第三方控件，如：[Lottie](https://airbnb.design/lottie/)、GIF、Webp动画、视频等。

###一、属性动画原理

```
ObjectAnimator
        .ofFloat(button, "alpha", 0.0f, 1.0f)
        .setDuration(5000)
        .start();
```

上述是最简单的使用方式了。

详细原理请查看原理图，如下：

[ObjectAnimator原理图](images/ObjectAnimator.jpg)

####1. ObjectAnimator和ValueAnimator

`ObjectAnimator`继承自`ValueAnimator`，`ValueAnimator`实现了`AnimationHandler#AnimationFrameCallback`接口；`ValueAnimator#mValues`是用于保存`PropertyValuesHolder`对象的。

**`fraction` 表示动画进度。**

**共同点：**

1. 通过`Duration`计算进度`fraction`；
2. 通过插值器来计算对应的进度`fraction`；
3. 都是通过`PropertyValuesHolder`计算对应的属性值。

**不同点：**

1. `ObjectAnimator`是通过`PropertyValuesHolder`更新属性的，而`ValueAnimator`是通过`AnimatorUpdateListener#onAnimationUpdate()`更新属性的。

####2. PropertyValuesHolder

**作用：**

1. 通过`KeyframeSet`计算当前属性值；
2. 更新`target`的属性；
3. 初始化估值器；
4. 获取关键帧等。

####3. KeyframeSet和Keyframe

`KeyframeSet`实现了`Keyframes`接口；

**`KeyframeSet`的作用：**

1. 创建并保存关键帧`Keyframe`；
2. 根据进度`fraction`计算属性值；

如：`ObjectAnimator#ofFloat(button,"alpah",0f,0.8f,0.4f)`，那就有三个关键帧；
如：`ObjectAnimator#ofFloat(button,"alpah",0.8f)`，那就有两个关键帧：开始帧与结束帧；

`Keyframe`代表一个关键帧，如`FloatKeyframe`继承自`Keyframe`，主要用于保存关键值：此帧播放的时间点、属性值、属性值的类型等。

####4. AnimationHandler

`AnimationHandler`是一个单例，所有正在执行、延迟执行的属性动画都保存此对象的`mAnimationCallbacks`集合中，它起到一个管理、传达的作用；

`mAnimationCallbacks`是一个很重要的变量，它保存的是`AnimationHandler#AnimationFrameCallback`对象，而`ValueAnimator`就是实现了此接口；

当`mAnimationCallbacks`为空时，`Choreographer`就不会工作了，当再次添加`AnimationFrameCallback`对象时，`Choreographer`就又开始工作，直到`mAnimationCallbacks`再次变为空。

####5. Choreographer

`Choreographer`是一个单例，作用就相当于一个动画进度管理者，它内部定义了Handler，动画一旦触发，它就会通过Handler发送消息来一帧一帧的更新，每更新完一帧，就发送一条消息来更新下一帧，**两帧之间间隔至少10ms**。

###二、补间动画

```
/**
 * 1. fromXDelta ：视图在水平方向x 移动的起始值
 * 2. toXDelta ：视图在水平方向x 移动的结束值
 * 3. fromYDelta ：视图在竖直方向y 移动的起始值
 * 4. toYDelta：视图在竖直方向y 移动的结束值
 */
Animation translateAnimation = new TranslateAnimation(0，500，0，500);
translateAnimation.setDuration(3000);
mButton.startAnimation(translateAnimation);
```
上述是最简单的实现了。




