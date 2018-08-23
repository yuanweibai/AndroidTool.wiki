## Android 四种启动模式
`Android` 四大组件中，只有 `Activity` 具有该属性，其他的没有。

任务栈是存放 `Activity` 的容器，一个应用可以拥有多个任务栈，是否在同一个任务栈，是由两个属性决定的：

1. 启动模式：`launchMode`
2. 关联: `taskAffinity`

**备注：**

- `Activity` 是否在同一个任务栈，跟是否在同一个进程是没有关系的。（不管是私有进程，还是全局进程）
 
### 一、[taskAffinity](https://developer.android.com/guide/topics/manifest/activity-element?hl=zh-cn#aff)
同一个应用中，默认 `taskAffinity`是一样的，都是包名，即具有关联性；除非单独指定一个值（字符串），这就没有关联了。

`taskAffinity` 值的规范：xxx.yyy，如果设置为xxx，就会导致该应用安装不上，提示错误：

> Installation failed with message INSTALL_PARSE_FAILED_MANIFEST_MALFORMED. It is possible that this issue is resolved by uninstalling an existing version of the apk if it is present, and then re-installing.

### 二、在一个应用中新起一个进程
`android:process=` ，如果是冒号（":"）开头，则是私有进程，如果是小写字母开头，则是全局进程；

设置全局进程时，值的规范是 xxx.yyy，如果是xxx，就会导致该应用安装不上，提示错误:

> Installation failed with message INSTALL_PARSE_FAILED_MANIFEST_MALFORMED. It is possible that this issue is resolved by uninstalling an existing version of the apk if it is present, and then re-installing.

### 三、启动模式
####1. standard (默认模式)
存放位置跟 `taskAffinity` 没有关系；

首先是判断启动该 `Activity` 的 `Activity` 的启动模式，如果是 `singleInstance`，则继续往前找，直到找到启动模式不是 `singleInstance` 的 `Activity`（假设此 `Activity` 是 `Activity_C`）,然后才开始以下操作：

- 新建一个该 `Activity` 实例，放在 `Activity_C` 所在任务栈的栈顶。

####2. singleTop
存放位置跟 `taskAffinity` 没有关系；

首先是判断启动该 `Activity` 的 `Activity` 的启动模式，如果是 `singleInstance`，则继续往前找，直到找到启动模式不是 `singleInstance` 的 `Activity`（假设此 `Activity` 是 `Activity_C`）,然后才开始以下判断：

检查 `Activity_C` 所在任务栈的栈顶：

- 如果是该 `Activity` 的实例，则复用该 `Activity` 的实例，且通过调用其 `onNewIntent()` 方法向其传 `Intent` 对象；
- 如果不是该 `Activity` 的实例，则新建一个该 `Activity` 的实例，放在 `Activity_C` 所在任务栈的栈顶；

####3. singleTask
首先是判断启动该 `Activity` 的 `Activity` 的启动模式，如果是 `singleInstance`，则继续往前找，直到找到启动模式不是 `singleInstance` 的 `Activity`（假设此 `Activity` 是 `Activity_C`）,然后才开始以下判断：

检查 `Activity_C` 所在任务栈中是否存在该 `Activity` 的实例：

- 存在该 `Activity` 的实例，则先把该 `Activity` 实例之上的任务（其他 `Activity` 实例）从 `Activity_C` 所在任务栈中弹出，然后复用该 `Activity` 实例，且通过调用其 `onNewIntent()` 方法向其传 `Intent` 对象；
- 不存在该 `Activity` 的实例，且该 `Activity` 的 `taskAffinity` 与 `Activity_C` 的 `taskAffinity` 相同，则会新建一个该 `Activity` 的实例，并压入 `Activity_C` 所在的任务栈，放在栈顶；
- 不存在该 `Activity` 的实例，且该 `Activity` 的 `taskAffinity` 与 `Activity_C` 的 `taskAffinity` 不同，则先新建一个任务栈来存放该 `Activity` 的实例。

####4. singleInstance
存放位置跟 `taskAffinity` 没有关系；

首先全局检查，判断是否存在该 `Activity` 的实例，如果有，则复用该 `Activity` 实例，且通过其 `onNewIntent()` 方法向其传 `Intent` 对象；

如果不存在，则新建一个任务栈来存在该 `Activity` 的实例，且该 `Activity` 实例始终是**该任务栈唯一仅有**的成员。

### 四、总结
1. `Activity` 存放在那个任务栈中，跟此 `Activity` 所属的进程没有关系，只跟 `launchModel` 和 `taskAffinity` 有关；
2. 当 `Activity` 的启动模式是 `singleTop` 或者 `singleTask` 的时候，记得必须要重写其 `onNewIntent()` 方法，因为有时候 `Intent` 对象是通过 `onNewIntent()` 方法传递的，**完整的流程：`onNewIntent()` -> `onRestart()` -> `onStart()` -> `onResume()`**;