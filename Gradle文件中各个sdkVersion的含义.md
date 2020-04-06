## Gradle文件中各个sdkVersion的含义

### CompileSdkVersion

`CompileSdkVersion` 是指编译程序的 `Android sdk` 版本。

更新 `CompileSdkVersion` 后，可能会出现新的编译警告等（这些警告应该及时修复），但是并不会改变 `app` 运行时的行为，即 `CompileSdkVersion` 只是用于程序编译期。

强烈推荐使用最新的 `sdk` 进行编译，这样可以在编译期就能发现一些警告、弃用的 API 等。

**备注：**如果使用 `Support Library`，则其版本号必须小于等于 `CompileSdkVersion`，如 `com.android.support:appcompat-v7:26.1.0`，则 `CompileSdkVersion` 至少是 26；通常，新版的 `Support Library` 随着新的系统版本发布而发布，主要是为系统新增的 `API` 和新特性提供兼容性支持。

### MinSdkVersion

`MinSdkVersion` 是指该程序可以正常运行的手机的最低 sdk 版本号，即低于 `MinSdkVersion` 版本的手机上无法安装此程序。

`MinSdkVersion` 是 `Google Play` 商店用来判断用户是否可以安装此 app 的标志之一。

可以参考当前的 [`Android` 分布统计](https://developer.android.com/about/dashboards/) 来决定要不要升级 `MinSdkVersion`，主要是看一看有没有必要再支持当前的 `MinSdkVersion` 版本的手机了。

**备注：**当项目中使用第三方库的时候，要保证我们自己项目中的 `MinSdkVersion` 要大于等于第三方库的，这样才能保证第三方库运行正常。

### TargetSdkVersion (向前兼容)

参考 [`Android TargetSdkVersion` 原理](https://www.race604.com/android-targetsdkversion/)​

`TargetSdkVersion` 是 `Android` 系统提供向前兼容的主要手段。

**向前兼容:**

随着 `Android` 系统的升级，出现新的 `API` 和新的特性，`TargetSdkVersion` 保证了老 `API` 运行在新 `API` 的机子上保持了老 `API` 的行为，而不是新 `API` 的行为特性；运行在小于 `TargetSdkVersion` 的机子上就以当前机子的 `API` 为准。

如：当 `TargetSdkVersion = 21`，且此 `app` 运行在 `api = 23` 的 `Android` 机子上时，此`app` 的行为还是 `api = 21` 的行为，我们都知道 `api 23` 的手机上需要动态获取权限，但是我们只要保证 `TargetSdkVersion` 小于 `23`，就不需要动态获取权限，还是跟之前一样，只要在 `AndroidManifest.xml` 文件中申明权限就行了。

当 `TargetSdkVersion = 23` 时，此时运行在大于等于 `23` 的机子上需要动态申请权限，运行在小于 `23` 的机子上就不需要动态申请权限，在 `AndroidManifest.xml` 注册就可以了。

### BuildToolsVersion

构建工具的版本号，主要包括打包工具aapt、dx等，工具的目录位于 < sdk 路径>/build-tools/。