## Git 实用功能

以 `Mac` 为例，首次使用 `git` 需要下载一个组件，在终端输入 `git` 回车，就会提示去下载组件，或者下载 `Xcode`，`Xcode` 太大，建议晚上下班后下载，可以先下载 `git` 组件。或者自己去[下载 `git-osx-installer`](https://code.google.com/archive/p/git-osx-installer/)，下载成功后，安装即可。

###一、访问Git仓库的方式

我们可以通过 `https` 或者 `ssh` 的方式来访问 `git` 仓库。

####1.1 https 方式
 
`https` 的方式是通过账户、密码的方式验证用户的，一般需要先在 `git` 仓库的网站设置密码，然后通过账户、秘密的方式访问 `git` 仓库。

首次使用 `git` 时，需要配置一下账户邮箱和用户名，如下：

```
$ git config --global user.name "yuanwei.bai"
$ git config --global user.email johndoe@example.com
```

这些配置信息保存在 `/Users/yuanwei.bai/.gitconfig` 文件中；之后只有在第一次使用 `git` 命令时，会要求输入 `git` 密码，其他时候不会要求输入 `git` 密码。

如果不配置这些信息，就会导致之后每次使用 `git`	命令，都要求输入用户名和密码。

####1.2 ssh 方式

`ssh` 方式需要生成一个密钥，然后添加到 `git` 仓库对应的网址中。

**生成密钥的方法：**

```
$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

一路回车就可以了，最后在 `/Users/yuanwei.bai/.ssh` 文件夹中生成两个文件 `id_rsa` 和 `id_rsa.pub`；`id_rsa.pub` 就是我们的密钥，复制此文件中的**全部内容**到git网页中对应的位置；

**复制 `id_rsa.pub` 中内容的方法：**

1. 使用文本编辑器打开，`Control+C` 就可以了；
2. 使用命令复制：`pbcopy < /Users/yuanwei.bai/.ssh/id_rsa.pub`；

**备注：**

1. 如果已经有 `ssh` 密钥了，就可以复用，一般不需要重新生成。
2. 一般的 `git` 仓库网站都提供了生成 `ssh` 密钥的方法，如 [`github`](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)

**检验 `ssh` 已经能够正确连接的方法：**

```
$ ssh -T git@gitlab.com
```

`gitlab.com` 对应的是自己 `git` 仓库的域名，如：`git.infinigames.cn`。

此过程中会让你确认是否要连接，此时你**必须按照提示输入 `yes` 或者 `no`**，然后再回车。

####1.3 https 与 ssh 对比

- `https` 简单，不需要生成密钥，而 `ssh` 需要生成密钥；
- `ssh` 克隆大项目不会出现问题，而 `https` 克隆大项目时，往往出现内存不足而失败的情况。
-  `ssh` 克隆项目要比 `https` 更快，且快很多，推荐使用 `ssh` 方式。

###二、Git 仓库迁移

有时由于某些不可靠力，需要迁移 `git` 仓库，`git` 命令如下：

```
git clone --mirror <URL to my OLD repo location>
cd <New directory where your OLD repo was cloned>
git remote set-url origin <URL to my NEW repo location>
git push -f origin
```

**步骤描述：**

1. 通过 `--mirror` 字段把仓库的镜像克隆下来；
2. 切换到项目的目录；
3. 修改远端仓库的 `url`;
4. 把镜像 `push` 到新的远端仓库，完成，所以的代码以及提交记录都会有。

**例子：**

```
git clone --mirror http://git.ihandysoft.com/bingroup/Bin_ZmojiLite_Android.git
cd Bin_ZmojiLite_Android.git
git remote set-url origin https://git.infinigames.cn/060-group/bin_zmojilite_android.git
git push -f origin
```

**备注：**

当遇到仓库太大，使用 `https` 会发现 `push` 失败，此时使用 `ssh` 的方式重新走一遍就可以了。或者重新执行 `git remote set-url origin ...`，然后再 `git push -f origin` 就可以了。
 
###三、子模块-submodule

如果一个项目提供给多个其他项目用，此时这个项目可以作为其他项目的子模块，类似于一个 `module`，在目标项目中依赖此 `module` 就可以了；此 `module` 具有独立的 `git` 仓库。

####3.1 添加一个 submodule

```
git submodule add <git 仓库 url> <submodule在该项目中的名字>
```
如：

```
git submodule add https://github.com/yuanweibai/GitTest.git LibGitTest
```

此命令执行过后，就会在当前目录下生成一个 `LibGitTest` 的文件夹存放 `GitTest` 项目；因此一般都会先在项目的根目录下创建一个 `libs` 的文件夹，用于存放所有的子模块，我们就可以直接 `libs/LibGitTest` 就可以了。

首次克隆带有子模块的项目需要初始化以及更新子模块，命令如下：

```
// 首先切换到项目的根目录下

$ git submodule init   //初始化
$ git submodule update //更新子模块
```

####3.2 更换子模块的远程仓库地址

1. 在 `.gitmodules` 文件中更改对应的子模块的 url;
2. 然后切换到项目的根目录，使用 `git submodule sync` 来更新子模块的配置信息；主要是更新 `.git/config` 文件和 `.git/modules/` 中对应的子模块的信息；
3. 删除原来的子模块源码及文件夹，重新 `init` 和 `update` 即可。

####3.3 删除 submodule

`git` 并没有提供相应的删除 `submodule` 的命令，只能自己想办法了。

#####3.3.1 通过删除相应文件及配置信息来删除子模块

1. 删除子模块目录及源码，即对应的整个文件夹；
2. 删除项目根目录下 `.gitmodules` 文件中子模块相关条目，如果只有一个子模块，就可以把整个 `.gitmodules` 删掉；
3. 删除项目根目录下 `.git/config` 文件中关于子模块信息，需要在 `Finder` 中打开；
4. 删除项目根目录下 `.git/modules/*` 文件夹中的子模块目录，每个子模块对应一个目录，注意只删除对应的子模块目录即可，如果只有一个子模块，就可以删除整个 `.git/modules` 文件夹。

**备注：**

`.git` 目录只有在 `Finder` 中显示隐藏文件后，才能看到，在 `AndroidStudio` 中是看不到的。

#####3.3.2 通过逆初始化的方式删除子模块（不靠谱）

```
# 逆初始化模块，其中{MOD_NAME}为模块目录，执行后可发现模块目录被清空
git submodule deinit {MOD_NAME} 
# 删除.gitmodules中记录的模块信息（--cached选项清除.git/modules中的缓存）
git rm --cached {MOD_NAME} 
```

此方法并不靠谱，并不能把 `.git/modules` 文件夹中对应的子模块文件夹删掉，还有 `.gitmodules` 文件也删不掉。

###四、一个本地仓库对应多个远程仓库

**1. 查看本地仓库对应的远端仓库：**

```
git remote -v
```

>origin	https://github.com/mopub/mopub-android-sdk.git (fetch)
>
>origin	https://github.com/mopub/mopub-android-sdk.git (push)

**2. 添加新的远程仓库：**

```
git remote add 060(自己起的名字) https://git.infinigames.cn/060-group/lib_mopub_android.git(仓库地址)
```

>060	https://git.infinigames.cn/060-group/lib_mopub_android.git (fetch)
>
>060	https://git.infinigames.cn/060-group/lib_mopub_android.git (push)
>
>origin	https://github.com/mopub/mopub-android-sdk.git (fetch)
>
>origin	https://github.com/mopub/mopub-android-sdk.git (push)

**3. 指定远端仓库推送：**

```
git push 060
```

`060` 就是刚刚起的远端仓库的名字，此命令就会把本地内容推送到 `060` 的仓库。

**4. 查看本地分支对应的远端分支：**

```
git branch -vv
```

>* master 07e05ad [origin/master] Release: version 5.12.0

**5. 修改本地分支对应的远端分支：**

```
git branch --set-upstream-to=060/master master
```

>Branch 'master' set up to track remote branch 'master' from '060'.

**备注：**

删除指定的远程仓库：

```
git remote rm origin   // origin 是我们起的远端仓库的名字
```

## 多账户Git配置

### 一、SSH 方式

#### 1.取消全局的账户配置

**查看全局账户：**

```
git config --global user.name
```

**如果存在，取消全局设置:**

```
 git config --global --unset user.name
 git config --global --unset user.email  
```

#### 2.创建不同user的ssh key

**新建`ssh key`:** 

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"  # 生成新的ssh key，必须重新命名，防止覆盖原来的 ssh key
```

**设置新的 `ssh key` 的名称：**

```
Enter file in which to save the key (/Users/{username}/.ssh/id_rsa): id_rsa_github
```

####3.修改config文件

在~/.ssh目录下找到config文件，如果没有就创建

```
touch config #创建config文件
```

config 文件信息如下：

```
# iHandy gitlab(yuanwei.bai@infinigames.mobi)
Host git@gitlab.com
HostName https://git.infinigames.cn
User git
IdentityFile ~/.ssh/id_rsa

# Rango github(yuanwei204@gmail.com)
Host git@github.com
HostName https://github.com
User github
IdentityFile ~/.ssh/id_rsa_github
```

很明显，配置了两个 `ssh key`，两个 User 是不同的。

#### 4.新密钥添加到 `ssh agent` 中

默认只添加了id_rsa，因此需要将新的ssh key 添加

```
ssh-add -K ~/.ssh/id_rsa_github
```

如果添加报错：Could not open a connection to your authentication agent，尝试以下命令

```
ssh-agent bash
ssh-add -K ~/.ssh/id_rsa_github
```

也可以不加 `-K`，直接 `ssh-add ~/.ssh/id_rsa_github`

#### 5.测试

```
ssh -T git@github.com
```

####备注：

当出现以下问题：

```
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

重新执行上述第四步，即 `ssh-add ~/.ssh/id_rsa_github`，`id_rsa_github` 是对应仓库的 `ssh` 密钥。

**上述问题的原因：**

一般是因为电脑重启了，就会造成这个问题，导致 ssh 失效。这是因为从 macOS Sierra 10.12.2 以后，SSH 的配置内容更新了，默认不会主动添加 SSH 密钥到钥匙串中，也不会主动从 ssh-agent 加载密钥，详情请参考[官方文档](https://developer.apple.com/library/archive/technotes/tn2449/_index.html)

**解决方案：**

在 .ssh/config 中加入两项配置，如下：

```
#加载到 ssh-agent
AddKeysToAgent yes

# 添加到用户钥匙串
UseKeychain yes
```

config 最终的内容，如下：

```
# iHandy gitlab(yuanwei.bai@infinigames.mobi)
Host git@gitlab.com
HostName https://git.infinigames.cn
User git
IdentityFile ~/.ssh/id_rsa

# 加载到 ssh-agent
AddKeysToAgent yes

# 添加到用户钥匙串
UseKeyChain yes




# Rango github(yuanwei204@gmail.com)
Host git@github.com
HostName https://github.com
User github
IdentityFile ~/.ssh/id_rsa_github

#加载到 ssh-agent
AddKeysToAgent yes

# 添加到用户钥匙串
UseKeychain yes
```

### 二、Https 方式

`Https` 方式需要账户和密码信息，如果是 `github`，账户就是 `github` 账户名，如：`yuanweibai`，密码就是 `github` 的登陆密码，`gitlab` 可以单独设置密码。

使用  `Https` 方式时，第一次推送，不要使用  `SourceTree`，用命令行；使用 `SourceTree` 会提示你输入密码，但是这个账户可能是错的，但是用命令行，第一次推送，就会提示你输入账户和密码，此时输入正确的账户和密码就可以了。


## 忘记 Git密码怎么办

只使用于 `Mac` 电脑。

- 打开 `钥匙串访问` 应用，这是 `Mac` 自带的，并搜索 `git`，如下：

![](images/keychain_git.png)

- 选中 `github.com`，右键，点击 `显示简介`，如下：

![](images/github_password.png)

- 点击 `显示密码`，此时应该要输入电脑的登陆密码，如下：

![](images/github_password_successful.png)

- 这样就看到密码了。


## 回退 commit

####1. 通过 commitId 回退

此方法适用于任何回退，**merge与同一个分支**

```
git reset --hard commitId
```

如：
```
git reset --hard 4d4890291
```

####2. 通过 HEAD^ 回退

此方法只适用于同一个分支的回退。

```
git reset --hard HEAD^
```

**^** 的个数代表回退的版本数。



---------
---------


## Git 常用命令

1. git clone 复制的地址
2. git log     //查看git提交记录
3. git log -p //查看每个commit的改动细节
4. git log --stat //查看简要统计
5. git show //查看当前commit的改动内容，加commit码，可以查看任意一个commit的改动内容
6. git diff --staged // 显示暂存区和上一条提交之间的不同
7. git diff // 显示工作目录与暂存区的不同
8. git diff HEAD // 显示工作目录与上一条提交的不同
9. git status  //查看当前状态
10. git add // 添加文件，”git add . “ 代表添加所有未添加的文件
11. git commit
12. git commit --amend //追加到上一个commit，最好是本地commit，远程commit会多一个提交
13. git push
14. git pull  // fetch -> merge
15. git branch branch_name // 创建分支，但并未切换到新创建的分支
16. git checkout branch_name // 切换分支
17. git checkout -b branch_name. // 创建分支，并切换到新分支
18. git branch -d branch_name // 删除分支，但是当分支branch_name没有被合并到master分支，就会删除失败
19. git branch -D branch_name   //  强制删除分支
20. git branch // 查看本地所有分支
21. git branch -a // 查看本地及远程所有分支
22. git push origin -d branch_name // 删除远程仓库的分支
23. git push origin branch_name  // 将新建的分支推到远端仓库（origin 代表远端仓库）
24. git push --set-upstream origin branch_name // 猜测：本地branch_name没有跟远程branch_name关联，所以需要此命令将其关联起来
25. git reset HEAD //取消所有文件暂存
26. git reset HEAD file_name // 取消特定文件暂存
27. git reset —soft commit_id // 撤销已提交的commit，不会修改暂存区和工作区
28. git reset —mixed commit_id //撤销已提交的commit和暂存区，不会修改工作区
29. git reset —hard commit_id // 彻底将工作区、暂存区和已提交的commit恢复到指定的commit_id
30. git reset —hard HEAD^ //回退一个commit，”^”的数量有几个，就回退几个
31. git checkout .  //舍弃工作目录下的所有修改
32. git merge branch_name// 将分支branch_name合并到当前分支，并生成一个新的commit，如果合并有冲突，手动解完，再次add -> commit就可以了
33. git merge --abort // 取消合并
34. git rebase branch_name  // 已branch_name作为基础点 
35. git rebase -i //交互式rebase
36. git revert commit_id // 撤销此commit，此命令会生成一个新的commit，push就可以了
37.   git revert commit_id -m x   // 撤销一个 merge 后的 commit，x代表从左往右第几个分支，1是第一个分支，一般是当前分支。如：git revert 26236ca6 -m 1
37. git stash // 保存到临时工作目录，从来没有被add过的文件无法识别，可以先 add 然后再stash，或者git stash -u
38. git stash push -m message  //保存到临时工作目录，message是描述
39. git stash list // 列出所有保存在临时工作目录下的记录
40. git stash apply // 应用最上层的记录
41. git stash pop  //应用最上层的记录
42. git stash apply stash@{1} // 应用第二个stash
43. git reflog //查看 Git 仓库中的引用的移动记录，默认是HEAD的移动记录


**备注：**

1. untracked files   // 未追踪的文件，可以通过git add 来添加
2. not staged for commit  // staged 已暂存，可以通过git add 来添加
3. merge 空操作：合并的分支落后于当前分支，并没有分叉
4. merge fast-forward: 合并的分支领先于当前分支，并没有分叉
5. 暂存区：准备要commit的内容
6. 工作目录：还没有添加到暂存区的内容，可以通过git add添加
7. 如果一个文件从来没有被git add, 那通过diff是看不到此文件的，因为此文件不被git识别
8. git reset 只撤销本地commit，如果是远程commit，则相当于checkout的作用


**commit偏移**
>
说明：在 Git 中，有两个「偏移符号」： ^ 和 ~。
>
^ 的用法：在 commit 的后面加一个或多个 ^ 号，可以把 commit 往回偏移，偏移的数量是 ^ 的数量。例如：master^ 表示 master 指向的 commit 之前的那个 commit； HEAD^^ 表示 HEAD 所指向的 commit 往前数两个 commit。
>
~ 的用法：在 commit 的后面加上 ~ 号和一个数，可以把 commit 往回偏移，偏移的数量是 ~ 号后面的数。例如：HEAD~5 表示 HEAD 指向的 commit往前数 5 个 commit。
>

###二、Git Submodule 的增加与删除

[参考](https://www.jianshu.com/p/957f5903b6b8)

### 三、Git 密钥

[参考](https://www.liuguogy.com/archives/git-bash-connect-failed.html)


##遇到过的问题

####1. 拉取或者推送代码时，报错，信息如下：
```
[user@hostname ~]$ ssh root@pong
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
6e:45:f9:a8:af:38:3d:a1:a5:c7:76:1d:02:f8:77:00.
Please contact your system administrator.
Add correct host key in /home/hostname /.ssh/known_hosts to get rid of this message.
Offending RSA key in /var/lib/sss/pubconf/known_hosts:4
RSA host key for pong has changed and you have requested strict checking.
Host key verification failed.
```

**解决方案：**

上述信息表明 `/.ssh/known_hosts` 文件不行的，即需要更新，更新命令如下：

>ssh-keygen -R 54.223.155.233

如下：

```
yuanwei.bai@~> ssh-keygen -R 54.223.155.233
# Host 54.223.155.233 found: line 1
/Users/yuanwei.bai/.ssh/known_hosts updated.
Original contents retained as /Users/yuanwei.bai/.ssh/known_hosts.old
```

`54.223.155.233` 是项目远程仓库对应的 `IP` 地址，一般我们只能看到一个域名，如：`git.infinigames.cn`，我们只需要在终端中 `ping` 一下就知道 `IP` 地址了，如下：

```
yuanwei.bai@/etc> ping git.infinigames.cn
PING git.infinigames.cn (54.223.155.233): 56 data bytes
64 bytes from 54.223.155.233: icmp_seq=0 ttl=46 time=8.285 ms
64 bytes from 54.223.155.233: icmp_seq=1 ttl=46 time=7.432 ms
```

**如果上述还没有解决问题，并使用上述命令后，发生类似如下错误：**

```
54.223.155.233 not found in /Users/yuanwei.bai/.ssh/known_hosts
```

**解决方案：**

1. 删除 `/Users/yuanwei.bai/.ssh/known_hosts` 文件
2. 切到 git 项目路径，利用命令 `git fetch` 获取一下项目最新代码信息，就会在原来的位置重新生成一个 `known_hosts` 文件
3. 就应该没问题了。

