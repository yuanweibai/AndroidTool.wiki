##MacOS Catalina/Big Sur 无法打开app，提示“因为无法确认开发者身份”问题的解决方法

[Mac 提示“因为无法确认开发者身份”问题的解决方法](https://heipg.cn/tutorial/solution-for-macos-10-15-catalina-cant-run-apps.html)

方法五：关闭SIP
此方法适用于以上都没用的情况，`SIP(System Integrity Protection，系统完整性保护)` 被关闭后，macOS会面临一定的安全风险，如果你的数据非常重要请谨慎关闭。先点击左上角苹果图标，打开关于本机，再点击系统报告，左侧列表切到软件一项：


这里显示“已启用”，就是SIP是开启的状态，这个时候需要重启，在显示苹果图标前，按住 Command + R 键，强制进入macOS恢复模式，然后在左上角实用工具选择终端：


在终端中输入以下代码：

csrutil disable
全选复制

出现以下显示即代表成功：


再重启进入macOS，查看系统报告，软件部分即会显示：


这个时候，之前不能打开的app即可成功打开了：


 