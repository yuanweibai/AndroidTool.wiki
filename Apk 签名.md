## Apk 签名

### 一、获取签名信息

####1. 通过签名文件获取该签名文件的别名（keyAlias）和证书指纹（MD5、SHA1等）

命令如下：

```
keytool -v -list -keystore “签名文件路径”
```

如：

```
yuanwei.bai@~> keytool -v -list -keystore /Users/yuanwei.bai/Documents/iHandy/Projects/AppPigFarmAndroid/app/keystore/keystore-launcher.keystore 
输入密钥库口令:  
密钥库类型: jks
密钥库提供方: SUN

您的密钥库包含 1 个条目

别名: light2019
创建日期: 2019-1-18
条目类型: PrivateKeyEntry
证书链长度: 1
证书[1]:
所有者: CN=Light2019, OU=Business, O=Light2019, L=CN, ST=CN, C=CN
发布者: CN=Light2019, OU=Business, O=Light2019, L=CN, ST=CN, C=CN
序列号: 63975fb
有效期为 Fri Jan 18 19:44:22 CST 2019 至 Sun Dec 25 19:44:22 CST 2118
证书指纹:
	 MD5:  4B:02:BC:B9:42:C7:DB:C0:12:7B:5A:0A:AE:18:CF:FB
	 SHA1: 1D:DE:60:1F:F0:99:02:45:8C:65:5C:E0:DC:7D:07:E7:DD:81:0D:EC
	 SHA256: 3F:CA:30:86:83:EB:03:6D:FB:FD:37:64:50:49:C8:DE:7A:19:B9:13:59:D9:88:39:79:21:68:AE:7C:A4:D3:C3
签名算法名称: SHA256withRSA
主体公共密钥算法: 2048 位 RSA 密钥
版本: 3

扩展: 

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: 85 2C 85 34 A6 8F 7F F6   27 7E 51 27 97 9F B3 B3  .,.4....'.Q'....
0010: 79 C1 24 24                                        y.$$
]
]



*******************************************
*******************************************



Warning:
JKS 密钥库使用专用格式。建议使用 "keytool -importkeystore -srckeystore /Users/yuanwei.bai/Documents/iHandy/Projects/AppPigFarmAndroid/app/keystore/keystore-launcher.keystore -destkeystore /Users/yuanwei.bai/Documents/iHandy/Projects/AppPigFarmAndroid/app/keystore/keystore-launcher.keystore -deststoretype pkcs12" 迁移到行业标准格式 PKCS12。
yuanwei.bai@~>

```

####2. 对比两个apk的签名

方法：

- 利用 `apktool` 反编译 `apk`，获取 `.RSA` 文件，一般在 `original/META-INF` 文件夹下；如果 `apktool` 不行，使用 `unzip` 命令，直接在终端输入 `unzip + apk路径` 即可，如下：

```
➜  ~ unzip /Users/yuanwei.bai/Desktop/test.apk
```
此时，就可以在当前路径下找到 `original/META-INF` 文件夹，从而找到 `.RSA` 文件。

- `keytool -printcert -file ".RSA 文件路径"`。

如：

```
yuanwei.bai@~> keytool -printcert -file /Users/yuanwei.bai/Documents/Rango/Projects/AndroidTool/tools/RedGateReflector/apktool/result/original/META-INF/CERT.RSA 
所有者: CN=Light2019, OU=Business, O=Light2019, L=CN, ST=CN, C=CN
发布者: CN=Light2019, OU=Business, O=Light2019, L=CN, ST=CN, C=CN
序列号: 63975fb
有效期为 Fri Jan 18 19:44:22 CST 2019 至 Sun Dec 25 19:44:22 CST 2118
证书指纹:
	 MD5:  4B:02:BC:B9:42:C7:DB:C0:12:7B:5A:0A:AE:18:CF:FB
	 SHA1: 1D:DE:60:1F:F0:99:02:45:8C:65:5C:E0:DC:7D:07:E7:DD:81:0D:EC
	 SHA256: 3F:CA:30:86:83:EB:03:6D:FB:FD:37:64:50:49:C8:DE:7A:19:B9:13:59:D9:88:39:79:21:68:AE:7C:A4:D3:C3
签名算法名称: SHA256withRSA
主体公共密钥算法: 2048 位 RSA 密钥
版本: 3

扩展: 

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: 85 2C 85 34 A6 8F 7F F6   27 7E 51 27 97 9F B3 B3  .,.4....'.Q'....
0010: 79 C1 24 24                                        y.$$
]
]
```

