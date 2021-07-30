##网络基础

### 一、网络结构

![d](images/network/network_structure.jpg)

目前网络模型分为三个，如上图，四层参考模型、七层参考模型、五层参考模型；最基本是 `OSI` 的七层参考模型，最容易理解的是五层参考模型。

以七层参考模型为例，一一说明。

####1.1 应用层

规定好应用程序的数据格式，即**以一定的数据格式向传输层传递数据**。

如 `http` 协议，请求的 `url` 、请求头、请求体等。

```
http://www.baidu.com/user/5554/shows?per_page=20&page_index=1
```

常见的应用层协议：

| 协议名称 | 简介 |
| ------- | ----|
| http    | 超文本传输协议，格式：http://host:port/path?query#fragment |
| https   | 可以认为是 http + ssl，用来进行加密数据网络的传输 |
| FTP     | 文件传输协议 |
| SMTP    | 简单邮件传输协议 |

`http` 是明文传输，不安全，存在信息劫持、篡改的风险。

`https` 是 `http+ssl` 的集合，采用**对称加密与非对称加密的加密方式**；对信息进行加密，安全可靠。但是 `https` 需要到对应的云服务（如：阿里云）申请 `CA` 证书，需要花钱的。

[什么是对称加密？什么是非对称加密？](https://juejin.cn/post/6925296374628122632)
 

####1.2 表示层

完成数据的表示、安全、压缩、翻译等。比如要基于 `Unix` 系统的 `Mac` 电脑给 `PC` 机发送数据，表示层为我们解决了通信间语法的问题。

####1.3 会话层

完成建立、管理、终止会话，使用应用程序之间的通信实现自动寻址、自动收发数据。

####1.4 传输层

定义好传输数据的协议端口号，以及流控和差错校验，定义了端口到端口之间的通信，使的不同的应用程序能接收到自己需要的数据。

传输层主要有两种协议：**`TCP`、`UDP`**

| TCP (传输控制协议) | UDP (用户数据报协议) |
| --- | ----| 
| 面向连接，发送数据前，建立连接。 | 无连接，发送数据不建立连接。|
| 通信可靠，理论上传输数据，无差错、不丢失、不重复、且按序到达。| 不可靠通信，不提供差错恢复和数据重传，尽最大努力交付，但不保证交付成功。|
| 面向字节流，把数据看成一连串无结构的字节流。| 面向报文，没有拥塞控制。|
| 实现复杂，开销大，但可靠。| 实现简单，开销小，但不可靠。|

常见的`http`、`https`、`FTP`、`SMTP` 用的都是 `TCP` 协议。

| http (超文本传输协议) | https (加密的超文本传输协议)|
| ---- | ---|
| 调用套接字（Socket），明文传输，不安全。|被嵌入加密套接字层（SSL），密文传输，安全。|
| 端口 80 | 端口 443 |
| 不需要证书。| 需要到CA申请证书。就是到云服务去申请，如阿里云，这是需要钱的。|

**TCP 连接过程：三次握手、四次挥手**

####1.4.1 TCP 连接：三次握手

![](images/network/tcp_connect.png)

如上图所示，在 `TCP` 连接过程中，共有三次握手，如下：

- 第一次握手：客户端发送请求，数据信息：`SYN = 1, Seq = X, Ack = 0`；此时客户端处于等待状态，等待服务端的响应；
- 第二次握手：服务端收到客户端的请求后，并确认，同时向客户端发送一个响应，响应信息：`SYN = 1,Seq = y,Ack = X+1`；此时服务端也处于等待状态，等待客户端的确认；
- 第三次握手：客户端收到服务端的响应后，向服务端发出确认包，信息：`Seq = X+1,Ack = Y+1`；服务器收到客户端发送的信息后，就完成了此次 **`TCP` 连接**，并已连接成功。

**疑问：**

**Q1:** 第三次握手，向服务端发送确认包后，为什么不需要等待服务端的响应？

**A1:** 因为既然到了第三次握手这个阶段，就说明客户端给服务端发送消息是成功的，所以没必要再次等待服务端的响应了而确认客户端向服务端发送消息是成功的。

----

**Q2:** 为什么还需要第三次握手呢？

**A2:** 发生第二次握手后，客户端收到消息就说明客户端给服务端发送消息是成功的，但是**服务端并不知道它给客户端发送的消息是否成功？**所以还需要第三次握手，客户端向服务端发送确认包，服务端收到此确认包，才能确保服务端给客户端发送消息是成功的。

**总结：**

三次握手的目的是为了**确保客户端与服务端互通**，即客户端可以正常地给服务端发送消息，服务端也可以正常地给客户端发送消息。

####1.4.2 TCP 断开：四次挥手

![](images/network/tcp_disconnect.png)

如上图所示，`TCP` 断开过程中，需要四次挥手，如下：

名词解释：

- `FIN` 包：最终包，即中断请求；
- `ACK` 包：确认包；
- `Close` 状态：不再接收或者发送消息；
- `MSL`: 全称 `Maximum Segment Lifetime`，即报文在网络上存在的最长时间；

四次挥手：

- 第一次挥手：客户端向服务端发起中断请求，发送 `FIN` 包，此时客户端处于等待状态，等待服务端确认；
- 第二次挥手：服务端收到客户端的 `FIN` 包后，先确认，同时向客户端发送一个 `ACK` 包，然后判断数据是否已发送完毕，如果没有，则继续发送；
- 第三次握手：等服务端确认数据已发送完毕，向客户端发送 `FIN` 包，此时服务端处于等待状态，等待客户端的确认，如果一定时间内没有收到客户端的响应，就会再次发送 `FIN` 包；
- 第四次握手：客户端收到服务端的 `FIN` 包后，先确认，同时向服务端发送一个 `ACK` 包；然后等待 `2MSL` 时间，此时间内，如果没有收到服务端的反馈，就进入 `Close` 状态，并释放资源；服务端收到客户端的 `ACK` 包后，服务端就进入 `Close` 状态，并释放资源。

**总结：**

1. 完成四次挥手后，客户端、服务端才会处于 `Close` 状态，不再接收和发送消息；
2. 四次挥手的目的是**为了确保客户端和服务端都没有要发送的数据了**，前两次挥手是客户端告诉服务端我没有数据发送给你了，后两次挥手是服务端告诉客户端我也没有数据发送给你了。

####1.5 网络层

数据链路层是通过**广播**的方式发送数据的，且只能是同一网络下的计算机才能收到数据，那不在同一网络下的计算机通信怎么办？网络层为了解决这一问题，定义了一套新的地址，我们称之为 **”网络地址“**，简称**”网址“**。因此每台电脑就有两个地址了：**网址和`MAC`地址**。

规定网络地址的协议叫做 **`IP` 协议**；它所定义的地址，称之为 **`IP` 地址**。习惯上我们用分成四段的十进制数来表示 `IP` 地址，从 `0.0.0.0` 一直 `255.255.255.255`，如：`192.168.1.100`，这是一个32位的地址，**`255`** 的二进制就是 `11111111`。

`IP` 地址的前一部分代表**网络**，后一部分代表**主机（电脑）**，网络部分相同的，就代表它们是处于同一个子网络的电脑，即处于同一个子网络的电脑，`IP` 地址的网络部分必定相同。

**子网掩码**就是代表子网络特征的一个参数，它在形式上跟 `IP` 地址一样，也是一个32位的地址，它的网络部分都是1，主机部分都是0，如：`255.255.255.0`；子网掩码与 `IP` 地址做 **“与”** 运算，得到的就是 `IP` 地址的网络部分，就可以判断两台电脑是否处于同一网络；剩下的部分就是主机部分了。

**举例：**

`IP` 地址：`192.168.1.100`；

子网掩码：`255.255.255.0`；

`192.168.1.100` & `255.255.255.0` = `192.168.1.0`，即 `IP` 地址的网络部分。

其实我们从子网掩码（`255.255.255.0`）就可以看出 `IP` 地址的前24位就是网络部分。

**数据传输：**

`IP` 数据包是放在以太网数据包中传输的，所以我们必须同时知道两个地址：`MAC` 地址和 `IP` 地址；`IP` 地址我们是已知的（域名就可以解析出对应的 `IP` 地址），因此现在得想办法获取到接收者的 `MAC` 地址。

第一种情况，如果两台主机不在同一个子网络的话，会先把数据发送到两个子网络连接处的**“网关”**，让网关去处理。

第二种情况，如果两台主机在同一个子网络，我们就可以利用 **`ARP` 协议**，得到接收方的 `MAC` 地址。

**`ARP` 协议：**

`ARP` 协议就是向本网络内的所有主机发送一个**“广播”**，并携带接收方的 `IP` 地址，主机接收到数据包后，解析出接收方的 `IP` 地址，与自己对比，如果一样，那自己就是接收方，把自己的 `MAC` 地址发送给对方，如果不一样，就丢弃。

####1.6 数据链路层

数据链路层确定了 0 和 1 的分组方式，即多少个电信号为一组？每个信号位有什么意义？

数据链路层使用的是**以太网协议**，以太网规定，一组电信号构成一个数据包，叫做 “帧”；每一帧分成两部分：**标头和数据**；

**标头**包含一些数据项：发送者信息、接收者信息、数据类型等；

**数据**是帧的具体数据内容；

以太网规定，接入网络的设备，必须具有 “网卡” 接口；数据包必须从一块网卡传到另一块网卡；而网卡的地址就是数据包的发送和接收地址，称为 **`MAC地址`**；每块网卡的 `MAC地址` 都是独一无二的。

以太网采用一种很 “原始” 的方式发送数据，它不是很精准的把数据包发送给接收方，而是向本网络所有计算机发送数据，所以同一个子网络内的计算机都会收到这个数据包，每个计算机都会从数据包的标头中读取接收者的 `MAC地址`，判断是否与自己的 `MAC地址` 相同，如果相同，则处理数据包，否则丢弃。这种发送方式称为 **“广播“**；

所以数据链路层是通过**广播**的方式向本网络内的所有计算机发送数据包。

####1.7 物理层

就是利用电缆、光缆、双绞线等方式把电脑连接在一起。

-----
-----

##  HTTP 协议

[Android网络编程之-HTTP协议详解](https://www.jianshu.com/p/dd7d8d2e6b3d)

###一、URL 构成分析

![url](images/network/url_element.png)

如：`http://www.baidu.com/user/5554/shows?per_page=20&page_index=1`

####1. Protocol

也可以用 **`Scheme`**表示，代表以什么协议去解析 `Url`，如 `http` 协议；

**使用的方式：**

`protocol://`，如 `http://`

**常见的协议：** `http`、	`https`

####2. subdomain + domain name

也可以用 `host` 表示，中文名称是“**域名**”，表示 `web` 资源的存放地址（但不是详细地址），我们要访问的 `web` 资源都有对应的 `ip` 地址，只是 `ip` 地址不容易记忆，如百度的 `119.75.217.109`，并不能看出这是那个网址，所以用 `www.baidu.com` 来表示。因此在访问 `www.baidu.com` 时，我们要通过 `DNS` 把 `www.baidu.com` 解析成 `1119.75.217.109`，然后再通过这个 `ip` 地址建立对应的 `tcp` 连接，从而进行访问资源。

> `DNS（Domain Name System）` 表示域名解析服务器， 域名和 `ip` 地址的关系是 `N:1` 的关系。
> 
> 我们可以使用 `ping` 命令，来查看域名的 `ip` 地址，如在终端中执行：`ping www.baidu.com`


####3. Port

端口号，`http` 协议是 80，`https` 协议的端口号是 443。

> `http` 协议的底层实现不一定是使用 `tcp` 实现的，也可以使用其他协议。对于 `http
` 底层是 `tcp` 实现的服务器而言，默认监视着 80 端口，而对于 `https` 底层是 `tcp` 实现的服务器而言，默认监视着 443 端口。

####4. Path

`path` 就代表的是 `web` 资源存放的具体位置，如：`/user/5554/shows`。

####5. Query

`?` 代表查询，因为我们在访问 `web` 资源时，并不知道有没有。而后面紧跟的 `per_page=20&page_index=1` 是查询的条件或者是返回数据的条件。

####6. Parameters

就是代表一些查询的条件或者返回数据的条件，如果有多个条件，就用 `&` 拼接在一起；如刚刚提到的 `per_page=20&page_index=1`。

####7. Fragment

用 `#` 表示，代表的是网页中的一个位置，不会传给服务器，浏览器会根据此 `Fragment` 滚动到对应的位置。

###二、http 报文

报文就类似于一个载体，以**一定的格式**存放传输数据，然后进行传输。

`http` 报文分为**请求报文**和**响应报文。**

每一行都是以 `CRLF(回车换行)` 结尾，`Android` 中可以用 **`System.lineSeparator()`** 来代替。

####2.1 报文格式

>行（请求行或者状态行）

>头（请求头或者响应头）

>不可缺少的空行，代表“头”已结束

>体（请求体或者响应体）

备注：

- "行" 之前不需要**空行**
- "行" 与 "头" 之间没有**空行**
- "头" 与 "体" 之间必须要有**空行**，尽管没有 "体"，也必须要有此**空行**，代表 "头" 已结束
- "体" 之后不需要**空行**

####2.2 常见的 “头” 中的 `key`

- `Host`: 就是域名，如：`www.baidu.com`；
- `Connection`: 表示传输层是否持久连接，即 `TCP` 是否持久连接，**`close`**----否，**`Keep-Alive`**----是，`http/1.1` 默认是要持久连接的；
- `Accept-Encoding`: 告诉服务器客户端所支持的压缩方式，如：`gzip`，即告诉服务器客户端接受 `gzip` 的数据；`OkHttp` 会默认添加 `Accept-Encoding: gzip`，详情请看 `okhttp3.internal.http.BridgeInterceptor`；
- `Content-Encoding`: 告诉客户端响应体数据的压缩方法，从而客户端需要做对应的解压缩处理。
- `User-Agent`: 告诉服务器客户端用的是什么网络框架，或者其他信息，如：`User-Agent: okhttp/3.12.0`；
- `Accept`: 告诉服务器客户端接收的响应体的数据类型，如：`application/json`；也可以不用写；
- `Content-Length`: 用来描述请求体或者响应体的长度，字节为单位；
- `Content-Type`: 告诉服务器客户端传输的数据类型，常见的有 `application/json`、`multipart/form-data` 和 `application/x-www-form-urlencoded`;
- `Transfer-Encoding`: `http` 规范中只定义了一种传输编码：**`chunked`**；代表传输的数据是分块传输的；

**备注：**

`Conent-Type` 与 `Transfer-Encoding` 是互斥的，只需要有一个就行，如果同时都有，就看客户端和服务端的代码是怎么样的？是以 `Content-Type` 为主，还是以 `Transfer-Encoding` 为主。

如 `OkHttp` 是先判断 `Content-Type`，再判断 `Transfer-Encoding`，具体代码如下：

```
public ResponseBody openResponseBody(Response response) throws IOException {
    streamAllocation.eventListener.responseBodyStart(streamAllocation.call);
    String contentType = response.header("Content-Type");

    if (!HttpHeaders.hasBody(response)) {
      Source source = newFixedLengthSource(0);
      return new RealResponseBody(contentType, 0, Okio.buffer(source));
    }

    if ("chunked".equalsIgnoreCase(response.header("Transfer-Encoding"))) {
      Source source = newChunkedSource(response.request().url());
      return new RealResponseBody(contentType, -1L, Okio.buffer(source));
    }
    ......
  }
```

####2.2.1 Content-Type

利用 `GET` 方法发出请求时，是没有 `Content-Type` 请求头的，这是因为 `GET` 方法没有请求体，不需要 `Content-Type` 和 `Content-Length`。利用 `POST`、`PUT` 等方法时，是有请求体的，需要告诉服务器请求体的数据类型（`Content-Type`），和数据长度(`Content-Length`)；

**application/json：**

代表是请求体和响应体是以 `json` 格式的字符串进行传输的，如：

```
 {
   "login_type": 1,
   "login_info": {
     "wechat_code": "071UQ4pS1jmnf517wRnS1dKPoS1UQ4pf"
   }
 }
```

**multipart/form-data：**

此方式一般用于上传文件，代表请求体是以表单的形式传输的；同时会随机生成一个 `boundary`，`boundary` 会把每条数据分开，如下：

```
...
Content-Type: multipart/form-data; boundary=2c96be8b-d023-48bd-a440-1a771ce56e0b
Content-Length: 112331
                    (不可缺少的空行)
--2c96be8b-d023-48bd-a440-1a771ce56e0b
Content-Disposition: form-data; name="name"
Content-Length: 18
 
噢噢噢哦哦龙
--2c96be8b-d023-48bd-a440-1a771ce56e0b
Content-Disposition: form-data; name="head_image"; filename="temp_avatar_image.jpg"
Content-Type: multipart/form-data
Content-Length: 111748

������JFIF����������������C��（文件内容，二进制）
--2c96be8b-d023-48bd-a440-1a771ce56e0b--
```

如上所示，在请求头中的 `Content-Type` 中添加了 `boundary=2c96be8b-d023-48bd-a440-1a771ce56e0b`，这是告诉服务器，表单是以此 `boundary` 分隔开的；在请求体中每一条数据，都是以 `--boundary` 分隔开，最后一条数据的结尾以 `--boundary--` 结尾，代表表单数据完成。

`boundary` 是随机生成的，如利用 `UUID.randomUUID().toString()` 生成即可，`OkHttp` 中就是利用此方法生成的。

如果是上传文件，就是用 **`multipart/form-data`**，且在表单数据中多了一个 `filename` 字段，以及在表单数据中文件的那一条数据中多加一行 `Content-Type`。

**application/x-www-form-urlencoded：**

不经常用，代表最终数据会以 `key-value` 的形式提交，如：

```
key1=val1&key2=val2
```

####2.2.2 Transfer-Encoding

[参考](https://juejin.im/entry/5a9fb2bf6fb9a028bf04dea9)

在 `http` 规范中只定义了一种传输编码：**`chunked`**；代表传输的数据是**分块传输**的，请求体或者响应体就分成了很多块进行传输。

每一块数据包含：**长度值**和**数据**，如下：

- **长度值：**长度值是独占一行，且长度值不包含其结尾的 `CRLF(\r\n)`，长度值是用十六进制表示；
- **数据：**也是独占一行，真实的数据，以 `CRLF(\r\n)` 结尾；

块与块之间没有空行，就新起一行就可以了；但是最后一块的长度值必须是 **`0`**，数据为空，表示请求体或者响应体已结束。

**没做过类似的需求，如断点下载、断点续传等。**

####2.2.3 Accept-Encoding 和 Content-Encoding

`Accept-Encoding` 是告诉服务器客户端所支持的数据压缩方式，`Content-Encoding` 是服务器告诉客户端响应体数据的压缩方式。

**常见的压缩方式有 `gzip`。**

如果没有主动添加 `Accept-Encoding`，`OkHttp` 会默认在请求头中添 `Accept-Encoding: gzip`；

当客户端收到服务端的数据时，如果响应头中有 `Content-Encoding: gzip`，则需要解压缩才能看到响应体真实的数据，否则是乱码；常见的 `gzip` 解压缩方法有：

- `okio` 提供的 `GzipSource` 和 `GzipSink`;
- `Android` 自带的 `GZIPInputStream` 和 `GZIPOutputStream`

####2.3 请求报文

####2.3.1 请求行格式

请求行只有一行，如下：

`<Request Method>空格<Request URL or Path>空格<Http版本号>`

**如：**

`GET http://www.baidu.com/user/5554/profile http/1.1` 或者 `GET /user/5554/profile http/1.1`

请求方法目前常用的有：`GET`、`POST`；都是大写。

目前 `http` 版本号都是 `1.1`，即 **http/1.1**。

####2.3.2 请求头格式

请求头有多行组成，每一行都是一对 `key-value`，如下：

>`<Key>:空格<Value>`
>
>`<Key>:空格<Value>`
>
>`<Key>:空格<Value>`

**如：**

```
X-ColorPhone-Signature: 1572335880034,c3a1c61d6c2
Host: dev-colorphone-service.appcloudbox.net
Connection: Keep-Alive
Accept-Encoding: gzip
User-Agent: okhttp/3.12.0
```

####2.3.3 不可缺少的空行

请求头后，必须要有一空行，无论有没有请求体，必须有此空行。

####2.3.4 请求体格式

请求体根据请求头中的 `Content-Type` 或者 `Transfer-Encoding` 来决定以什么格式传输数据，一般的话，有两种：**`json` 格式的字符串**和**表单**；

####2.3.5 完整的例子

第一个：`application/json`

```
POST http://dev-colorphone-service.appcloudbox.net/user/login http/1.1
Content-Type: application/json
Content-Length: 80
X-ColorPhone-Signature: 1572850980427,43408acc11988cc46b58a90d54233b3fb5c17526dd5d8669ce8961f7a20770d7
Host: dev-colorphone-service.appcloudbox.net
Connection: Keep-Alive
Accept-Encoding: gzip
User-Agent: okhttp/3.12.1
                         //不可缺少的空行
{
  "login_type": 1,
  "login_info": {
    "wechat_code": "071UQ4pS1jmnf517wRnS1dKPoS1UQ4pf"
  }
}
```
第二个：`multipart/form-data`

```
PUT http://dev-colorphone-service.appcloudbox.net/user/UUAIMAVYVJJDC/profile http/1.1
Content-Type: multipart/form-data; boundary=8d50970c-7bfc-4fa2-846c-2d4b28a7a9b9
Content-Length: 135515
X-ColorPhone-Session-Token: CNAIRSZP5BVA2X
X-ColorPhone-Signature: 1572853278917,dbc954983ae034fe7f3a82112086f7ff90bbb73382801cb4131cfc9aa04bab3f
Host: dev-colorphone-service.appcloudbox.net
Connection: Keep-Alive
Accept-Encoding: gzip
User-Agent: okhttp/3.12.1
                          // 不可缺少的空行
--8d50970c-7bfc-4fa2-846c-2d4b28a7a9b9
Content-Disposition: form-data; name="name"
Content-Length: 9

噢噢噢
--8d50970c-7bfc-4fa2-846c-2d4b28a7a9b9
Content-Disposition: form-data; name="gender"
Content-Length: 3

man
--8d50970c-7bfc-4fa2-846c-2d4b28a7a9b9
Content-Disposition: form-data; name="head_image"; filename="temp_avatar_image.jpg"
Content-Type: multipart/form-data
Content-Length: 134942

������JFIF����������������C�� // 文件内容，二进制
--8d50970c-7bfc-4fa2-846c-2d4b28a7a9b9--
```

第三个：`GET` 方式的请求

```
GET http://dev-colorphone-service.appcloudbox.net/shows?per_page=20&page_index=1 http/1.1
X-ColorPhone-Signature: 1572853546977,50c509e2cc2f2c7d5053cbc867d780587b0d57ba79dcf5a04e20fffa82c3c335
Host: dev-colorphone-service.appcloudbox.net
Connection: Keep-Alive
Accept-Encoding: gzip
User-Agent: okhttp/3.12.1
                         // 不可缺少的空行
```

####2.4 响应报文

####2.4.1 状态行

`<Http Version>空格<Status Code>空格<Reason Phrase>`

如：`HTTP/1.1 200 OK` 或者 `200 OK`；

1. `Http Version`: 表示服务器使用的 `http` 版本，**可有可无**；
2. `Status Code`: 状态码，代表请求结果；如 `200` 代表成功，`404` 代表请求资源找不到；
3. `Reason Phrase`: 对状态码的文字描述；

**空格不可少。**

####2.4.2 响应头

与请求头格式一致；

####2.4.3 不可缺少的空行

响应头后，必须要有一空行，无论有没有响应体，必须有此空行。

####2.4.4 响应体

也是根据响应头中的 `Content-Type` 或者 `Transfer-Encoding` 来决定以什么格式传输数据；

####2.4.5 完整的例子

```
200 OK
Server: nginx/1.10.3 (Ubuntu)
Date: Mon, 04 Nov 2019 07:53:05 GMT
Content-Type: application/json
Connection: keep-alive
Vary: Accept-Encoding
Content-Encoding: gzip

{
  "login_type": 1,
  "login_info": {
    "wechat_code": "071UQ4pS1jmnf517wRnS1dKPoS1UQ4pf"
  }
}
```

###三、Http 请求方法

`Http` 请求方法代表了客户端对服务端的操作，比如：`GET`、`POST`、`PUT`、`DELETE`;

####3.1 GET 方法

`GET` 请求是没有请求体的，对于 `GET` 请求的请求参数是在 `URL` 后加一个 "?" 的后面，参数以 `key-value` 的形式存在，且参数之间用 "&" 隔开，如：

```
http://dev-colorphone-service.appcloudbox.net/user/UUAIMAVYVJJDC/reviewed_shows?per_page=20&page_index=1 
```

`GET` 请求的请求参数是有长度限制的，具体可在服务端配置。

####3.2 POST 和 PUT 方法

`POST` 和 `PUT` 请求都是有请求体的，都是向服务器发送数据，都可以创建和修改数据；具体以什么格式发送，由请求头中的 `Content-Type` 或者 `Transfer-Encoding` 决定。

**`POST` 与 `PUT` 的区别：**

**幂等**：一个方法执行多次，产生的效果是一样的，那此方法就是幂等的；

`POST` 方法不是幂等的，`PUT` 方法是幂等的；

假如博客系统提供了一个 `api`来创建博客，对于同一个博主，假如连续发送两次 `api` 请求，如果要生成两篇博客，那就可以用 `POST` 请求，如果要生成一篇博客，那就用 `PUT` 请求。

####3.3 DELETE 方法

用来删除服务器上的资源文件。

###四、Http 请求数据量限制

HTTP 协议并没有规定 GET/POST 的最大传输数据量；这个一般是由服务器或者客户端来决定。

Chrome 浏览器对 GET 方法中的 URL 的最大长度限制是 8182 个字符，各个浏览器都有不同的限制。

POST 方法按理说也是没有大小限制的，但是服务器处理程序对 POST 数据大小可能做了限制，如 Tomcat 默认配置是 2M。也可以把此配置改成 0，即代表没有限制。


----
----

## https 原理解析

[写一篇最好懂的HTTPS讲解](https://juejin.cn/post/6925296374628122632)

`https` 就是通过**对称加密与非对称加密相结合的方式**；对信息进行加密，安全可靠。但是 `https` 需要到对应的云服务（如：阿里云）申请 `CA` 证书，需要花钱的。

## 网络框架

[Android网络编程](https://blog.csdn.net/itachi85/article/details/50982995)
###一、网络请求 API

`Android` 系统提供了三种网络请求的 `API`，如下：

1. `HttpClient`: 已弃用；
2. `HttpURLConnection`
3. `Socket`

####1.1 HttpClient

在 `Android SDK` 中提供了 `HttpClient`，但是从 `Android 6.0` 版本开始，直接删除了 `HttpClient` 库，**大概是因为其庞大的 `API` 使人难以改进。**

####1.2 HttpURLConnection

在 `Android 2.2` 版本之前，`HttpURLConnection` 一直存在一些 `bug`，如： 对一个可读的 `InputStream` 调用 `close` 方法时，就有可能导致连接池失效等问题。

但是目前都没有 `Android 2.2` 的机子了，所以不用担心上述问题。

**获取 `HttpURLConnection` 对象:**

```
public static HttpURLConnection getHttpURLConnection(String url){
   HttpURLConnection mHttpURLConnection=null;
   try {
       URL mUrl=new URL(url);
       mHttpURLConnection=(HttpURLConnection)mUrl.openConnection();
       //设置链接超时时间
       mHttpURLConnection.setConnectTimeout(15000);
       //设置读取超时时间
       mHttpURLConnection.setReadTimeout(15000);
       //设置请求参数
       mHttpURLConnection.setRequestMethod("POST");
       //添加Header
       mHttpURLConnection.setRequestProperty("Connection","Keep-Alive");
       //接收输入流
       mHttpURLConnection.setDoInput(true);
       //传递参数时需要开启
       mHttpURLConnection.setDoOutput(true);
   } catch (IOException e) {
       e.printStackTrace();
   }
 return mHttpURLConnection ;
}
```

如果有请求体，可以用通过 `HttpURLConnection#getOutputStream()` 得到的 `OutputStream` 对象向服务器发送数据；

然后通过 `HttpURLConnection#connect()` 方法连接服务器；

通过 `HttpURLConnection#getInputStream()` 得到的 `InputStream` 对象从服务器读取数据。

####1.3 Socket

使用 `Socket` 发起网络请求，如下：

```
URL url;
try {
    url = new URL(addressUrl);
} catch (MalformedURLException e) {
    callFailure(e.getMessage());
    return;
}
StringBuilder pathBuilder = new StringBuilder(url.getPath());
// 查询参数
if (params != null && !params.isEmpty()) {
    pathBuilder.append("?");
    int index = 0;
    int count = params.size();
    for (Map.Entry<String, String> entry : params.entrySet()) {
        pathBuilder.append(entry.getKey()).append("=").append(entry.getValue());
        if (index < count - 1) {
            pathBuilder.append("&");
        }
        index++;
    }
}
StringBuilder requestBuilder = new StringBuilder();
//请求行
requestBuilder.append(method).append(" ").append(pathBuilder.toString()).append(" HTTP/1.1
//请求头
String host = url.getHost();
headers.put("Host", host);
for (Map.Entry<String, String> entry : headers.entrySet()) {
    requestBuilder.append(entry.getKey());
    requestBuilder.append(": ");
    requestBuilder.append(entry.getValue());
    requestBuilder.append(System.lineSeparator());
}
//空行
requestBuilder.append(System.lineSeparator());
//请求体
String requestBodyContent = ".......";
requestBuilder.append(requestBodyContent);
//构造 Socket 对象，连接服务器
Socket socket = new Socket();
int port = url.getDefaultPort();
SocketAddress address = new InetSocketAddress(host, port);
BufferedWriter writer = null;
BufferedReader reader = null;
try {
    socket.connect(address);
    //向服务器写数据
    writer = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()));
    String requestMessage = requestBuilder.toString();
    writer.write(requestMessage);
    writer.flush();
    //读取服务器返回的数据
    long mills = System.currentTimeMillis();
    InputStream inputStream = socket.getInputStream();
    reader = new BufferedReader(new InputStreamReader(inputStream));
    StringBuilder responseBuilder = new StringBuilder();
    String line;
    while ((line = reader.readLine()) != null) {
        if (TextUtils.isEmpty(line)) {
            break;
        }
        responseBuilder.append(line);
        responseBuilder.append(System.lineSeparator());
    }
    byte[] result = new byte[1024];
    inputStream.read(result);
    String resultStr = new String(result, "utf-8");
    String response = responseBuilder.toString() + resultStr;
    callSuccess(response);
} catch (IOException e) {
    callFailure(e.getMessage());
} finally {
    try {
        if (reader != null) {
            reader.close();
        }
        if (writer != null) {
            writer.close();
        }
        socket.shutdownOutput();
        socket.shutdownInput();
        socket.close();
    } catch (IOException ignore) {
    }
}
```
使用 `Socket` 发起网络请求，需要自己构造**请求报文**，并解析**响应报文**。

关键代码如下：

```
Socket socket = new Socket();
SocketAddress address = new InetSocketAddress(host, port);
try {
    socket.connect(address);
}catch(IOException e){
}
```

通过上述代码就可以跟服务器建立连接，然后通过 `Socket#getOutputStream()` 得到的 `OutputStream` 对象向服务器发送数据，通过 `Socket#getInputStream()` 得到的 `InputStream` 对象从服务器读取数据。

###二、主流网络框架

####2.1 OkHttp

[Okhttp-wiki 之 Home 主页](https://www.jianshu.com/p/d2667e156097)

####2.2 Retrofit 


















