## 壁纸设置原理

1. 静态/动态壁纸设置流程
2. 动态壁纸常见问题

[基于android api-23](https://android.googlesource.com/platform/packages/wallpapers/LivePicker/+/android-6.0.0_r23/src/com/android/wallpaper/livepicker)

###一、前提条件
1. 设置壁纸的权限(**此权限为一般权限，静态和动态壁纸都需要此权限**):
```
<uses-permission android:name="android.permission.SET_WALLPAPER" />
```

###二、动态壁纸的设置
![liveWallpaper](images/LiveWallpaper/live_wallpaper_0.png)

通过一个`action`启动一个系统的`activity`，来设置动态壁纸，代码如下：

```
 Intent intent = new Intent();
 intent.setAction(WallpaperManager.ACTION_CHANGE_LIVE_WALLPAPER);
 intent.putExtra(WallpaperManager.EXTRA_LIVE_WALLPAPER_COMPONENT,
                    new ComponentName(context.getApplicationContext(), LiveWallpaperService.class));
activity.startActivityForResult(intent, requestCode);
```
**备注：**

1. `action`: `WallpaperManager.ACTION_CHANGE_LIVE_WALLPAPER`
2. 需要传递一个`service`类型的`Component`，此`LiveWallpaperService`是自定义的，且继承`WallpaperService`

####Service的创建
**注册：**

在`AndroidManifest.xml`中注册，代码如下:

```
<service
    android:name=".service.LiveWallpaperService"
    android:label="@string/wallpaper_name" //有无都行
    android:permission="android.permission.BIND_WALLPAPER" //此权限必须要有，否则会导致动态壁纸设置失败，但是可以预览
    >
    <intent-filter>
        <action android:name="android.service.wallpaper.WallpaperService" />
    </intent-filter>
    
    //如果没有此meta-data，就不能预览，更不能设置了
    <meta-data
        android:name="android.service.wallpaper"
        android:resource="@xml/my_wallpaper" />
    </service>
```
上述除了`android:label`其他的必须都要有。

此`service`是提供给系统使用的，所以其`android:exported`属性应该为`true`,上述虽然没有设置，但是只要有`<intent-filter>`,就默认是`true`,否则默认是`false`。

此`service`中有一个`meta-data`,用于配置一些额外的信息，具体请看`my_wallpaper.xml`:

```
<?xml version="1.0" encoding="utf-8"?>
<wallpaper xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/wallpaper_name" //有无都行
    
    //此属性会导致动态壁纸预览页多一个设置按钮，点击就会跳转至此activity
    android:settingsActivity="com.coolspan.livewallpaper.ui.SettingActivity"
    
    android:thumbnail="@mipmap/ic_launcher" //有无都行
     />
```
上述文件必须放在`xml`文件夹中，即在`res`路径下新建一个`xml`的文件夹；

此文件可以是一个空文件，即`wallpaper`标签内不包含任何属性。

**新建LiveWallpaperService**

```
public class LiveWallpaperService extends WallpaperService {

    private Context context;

    private LiveWallpaperEngine liveWallpaperEngine;

    @Override
    public Engine onCreateEngine() {
        context = this;
        liveWallpaperEngine = new LiveWallpaperEngine();
        return liveWallpaperEngine;
    }
}
```
可以发现关键在于`LiveWallpaperEngine`的实现；




















