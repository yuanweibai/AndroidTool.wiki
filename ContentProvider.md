##ContentProvider

###四、4月9号

####1. ContentProvider与Application的启动顺序
![hhh](images/ContentProviderAndApplication.jpg)

如上图所示，首先创建`Application`并调用其`attachBaseContext(Context context)`方法，我们可以通过重写此方法来获取`Context`对象，然后再创建所有的`ContentProvider`，并调用其`onCreate()`方法，最后再调用`Application#onCreate()`方法。

**疑问：**

有时候会遇到一些问题，貌似就是因为`Application#onCreate()`方法在`ContentProvider#onCreate()`之前执行所导致的？？？