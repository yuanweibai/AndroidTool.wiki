##Lottie实现原理

###一、概述
1. `LottieAnimationView`: 负责展示动画；
2. `LottieDrawable`: 负责绘制动画；
3. `LottieComposition`: 负责加载动画数据。

###二、加载动画数据

#####1. 重要数据对象

**LottieComposition.java**

```
 private List<Layer> layers; //图层集合
 
 /**
  *动画时长(毫秒)：duration = (endFrame - startFrame)/frameRate * 1000
  */
 private float startFrame;
 private float endFrame;  
 private float frameRate;  
 
 private Map<String, Font> fonts; //？？？
 private SparseArrayCompat<FontCharacter> characters;//？？？
```

**Layer.java**

```
/**
 *1. 
 */
 private final List<ContentModel> shapes;
 private final LayerType layerType;
```


###三、Lottie 性能调优

**耗时行为：**

lottie 存在 merge path。

**解决方案：**

联系设计师，去掉 merge path。