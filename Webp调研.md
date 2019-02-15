##Webp调研

###一、概述
[参考1](https://developers.google.com/speed/webp/docs/cwebp)

[参考2](https://developer.android.com/guide/topics/media/media-formats)

**`webp`对于`android`版本号的要求：**

![webp_support](images/webp_support_api.png)

* `api >= 18`: 对于`webp`完全支持，包括半透明的`webp`图；
* `18 > api >= 16`: 只支持完全不透明的`webp`图，如果**强行**加载了半透明的`webp`图，会显示空白，不会崩溃；
* `api < 16`: 不支持`webp`图。 

Webp支持静态图，也支持动态图（序列帧）。
####带来的好处：
#####1.图片更小
* 实测1：壁纸图片，目前-`67.9M`，转换后-`35.8M`，`52.72%`；
* 实测2：emoji图，目前-`410.4M`，转换后-`183.3M`，`44.66%`;
* 实测2：包体积
![apk](images/apk_size.png)
* 官方：比相同质量的`jpeg`格式的图片小`25%～34%`。

#####2.webp动态图比gif更小、比lottie性能更好？？
* `gif`有锯齿，`webp`没有锯齿
*  .......

####缺点：
**官方：**目前`webp`与`jpg`相比较，编码速度慢10倍，解码速度慢1.5倍，但是由于减少了文件体积，缩短了加载的时间，实际上文件的渲染速度反而变快了。

####风险：
#####1. `Glide`不支持`webp`动画加载，需要增加第三方库支持`webp`动画，不知道对Android手机的支持度如何？？？
* `com.zlc.glide:webpdecoder:1.3.4.8.0` // `4.8.0`是`Glide`的版本号，Mac磁盘占用 = 868KB
* `com.facebook.fresco:animated-webp:1.9.0` // Mac磁盘占用 = 12KB，但是需要额外添加一些代码，见下方：**`webp`动画加载方式**

#####2. 由于`api-16`不支持半透明的`webp`图片，所以我们可以采取以下三种方案：
* 把`minSdkVersion`升至`18`；**（推荐方案）**
* 寻找兼容方案；
* 容忍这个bug，只是显示不出，不会崩溃（还需要测试）。

###二、安装`webp`转换工具
**1. Mac-命令行：**
 
 ```
 //通过此方法安装的webp中没有gif2webp命令
 brew install webp
 ```
 
**2. 下载地址**

[webp download](https://storage.googleapis.com/downloads.webmproject.org/releases/webp/index.html)

###三、转换方法

####1. 命令行

* 有损压缩：

```
//-q 压缩系数0～100，100代表同等质量，并不是无损
cwebp -q 80 welcome_set_as_default_bg.jpg -o cc.webp
```

* 无损压缩

```sudo
// -lossless 无损压缩
cwebp -lossless wallpaper_thumbnail_2.jpg -o yyy.webp
``` 

* `webp`动画

```
webpmux.....
```

* `webp`图片转换shell脚本，批量转换：

```
#!/usr/bin/env bash
echo "Please enter file folder path"
read fileFolderPath
mkdir $fileFolderPath/webp/
for file in $fileFolderPath/*
do
	if [[ -d $file ]]; then
		echo $file "是一个文件夹"
	else
		echo $file
		fullname=$(basename $file)
		filename=$(echo $fullname | cut -d . -f1)
		echo $filename
		cwebp -q 75 $file -o $fileFolderPath/webp/$filename.webp
	fi
done

echo "Cwebp images successfully!!!"
```

* `webp`动画转换脚本：

```
#!/usr/bin/env bash
echo "Please enter file folder path"
read fileFolderPath
mkdir $fileFolderPath/webp
anim=""
for file in $fileFolderPath/*
do
	if [[ -d $file ]]; then
		echo $file "是一个文件夹"
	else
		echo $file
		fullname=$(basename $file)
		filename=$(echo $fullname | cut -d . -f1)
		echo $filename
		if [[ ${file##*.} != "webp" ]]; then
			cwebp -q 75 $file -o $fileFolderPath/webp/$filename.webp
			anim=$anim"-frame "$fileFolderPath/webp/$filename.webp" +45+0+0+0-b "
		else 
			anim=$anim"-frame "$file" +45+0+0+0-b "
		fi
	fi
done
mkdir $fileFolderPath/webp/anim
echo "---------webpmux command: " $anim
webpmux $anim -loop 0 -o $fileFolderPath/webp/anim/anim.webp
```
####2. Android Studio自带工具

**支持单张图片转换，也支持文件夹批量转换。**
![webp](images/android_studio_webp.png)

####3. 第三方工具: xnConvert

**`App Store` 就可以搜到，免费的。支持单张图片转换，也支持文件夹批量转换。**
![webp](images/xnConvert_webp_0.png)
![webp](images/xnConvert_webp.png)

###四、`webp`图片以及动画的加载方式
####1. `webp`图片的加载方式
```
//与png、jpg一样，webp图片放在drwable文件夹下
imageView.setImageResource(R.drawable.webp_format)
```

####2. `webp`动画的加载方式
1. `Glide`库 + 第三方库`webpdecoder`：
   * `com.zlc.glide:webpdecoder:1.3.4.8.0` // `4.8.0`是`Glide`的版本号，Mac磁盘占用内存 = 868KB

   ```
//webp动画文件需放在assets文件夹下
GlideApp.with(this)
        .load("file:///android_asset/anim.webp")
        .into(imageView);
   ```

2. `Glide`库 + `fresco：animated-webp`库：

    [参考GlideWebpSupport](https://github.com/roths/GlideWebpSupport)
    * `com.facebook.fresco:animated-webp:1.9.0` // Mac磁盘占用内存 = 12KB

    1. 添加五个类，见参考
    2. 在`Application#onCreate()`方法中添加如下代码：
    
       ```
        ResourceDecoder decoder = new WebpResourceDecoder(this);
        ResourceDecoder byteDecoder = new WebpBytebufferDecoder(this);
        // use prepend() avoid intercept by default decoder
        Glide.get(this).getRegistry()
                .prepend(InputStream.class, Drawable.class, decoder)
                .prepend(ByteBuffer.class, Drawable.class, byteDecoder);
       ```
    3. 加载`webp`动画
    
       ```
       //webp动画文件需放在assets文件夹下
       GlideApp.with(this)
               .load("file:///android_asset/anim.webp")
               .into(imageView);
       ```
       
3. `fresco`库：
