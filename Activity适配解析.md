# Android适配解析

## _Di Wu_

## _iHandy Inc_ ##

## 2017.1.5 ##

---

# 来源

- 官方文档 + 测试总结 + 实践 + blog
- Andorid 源码分析总结

# 一.为什么要进行屏幕适配

## 1.Android设备分布数据
&#160; &#160; &#160;&#160;2012年到2014年支持Android设备的种类从3997增长到18796(数据比较老)。同时各大厂商定制的屏幕尺寸也非常多。这将非常不利于我们进行屏幕适配。这要求我们必须掌握屏幕适配技能，以便使我们的app可以适用于不同屏幕尺寸的设备上。

![inline 100%](images/1.png)

## 2.Air Launcher用户设备分布数据

![inline 100%](images/2.png)

## 3.Google Play商店Android设备屏幕尺寸统计：
![inline 100%](images/18.png)

## 4.主流屏幕数据
&#160; &#160; &#160;&#160;从以上数据可以看出，主流的分辨率是前六种：1280×720、1920×1080、800×480、854×480、960×540、1184×720

# 二. 核心概念与单位详解
首先介绍几个在Android屏幕适配上非常重要的名词 :</br>
###<b>1. 什么是屏幕尺寸、屏幕分辨率?</b>
- <b>屏幕尺寸</b></br>是指屏幕对角测量的实际物理尺寸,单位是英寸，1英寸=2.54厘米;为简便起见，Android 将所有实际屏幕尺寸分组为四种通用尺寸：小、 正常、大和超大。</br></br>
- <b>屏幕分辨率</b></br>是指在横纵向上的像素点数，屏幕上物理像素的总数, 单位是px，1px=1像素点，一般是纵向像素横向像素，如1280×720；
<br><b>VGA：</b>Video Graphics Array，即：显示绘图矩阵，相当于640×480 像素；
<br><b>HVGA：</b>Half-size VGA，即：VGA的一半，分辨率为480×320，像三星盖世Ace S5830就是使用这分辨率；
<br><b>QVGA：</b>Quarter VGA，即：VGA的四分之一，分辨率为320×240，一般用于小屏手机 像三星盖世Mini S5570就是使用这分辨率；
<br><b>WQVGA：</b>Wide Quarter VGA，即：扩大的QVGA，分辨率比QVGA高，比VGA低，一般是：400×240，480×272；
WVGA：Wide Video Graphics Array，即：扩大的VGA，分辨率为800×480像素，像三星i9000就是使用这分辨率；
<br><b>FWVGA：</b>Full Wide VGA ，数码产品屏幕材质的一种，VGA的另一种形式，比WVGA分辨率高, 其分辨率为854×480象素(16:9)。

###<b>2. 什么是dp、dip、dpi、sp、px？之间的关系是什么？</b></br>
- <b>dip：</b>Density Independent Pixels（密度无关像素）的缩写。以<b>160dpi</b>为基准，1dp=1px
- <b>dp：</b>在定义UI布局时应使用的虚拟像素单位，用于以密度无关方式表示布局维度或位置。密度无关像素等于160dpi屏幕上的一个物理像素，这是系统为“中”密度屏幕假设的基线密度。在运行时，系统根据使用中屏幕的实际密度按需要以透明方式处理 dp 单位的任何缩放 。dp 单位转换为屏幕像素很简单： px = dp * (dpi / 160)。 例如，在 240 dpi 屏幕上，1 dp 等于 1.5 物理像素。在定义应用的UI时应始终使用dp单位，以确保在不同密度的屏幕上正常显示UI。这个是最常用但也最难理解的尺寸单位。它与“像素密度”密切相关(下面有图例说明)。同dip,在早期的Android版本里多使用dip，后来为了与sp统一就建议使用dp这个名字了。
- <b>dpi：</b>屏幕像素密度的单位，“dot per inch”的缩写，即屏幕物理区域中的像素量,每英寸像素数量。横向和纵向的这个值都是相同的，原因是大部分手机屏幕使用正方形的像素点。像素密度和屏幕尺寸和屏幕分辨率有关。例如， 与“正常”或“高”密度屏幕相比，“低”密度屏幕在给定物理区域的像素较少。为简便起见，Android 将所有屏幕密度分组为六种通用密度： 低、中、高、超高、超超高和超超超高。<br>
六种通用的密度：<br>
ldpi（低）~120dpi<br>
mdpi（中）~160dpi<br>
hdpi（高）~240dpi<br>
xhdpi（超高）~320dpi<br>
xxhdpi（超超高）~480dpi<br>
xxxhdpi（超超超高）~640dpi<br>
通用的尺寸和密度按照基线配置（即正常尺寸和 mdpi（中）密度）排列。 **此基线基于第一代 Android 设备 (T-Mobile G1) 的屏幕配置，该设备采用 HVGA 屏幕（在 Android 1.6 之前，这是 Android 支持的唯一屏幕配置）。**<br>
每种通用的尺寸和密度都涵盖一个实际屏幕尺寸和密度范围。例如，两部都报告正常屏幕尺寸的设备在手动测量时，实际屏幕尺寸和高宽比可能略有不同。类似地，对于两台报告hdpi屏幕密度的设备，其实际像素密度可能略有不同。Android将这些差异抽象概括到应用，使您可以提供为通用尺寸和密度设计的 UI，让系统按需要处理任何最终调整。图1说明不同的尺寸和密度如何粗略归类为不同的尺寸和密度组。<br>
![inline 100%](images/20.png)


![inline 100%](images/3.png)<br>
#####例如：计算Nexus5的屏幕像素密度：
屏幕尺寸：4.95inch、分辨率：1920×1080，屏幕像素密度：445<br>
![inline 100%](images/4.png)<br>
和官方给出的一样，说明我们计算正确。</br></br>
#####Google顺便把手机按照屏幕的密度分了几个档次：
![inline 100%](images/18.png)</br>
- <b>px：</b>像素，物理上的绝对单位。1px代表屏幕上一个物理的像素点；px单位不被建议使用，因为同样100px的图片，在不同手机上显示的实际大小可能不同，如下图所示（图片来自android developer guide，下同）。<br>
![inline 100%](images/5.png)<br>
偶尔用到px的情况，是需要画1像素表格线或阴影线的时候，用其他单位如dp会显得模糊。

- <b>px和dp的换算公式是</b> dp=px / (dpi/160)。
<br>mdpi区间的手机，dp=px
<br>hdpi区间的手机， dp=px/1.5
<br>xhdpi区间的手机，dp=px/2
<br>**xxhdpi区间的手机，dp=px/3**
<br>xxxhdpi区间的手机，dp=px/4

- <b>sp：</b>与缩放无关的抽象像素Scale-Independent Pixels，可以根据文字大小首选项自动进行缩放。Google推荐我们使用12sp以上的大小，通常可以使用12sp，14sp，18sp，22sp，最好不要使用奇数和小数。sp和dp很类似但唯一的区别是，Android系统允许用户自定义文字尺寸大小（小、正常、大、超大等等），当文字尺寸是“正常”时1sp=1dp=0.00625英寸，而当文字尺寸是“大”或“超大”时，1sp>1dp=0.00625英寸。类似我们在windows里调整字体尺寸以后的效果——窗口大小不变，只有文字大小改变。
- <b>ppi</b><br>
我们会经常看到iPad、iPhone是用PPI来表示屏幕密度，小米Pad也是用PPI来表示。
其实对Android而言，DPI等价于PPI(Pixels-Per-Inch)，DPI最早是用于印刷行业，跟PPI还是有本质不同的，Android应该是误用了DPI这个概念。ppi表示显示设备的点密度，dpi表示印刷品点密度。其实我们只要知道在Android设备中，DPI等价于PPI就可以了。
- <b>mm：</b>
即毫米；
- <b>in：</b>
即英寸，1英寸=2.54厘米（约）；
- <b>pt：</b>
1pt=1/72英寸=0.035厘米；
- 不同的手机/平板可能具有不同的像素密度，例如同为4寸手机，有480x320分辨率的也有800x480分辨率的，前者的像素密度就比较低。Android系统定义了多种像素密度：低（120dpi）、中（160dpi）、高（240dpi）和超高（320dpi）等(后面有具体介绍)，它们对应的dp到px的系数分别为0.75、1、1.5和2等，这个系数乘以dp长度就是像素数。例如界面上有一个长度为“80dp”的图片，那么它在240dpi的手机上实际显示为80x1.5=120px，在320dpi的手机上实际显示为80x2=160px。如果你拿这两部手机放在一起对比，会发现这个图片的物理尺寸“差不多”，这就是使用dp作为单位的效果，见下图。
<br>![inline 100%](images/6.png)<br>
- <b>是不是所有android手机的屏幕宽度用dp衡量都是固定值（例如320dp）呢？</b><br>答案是否定的，如果写一个程序画宽度等于320dp的横线，在不同手机上运行，会发现在有些手机上横线比手机屏幕短，有些则比屏幕长，在平板上与手机上相比差别则更加明显。在1080 x 1920(480dpi,1dp = 3px) ==> 360dp x 640dp,在480 x 800(240dpi, 1dp = 1.5px) ==> 320dp x 533dp,在320 x 480(160dpi, 1dp = 1px) ==> 320dp x 480dp，宽高转换成dp是不一样的，也就是说设置同样的dp值在不同分辨率和dpi的手机上显示效果不同，具体例如在1080 x 1920手机上设置180dp宽，占屏幕的一半，在480 x  800和320 x 480的手机上，则超过一半屏幕宽度，这两个手机上一半屏幕宽度为160dp。
<br>![inline 100%](images/7.png)<br>
- 说明：如果A设备的参数为480×320，160dpi，B设置的参数为800×480，240dpi。我们要画出一条和屏幕宽度一样长的直线，如果使用px作为单位，必须在A设备上设置为320px，在B设备上设置480px。但是如果我们使用dp作为单位，由于以160dpi为基准，1dp=1px，所以A设备上设置为320dp就等于屏幕宽度（320px），在B设备上设置为320dp就等于320×（240/160）=480px，即B设备的屏幕宽度。这样，使用dp作为单位就可以实现简单的屏幕适配。这只是一种巧合，也有B设备的像素密度不是这样刚刚好的，就需要我们运用别的屏幕适配技术。
###<b>3. 什么是mdpi、hdpi、xdpi、xxdpi、xxxdpi？如何计算和区分？</b>
用于区分不同的像素密度。
<br>![inline 100%](images/8.jpg)<br>
<br>![inline 100%](images/9.png)<br>
- 在Google官方开发文档中，说明了 mdpi：hdpi：xhdpi：xxhdpi：xxxhdpi=2：3：4：6：8 的尺寸比例进行缩放。例如，一个图标的大小为48×48dp，表示在mdpi上，实际大小为48×48px，在hdpi像素密度上，实际尺寸为mdpi上的1.5倍，即72×72px，以此类推。
# 二. 解决方案-支持各种屏幕尺寸
我们可以通过以下几种方式来支持各种屏幕尺寸：
### 1. 使用wrap_content、math_parent、weight
- wrap_content：根据控件的内容设置控件的尺寸
- math_parent：根据父控件的尺寸大小设置控件的尺寸
- <b>weight：</b>权重，在线性布局中可以使用weight属性设置控件所占的比例
<br><b>公式：所占宽度=原来宽度+剩余空间所占百分比的宽度</b>
一般情况，我们都是设置要进行比例分配的方向的宽度为0dp，然后再用权重进行分配。如下：

```
<Button    
      android:layout_width="0dp"    
      android:layout_height="wrap_content"    
      android:layout_weight="1"    
      android:text="Button1" />
<Button    
     android:layout_width="0dp"    
     android:layout_height="wrap_content"    
     android:layout_weight="2"    
     android:text="Button2" />

```
- 效果为：
<br>![inline 100%](images/10.png)<br>
- 设屏幕宽度为L，根据公式<br>
button1宽度=0+L×1/（1+2）=1/3L<br>
button2宽度=0+L×2/（1+2）=2/3L
但如果设置为match_parent：
```
<Button    
      android:layout_width="match_parent"    
      android:layout_height="wrap_content"    
      android:layout_weight="1"    
      android:text="Button1" />
<Button    
     android:layout_width="match_parent"    
     android:layout_height="wrap_content"    
     android:layout_weight="2"    
     android:text="Button2" />
     ```
- 效果为：
<br>![inline 100%](images/11.png)<br>
button1宽度=L+（L-2L）×1/3=2/3L<br>
button2宽度=L+（L-2L）×2/3=1/3L<br>
当然，还有其他的方式，都可以运用此公式进行计算。<br>
在实际开发中，我们一般使用0dp的方式，而不使用其他方式。<br>
### 2. 使用相对布局，禁用绝对布局
简单的布局一般都使用线性布局，而略微复杂点的布局，我们使用相对布局，大多数时候，我们都是使用这两种布局的嵌套。
我们使用相对布局的原因是，相对布局能在各种尺寸的屏幕上保持控件间的相对位置。
### 3. 使用限定符
- Android 支持多种配置限定符，可让您控制系统 如何根据当前设备屏幕的特性选择备用资源。配置限定符是可以附加到 Android 项目中资源目录的字符串，用于指定在其中设计资源的配置。
- 要使用配置限定符：
- [ ] 1.在项目的 res/ 目录中新建一个目录，并使用以下 格式命名：
- <resources_name> 是标准资源名称（例如 drawable 或 layout）。
- <qualifier> 是下表 1 中的配置限定符，用于指定 要使用这些资源的屏幕配置（例如 hdpi 或 xlarge）。
<br>您可以一次使用多个 <qualifier> — 只需使用短划线分隔每个 限定符。
- [ ] 2.将适当的配置特定资源保存在此新目录下。这些资源 文件的名称必须与默认资源文件完全一样。
- 例如，xlarge 是超大屏幕的配置限定符。将 此字符串附加到资源目录名称（例如 layout-xlarge）时，它指向 要在具有超大屏幕的设备上使用这些资源的系统。
- 可用于为不同屏幕配置提供特殊资源的配置限定符。
<br>![inline 100%](images/21.png)<br>
- 例如，以下应用资源目录 为不同屏幕尺寸和不同可绘制对象提供不同的布局设计。使用 mipmap/ 文件夹放置 启动器图标。
- [ ] res/layout/my_layout.xml              // layout for normal screen size ("default")
- [ ] res/layout-large/my_layout.xml        // layout for large screen size
- [ ] res/layout-xlarge/my_layout.xml       // layout for extra-large screen size
- [ ] res/layout-xlarge-land/my_layout.xml  // layout for extra-large in landscape orientation<br>
- [ ] /drawable-mdpi/graphic.png         // bitmap for medium-density
- [ ] res/drawable-hdpi/graphic.png         // bitmap for high-density
- [ ] res/drawable-xhdpi/graphic.png        // bitmap for extra-high-density
- [ ] res/drawable-xxhdpi/graphic.png       // bitmap for extra-extra-high-density<br>
- [ ] res/mipmap-mdpi/my_icon.png         // launcher icon for medium-density
- [ ] res/mipmap-hdpi/my_icon.png         // launcher icon for high-density
- [ ] res/mipmap-xhdpi/my_icon.png        // launcher icon for extra-high-density
- [ ] res/mipmap-xxhdpi/my_icon.png       // launcher icon for extra-extra-high-density
- [ ] res/mipmap-xxxhdpi/my_icon.png      // launcher icon for extra-extra-extra-high-density<br>
- 请注意，当 Android 系统在运行时选择使用哪些资源时，它会使用特定逻辑确定“最佳匹配”资源。也就是说，您使用的限定符无需在所有情况下精确匹配当前屏幕配置，系统也可 使用它们。特别是，根据屏幕尺寸限定符选择资源时，如果没有更好的匹配资源，则系统将 使用专为小于当前屏幕的屏幕而设计的 资源（例如，如有必要，大尺寸屏幕将使用标准尺寸的屏幕 资源）。
- 提示：如果您有一些系统应用永远不会缩放（或许是因为您在 运行时亲自对图像做一些调整）的可绘制对象资源，则应将它们放在有 nodpi 配置限定符的目录中。 使用此限定符的资源被视为与密度无关，系统不会缩放 它们。
- 屏幕尺寸的新配置限定符 （在 Android 3.2 中引入）。
<br>![inline 100%](images/22.png)<br>
虽然使用这些限定符似乎比使用屏幕尺寸组更复杂，但 当您确定 UI 的要求后，它实际上应该更简单。在设计 UI 时， 您主要关注的可能是应用在 手机样式 UI 与使用多窗格的平板电脑样式 UI 之间切换时的实际尺寸。此确切的精确时间 取决于特定设计 — 可能平板电脑布局需要 720dp 宽度， 但 600dp、480dp 或这两者之间的某个值就够了。使用表 2 中的这些限定符 可以控制布局切换时的精确尺寸。
### 4.使用自动拉伸位图（.9.png)
自动拉伸位图，即android下特有的.9.png图片格式。<br>
当我们需要使图片在拉伸后还能保持一定的显示效果，比如，不能使图片中的重要像素拉伸，不能使内容区域受到拉伸的影响，我们就可以使用.9.png图来实现。<br>
要使用.9.png，必须先得创建.9.png图片，androidSDK给我们提供了的工具就包含9.png文件的创建和修改工具。双击SDK安装目录 oolsdraw9patch.bat，就会打开下图所示的窗口。<br>
<br>![inline 100%](images/12.png)<br>
- 直接把图片拖进去，选择Filesave.9.png，即可保存为9.png图片。不过，这和原图没有什么区别，我们要制作成自动拉伸的图片，还需要进行简单的处理。
- 在左边和上边点下一个像素或多个像素点，是选择了拉伸的像素，即把选择的像素点进行拉伸。选择的像素点越多，拉伸的程度也越大。
- 右边和下边是选择内容区域，在右边和下边画上直线，交叉的区域就是内容区域。
- 什么事内容区域呢？比如，我们给Button设置了一个9.png作为背景，还要设置其android:text属性，设置的text所占的位置就是内容区域。
- 我们必须保证内容区域包含text文本，才会正常显示出text文本的内容。
下面是一个例子：<br>
<br>![inline 100%](images/13.png)<br>
上图是我们制作的9.png，设置好了左上拉伸像素点和内容区域。<br>
Button属性设置：<br>
```
<Button    
    android:layout_width="300dp"    
    android:layout_height="300dp"    
    android:background="@drawable/button"    
    android:text="Button" />
```
如果我们选择的内容区域偏差太大，可能就不会显示出text值BUTTON。### 5.Android Studio all screen sizes
Android studio 在 2.2版本之前，layout中可以使用All Screen Sizes预览，如下：<br>
<br>![inline 100%](images/16.png)<br>
<br>![inline 100%](images/14.png)<br>
Android studio 在 2.2版本之后，可以手动拖动缩放布局大小预览适配效果，如下：<br>
<br>![inline 100%](images/15.gif)<br>### 6.应用图标放到mipmap-[density]文件夹中
将您的所有启动器图标放在 res/mipmap-[density]/ 文件夹中，而非 res/drawable-[density]/ 文件夹中。无论安装应用的设备屏幕分辨率如何，Android系统都会将资源保留在这些**密度特定**的文件夹中，例如mipmap-xxxhdpi。此行为可让启动器应用为您的应用选择要显示在主屏幕上的最佳分辨率图标。对launchericon优化。
# 总结
1.在Android源码中，系统会用applyDimension()将所有单位都转换成px 再处理： 
```
public static float applyDimension(int unit, float value, DisplayMetrics metrics) 
{ 
switch (unit) { 
case COMPLEX_UNIT_PX: 
return value; 
case COMPLEX_UNIT_DIP: 
return value * metrics.density; 
case COMPLEX_UNIT_SP: 
return value * metrics.scaledDensity; 
case COMPLEX_UNIT_PT: 
return value * metrics.xdpi * (1.0f/72); 
case COMPLEX_UNIT_IN: 
return value * metrics.xdpi; 
case COMPLEX_UNIT_MM: 
return value * metrics.xdpi * (1.0f/25.4f); 
} 
return 0; 
} 
```
平时在使用时一般是这样：文字的尺寸一律用sp单位，非文字的尺寸一律使用dp单位。例如textSize="16sp"、layout_width="60dp"；
<br><br>2.dp无法适配的，通过百分比或weight进行调整。比例也可以根据设计图计算，比如设计以1080 x 1920出的图，一个button的宽度是720px，高度是100px，按比例计算其他分辨率下的宽度 = 720 * screenWidth / 1080; 高度 = 100 * screenHeight / 1920。
<br><br>3.布局尽量用wrap_content，item view的高度不能写成固定的dp值。可以用padding去设置TextView等的大小。
<br><br>4.svg图的使用
<br><br>5.用.9图适配，理解内容区的含义。
<br><br>6.layout进行布局时要有适配的思想，考虑到TextView文字的极限情况，多行显示的情况，FrameLayout，RelativeLayout会不会有View重叠的情况，如何处理。图片可以设置scaleType进行固定大小缩放(原图可能大小不一)。
<br><br>7.一个比较宽的button不要设置几百的dp值，前面有说明，尽量设置math_content，然后用margin_left,margin_right,margin_start,margin_end进行设置，或者设置宽度百分比。
<br><br>8.TextView如果文字长度可变，开发过程中就模拟测试text的极限长度情况下是否有适配问题(包括view重叠，view显示不全等问题)；TextView设置Lines，MaxLines确定最多显示几行;TextView的SingleLine（不推荐）属性显示单行，显示不下会以三个点的省略号结束，字符串截取以末尾字符为标准；maxLines属性+ellipsize，字符串截取和空格还有单词完整度有关，根据需求具体处理。<br><br>9.adb命令<br>
adb shell wm density<br>
adb shell wm size
<br><br>10.RTL<br>
所有 marginLeft marginRight paddingLeft paddingRight 属性，除设计上单独指明不做 RTL 适配的部分外，原则上均应使用对应的 start/end 属性书写布局。由于对应的 marginStart marginEnd paddingStart paddingEnd 属性在 API 17 才开始支持，为了兼容 API 16，需要 marginLeft 与 marginStart 同时使用，marginRight 与 marginEnd 同时使用（设置的 marginLeft 和 marginRight 数值相同时，可以省略不写 start/end）。所有书写在 styles.xml 的属性，含有 left/right 的均需在 v17 的 styles.xml 文件中声明相同名称的 style，使用 start/end 做适配，并在修改时注意保持两者内容一致;marginStart和 marginEnd要同时使用，即使另一个是0dp，如果只设置一个，在RTL环境下另一个可能不生效，不会覆盖marginLeft，marginRight。
<br>11.项目中遇到过的适配问题
<br>(1)Security中RecyclerView的item view中文字显示不全。
原因是item view行高设置成固定dp值。修改使用wrap_content属性。
<br>(2)Air Launcher中Battery Mode页文字显示不全。
原因是item view行高设置成固定dp值。修改使用wrap_content属性。设置lines=2保持每个item view高度一致。
<br>![inline 100%](images/17.png)<br>
(3)Air Launcher中Boost PlusRecyclerView item view中文字重叠。
原因是FrameLayout布局重叠，没有适配文字过长的极限情况。
<br>(4)Air Launcher中Nearby自定义View中，
fabric报的在230*320大小的设备上的适配问题，云因为具体计算cell的大小的问题，没有考虑到超小分辨率的情况。


# References

- https://developer.android.com/guide/practices/screens_support.html
- http://www.imooc.com/article/2265