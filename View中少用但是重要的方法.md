##View 中少用但是重要的方法
###一、setPivotX()、setPivotY()
通过`setPivotX()`、`setPivotY()`可以设置`View`的旋转和缩放中心，默认`View`的旋转和缩放中心是此`View`的**中心点**。

**这两个方法对应坐标的原点是该`View`的左上角**，因此计算`setPivotX()`、`setPivotY()`对应的值时，应以该`View`的左上角的坐标为原点（0，0）进行计算。