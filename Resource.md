##Resource

###一、控制字体大小

**需求：** 应用内的字体大小**【不随】**系统的调整而调整；

**解决方案：** 在 `Activity` 中重写 `getResources()` 方法，如下：

```
@Override
public Resources getResources() {
    Resources resources = super.getResources();
    Configuration configuration = resources.getConfiguration();
    configuration.fontScale = 1f;
    resources.updateConfiguration(configuration, null);
    return resources;
}
```

