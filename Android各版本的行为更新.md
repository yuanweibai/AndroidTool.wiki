##Android 各版本的行为更新


###Android 11



Android 10: 



Android 9:

不能发送http明文，不过有解决方案，在 Application 中加个配置项就可以了。



Android 8:

加强后台管理，对 BroadcastReceiver 和 service 限制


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



