##Android 各版本的行为更新


###Android 11


#### 当 `targetSdkVersion >= 30` 时

**隐私设置:**

Android 11 引入了一些变更和限制来加强用户隐私保护，其中包括：

- 强制执行分区存储：对外部存储目录的访问仅限于应用专用目录，以及应用已创建的特定类型的媒体。
- 自动重置权限：如果用户几个月未与应用互动，系统会自动重置应用的敏感权限。
- 在后台访问位置信息的权限：用户必须转到系统设置，才能向应用授予在后台访问位置信息的权限。
- 软件包可见性：当应用查询设备上已安装应用的列表时，系统会过滤返回的列表。


### Android 10

#### 当 `targetSdkVersion >= 29` 时

**针对全屏 Intent 的权限变更：**

如果应用以 `Android 10` 或更高版本为目标平台并使用涉及全屏 `intent` 的通知，则必须在应用的清单文件中请求 `USE_FULL_SCREEN_INTENT` 权限。这是普通权限，因此，系统会自动为请求权限的应用授予此权限。

如果以 Android 10 或更高版本为目标平台的应用尝试创建使用全屏 intent 的通知而未请求必要权限，则系统会忽略此全屏 intent 并输出以下日志消息：

```
    Package your-package-name: Use of fullScreenIntent requires the USE_FULL_SCREEN_INTENT permission
```

全屏 Intent 通知：

```
NotificationCompat.Builder builder = new NotificationCompat.Builder(context, CHANNEL_WHATEVER);

    builder.setAutoCancel(true)
             .xxx()
             .setFullScreenIntent(buildPendingIntent(context, intent), true);
```

主要是在 `setFullScreenIntent()` 方法。

#### 无论 `targetSdkVersion` 是多少，只要在 `Android 10` 及其以上的机子

**在后台运行时访问设备位置信息需要权限：**

为了让用户更好地控制应用对位置信息的访问权限，Android 10 引入了 `ACCESS_BACKGROUND_LOCATION` 权限。

与 `ACCESS_FINE_LOCATION` 和 `ACCESS_COARSE_LOCATION` 权限不同，`ACCESS_BACKGROUND_LOCATION` 权限仅会影响应用在后台运行时对位置信息的访问权限。

**针对从后台启动 Activity 的限制：**

**对不可重置的设备标识符实施了限制：**

从 Android 10 开始，应用必须具有 `READ_PRIVILEGED_PHONE_STATE` **特许权限**才能访问设备的不可重置标识符（包含 IMEI 和序列号）。

受影响的方法包括：

```
Build#getSerial();
TelephonyManager#getImei()
TelephonyManager#getDeviceId()
TelephonyManager#getMeid()
TelephonyManager#getSimSerialNumber()
TelephonyManager#getSubscriberId()
```

如果您的应用没有该权限，但您仍尝试查询不可重置标识符的相关信息，则平台的响应会因目标 SDK 版本而异：

- 如果应用以 Android 10 或更高版本为目标平台，则会发生 `SecurityException`。
- 如果应用以 Android 9（API 级别 28）或更低版本为目标平台，则相应方法会返回 null 或占位符数据（如果应用具有 `READ_PHONE_STATE` 权限）。否则，会发生 `SecurityException`。

这就导致我们无法在 `Android 10` 的机子上获取 `imei` 了，因此我们使用 `OAID` 作为唯一标示。

**`onNewIntent()` 方法时机发生变化：**

在 Android 10 以前：onNewIntent() -> onRestart() -> onStart() -> onResume()

在 Android 10 及其以上：onRestart() -> onStart() -> onNewIntent() -> onResume()

### Android 9:

#### 当 `targetSdkVersion >= 28` 时

**前台服务**

如果应用以 Android 9 或更高版本为目标平台并使用前台服务，则必须请求 `FOREGROUND_SERVICE` 权限。这是**普通权限**，因此，系统会自动为请求权限的应用授予此权限。

如果以 Android 9 或更高版本为目标平台的应用尝试创建前台服务且未请求 `FOREGROUND_SERVICE`，则系统会抛出 `SecurityException`。

**默认启用网络传输层安全协议 (TLS)**

不过有解决方案，在 Application 中加个配置项就可以了。

如果您的应用以 Android 9 或更高版本为目标平台，则 `isCleartextTrafficPermitted()` 方法默认返回 false。如果您的应用需要针对特定网域启用明文，则您必须在应用的网络安全配置中，针对这些网域明确将 `cleartextTrafficPermitted` 设置为 true。

也就是说默认情况下，不能发送http明文；如果需要发送，则需要添加网络安全配置，将 `cleartextTrafficPermitted` 设置为 true，如下：

1. 在 `AndroidManifest.xml` 中加入如下信息：

```
<?xml version="1.0" encoding="utf-8"?>
    <manifest ... >
        <application android:networkSecurityConfig="@xml/network_security_config">
            ...
        </application>
</manifest>
```

2. 在 `res/xml` 文件夹下创建 `network_security_config.xml`，如下：

```
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true" />
</network-security-config>
```

具体配置规则可参考[官方网络安全配置](https://developer.android.com/training/articles/security-config?hl=zh-cn)



#### 无论 `targetSdkVersion` 是多少，只要在 `Android 9` 及其以上的机子

**限制访问通话记录**

Android 9 引入 `CALL_LOG` 权限组并将 `READ_CALL_LOG`、`WRITE_CALL_LOG` 和 `PROCESS_OUTGOING_CALLS` 权限移入该组。 在之前的 Android 版本中，这些权限位于 `PHONE` 权限组。

对于需要访问通话敏感信息（如读取通话记录和识别电话号码）的应用，该 `CALL_LOG` 权限组为用户提供了更好的控制和可见性。

如果您的应用需要访问通话记录或者需要处理去电，则您必须向 `CALL_LOG` 权限组明确请求这些权限。 否则会发生 `SecurityException`。

**限制访问电话号码**

在未首先获得 `READ_CALL_LOG` 权限的情况下，除了应用的用例需要的其他权限之外，运行于 `Android 9` 上的应用无法读取电话号码或手机状态。

与来电和去电关联的电话号码可在手机状态广播（比如来电和去电的手机状态广播）中看到，并可通过 `PhoneStateListener` 类访问。 但是，如果没有 `READ_CALL_LOG` 权限，则 `PHONE_STATE_CHANGED` 广播和 `PhoneStateListener` 提供的电话号码字段为空。

要从手机状态中读取电话号码，请根据您的用例更新应用以请求必要的权限：

- 要通过 `PHONE_STATE` `Intent` 操作读取电话号码，同时需要 `READ_CALL_LOG` 权限和 `READ_PHONE_STATE` 权限。
- 要从 `onCallStateChanged()` 中读取电话号码，只需要 `READ_CALL_LOG` 权限。 不需要 `READ_PHONE_STATE` 权限。

**现在强制执行 `FLAG_ACTIVITY_NEW_TASK` 要求**

在 Android 9 中，您不能从非 Activity 环境中启动 Activity，除非您传递 Intent 标志 `FLAG_ACTIVITY_NEW_TASK`。 如果您尝试在不传递此标志的情况下启动 Activity，则该 Activity 不会启动，系统会在日志中输出一则消息。

注：在 Android 7.0（API 级别 24）之前，标志要求一直是期望的行为并被强制执行。 Android 7.0 中的一个错误会临时阻止实施标志要求。


### Android 8:

#### 当 `targetSdkVersion >= 26` 时

**悬浮窗（WindowManager）**

无法使用的窗口类型：

- `TYPE_PHONE`
- `TYPE_PRIORITY_PHONE`
- `TYPE_SYSTEM_ALERT`
- `TYPE_SYSTEM_OVERLAY`
- `TYPE_SYSTEM_ERROR`

相反，应用必须使用 `TYPE_APPLICATION_OVERLAY` 的新窗口类型，新窗口类型的特性：

- 应用的提醒窗口始终显示在状态栏和输入法等关键系统窗口的下面。
- 系统可以移动使用 `TYPE_APPLICATION_OVERLAY` 窗口类型的窗口或调整其大小，以改善屏幕显示效果。
- 通过打开通知栏，用户可以访问设置来阻止应用显示使用 `TYPE_APPLICATION_OVERLAY` 窗口类型显示的提醒窗口。

**权限**

在 Android 8.0 之前，如果应用在运行时请求权限并且被授予该权限，系统会错误地将属于同一权限组并且在清单中注册的其他权限也一起授予应用。

对于针对 Android 8.0 的应用，此行为已被纠正。系统只会授予应用明确请求的权限。然而，一旦用户为应用授予某个权限，则所有后续对该权限组中权限的请求都将被自动批准。

例如，假设某个应用在其清单中列出 `READ_EXTERNAL_STORAGE` 和 `WRITE_EXTERNAL_STORAGE`。应用请求 `READ_EXTERNAL_STORAGE`，并且用户授予了该权限。如果该应用针对的是 API 级别 24 或更低级别，系统还会同时授予 `WRITE_EXTERNAL_STORAGE`，因为该权限也属于同一 `STORAGE` 权限组并且也在清单中注册过。如果该应用针对的是 Android 8.0，则系统此时仅会授予 `READ_EXTERNAL_STORAGE`；不过，如果该应用后来又请求 `WRITE_EXTERNAL_STORAGE`，则系统会立即授予该权限，而不会提示用户。

#### 无论 `targetSdkVersion` 是多少，只要在 `Android 8` 及其以上的机子

为提高电池续航时间，对 BroadcastReceiver 和 service 进行了一系列限制；且降低了后台应用接收位置更新的频率。

- 要创建一个后台服务，不能使用 `startService()` 方法了，否则会抛出异常；需要使用 `startForegroundService()` 方法；
- 应用无法使用其清单注册大部分隐式广播，当前应用的广播除外（即，发送广播的时候指定了该应用的包名）。

`Android 8.0` 对网络连接和 HTTP(S) 连接行为做出了以下变更:

- 无正文的 OPTIONS 请求具有 Content-Length: 0 标头。之前，这些请求没有 Content-Length 标头。


### Android 7

#### 当 `targetSdkVersion >= 24` 时

1. 应用不会收到 `CONNECTIVITY_ACTION` 广播，此广播是监听网络切换，如 WIFI 与 移动数据之间切换时，就会发送此广播；在前台运行的应用如果使用 BroadcastReceiver 请求接收通知，则仍可以在主线程中侦听 `CONNECTIVITY_CHANGE`。
2. `DownloadManager` 不再按文件名分享私人存储的文件。旧版应用在访问 `COLUMN_LOCAL_FILENAME` 时可能出现无法访问的路径，会触发 `SecurityException`。访问方式应是使用`ContentResolver.openFileDescriptor()`。

#### 无论 `targetSdkVersion` 是多少，只要在 `Android 7` 及其以上的机子

1. 应用无法发送或接收 `ACTION_NEW_PICTURE` 或 `ACTION_NEW_VIDEO` 广播；
2. 应用私有目录被限制访问，应用间共享文件也被限制，**只能通过 `FileProvider` 去访问**；


### Android 6

#### 当 `targetSdkVersion >= 23` 时

**危险权限需要动态申请：**

在 `Android 6.0` 及其以上的机型，不仅在 `AndroidManifest.xml` 中指定需要的权限，而且危险权限需要动态申请。方法如下：

**`ContextCompat.java`** 提供检查权限是否已获取的方法，如下：

```
/**
     * Determine whether <em>you</em> have been granted a particular permission.
     *
     * @param permission The name of the permission being checked.
     *
     * @return {@link android.content.pm.PackageManager#PERMISSION_GRANTED} if you have the
     * permission, or {@link android.content.pm.PackageManager#PERMISSION_DENIED} if not.
     *
     * @see android.content.pm.PackageManager#checkPermission(String, String)
     */
    public static int checkSelfPermission(@NonNull Context context, @NonNull String permission) {
        if (permission == null) {
            throw new IllegalArgumentException("permission is null");
        }

        return context.checkPermission(permission, android.os.Process.myPid(), Process.myUid());
    }
```

**`Activity.java`** 提供请求权限的方法，有两个方法都可以请求权限；如下：

```
    public boolean shouldShowRequestPermissionRationale(@NonNull String permission) {
        return getPackageManager().shouldShowRequestPermissionRationale(permission);
    }
    
     public final void requestPermissions(@NonNull String[] permissions, int requestCode) {
        if (requestCode < 0) {
            throw new IllegalArgumentException("requestCode should be >= 0");
        }
        if (mHasCurrentPermissionsRequest) {
            Log.w(TAG, "Can request only one set of permissions at a time");
            // Dispatch the callback with empty arrays which means a cancellation.
            onRequestPermissionsResult(requestCode, new String[0], new int[0]);
            return;
        }
        Intent intent = getPackageManager().buildRequestPermissionsIntent(permissions);
        startActivityForResult(REQUEST_PERMISSIONS_WHO_PREFIX, intent, requestCode, null);
        mHasCurrentPermissionsRequest = true;
    }
```

#### 当 `targetSdkVersion < 23` 时

在任何版本的机子上，不需要动态申请权限，只需要在 `AndroidManifest.xml` 中指定权限就可以了。

#### 无论 `targetSdkVersion` 是多少，只要在 `Android 6.0` 及其以上的机子

1. 取消支持 Apache HTTP 客户端
2. 硬件标识符访问权，如 获取 `Mac` 地址的方法变了



