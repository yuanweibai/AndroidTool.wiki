##Android 中各种 ID

 
###一、IMEI

IMEI是国际移动设备识别码，一串**15位的号码**，每部通过正规渠道销售的 GSM 手机均有唯一的 IMEI 码。IMEI 码由 GSMA 协会统一规划，并授权各地区组织进行分配，一般由运营商存储在 SIM 卡中。

####1. IOS体系下：无法获取
 在IOS5.0以后，苹果官方就屏蔽了获取IMEI号的接口，因此后续版本的苹果设备都无法获取到IMEI号。

####2. Andriod体系下：可以获取

Andriod的手机设备是允许开发者获取IMEI号的，但是需要权限，如下：

**权限: `READ_PHONE_STATE`** 

```
 <uses-permissionandroid:name="android.permission.READ_PHONE_STATE" />
```
在 `Android 6.0` 及其以上，需要动态申请此权限。

**获取 IMEI 的方法：**

`Android 8.0` 及其以上废弃 `getDeviceId()` 方法，提供的新的方法 `getImei()`，如下：

```
private String getIMEI(Context context) {
    TelephonyManager tm = (TelephonyManager) context.getSystemService(Service.TELEPHONY_SERVICE);
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        return tm.getImei();
    } else {
        return tm.getDeviceId();
    }
}
```

####3. IMEI 是一串 15 位的号码，如：

> 359881030314356 

####4. Android 10 及其以上无法获取 IMEI

从 `Android 10` 开始，应用必须具有 `READ_PRIVILEGED_PHONE_STATE` 特许权限才能访问设备的不可重置标识符（包含 IMEI 和序列号）。

因此在 `Android 10` 及其以上我们使用 `OAID` 代替 `IMEI`。

[OAID 集成方法](http://www.msa-alliance.cn/col.jsp?id=120)

**OAID 格式：**

华为：`1fe9a970-efbb-29e0-0bdd-f5dbbf751ab5`

其他：

> 8774898dd1981210
> 
> f858df44b3e51a94fa123daee42264b48b83e757e279c0c661d35bfa2bc36199
> 
> C42D5A6BE4834B3C862066B0084DB3E223ff817c33a4d12a4579bf3e46704862


###二、Andriod_ID

在设备首次启动时，系统会随机生成一个 64 位的数字，并把这个数字以 16 进制字符串的形式保存下来，这个 16 进制的字符串就是 `ANDROID_ID`，当设备被恢复出厂设置后该值会被重置。

```
String ANDROID_ID = Settings.System.getString(getContentResolver(),Settings.System.ANDROID_ID);
```

**`Android_Id` 的格式：** 16进制的字符串

>9774d56d682e549c

**缺点：**

1. 设备刷机wipe数据或恢复出厂设置时ANDROID_ID值会被重置。

2. 现在网上已有修改设备ANDROID_ID值的APP应用。

3. 某些厂商定制的系统可能会导致不同的设备产生相同的ANDROID_ID。

4. 某些厂商定制的系统可能导致设备返回ANDROID_ID值为空。

5. CDMA设备，ANDROID_ID和DeviceId返回的值相同


###三、UUID

`UUID` 是 `Universally Unique Identifier` 的缩写，它是在一定的范围内（从特定的名字空间到全球）唯一的机器生成的标识符。

**UUID 的获取方法：**

```
UUID.randomUUID().toString()
```

**UUID 格式：**

1个UUID是1个16字节（128位）的数字；

1个UUID被连字符分为五段，形式为8-4-4-4-12的32个字符。

其中的字母是16进制表示，大小写无关，如下：

```
123e4567-e89b-12d3-a456-426655440000
```


###三、IDFA

苹果和Google针对移动设备推出的 广告标识符

####1. IOS体系下：可以获取
 在IOS6.0以后版本均可以正常获取IDFA，但手机用户可以手动还原 以及 手动禁止获取（手动关闭广告追踪，目前关闭的用户占比较小）。

####2. Andriod体系下：受限获取
 其实在Andriod2.3以后，Google也学苹果推出了IDFA，用于跟踪广告的唯一标识，功能基本上与苹果的IDFA是一样一样的。但是Google的这个IDFA是需要基于Google Play等基础APP的，在国内环境下，Google的这些基础APP要么无法访问使用，要么被手机厂商直接去掉了，因此Android手机上的IDFA在国内没有起到唯一ID的作用。


###四、UDID

原苹果设备的唯一识别ID，它是40个字符组成。
1、IOS体系下：无法获取 在IOS旧版本可以使用，但在IOS7.0以后版本苹果停用了此ID，新版都无法获取。
2、Andriod体系下：无法获取 Andriod体系没有这个ID。


###四、MAC

MAC是指无线网卡地址。

####1、IOS体系下：无法获取
 在IOS7.0以后版本IOS设备无法获取到MAC（准确说是会返回一个固定值的MAC，不具有唯一性）。

####2、Andriod体系下：可以获取
 APP的开发者可以主动获取当前Andriod手机的MAC地址，另外 如果是通过 WIFI上网 或者 WIFI AP 探针 也都可以获取到当前设备的MAC地址。




六、其它 IDFV、openUDID、UUID
IDFV 是苹果设备给单个APP自身用于追踪用户的唯一ID，这个IDFV在一个APP内是唯一的，跨APP就不唯一了，因此只能用于单个APP自身用于追踪用户行为。
openUDID 是非官方提供的API，在IOS和Andriod体系下都可以使用，效果一般，有部分公司也会使用这个ID。
UUID由于Andriod体系ID确实太复杂了，所以还有厂商会根据UUID生成标准在APP中生成UUID来使用。
无论是苹果还是Google，都越来越注重用户隐私的保护。因此可以看到，只要是涉及到 设备的唯一性且不可更改性的ID，都慢慢的不会苹果/Google推荐使用，例如 MAC地址、UDID等，都是与设备永久性绑定，一旦泄漏涉嫌侵犯用户隐私的。所以现在厂商都开始推各类的 广告ID，例如 IDFA，可用于追踪广告，也可由用户自主设置。


目前，在国内，Android设备主要还是以 IMEI 为主，IOS设备主要以 IDFA 为主。
 
