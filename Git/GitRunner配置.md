##GitLab Runner 配置

[Install GitLab Runner on macOS-官方](https://docs.gitlab.com/runner/install/osx.html)

[centos 7 配置 gitlab runner](https://www.jianshu.com/p/c78f8cd78d71)

###一、查看当前有没有安装 gitlab runner

**命令：**

```
gitlab-runner -v
```

**已经安装：**

```
➜  ~ gitlab-runner -v
Version:      13.5.0
Git revision: ece86343
Git branch:   13-5-stable
GO version:   go1.13.8
Built:        2020-10-20T12:05:24+0000
OS/Arch:      darwin/amd64
```

**没有安装：**

```
~ gitlab-runner -v
zsh: command not found: gitlab-runner
```

###二、如何安装 gitlab runner

####1. 下载 gitlab runner 的库

```
sudo curl --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-darwin-amd64
```

下载时需要电脑屏幕的解锁密码
 
####2. 授予 gitlab runner 权限

```
sudo chmod +x /usr/local/bin/gitlab-runner
```
此路径在 MacOS 固定不变的，都是这个路径，如果找不到，可以直接搜，如下：

```
➜  ~ which gitlab-runner
/usr/local/bin/gitlab-runner
```

####3. 安装完成后，可以查看当前版本，并验证安装成功

```
➜  ~ gitlab-runner -v
Version:      13.5.0
Git revision: ece86343
Git branch:   13-5-stable
GO version:   go1.13.8
Built:        2020-10-20T12:05:24+0000
OS/Arch:      darwin/amd64
```

###三、注册 Runner

**命令：**

```
gitlab-runner register
```

**需要的信息在 gitlab 上查找，如下：**

![](images/gitlab_runer_msg.png)

如上图所示，在左下角 `Set up a specific Runner manually` 一栏中，包含了配置 gitlab-runner 所需的必要信息：**URL 和 token**。

执行注册命令后，提示输入注册信息，如下：

```
➜  ~ gitlab-runner register                  
# 引导会让你输入gitlab的url，输入自己的url，例如http://gitlab.example.com/                           
Please enter the gitlab-ci coordinator URL (e.g. https://gitlab.com/):
http://xxx.xxx.xxx:xxx/
# 引导会让你输入token，去相应的项目下找到token，例如xrjc3tWcdQpLcEwoYzkU
Please enter the gitlab-ci token for this runner:
xrjc3tWcdQpLcEwoYzkU
# 输入描述
Please enter the gitlab-ci description for this runner:
[yuanweibaideMacBook-Pro.local]: Test
# 引导会让你输入tag，一个项目可能有多个runner，是根据tag来区别runner的，输入若干个就好了，比如web,hook,deploy,develop
Please enter the gitlab-ci tags for this runner (comma separated):
develop
# 是否运行未标记的版本
Whether to run untagged builds [true/false]:
[false]: false
# 是否将运行程序锁定到当前项目
Whether to lock Runner to current project [true/false]:
[false]: true
Registering runner... succeeded                     runner=xrjc3tWc
#  引导会让你输入executor，这个是要用什么方式来执行脚本，图方便输入shell就好了
Please enter the executor: shell, ssh, docker+machine, docker, docker-ssh, parallels, virtualbox, docker-ssh+machine, kubernetes:
shell
Runner registered successfully. Feel free to start it, but if it's running already the config should be automatically reloaded! 
```

上述最后一步，使用什么方式运行脚本，**最好输入 `shell` ，此方式时最方便的。**

配置成功后，在 gitlab 网页上就能看到此 runner，如下图：

![](images/gitlab-runner-success.png)

`PigFarm` 就是在注册的时候，写的描述。

###四、安装并运行 Runner

```
cd ~
gitlab-runner install // 如果已经安装，可以跳过此步骤
gitlab-runner start
```

执行完命令，电脑重启后，此 Runner 就会开始运行了。

###五、修改配置文件 config.toml

[配置信息中各个字段说明文档](https://docs.gitlab.com/runner/configuration/advanced-configuration.html)

MacOS 上默认路径：

```
/Users/yuanwei.bai/.gitlab-runner/config.toml
```

**内容如下：**

```

# 代表同时最多有几个 job 可以同时 build
concurrent = 10

# defines the interval length, in seconds, between new jobs check. The default value is 3; if set to 0 or lower, the default value will be used.
check_interval = 0

[session_server]
  # How long in seconds the session can stay active after the job completes (which will block the job from finishing), defaults to 1800 (30 minutes).
  session_timeout = 1800

[[runners]]
  # runner 的 name，根据此 name 可以取消 runner
  name = "colorphone-cn"
  url = "https://git.infinigames.cn/"
  token = "B8XM1xczxytLaFqzwTDF"
  executor = "shell"
  [runners.custom_build_dir]
  [runners.cache]
    [runners.cache.s3]
    [runners.cache.gcs]
```

###六、其他执行命令

```
# 运行
gitlab-runner run
# 启动
gitlab-runner start
# 重启
gitlab-runner restart
# 通过name 取消注册，此 name 就是刚刚在 config.toml 配置文件中 runner 的name
gitlab-runner unregister --name develop
# 删除所有注册runner
gitlab-runner unregister --all-runners
```

## 如何编写 .gitlab-ci.yml 文件

[.gitlab-ci.yml 配置规则](https://docs.gitlab.com/ce/ci/yaml/README.html)

**样例：**

```
stages:
  - build
  - cleanup_build

build_dog:
  stage: build
  script:
    - commit_msg=$(git log --format=%B -n 1)
    - echo $commit_msg
    - ./gradlew clean
    - mkdir outputs
    - if [[ $commit_msg == *"[BuildAllDebug]"* ]] || [[ $commit_msg == *"Merge branch"* ]]; then
    - git submodule update --init
    - ./gradlew :app:assembleDebug
    - ./gradlew -p . :app:dependencies > outputs/build-dependencies.txt
    - cp app/build/outputs/apk/debug/*.apk outputs/
    - fi
    - if [[ $commit_msg == *"[BuildDog]"* ]]; then
    - git submodule update --init
    - ./gradlew clean
    - python ./tools/package_modifier.py com.infini.pigfarm com.dograise.richman.cn
    - ./gradlew :app:clean :app:assembleDogRelease --stacktrace
    - python ./tools/package_modifier.py com.dograise.richman.cn com.infini.pigfarm
    - ./gradlew -p . :app:dependencies > outputs/build-dependencies.txt
    - cp app/build/outputs/apk/dog/release/app-dog-release.apk outputs/
    - cp app/build/outputs/mapping/dog/release/mapping.txt outputs/
    - cp app/build/intermediates/merged_assets/dogRelease/out/config.la outputs/
    - cp app/build/intermediates/merged_assets/dogRelease/out/config_local.la outputs/
    - cp app/build/intermediates/merged_assets/dogRelease/out/config.ya outputs/
    - cp app/build/intermediates/merged_assets/dogRelease/out/alerts.la outputs/
    - if [[ $commit_msg == *"("* ]] || [[ $commit_msg == *")"* ]]; then
    - version_code_temp=${commit_msg#*(}
    - version_code=${version_code_temp%)*}
    - mv outputs/app-dog-release.apk outputs/app-dog-$version_code.apk
    - mv outputs/config.la outputs/config-dograise-$version_code.la
    - mv outputs/alerts.la outputs/dograise-$version_code-alerts.la
    - fi
    - fi
  only:
    variables:
      - $CI_COMMIT_MESSAGE =~ /^\[Build.*/
  artifacts:
    paths:
      - outputs/*.apk
      - outputs/*.txt
      - outputs/*.la
      - outputs/*.ya

    expire_in: 1 week
  tags:
    - Android
```