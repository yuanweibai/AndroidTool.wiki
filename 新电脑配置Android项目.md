##以Launcher为例

1. 下载`Android studio`, 安装过程中会自动下载`Android Sdk`，`Android Studio`会包含`JDK`的，也是推荐使用此`JDK`，你也可以自己去`JDK`官网下载。
2. 在`git.ihandysoft.com`中设置`git`密码；
2. 安装Git，在终端输入git，回车，此时自动弹出对话框，安装git
3. Git 安装成功后，clone 项目到本地；
4. 首先切换分支到develop，在终端中切换到`app_crystalllauncher_android`的根目录，然后运行`SaveAccountInfo`脚本，如：`./SaveAccountInfo`
5. 如果运行`SavaAccountInfo`脚本过程中出现`No Java runtime present, requesting install`，则需要配置JDK环境;
6. 当`SaveAccountInfo`脚本运行成功后，运行`git submodule update --init`来拉取`submodule`的库，如果出现由于文件夹存在而失败的情况，则删除对应的文件夹，再次执行此命令；
7. 再打开android studio编译，编译过程中会发现需要下载不同版本的`build tools`，直接点击下载就行了，但是不要点击更新`gradle`，直到运行成功为止。


###Mac配置JDK环境

如果没有安装`Jdk`，请先安装`Jdk`；

如果是安装了`AndroidStudio`，那就用`AndroidStudio`推荐的`Jdk`，在`File` -> `Project Structure` -> `SDK Location`中可以查到`Jdk`目录。

####1. 在终端切换到根目录，命令如下：

```
cd ~
```

####2. 创建或者打开`.bash_profile`文件，命令如下：

```
vim .bash_profile
```

####3. 输入以下信息：

```
export JAVA_HOME="jdk目录"
export PATH=${JAVA_HOME}/bin:$PATH
```
上述`jdk目录`就是你本地`jdk`的安装目录，如下：
 
```
export JAVA_HOME="/Applications/Android Studio.app/Contents/jre/jdk/Contents/Home"
export PATH=${JAVA_HOME}/bin:$PATH
```
####4. 使 `.bash_profile`生效，命令如下：

```
source .bash_profile
```

####5. 此时就可以查看`java`版本了，命令如下：

```
java -version
```

###Git配置SSH公钥

[参考](https://git-scm.com/book/zh/v1/%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%B8%8A%E7%9A%84-Git-%E7%94%9F%E6%88%90-SSH-%E5%85%AC%E9%92%A5)

`ssh`公钥默认是存储在`~/.ssh`目录下的，到此目录中看看，有没有类似`xxx`、`xxx.pub`文件，一般为`id_rsa`、`id_rsa.pub`或者`id_dsa`、`id_dsa.pub`，有`.pub`后缀的文件就是公钥，另一个就是密钥。

如果有，就可以忽略，你生成新的`ssh`公钥的时候，更改一下名字就行，不要使用`id_rsa`或者`id_dsa`。

如果没有，或者都没有此目录，那就需要生成`ssh`公钥，打开终端，输入以下命令：

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
具体生成方式可以查看对应`git`网站中`ssh`设置页，一般都有说明。

**说明：**

只有在`git`服务器使用`ssh`协议传输数据的时候才需要`ssh`公钥。

`git`可以使用四种主要的协议来传输数据: 本地协议`Local`，`HTTP(S)` 协议，`SSH（Secure Shell）`协议及 `git` 协议。

[Git的传输协议说明](https://blog.cuiyongjian.com/engineering/git-https-ssh/)
