<h1 align="center" padding="100">开放接口与调用</h1>

<p align="center">动手创造无限可能性！</p>

> [!NOTE]
> **2027-01-02** 开发中的接口以人升 1.109.7 和云人升 4.0.0 分支为准。各渠道上线时间不同。 先用 `GET /info` 查看字符串数组 `capabilities`。旧版本未返回某项能力时，保留原值，不要用写入操作试探。换手机或重连后重新查询。

?> 在 v1.90 版本中，`人升`既开放了多种功能接口，欢迎任意外部应用联动。<br/>亦提供了商品的“链接”效果，用户可以直接使用商品来调用外部应用或者《人升》的接口。<br/>这可以使你的`人升`获得无限的可能性，但也需要你有一定的学习理解和动手能力。

**2027/01/02**

本文的 API 参数和定义基于 **v1.109.7（开发中）** 编写。

使用最新契约前，请将 App 更新到对应构建；若暂未收到推送，可切换更新渠道到【会员内测-尝鲜版】。

> [!TIP]
> **AI 与 MCP——使用这套接口最强的方式。** 《人升》提供了官方的 [MCP 服务器与 Skills](/guide/api_mcp.md)（需要配合《云人升》）。在 Cursor、Claude Desktop、Codex 或任意 MCP 客户端里装好后，AI Agent 就能通过局域网连接你的手机，用自然语言直接操作你的数据：排序今天的待办、拆解统计、按属性等级设计任务，甚至一句话搭建完整的主题化游戏化体系——全程不需要写代码。由于 MCP 是开放的，你也可以基于它自制客户端（例如做一个自己的网页版）。上手请看 **[MCP 与 Skills](/guide/api_mcp.md)**。

## 场景示例

| 调用方                                    | 场景                                                         | 备注     |
| ----------------------------------------- | ------------------------------------------------------------ | -------- |
|**人升 ->外部应用**<br/>商品的“链接”效果 | **使用商品后：**<br/>1. 使用浏览器访问某个网页<br/>2. 跳转微信扫一扫，或指定小程序<br/>3. 自动添加记账记录（[如《钱迹》支持记账接口](http://docs.qianjiapp.com/plugin/auto_tasker.html)）<br/>4. 存储自动化工具 Tasker 配置（甚至分享到橱窗），使用后自动将配置导入 Tasker<br/>5. 使用 Tasker 随机切换桌面壁纸<br/>6. 触发 Tasker 显示自己编写的交互 UI 逻辑<br/>7. ... （只要外部应用支持该方法调用）<br/> | 任意用户都可调用<br/>Tasker 是一款自动化工具，并且它支持将配置导出成 Uri |
|**人升 ->人升**<br/>商品的“链接”效果     | **使用商品后：**<br/>1. 打开人升某个页面<br/>2. 提升 ATM 利率<br/>3. 弹窗让用户选择商品，降低商品价格（降价券）<br/>4. 触发某个任务完成<br/>5. 弹出自定义的激励语消息<br/>6. 创造任务奖励模板，只需要输入名称即可自动创建任务<br/>7. 弹窗询问用户的分支选择，创造情景化的小互动<br/>8. 更多应用内的操作... | 👑仅限会员使用 |
|**外部应用/网页 ->人升**                 | **配置自动化工具：**<br/>1. 判断每天第一次打开手机的时间，完成早起任务，或者直接触发“晚起”惩罚<br/>2. 每背完 25 个单词，刷一次特定的 NFC 卡片，自动打卡任务<br/>3. GPS 判断到达某个新地方，解锁“新地点”成就<br/>4. 每天连接打工 WIFI 时，触发解锁条件进度增长。累计 20 天的时候，解锁「打工人」成就<br/>5. 每天首次连接家里 WIFI 时，奖励自己“到家”金币<br/>6. 捕获其他番茄或专注软件的通知，自动将计时记录到人升中<br/>7. 捕获运动类、背单词类软件的完成或结束通知，自动发放「力量」、「学识」经验值<br/>8. 在自己设定的时间段内，每开一次手机，触发一次惩罚<br/>9. ...<br>**外部应用联动/自己开发应用：**<br/>1. 若不满意「人升」的番茄钟：可以自己开发计时软件，可以是网页应用或安卓应用，通过接口与「人升」联动，以添加计时记录或添加奖励<br/>2. 改动一些智力小游戏（如下文中有个 Wordle 例子），成功完成游戏时，触发「人升」发送奖励<br/>3. 开发应用与「人升」联动实现应用锁功能 | 👑仅限会员使用 |

<br/>换种说法，上述所有场景其实都是「事件」触发了「操作」。

而`人升`本次更新是提供了「使用商品」这个事件触发点，然后是提供了各式各样的「操作」（奖励、完成任务等等）。

如果你需要

- 点击网页按钮
- 刷 NFC 卡片
- 每天起床第一次解锁屏幕

这种触发事件，就需要使用到外部的自动化工具，或者通过编程实现。

如果是应用内的指标事件，你可以通过搭配成就来实现。

**如果你想实现，力量达到5级后，提升 ATM 利率0.01%。就可以通过功能组合实现：**

> 成就跟踪力量等级 -> 达到5级后，自动解锁成就 -> 获取特殊商品奖励 -> 使用后提升 ATM 利率。

诸如番茄钟专注时长之类的场景也能举一反三。

**人升1.90.2更新将会增加一系列「广播事件通知」，但这些事件需要由自动化工具或者外部应用接收。**

可以用来实现：

使用商品后，触发 Tasker 等自动化工具切换桌面壁纸。

完成任务后，触发 Tasker 等自动化工具打开某个 App。

**换种说法，就是 1.90.2 版本之前，只能由「Tasker的事件」触发「人升的操作」。**

**而在 1.90.2 版本，可以实现「人升的事件」触发「Tasker的操作」。**

Tasker 拥有着极高的权限，可以实现操作更换壁纸、卸载应用、提升音量、选择打开指定 app 等等操作。甚至可以自己无编程基础编写 UI 交互逻辑。

---

## 使用建议

**如果你不熟悉网络或计算机基础知识，**你可以直接在橱窗搜索、进货相关的商品；也可以尝试根据示例或者其他人的商品，编辑参数。

**如果你熟悉相关基础知识，**可以尝试阅读下述的接口文档，自己编辑出所需的效果。并且搭配自动化软件（如 Tasker）使用，即便不会编辑 Tasker 的配置，只要你能成功安装 Tasker，也能在橱窗或者其他社区导入其他人分享的自动化配置。

**如果你有编程基础，**可以尝试开发网页、安卓应用与人升联动。这个网页就是个超简单的例子。或者编写自动化工具的配置，分享给大家！

<br/>
如果你在使用途中遇到了任何关于 API 自身的问题，欢迎随时反馈~

但如果你是使用外部工具如 Tasker、获取外部应用的 API，或者学习编程遇到了困难，**我们仅提供有限支持**。因为这并非我们职责，我们需要将有限的时间投入到《人升》的维护开发中。如需长时间支持，请走付费咨询流程~感谢理解。

---

## 调用外部 APP

如果你想要在「人升」中调用外部应用，只需要为商品添加“链接”效果，并**输入网页或应用专属链接**，再使用该商品即可完成调用。

### 示例

**以下是一些示例，你可以把这些链接添加到「人升」中任意商品的「链接」使用效果里触发，也可以直接在这里点击确认效果：**

- 浏览器打开百度:<https://www.baidu.com>
- 微信：[weixin://](weixin://)
- <del>微信扫一扫（可能失效了）：[weixin://scanqrcode](weixin://scanqrcode)</del>
- 支付宝扫一扫：[alipayqr://platformapi/startapp?saId=10000007](alipayqr://platformapi/startapp?saId=10000007)
- 支付宝蚂蚁森林：[alipays://platformapi/startapp?appId=60000002](alipays://platformapi/startapp?appId=60000002)
- 支付宝高德地图：[alipays://platformapi/startapp?appId=2018070960585195](alipays://platformapi/startapp?appId=2018070960585195)
- 支付宝记账：[alipay://platformapi/startapp?appId=20000168](alipay://platformapi/startapp?appId=20000168)
- QQ：[mqq://](mqq://)
- 网易云：[orpheuswidget://](orpheuswidget://)
- 网易云听歌识曲：[orpheuswidget://recognize](orpheuswidget://recognize)
- 钱迹的自动化记账接口：[自动化记账接口 · 钱迹用户指南 (qianjiapp.com)](http://docs.qianjiapp.com/plugin/auto_tasker.html)
- ...

理论上，只要外部 APP 开放了对应的链接，你就可以通过使用商品的方式进行跳转。

**这些链接与「人升」无关，「人升」只提供跳转功能。**

**因此我们不会也没人力维护链接列表。**

**但由于「世界」-「橱窗」已支持上传链接类商品，你可以搜索橱窗是否有你想要的商品。**

<br/>

### 如何获取上述 URL 链接

> 获取其他应用的 URL 链接并不属于**人升**的功能、会员的权益或者开发者的职责，此处仅为简单介绍。

**常规方式**

- 使用网络搜索`URL Schemes`的方式搜索你需要的应用链接。
- 在「人升」`世界`-`橱窗`搜索应用，查看是否有人已经分享过链接。
- 查询对应的应用使用文档，查阅或咨询开发者有没有提供。
- 咨询对应的开发者。

<br/>

**非常规方式**

> 通过这种方式获取的 URL 不一定能够正常或稳定使用。

- 查看对应的 H5 网页跳转应用的网页源码。
- 使用技术手段查看 AndroidManifest 文件。

<br/>

**通过第三方高权限 APP 做跳板**

比如 Anywhere（方法由用户 @喵喵喵 贡献），可以在**酷安**下载。

\>>需要的app：***Anywhere-***，*当前Activity*

\>>>方法：使用 Anywhere- 的 活动列表——选择需要打开的活动——点击即可自动制作卡片——然后长按卡片——自动生成了卡片的URL——长按复制入人升商品使用中即可(不需要锁定Anywhere-在后台)

\>>>> *Anywhere-*：一般用app(Launcher)就可以直接打开选中的app，还可以直接制卡快捷搜索看看 **捷径社区** 里有没有app的直接URL，有的话就直接把appURL直接输入人升链接中就行。(一个一个活动试也是有用的)

\>>>>> *当前Activity*：使用 *当前Activity* 可以查看当前活动的名称，以便在Anywhere- 中选择活动。

---

## 调用人升

如果你：

- 需要在「人升」中调用「人升」的接口，也是只需要为商品添加“链接”效果，并**输入网页或应用专属链接**，再使用该商品即可完成调用。
- 通过网页调用，则只需要超链接跳转我们的接口链接即可。
- 通过自己开发的 APP 调用，只需要使用 Intent 跳转对应的接口链接即可。
- 通过自动化工具（如 Tasker）调用，在合适的地方填入对应的接口链接即可。

### 链接🔗

**一些例子：**

当你点击下面这个链接，「人升」会弹出提示“你学会了调用！”。

[lifeup://api/toast?text=你学会了调用！&type=1&isLong=true](lifeup://api/toast?text=你学会了调用！&type=1&isLong=true)

当你点击下面这个链接，「人升」中会获得一个金币，并且获得原因为“学习API调用”。

[lifeup://api/reward?type=coin&content=学习API调用&number=1](lifeup://api/reward?type=coin&content=学习API调用&number=1)

当你把链接复制到商品的“链接”效果中，使用商品也能够触发类似的效果。

### 外部网页🌐（Wordle）

**一个外部应用联动的例子：**

[Wordle Clone (lifeupapp.fun)](https://wiki.lifeupapp.fun/zh-cn/example/wordle/index.html)

Wordle 是猜单词的小游戏：猜长度为 5 的单词。橙黄色代表答案的单词中包含该字母。绿色代表包含且位置正确。

**该版本的 Wordle 支持与「人升」联动：**

1. 当你猜中了单词，能够获得 10 点金币。并且有对应的获得原因。
2. 当你最终也没猜中单词，会有安慰奖 1 点金币。

![](_media/api/wordle.png ':size=30%')

<br/>

### 自动化工具-Tasker

**与 Tasker 联动的例子：**

?> Tasker 是一款付费的自动化工具，需要从 Google Play 或官网付费获取正版。如果你没有对应的渠道，也可以试试下方的 MacroDroid。

> Tasker 调用的方式是，选择`操作类别`-`程序`-`快捷方式`。在快捷方式一栏输入 lifeup:// 开头的链接即可。

每天 5 点后第一次解锁屏幕，能触发完成一个名称包含“起床”的任务。

**注意：你需要先自己创建这个名字包含“起床”的每日任务。**

如果你已经安装了 Tasker，[点击这里可以导入已经配置好的任务。](taskerproject://H4sIAAAAAAAAAKVWTW/TQBA9p78iskRPxV7biZNQxyiFHCpFCLVVLxzQKt6kWxzHsrdBvRWEVFS1KkgIIW6IigKqWi6IEvFv2qThxF9g1rv5atyKlEs8nje7fjtv3ir2Co6ekPA+ZjgdhUVFSbstWlR0Jc1aRcVSkaojxZlJ2Q/DZo16JC4KIDYNJd0iRcXgaMquupgRR7cslLFMlMnqRt7WRJLDZBQ2MlnTMG2NDOCah+uRAytEwFPUdUzD1uDB3xrURY4OBXHAM36DON2T/c7Bl4ujo/PTre7Rh97hx99vnv35tds7/NTZf9053u2+fHW2tdv7/qPT3jnb2rM1voqvLreIz+KzVJs+Gj0JHKXpAlWEEByAh7xeixfE4TID1v2letJSKztcmbLvNX2XMtr0KzQSn6Q1UT6Cif0kEVPCKdtbi5xbPnnq4k1b4y8y3wwcHZoDD5kIAbO1sF9ha4OdBQltjIU4UnwQLq0mtU2U2ZxG5qoXOCzcIJDzgknhdTNv5tE/CG9eEr6QKHz24vnP3vHB+Wm7++6k+/bbxfsXMAgADHVeoQ0ylFn0orbmgEDwK94aDjCC3/iNxRiTGIsx1hD94nsltGudVFm/Xevoym4ZOSOHCmPd8jFseN5ud/a2e9tfOzufxcQCeyzpB9SNwAZzvCFxzJOMB3p+jneFiWTMiRPhMXd0TIhBoOfHqQCJjJWxcnrBmsKfIAY3n9QkCCn3B1CCgCdK1cEM4yqTPciNeiKbKYx6YpmFojqsD2d+MOiAirJF6VEo40bDXlFBijaBGddg5jhma4JrAm09gbaZQ6O0I+LUsBfBeEcys7Dhu9It8Vmk/VahKk7Ctwdm9glTXerXPRpV11Tsu2GTuiqL7191qVwpr5YerDxeLS0tlhYq5WVn1mPz0ApYUQpDvCmuZ222zuZhQqbc62YUbrPNgDiPKuu4hVUP+3VV8JmegNhJ3k28O/JaEv2bGAp9MBQerZGN4I6m4YCCEo3AI4zc5QYpimt9MC4j0oJXgcikFwpJXkAoa6IrvYAsM1/IXfZC4f+8kLuBFxK7oyebZQpDjGGZa7CsxMwEzJKYPmGyvhLiKf5nODN/AQAzsyt1CAAA)

![](_media/api/tasker_01.png ':size=30%')

![](_media/api/tasker_02.png ':size=30%')

<br/>

### 自动化工具-MacroDroid

**MacroDroid 的调用方式：**

> MacroDroid 也是一款自动化工具，它可以免费下载，UI也更加易用。

1. 增加宏，然后设定你所需要的条件（或者稍后设置）
2. 新增`动作`
3. 选择`应用程序`
4. 选择`打开网站`
5. 在`输入网址`一栏输入 `lifeup://` 开头的 URL 地址
6. 【取消勾选】下面的所有可选项，比如不要勾选`URL参数编码`...
7. 保存即可，可以点击该动作，然后选择`测试`动作进行验证

<br/>

> 你可以通过新建`触发器 - 设备事件 - 收到 Intent`，向「动作框」中填入下方`广播事件通知`对应的名称，来调用人升中功能多样的传入广播触发功能。(intent Extra 中，Extra 名称对应`返回值参数`)
> 对于参数取值为「JSON文本」的复合型数据类型，你可以通过新建`动作 - 网络互动 - HTTP 请求`，参考开放接口中「云人升」文档中的配置信息进行配置

**通过该功能，无论你是否会开发，你都可以无限扩展人升的可能性！**

具体调用规则请看下文。

---

## 基础知识

### 基础知识 - 示例

人升的 API 是以 URL Scheme 的方式提供的。

URL（Uniform Resource Locator，统一资源定位符）是用于定位互联网上资源的地址。它的结构通常包括以下部分：

```
scheme://host/path?query
```

- scheme: 指定协议，例如 http、https 或应用自定义的 Scheme（如 lifeup://）。
- host: 资源所在的服务器地址（在自定义 URL Scheme 中可以省略）。
- path: 资源在服务器上的路径。
- query: 查询参数，通常用于传递数据。

<br/>

URL 并不算是编程语言，它只是一个描述资源的地址。跟网址其实是类似的，它也能实现跳转到 app 内的某一个页面。

在人升的 API 中，一个 URL 基本可以代表一个应用内的操作，比如以下这个示例就是让「人升」弹出一个提示：

| 类型     | 说明                                                         |
| -------- | ------------------------------------------------------------ |
| 示例     | [lifeup://api/toast?text=你学会了调用！&type=1&isLong=true](lifeup://api/toast?text=你学会了调用！&type=1&isLong=true) |
| 接口格式 | 固定前缀/方法名?参数1=数值1&参数2=数值2                      |
| 固定前缀 | lifeup://api/                                                |
| 方法名   | toast                                                        |
| 参数     | ?text=你学会了调用！&type=1&isLong=true                      |

<br/>

### 基础知识 - URL 转义（编码）

URL 中的某些字符，如空格或特殊符号，不能直接在 URL 中使用。又或者是一些符号有特殊含义：比如`&`一般作为参数的拼接，`:`、`/`是URL的基本组成成分，它们作为一个参数的值时，就需要进行转义（编码）操作，以便程序将它们认为是一个值。

为了确保 URL 可以正确传输和解析，需要对这些字符进行编码。URL 编码将这些字符转换为百分号 % 开头的编码值。

| 特殊字符 | 代表含义                     | 替换内容 |
| :------- | :--------------------------- | :------- |
| +        | URL 中+号表示空格            | +        |
| 空格     | URL中的空格可以用+号或者编码 | %20      |
| /        | 分隔目录和子目录             | %2F      |
| ?        | 分隔实际的URL和参数          | %3F      |
| %        | 指定特殊字符                 | %        |
| #        | 表示书签                     | %23      |
| &        | URL 中指定的参数间的分隔符   | %26      |
| =        | URL 中指定参数的值           | %3D      |

比如上述例子中的文本内容，如果要最终提示的文本是：`?text=你学会了调用！`

则需要替换文本中的特殊符号`?`和`=`为，最终效果为：

[lifeup://api/toast?text=%3Ftext%3D你学会了调用！&type=1&isLong=true](lifeup://api/toast?text=%3Ftext%3D你学会了调用！&type=1&isLong=true)

<br/>

!> 手动处理编码问题十分容易出错，仅适用于简单场景。复杂场景请考虑使用对应的开发工具或者库，它们将自动为你处理编码。🧑‍💻

大多数现代开发工具和库都会自动处理 URL 编码和解码，因此开发者只需确保传递的数据格式正确。

<br/>

**这是一个用 JS 实现的简单编码工具：**

这个工具会将中文、空格、各种符号编码。

<iframe src="guide/html/url_encoded.html" frameborder="0" scrolling="no" width="90%"> </iframe>

2024/10/04更新：

由于编码方面太容易出现问题， 市面上也很少面向普通用户的URL Builder（构造工具），我们尝试使用 AI 协助开发了一款 URL 构造器。

在其中，你只需要按照 API 定义填入 API 名称、参数名称（键）和参数数值即可。

[点击这里跳转到工具](https://wiki.lifeupapp.fun/zh-cn/guide/html/url-builder-parser.html)

<br/>

### 基础知识 - URL 嵌套

有些 API 支持将 完整的 URL 作为查询参数传递，这被称为嵌套 URL。嵌套 URL 必须经过额外的**两次**URL 编码，以确保它们在整个 URL 中正确解析。具体来说，嵌套的 URL 中的特殊字符不仅需要进行常规编码，还需要对包含的 URL 本身进行额外的编码。

在这个例子中，我们希望通过 lifeup://api/random 接口，随机调用显示“石头”、“剪刀”或“布”的 toast 接口。为了实现这一目标，

1. **原始URL**

其实这是由一层嵌套实现的 API。其中作为参数的三个原始 API 为三个 `toast` API 调用，它们分别用于显示“石头”、“剪刀”和“布”：

- lifeup://api/toast?text=石头
- lifeup://api/toast?text=剪刀
- lifeup://api/toast?text=布

2. **第一次 URL 编码**

因为我们将这些 API 调用作为参数传递给 lifeup://api/random，所以需要对嵌套的 URL 进行第一次编码。主要是对特殊字符（如 :、/、? 和 =）进行编码。

- lifeup://api/toast?text=石头 -> lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头
- lifeup://api/toast?text=剪刀 -> lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀
- lifeup://api/toast?text=布 -> lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布

3. **组合嵌套 URL**

接下来，将这三个编码后的 URL 作为 lifeup://api/random 的查询参数传递

```
lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布
```

<br/>

### 基础知识 - 复杂场景下 URL 应如何编写？

我们设计这套 API 的初衷是为了让社区开发者能够利用《人升》作为基础平台，进行二次开发和扩展更多的功能。例如，开发者可以获取《人升》的数据，来设计个性化的小部件、人物形象等扩展内容。

随着开发的推进，我们发现《人升》的商品和效果可以很好地与 API 融合。为了降低使用门槛，让更多用户轻松体验 API 的功能并参与开发的乐趣，我们增加了一些简化的 API 机制。这些机制让用户即便对 URL 概念了解不深，也能轻松实现一些简单的 API 调用：

- 商品调用 API（无需外部调用）
- 应用内显示数据 ID（无需通过接口获取 ID）
- 模糊搜索商品名称（ID 可选）
- 输入、随机占位符，弹窗 API（无需外部开发或自动化工具即可实现简单交互）

这些机制的目的是帮助用户「快速体验 API」，它们适用于简单的场景，而不适合复杂的条件控制或逻辑操作。如果我们在《人升》中加入过多的基础控制逻辑，它就会逐渐变成一个“自动化工具”或“编程软件”，这并非我们 API 的设计初衷。

API 的核心价值在于开放接口，主要面向外部开发，而非仅限于内部使用。它的主要应用场景包括：

- 无需编程门槛的快速体验：用户可以轻松调用商品的使用效果
- 无需编程门槛的自动化应用：通过 Tasker、Macrodroid 等自动化工具集成
- Android 开发：提供 SDK 支持
- 跨设备开发（桌面端）：支持云人升平台

<br/>

虽然这些简化机制让更多用户体验到了 API 的便利，但也带来了某些误解。为了避免错误的理解和信息传播，我们在这里做一些澄清：

> 1. URL 机制设计不合理，一会需要编码，一会又不需要编码。

URL 和编码标准是由互联网标准规定的，并非《人升》的独特设计。具体细节请参考：[https://en.wikipedia.org/wiki/Percent-encoding](https://en.wikipedia.org/wiki/Percent-encoding)

编码的需求非常明确：在 URL 中，每一个查询参数的“值”都需要进行编码。这是标准化的要求，不是偶然现象。

> 2. URL 参数顺序影响执行逻辑。

绝大多数情况下，URL 参数的顺序是无关紧要的，不会影响 API 的执行逻辑。解析是基于参数名称，而不是顺序。

目前只有随机（`random`） API 的比重参数与顺序有关。

> 3. URL 不能嵌套超过两层。

实际上，URL 可以根据需要进行多层嵌套，嵌套层级没有限制。错误的嵌套通常是因为没有正确理解 URL 规范。

> 4. URL 中的中文千万不要编码，否则会出错。

根据规范，URL 中的中文字符是需要编码的。然而，由于 Android 的 API 容错机制，即使未编码的中文也能正确解析，但为了兼容性和标准化，建议始终进行编码。

---

**建议：** 对于复杂的 URL 场景，请使用程序或工具来协助生成正确的 URL，以避免不必要的错误。如果希望更好地利用 API，建议多了解一些 URL 规范，这样能够更准确地编写和调试 API。

<br/>

### 基础知识 - 人升数据 ID

「人升」中的数据存储基本都会有一个唯一 id。

下述的部分接口支持修改**指定**的商品、完成**指定**的任务。

为了让「人升」能找到对应的数据，你需要为其提供 id。

**你可以启用「设置」-「实验」-「开发者模式」，即可在应用内的各个详情页面查看到数据的原始id。**

比如力量（1），它的属性id就是1。

#### 事项 id

可以在事项详情页面查看。

id：如果是重复任务，每次重复，id都会更新。

gid: 事项组id，针对同一个重复任务，其 gid 都不会发生变化。

#### 清单 id

开启「开发者模式」后，在「选择清单」弹窗查看。

#### 属性 id

开启「开发者模式」后，在「自定义属性」页面查看。

#### 商品 id

「开发者模式」，然后点击商品查看详情查看。

#### 成就条件 id

为成就自定义解锁条件「需要外部API调用以解锁」后，可以在详情页面看到条件id

<br/>

### 基础知识 - 名称匹配规则

当接口支持通过名称查找任务、商品或子任务时，会先尝试忽略大小写的完整名称匹配；如果没有完整匹配，才会回退到包含关系的模糊匹配。

例如同时存在「金币」和「金币箱」时，传入 `name=金币` 会优先匹配「金币」，而不是较早出现在搜索结果中的「金币箱」。

如果同名或近似名称可能造成歧义，仍建议优先传入对应的 id。

<br/>

### 基础知识 - 返回值

有一部分接口可能会有返回值。

**如果你是在开发 Android 应用，**可以用`onActivityResult`方法接收返回值。

**如果你是用 Tasker 等自动化应用：**

一般这类应用没法接收 Activity 类型的返回值。所以你需要增加一个 broadcast 参数，然后使用`收到的意图`事件来接收返回值。

详情可以查看下文的 broadcast 广播参数。

<br/>

### 基础知识 - 未列出的参数

URL Scheme 只处理各接口参数表里列出的 query 参数。未列入的参数会被忽略，请求仍可能成功。请以各接口参数表为准。

### 基础知识 - 排序依据（order）

部分 API 接口提供了排序依据（`order`）的设置字段：

`order` 字段用于确定项目在列表中的相对排序。

**注意：`order` 的数值本身并无独立意义，只有在与其他项目进行对比时才发挥作用**。

因此，更新 `order` 字段时，建议您 **同时对多个项目的 `order` 值进行交换或对整个列表的 `order` 值进行重新排序**，以确保排序结果的可预测性。

**请勿仅更新单个项目的 `order` 值**，因为这将导致排序结果不可预期。

此外，App 的内部排序逻辑可能会根据不同版本随时进行调整，单次更新 `order` 值无法保证在未来版本中的一致性或预期效果。

### 基础知识 - JSON 数据结构

?> 需要 v1.98.0+

本节介绍 API 中常用的 JSON 数据结构。

#### 1. 物品奖励结构

用于指定物品奖励的 JSON 数组，每个物品包含 ID 和数量。

```json
[
    {
        "item_id": 1,
        "amount": 2
    },
    {
        "item_id": 2,
        "amount": 3
    }
]
```

#### 2. 成就解锁条件结构

条件类型 `7` 表示当前金币数达到 `target`。这类条件无需关联对象，其他类型的 `related_id` 见条件表。

```json
[
    {
        "type": 7,
        "related_id": null,
        "target": 1000000
    }
]
```

#### 3. 购买限制结构

`purchase_limit` 是一个 JSON 数组，其中每个对象代表一条限制规则。

| 字段 | 含义 | 类型 | 是否必须 | 备注 |
| ---- | ---- | ---- | -------- | ---- |
| limitType | 限制类型 | 数字 | 是 | 见下方类型表 |
| limitNumber | 主要数值 | 数字 | 否* | 用于次数/区间类规则 |
| maxNumber | 区间上限 | 数字 | 否 | 用于属性等级区间、拥有物品数量区间 |
| limitId | 关联目标 ID | 数字 | 否* | 属性 / 物品 / 任务 / 任务周期 / 成就类规则需要 |
| extendInfo | 扩展信息 | 字符串 | 否 | 用于时间类规则；字段值本身是一个 JSON 字符串 |

**类型定义**

| limitType | 含义 | 必填字段 / 说明 |
| --------- | ---- | --------------- |
| 0 | 每日周期数量限制 | `limitNumber`：每天最多次数 |
| 1 | 每周周期数量限制 | `limitNumber`：每周最多次数 |
| 2 | 每月周期数量限制 | `limitNumber`：每月最多次数 |
| 3 | 每年周期数量限制 | `limitNumber`：每年最多次数 |
| 10 | 属性等级限制 | `limitId`：属性 ID<br/>`limitNumber`：最低等级<br/>`maxNumber`：可选，最高等级 |
| 20 | 每日时间段限制 | `extendInfo`：`{"startMinuteOfDay":540,"endMinuteOfDay":1320}` |
| 21 | 每周几限制 | `extendInfo`：`{"weekdays":[1,2,3,4,5]}`<br/>周一 = 1，周日 = 7 |
| 22 | 绝对时间段限制 | `extendInfo`：`{"startMillis":1710000000000,"endMillis":1710086400000}` |
| 23 | 月份限制 | `extendInfo`：`{"months":[1,6,12]}` |
| 24 | 每月日期限制 | `extendInfo`：`{"daysOfMonth":[1,15,31]}` |
| 30 | 拥有某物品数量限制 | `limitId`：目标物品 ID<br/>`limitNumber`：最小拥有数量<br/>`maxNumber`：可选，最大拥有数量 |
| 31 | 完成某任务限制 | `limitId`：任务 ID |
| 32 | 解锁某成就限制 | `limitId`：成就 ID |
| 33 | 按任务周期完成限制 | `limitId`：重复任务组 ID（`groupId`）<br/>按该任务组最新已开始周期是否完成来判定 |

**说明**

- 为兼容旧写法，可以不传 `maxNumber` 与 `extendInfo`。
- `limitType=33` 时，`limitId` 不是任务 ID，而是重复任务的 `groupId`。
- `extendInfo` 本身是字符串字段，因此通过 URL 调用 API 时，内部 JSON 字符串通常还需要额外转义/编码一次。

**示例：**

```json
[
    {
        "limitType": 0,
        "limitNumber": 5
    },
    {
        "limitType": 10,
        "limitId": 1,
        "limitNumber": 5,
        "maxNumber": 10
    }
]
```

#### 4. 商品效果结构

效果类型 `2` 会增加金币。以下示例的奖励范围是 100 到 200 金币。

```json
[
    {
        "type": 2,
        "info": {
            "min": 100,
            "max": 200
        }
    }
]
```

#### 效果类型说明

?> v1.102.0+ 新增了 10-16 等效果类型，并增强了金币/经验值效果参数（支持 min/max 随机与正负变动等）。

| 类型代码 | 含义 | 参数说明 |
| ------- | ---- | ------- |
| 0 | 无特殊效果 | 无需参数 |
| 1 | 不可使用 | 无需参数 |
| 2 | 增加金币 | min: 最小金币数<br/>max: 最大金币数（可选，不填则等于min）<br/>using_limit: 是否应用系统限制（可选） |
| 3 | 减少金币 | min: 最小金币数<br/>max: 最大金币数（可选，不填则等于min）<br/>using_limit: 是否应用系统限制（可选） |
| 4 | 增加经验值 | ids: 技能ID数组<br/>value: 经验值（旧写法，等同 min）<br/>min: 最小经验值（value 不存在时可用）<br/>max: 最大经验值（可选，不填则等于min/value）<br/>using_limit: 是否使用限制（可选，默认false） |
| 5 | 减少经验值 | ids: 技能ID数组<br/>value: 经验值（旧写法，等同 min）<br/>min: 最小经验值（value 不存在时可用）<br/>max: 最大经验值（可选，不填则等于min/value）<br/>using_limit: 是否使用限制（可选，默认false） |
| 6 | 简易合成 | require_number: 需求数量<br/>item_id: 物品ID |
| 7 | 开箱 | items: 物品数组，每个物品包含：<br/>- item_id: 物品ID<br/>- amount: 数量<br/>- probability: 概率<br/>- is_fixed_reward: 是否固定奖励 |
| 8 | 倒计时 | seconds: 倒计时秒数 |
| 9 | 网页链接 | url: 链接地址<br/>use_web_view: 是否使用内置浏览器（可选，默认false） |
| 10 | 记录感想 | 无需参数 |
| 11 | 变动金币（可增可减） | min: 最小金币数（可为负）<br/>max: 最大金币数（可选，不填则等于min）<br/>using_limit: 是否应用系统限制（可选） |
| 12 | 变动经验值（可增可减） | ids: 技能ID数组<br/>value: 经验值（旧写法，等同 min）<br/>min: 最小经验值（可为负）<br/>max: 最大经验值（可选，不填则等于min/value）<br/>using_limit: 是否使用限制（可选，默认false） |
| 13 | 增加物品库存 | item_id: 目标物品ID<br/>min: 最小库存变动<br/>max: 最大库存变动（可选，不填则等于min）<br/>using_limit: 是否应用库存限制（可选） |
| 14 | 减少物品库存 | item_id: 目标物品ID<br/>min: 最小库存变动<br/>max: 最大库存变动（可选，不填则等于min）<br/>using_limit: 是否应用库存限制（可选） |
| 15 | 变动物品库存（可增可减） | item_id: 目标物品ID<br/>min: 最小库存变动（可为负）<br/>max: 最大库存变动（可选，不填则等于min）<br/>using_limit: 是否应用库存限制（可选） |
| 16 | 播放音效 | file_name: 本地音效文件名（优先）<br/>uri: 导入音效的 Uri（可替代 file_name）<br/>display_name: 显示名称（可选） |

**效果示例：**

增加随机金币：

```json
{
    "type": 2,
    "info": {
        "min": 100,
        "max": 200
    }
}
```

增加经验值：

```json
{
    "type": 4,
    "info": {
        "ids": [1, 2],
        "value": 50,
        "using_limit": false
    }
}
```

随机增减金币：

```json
{
    "type": 11,
    "info": {
        "min": -10,
        "max": 20
    }
}
```

随机增减目标物品库存：

```json
{
    "type": 15,
    "info": {
        "item_id": 1,
        "min": -3,
        "max": 5
    }
}
```

播放音效：

```json
{
    "type": 16,
    "info": {
        "display_name": "API测试音效",
        "uri": "android.resource://net.sarasarasa.lifeup/raw/bellringing"
    }
}
```

开箱效果：

```json
{
    "type": 7,
    "info": {
        "items": [
            {
                "item_id": 1,
                "amount": 1,
                "probability": 50,
                "is_fixed_reward": false
            },
            {
                "item_id": 2,
                "amount": 1,
                "probability": 50,
                "is_fixed_reward": true
            }
        ]
    }
}
```

<br/>

## 接口文档

### 弹出消息

**方法名：**toast

**说明：**弹出各种样式的消息

**示例：**[[lifeup://api/toast?text=好好生活，好好吃饭！&type=1&isLong=true](lifeup://api/toast?text=好好生活，好好吃饭！&type=1&isLong=true)](lifeup://api/goto?page=lab)

**解释：**以奖励样式弹出提示“好好生活，好好吃饭！”，并且显示较长时间。

> 点击示例的链接可以测试效果

| 参数   | 含义             | 取值            | 示例           | 是否必须 | 备注                                                         |
| ------ | ---------------- | --------------- | -------------- | -------- | ------------------------------------------------------------ |
| text   | 要提示的文本消息 | 任意文本        | 你学会了调用！ | 是       |                                                              |
| type   | 文本样式类型     | 数字从0到6其一  | 1              | 否       | 0 - 普通样式<br/>1 - 奖励样式<br/>2 - 番茄样式<br/>3 - 成功样式<br/>4 - 提示样式<br/>5 - 警告样式<br/>6 - 错误样式 |
| isLong | 显示时长         | true 或者 false | true           | 否       | true - 长<br/>false - 短                                     |

<br/>

### 奖励

**方法名：**reward

**说明：**直接提供奖励，可定制奖励理由

**示例：**

- 获得 1 点金币，获得原因为「学习API调用」。且原因会在金币详情页面展示：

  [lifeup://api/reward?type=coin&content=学习API调用&number=1](lifeup://api/reward?type=coin&content=学习API调用&number=1)

- 获得 300 点「学识、创造力」经验值，获得原因为「学习API调用」。且原因会在经验值详情页面展示：

  [lifeup://api/reward?type=exp&content=学习API调用&number=300&skills=2&skills=6](lifeup://api/reward?type=exp&content=学习API调用&number=300&skills=2&skills=6)

- 获得 1 个模糊匹配「金币」商品，获得原因为「学习API调用」。且原因会在仓库历史页面展示：

  [lifeup://api/reward?type=item&content=学习API调用&number=1&item_name=金币](lifeup://api/reward?type=item&content=学习API调用&number=1&item_name=金币)

| 参数      | 含义             | 取值                                   | 示例        | 是否必须 | 备注                                                         |
| --------- | ---------------- | -------------------------------------- | ----------- | -------- | ------------------------------------------------------------ |
| type      | 奖励类型         | 目前仅支持：<br/>coin<br/>exp<br/>item | coin        | 是       | coin - 金币<br/>exp - 经验值<br/>item - 商品                 |
| content   | 奖励原因         | 任意文本                               | 学习API调用 | 是       | -                                                            |
| skills    | 技能（属性）     | 大于 0 的数字数组                      | 1           | 否       | 仅当 type 为 exp 时可用<br/>支持数组（如&skills=1&skills=2&skills=3）<br/>获取方式请查看上文 「基础知识 - 人升数据 ID」 |
| number    | 奖励数量         | 大于 0 的数字                          | 1           | 是       | 如果是金币，取值最大为999999<br/>如果是经验值，取值最大为99999<br/>如果是商品，取值最大为999999（超出按上限发放）<br/>开启「设置 → 实验 → 减少应用限制」后，金币/商品上限为999999999，经验值上限为99999999 |
| item_id   | 商品id           | 大于 0 的数字                          | 1           | 否*      | 仅当 type 为 item 时可用                                     |
| item_name | 商品名称         | 任意文本                               | 金币        | 否*      | 仅当 type 为 item 时可用，模糊匹配                           |
| silent    | 是否要禁用UI提示 | true 或者 false                        | false       | 否       | 默认为 false                                                 |

<br/>

### 惩罚

**方法名：**penalty

**说明：**直接提供惩罚，可定制惩罚理由

**示例：** *基本同奖励接口

- 惩罚 1 点金币，获得原因为「睡了懒觉」。且原因会在金币详情页面展示：

  [lifeup://api/penalty?type=coin&content=睡了懒觉&number=1](lifeup://api/penalty?type=coin&content=睡了懒觉&number=1)

- 惩罚 300 点「力量」经验值，原因为「睡了懒觉」。且原因会在经验值详情页面展示：

  [lifeup://api/penalty?type=exp&content=睡了懒觉&number=300&skills=1](lifeup://api/penalty?type=exp&content=睡了懒觉&number=300&skills=1)

- 惩罚 1 个模糊匹配「金币」商品，原因为「睡了懒觉」。且原因会在仓库历史页面展示：

  [lifeup://api/penalty?type=item&content=睡了懒觉&number=1&item_name=金币](lifeup://api/penalty?type=item&content=睡了懒觉&number=1&item_name=金币)

| 参数      | 含义             | 取值                                   | 示例     | 是否必须 | 备注                                                         |
| --------- | ---------------- | -------------------------------------- | -------- | -------- | ------------------------------------------------------------ |
| type      | 惩罚类型         | 目前仅支持：<br/>coin<br/>exp<br/>item | coin     | 是       | coin - 金币<br/>exp - 经验值<br/>item - 商品                 |
| content   | 惩罚原因         | 任意文本                               | 睡了懒觉 | 是       | -                                                            |
| skills    | 技能（属性）     | 大于 0 的数字数组                      | 1        | 否       | 仅当 type 为 exp 时可用<br/>支持数组（如&skills=1&skills=2&skills=3）<br/>获取方式请查看上文 「基础知识 - 人升数据 ID」 |
| number    | 奖励数量         | 大于 0 的数字                          | 1        | 是       | 如果是金币，取值最大为999999<br/>如果是经验值，取值最大为99999<br/>如果是商品，取值最大为999999（超出按上限发放）<br/>开启「设置 → 实验 → 减少应用限制」后，金币/商品上限为999999999，经验值上限为99999999 |
| item_id   | 商品id           | 大于 0 的数字                          | 1        | 否*      | 仅当 type 为 item 时可用                                     |
| item_name | 商品名称         | 任意文本                               | 金币     | 否*      | 仅当 type 为 item 时可用，模糊匹配                           |
| silent    | 是否要禁用UI提示 | true 或者 false                        | false    | 否       | 默认为 false                                                 |

<br/>

### 编辑金币

**方法名：**edit_coin

**说明：**直接编辑用户的金币余额。金币数量将被设置为指定的值。变更原因可自定义，并将显示在金币历史记录中。

**示例：**

- 将金币设置为1000，原因为"API调整"：<a href="lifeup://api/edit_coin?coin=1000&content=API调整">lifeup://api/edit_coin?coin=1000&content=API调整</a>
- 静默将金币设置为500：<a href="lifeup://api/edit_coin?coin=500&silent=true">lifeup://api/edit_coin?coin=500&silent=true</a>

| 参数 | 含义 | 取值 | 示例 | 是否必须 | 备注 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| coin | 目标金币数量 | 大于等于0的数字 | 1000 | 是 | 操作后的最终金币余额，最大值为999999 |
| content | 变更原因 | 任意文本 | API调整 | 否 | 如未提供则使用系统默认原因 |
| reason | 变更原因（别名） | 任意文本 | API调整 | 否 | content参数的别名 |
| silent | 禁用UI通知 | true或false | false | 否 | 默认为false，设置为true时不显示提示消息 |

<br/>

### 任务

#### 添加任务

?> 部分参数需要 v1.98.0+

**方法名：**add_task

**说明：**直接添加一个任务

通过 API 创建负面任务（`task_type=2`）时，`coin_penalty_factor` 和 `exp_penalty_factor` 均固定为 `1`，即使请求或模板指定了 `0` 或其他值也不例外。

**示例：**
[lifeup://api/add_task?todo=这是自动添加的任务&notes=备注&coin=10&coin_var=1&exp=2048&skills=1&skills=2&skills=3&category=0&item_name=金币](lifeup://api/add_task?todo=这是自动添加的任务&notes=备注&coin=10&coin_var=1&exp=2048&skills=1&skills=2&skills=3&category=0&item_name=金币)

`lifeup://api/add_task?todo=Yoga&frequency=1&deadline=1924992000000&reminder_before_deadline_ms=600000&repeat_end_mode=0&repeat_target_times=3&repeat_end_behavior=1`

`task.auto_rewards` — 可将一个或两个参数设为 `true`。按本次保存的 `importance` 和 `difficulty` 计算奖励，经验还取决于选中的可用属性（`skills`）数量，重复属性只计一次。只保存计算结果，不保存开关。省略或传 `false` 时沿用原有数值规则。

例如，属性 2 可用时，以下请求会保存 70 金币和 390 经验。

`lifeup://api/add_task?todo=Study&importance=4&difficulty=2&skills=2&auto_coin=true&auto_exp=true`

`/info` → `capabilities` — 先检查对应能力。旧端可能忽略新参数，仍执行其他修改。

- 绝对时间 `remind_time`、两种相对提醒和清除提醒只能选一项。相对提醒需要对应时间，0 表示准时提醒。
- 显式模式决定采用哪个正值。未指定时，新增优先使用传入的日期，编辑优先使用正次数。单传 0 不会清除规则。 默认终止重复并包含结束时间。

| 参数             | 含义           | 取值                | 示例       | 是否必须 | 备注                           |
| --------------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| todo            | 任务内容       | 任意文本           | 写日记     | 是       |                               |
| notes           | 备注           | 任意文本           | 备注       | 否       | 默认为空                       |
| coin            | 金币奖励       | 大于等于0的数字    | 10        | 否       | 默认为 0，受系统限制约束        |
| coin_var        | 金币奖励浮动值  | 大于等于 0 的数字  | 1         | 否       | 默认为 0；如大于 0，则在 [coin, coin+coin_var] 范围内随机 |
| auto_coin | 本次自动计算金币 | `true`, `false` | true | 否 | 覆盖 `coin`，将 `coin_var` 设为 0。 |
| auto_exp | 本次自动计算经验 | `true`, `false` | true | 否 | 覆盖 `exp`。没有可用属性时为 0。 |
| exp             | 经验值奖励     | 大于等于0的数字    | 100       | 否       | 默认为 0，受系统限制约束        |
| skills          | 技能ID         | 大于 0 的数字数组   | 1         | 否       | 支持数组（如 &skills=1&skills=2）|
| category        | 清单ID         | 大于等于 0 的数字   | 0         | 否       | 默认为 0（默认清单）；不能选择智能清单 |
| frequency       | 重复频次       | 整数               | 0         | 否       | 默认为 0（单次）<br/>0 - 单次<br/>1 - 每日<br/>N (N>1) - 每 N 日<br/>-1 - 无限<br/>-3 - 艾宾浩斯（需v1.99.1）<br/>-4 - 每月<br/>-5 - 每年 |
| weekdays        | 每周几         | `1,3,5` 或 `none` | 1,3,5     | 否       | v1.106.0+；1=周一 … 7=周日，列出**要重复**的星期。出现时 frequency 须省略或为 1。add 不接受 `none`；edit 传 `none` 清回每日。七天都给时按每日处理 |
| importance      | 重要程度       | [1, 4]            | 1         | 否       | 默认为 1                       |
| difficulty      | 困难程度       | [1, 4]            | 1         | 否       | 默认为 1                       |
| deadline        | 截止时间       | 时间戳（毫秒）     | 1640995200000 | 否    |                               |
| no_deadline     | 无期限         | true/false         | true      | 否       | v1.104.0+；仅对重复任务有效，传入 `&no_deadline=true` 时会清除具体截止时间 |
| color           | 标签颜色       | 颜色字符串         | #66CCFF    | 否       | #需要转义为%23                 |
| background_url  | 背景图片URL    | 网络地址URL        | http://example.com/bg.jpg | 否 | 必须是可访问的网络图片地址    |
| background_alpha| 背景透明度     | [0, 1] 之间的浮点数 | 0.5        | 否      | 默认为 1.0                    |
| enable_outline  | 启用文字轮廓   | true 或者 false    | false      | 否       | 仅当设置 background_url 时有效，为文字添加轮廓以提高可读性 |
| use_light_remark_text_color | 使用浅色备注文字 | true 或者 false | false | 否 | 仅当设置 background_url 时有效，使用浅色显示备注文字 |
| start_time      | 开始时间       | 时间戳（毫秒）     | 1640995200000 | 否     | 任务开始时间                  |
| auto_use_item   | 自动使用奖励物品| true 或者 false   | false      | 否       | 完成任务时自动使用奖励物品      |
| remind_time     | 提醒时间       | 时间戳（毫秒）     | 1640995200000 | 否    | 任务提醒时间                  |
| reminder_before_start_ms | 开始前提醒 | ≥ 0 ms | 0 | 否 | `task.relative_reminder` |
| reminder_before_deadline_ms | 截止前提醒 | ≥ 0 ms | 600000 | 否 | `task.relative_reminder` |
| pin             | 置顶           | true 或者 false    | false     | 否       | 将任务置顶显示                 |
| words           | 完成激励语     | 任意文本           | 太棒了！   | 否       | 任务完成时显示的激励文本       |
| frozen          | 是否冻结       | true 或者 false    | false     | 否       | 默认为 false                   |
| freeze_until    | 冻结截止时间   | 时间戳（毫秒）     | 1640995200000 | 否    | 仅当 frozen 为 true 时生效     |
| coin_penalty_factor | 金币惩罚系数| [0, 100) 之间的浮点数 | 0.5    | 否       |                               |
| exp_penalty_factor | 经验惩罚系数 | [0, 100) 之间的浮点数 | 0.5    | 否       |                               |
| write_feelings  | 是否启用感想   | true 或者 false    | false     | 否       | 默认为 false                   |
| item_id         | 物品ID         | 大于 0 的数字      | 1         | 否*      | 与 item_name 必须提供其中一个   |
| item_name       | 物品名称       | 任意文本           | 宝箱      | 否*      | 与 item_id 必须提供其中一个     |
| item_amount     | 物品数量       | [1, 99]           | 1         | 否       | 默认为 1                       |
| items           | 物品奖励       | JSON文本           | 参见[物品奖励结构](#1-物品奖励结构) | 否 | 可一次性设置多个物品奖励 |
| task_type       | 任务类型       | [0, 4]            | 0         | 否       | 需v1.99.1, 0 - 普通任务<br/>1 - 计数任务<br/>2 - 负面任务<br/>3 - API任务<br/>4 - 计时任务（v1.102.0+） |
| target_times    | 目标次数       | 大于0的整数        | 1         | 否       | 仅当 task_type 为1(计数任务)时有效 |
| is_affect_shop_reward | 是否影响商店奖励 | true/false      | false    | 否       | 当 task_type 为1(计数任务)时有效，是否影响商品的奖励计算         |
| enable_proportional_settlement | 启用按比例结算 | true/false | false | 否 | v1.104.0+；仅当 task_type 为1(计数任务)时有效。开启后，计数进度结算会按完成比例发放奖励，最终完成不会重复发放已结算奖励 |
| expected_focus_minutes | 预期专注分钟数 | 大于 0 的整数 | 25 | 否 | 仅当 task_type 为4(计时任务)时有效；默认 25（v1.102.0+） |
| repeat_end_mode | 重复结束模式 | 0 或 1 | 0 | 否 | 仅对重复任务有效（frequency 非 0 / -1）<br/>0 - 按次数结束<br/>1 - 按日期结束（v1.102.0+） |
| repeat_target_times | 重复结束次数 | 大于 0 的整数 | 3 | 否 | repeat_end_mode=0 时使用（或通过该字段自动推断）；注意不要与 target_times（计数任务目标次数）混淆（v1.102.0+） |
| repeat_end_date | 重复结束日期 | 时间戳（毫秒） | 1640995200000 | 否 | repeat_end_mode=1 时使用（或通过该字段自动推断）（v1.102.0+） |
| repeat_end_behavior | 重复结束后的行为 | 0 或 1 | 0 | 否 | 0 - 终止任务<br/>1 - 冻结任务（v1.102.0+） |
| repeat_end_inclusive | 包含结束时间 | `true` / `false` | true | 否 | `repeat_end_mode=1`<br/>`task.repeat_end_mode` |

**返回数据：**

| 字段名   | 类型   | 说明       | 示例 | 备注             |
| -------- | ------ | ---------- | ---- | ---------------- |
| task_id  | 数字   | 任务ID     | 1000 |                  |
| task_gid | 数字   | 任务组ID   | 1000 |                  |

<br/>

#### 完成任务

**方法名：**complete

**说明：**触发任务完成，只会搜索到未完成的任务

**示例：**

- 完成id为1的任务：[lifeup://api/complete?id=1](lifeup://api/complete?id=1)
- 完成「任务组id」为1的任务：[lifeup://api/complete?gid=1](lifeup://api/complete?gid=1)
- 根据名字搜索任务并完成：[lifeup://api/complete?name=开始使用&ui=true](lifeup://api/complete?name=开始使用&ui=true)

**解释：**

每个任务都有一个 id。

对于重复任务而言，每次重复id都会刷新，但「任务组id」会保持不变。

id 的获取方法为「实验」页面打开「开发者模式」，然后在「任务详情」页面即可查看。

| 参数                      | 含义                     | 取值                                     | 示例     | 是否必须 | 备注                                                         |
| ------------------------- | ------------------------ | ---------------------------------------- | -------- | -------- | ------------------------------------------------------------ |
| id                        | 任务id                   | 大于 0 的数字                            | 1        | 否*      | 任务id；如果是重复任务，每次重复，id都会更新。               |
| gid                       | 任务组id                 | 大于 0 的数字                            | 1        | 否*      | 任务组id；                                                   |
| name                      | 名称                     | 任意文本                                 | 睡觉     | 否*      | 模糊搜索，只会完成搜索到的其中一个任务                       |
| ui                        | 是否展示弹窗UI           | true 或 false                            | true     | 否       | 默认为 false，只在后台显示一条消息                           |
| count                     | 计数值                   | 数字                                     | 1        | 否       | 仅适用于计数任务，请搭配`count_set_type`参数使用             |
| count_set_type            | 如何设置计数值           | 以下数值其一：<br/>absolute<br/>relative | absolute | 否       | 默认值为relative<br/>absolute - 绝对取值，即直接将目标设置为 value<br/>relative - 相对取值，在原数值的基础上增加或减少 |
| count_force_sum_up        | 是否强制结算计数任务奖励 | true 或 false                            | true     | 否       |                                                              |
| reward_factor             | 奖励系数                 | 大于0的浮点数                            | 1.1      | 否       | 不适用于计数任务<br/>奖励系数会影响奖励的经验值、金币数值（暂不影响商品数量） |

`/info` → `capabilities` → `complete.freeze`. 普通本地重复任务达到结束条件时，`repeat_end_behavior=1` 会创建并冻结下一期，0 则停止重复。

`lifeup://api/complete?gid=1&ui=false`

`ui=false` 同步完成任务时（含计数任务实际结算完成），返回 `id` 和 `operation=complete`。仅更新进度时没有这份回执。若生成下一期，还会返回其 `next_task_id` 和冻结状态 `next_frozen`。

惩罚任务会被放弃，返回 `id`、`operation=give_up` 和 `desc`。

**注意：**

1. 为了能够匹配到任务，id、gid、name 必须提供其一。
2. 计时任务不支持通过该接口手动完成（v1.102.0+）。

<br/>

#### 放弃任务

**方法名：**give_up

**说明：**触发任务放弃

**示例：**

- 根据名字搜索任务并放弃：[lifeup://api/give_up?name=早起](lifeup://api/give_up?name=早起)

**解释：**

| 参数 | 含义     | 取值          | 示例 | 是否必须 | 备注                                           |
| ---- | -------- | ------------- | ---- | -------- | ---------------------------------------------- |
| id   | 任务id   | 大于 0 的数字 | 1    | 否*      | 任务id；如果是重复任务，每次重复，id都会更新。 |
| gid  | 任务组id | 大于 0 的数字 | 1    | 否*      | 任务组id；                                     |
| name | 名称     | 任意文本      | 早起 | 否*      | 模糊搜索，仅会对搜索到的其中一个任务执行放弃操作 |

**注意：**

1. 为了能够匹配到任务，id、gid、name 必须提供其一。
2. 已经完成的任务不可放弃。

<br/>

#### 冻结任务

**方法名：**freeze

**说明：**触发任务冻结，只适用于重复任务

**示例：**

- 根据名字搜索任务并冻结：[lifeup://api/freeze?name=早起](lifeup://api/freeze?name=早起)

**解释：**

| 参数 | 含义        | 取值          | 示例          | 是否必须 | 备注                                           |
| ---- | ----------- | ------------- | ------------- | -------- | ---------------------------------------------- |
| id   | 任务id      | 大于 0 的数字 | 1             | 否*      | 任务id；如果是重复任务，每次重复，id都会更新。 |
| gid  | 任务组id    | 大于 0 的数字 | 1             | 否*      | 任务组id；                                     |
| name | 名称        | 任意文本      | 早起          | 否*      | 模糊搜索，仅会对搜索到的其中一个任务执行冻结操作 |
| time | 冻结直至... | 时间戳        | 1661688800682 | 否       | -                                              |

**注意：**

1. 为了能够匹配到任务，id、gid、name 必须提供其一。

<br/>

#### 解冻任务

**方法名：**unfreeze

**说明：**触发任务解冻

**示例：**

- 根据名字搜索任务并解冻：[lifeup://api/unfreeze?name=早起](lifeup://api/unfreeze?name=早起)

**解释：**

| 参数 | 含义     | 取值          | 示例 | 是否必须 | 备注                                           |
| ---- | -------- | ------------- | ---- | -------- | ---------------------------------------------- |
| id   | 任务id   | 大于 0 的数字 | 1    | 否*      | 任务id；如果是重复任务，每次重复，id都会更新。 |
| gid  | 任务组id | 大于 0 的数字 | 1    | 否*      | 任务组id；                                     |
| name | 名称     | 任意文本      | 早起 | 否*      | 模糊搜索，仅会对搜索到的其中一个任务执行解冻操作 |

**注意：**

1. 为了能够匹配到任务，id、gid、name 必须提供其一。

<br/>

#### 删除任务

**方法名：**delete_task

**说明：**触发任务删除

**示例：**

- 根据名字搜索任务并删除：[lifeup://api/delete_task?name=早起](lifeup://api/delete_task?name=早起)

**解释：**

| 参数 | 含义     | 取值          | 示例 | 是否必须 | 备注                                           |
| ---- | -------- | ------------- | ---- | -------- | ---------------------------------------------- |
| id   | 任务id   | 大于 0 的数字 | 1    | 否*      | 任务id；如果是重复任务，每次重复，id都会更新。 |
| gid  | 任务组id | 大于 0 的数字 | 1    | 否*      | 任务组id；                                     |
| name | 名称     | 任意文本      | 早起 | 否*      | 模糊搜索，仅会对搜索到的其中一个任务执行删除操作 |

**注意：**

1. 为了能够匹配到任务，id、gid、name 必须提供其一。

<br/>

### 编辑任务

?> 需要 v1.98.0+

**方法名：**edit_task

**说明：**编辑已有任务的内容和属性

**示例：**
[lifeup://api/edit_task?id=1&todo=修改后的任务内容&notes=备注&coin=10&exp=20&skills=1&skills=2&category=0](lifeup://api/edit_task?id=1&todo=修改后的任务内容&notes=备注&coin=10&exp=20&skills=1&skills=2&category=0)

`lifeup://api/edit_task?id=1&auto_start=true&clear_reminder=true`

`task.auto_rewards` — 可将一个或两个参数设为 `true`。按本次保存的 `importance` 和 `difficulty` 计算奖励，经验还取决于选中的可用属性（`skills`）数量，重复属性只计一次。只保存计算结果，不保存开关。省略或传 `false` 时沿用原有数值规则。

以下示例只重算金币。以后编辑时如需重算，请再次传入对应参数。

`lifeup://api/edit_task?id=1&difficulty=3&auto_coin=true`

月度和年度任务更改日期后，下个周期沿用新日期。选择月末会继续按月末重复。

`/info` → `capabilities` — 先检查对应能力。旧端可能忽略新参数，仍执行其他修改。

- 绝对时间 `remind_time`、两种相对提醒和清除提醒只能选一项。相对提醒需要对应时间，0 表示准时提醒。
- 显式模式决定采用哪个正值。未指定时，新增优先使用传入的日期，编辑优先使用正次数。单传 0 不会清除规则。 次数不能小于当前周期。省略结束行为或边界时沿用原值，无原值时默认终止并包含结束时间。
- 数值字段须为有效数字，开关请传 `true` 或 `false`。例如 `repeat_target_times=abc` 会返回 `invalid_parameter`，同一请求中的标题和奖励也不会保存。
- `task.edit_fields` — 省略字段保留原值。`skills=` 和 `items=[]` 分别清空属性和物品奖励。修改计数目标或奖励可能重置进度并回退已结算奖励。 若修改目标次数或属性触发按比例结算进度重置，已发经验会从原属性扣回。
- 未完成且未冻结的任务按保存后算出的时间预约提醒。移除截止时间后，原截止提醒不再生效。
- 本地任务若设为“截止当天开始”，修改 `deadline` 会同步重算开始时间和相对提醒。只有传入 `start_time` 或 `auto_start=true` 才会切换开始模式。

| 参数                | 含义           | 取值                | 示例     | 是否必须 | 备注                           |
| ------------------ | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| id                 | 任务ID         | 大于 0 的数字      | 1        | 否*      | id、gid、name 必须提供其中一个  |
| gid                | 任务组ID       | 大于 0 的数字      | 1        | 否*      | id、gid、name 必须提供其中一个  |
| name               | 任务名称       | 任意文本           | 写日记    | 否*      | id、gid、name 必须提供其中一个  |
| todo               | 任务内容       | 任意文本           | 写周记    | 否       |                               |
| notes              | 备注           | 任意文本           | 备注内容  | 否       |                               |
| coin               | 金币奖励       | 大于等于0的数字     | 10       | 否       | 完成任务获得的金币数量，受系统限制约束         |
| coin_var           | 金币浮动值     | 大于 0 的数字      | 1        | 否       | 奖励将在 [coin, coin+coin_var] 范围内随机 |
| auto_coin | 本次自动计算金币 | `true`, `false` | true | 否 | 覆盖 `coin`，将 `coin_var` 设为 0。 |
| auto_exp | 本次自动计算经验 | `true`, `false` | true | 否 | 覆盖 `exp`。没有可用属性时为 0。 |
| exp                | 经验值奖励     | 大于等于0的数字     | 20       | 否       | 完成任务获得的经验值，受系统限制约束           |
| skills             | 技能ID         | 大于 0 的数字数组   | 1        | 否       | 支持数组（如 &skills=1&skills=2）|
| category           | 列表ID         | 大于或等于 0 的数字 | 0        | 否       | 0 表示默认列表，不能选择智能列表 |
| frequency       | 重复频次       | 整数               | 0         | 否       | 默认为 0（单次）<br/>0 - 单次<br/>1 - 每日<br/>N (N>1) - 每 N 日<br/>-1 - 无限<br/>-3 - 艾宾浩斯（需v1.99.1）<br/>-4 - 每月<br/>-5 - 每年 |
| weekdays        | 每周几         | `1,3,5` 或 `none` | 1,3,5     | 否       | v1.106.0+；与 add_task 相同。省略则不改；`none` 清回每日；改 frequency 为非 1 时会清掉每周几 |
| importance         | 重要程度       | [1, 4]            | 1        | 否       | 默认为 1                       |
| difficulty         | 难度等级       | [1, 4]            | 2        | 否       | 默认为 1                       |
| deadline           | 截止时间       | 时间戳（毫秒）     | 1640995200000 | 否 |                               |
| no_deadline        | 无期限         | true/false         | true     | 否       | v1.104.0+；仅对重复任务有效，传入 `&no_deadline=true` 时会清除具体截止时间 |
| remind_time        | 提醒时间       | 时间戳（毫秒）     | 1640995200000 | 否 |                               |
| reminder_before_start_ms | 开始前提醒 | ≥ 0 ms | 0 | 否 | `task.relative_reminder` |
| reminder_before_deadline_ms | 截止前提醒 | ≥ 0 ms | 600000 | 否 | `task.relative_reminder` |
| clear_reminder | 清除提醒 | `true` / `false` | true | 否 | 传入 `remind_time=null` 会保留原提醒。<br/>`edit_task.clear_reminder` |
| auto_start | 恢复自动开始 | `true` / `false` | true | 否 | 仅适用于非艾宾浩斯的本地任务。 不能同时传入 `start_time`<br/>`edit_task.auto_start` |
| clear_background | 清除背景 | `true` / `false` | true | 否 | 不能同时传入 `background_url`, `background_alpha`, `enable_outline`, `use_light_remark_text_color`<br/>`edit_task.clear_background` |
| start_time         | 开始时间       | 时间戳（毫秒）     | 1640995200000 | 否 |                               |
| color              | 标签颜色       | 颜色字符串         | #66CCFF  | 否       | #需要转义为%23                 |
| background_url     | 背景图片URL    | 网络地址URL        | http://example.com/bg.jpg | 否 |                    |
| background_alpha   | 背景透明度     | [0, 1] 之间的浮点数 | 0.5      | 否       |                               |
| enable_outline | 启用文字轮廓 | true 或者 false | false | 否 | 可单独调整已有背景的样式 |
| use_light_remark_text_color | 使用浅色备注文字 | true 或者 false | false | 否 | 可单独调整已有背景的样式 |
| item_id            | 物品ID         | 大于 0 的数字      | 1        | 否*      | 与 item_name 必须提供其中一个  |
| item_name          | 物品名称       | 任意文本           | 宝箱      | 否*      | 与 item_id 必须提供其中一个    |
| item_amount        | 物品数量       | [1, 99]           | 1        | 否       | 默认为 1                       |
| items              | 物品奖励JSON   | JSON文本           | [{"item_id":1,"amount":1}] | 否 | 可一次设置多个物品奖励 |
| auto_use_item      | 自动使用物品   | true 或者 false    | false    | 否       |                               |
| frozen             | 是否冻结       | true 或者 false    | false    | 否       | 默认为 false                  |
| freeze_until       | 冻结截止时间   | 时间戳（毫秒）     | 1640995200000 | 否 | 仅当 frozen 为 true 时生效    |
| coin_penalty_factor| 金币惩罚系数   | [0, 100) 之间的浮点数 | 0.5    | 否       |                               |
| exp_penalty_factor | 经验惩罚系数   | [0, 100) 之间的浮点数 | 0.5    | 否       |                               |
| write_feelings     | 是否启用感想   | true 或者 false    | false    | 否       |                               |
| pin                | 是否置顶       | true 或者 false    | false    | 否       |                               |
| words              | 完成激励语     | 任意文本           | 太棒了！  | 否       | 任务完成时显示的激励文本       |
| task_type       | 任务类型       | [0, 4]            | 0         | 否       | 需v1.99.1, 0 - 普通任务<br/>1 - 计数任务<br/>2 - 负面任务<br/>3 - API任务<br/>4 - 计时任务（v1.102.0+） |
| target_times    | 目标次数       | 大于0的整数        | 1         | 否       | 仅当 task_type 为1(计数任务)时有效 |
| is_affect_shop_reward | 是否影响商店奖励 | true/false      | false    | 否       | 当 task_type 为1(计数任务)时有效，是否影响商品的奖励计算         |
| enable_proportional_settlement | 启用按比例结算 | true/false | false | 否 | v1.104.0+；仅当 task_type 为1(计数任务)时有效。编辑现有计数任务时，可单独传入该参数来开关按比例结算；改变该设置或奖励配置时，可能按应用内规则重置/回滚已结算进度 |
| expected_focus_minutes | 预期专注分钟数 | 大于 0 的整数 | 25 | 否 | 仅当 task_type 为4(计时任务)时有效；默认 25（v1.102.0+） |
| repeat_end_mode | 重复结束模式 | 0 或 1 | 0 | 否 | 0 → `repeat_target_times`, 1 → `repeat_end_date`. `task.repeat_end_mode` |
| repeat_target_times | 重复结束次数 | 大于 0 的整数 | 3 | 否 | `repeat_end_mode=0`, ≥ `current_cycle` (v1.102.0+) |
| repeat_end_date | 重复结束日期 | 时间戳（毫秒） | 1640995200000 | 否 | 仅对重复任务有效（frequency 非 0 / -1）（v1.102.0+） |
| repeat_end_behavior | 重复结束后的行为 | 0 或 1 | 0 | 否 | 0 - 终止任务<br/>1 - 冻结任务（v1.102.0+） |
| repeat_end_inclusive | 包含结束时间 | `true` / `false` | true | 否 | `repeat_end_mode=1`<br/>`task.repeat_end_mode` |
| clear_repeat_end | 清除重复结束条件 | `true` / `false` | true | 否 | 仅适用于非艾宾浩斯的本地任务。清除结束条件还要求任务未完成。 不能同时传入 `repeat_target_times`, `repeat_end_*`<br/>`edit_task.clear_repeat_end` |
| coin_set_type     | 如何设置金币值 | One of:<br/>absolute<br/>relative | absolute | 否 | absolute - 直接设置金币为 value<br/>relative - 在原金币值的基础上增加或减少 |
| exp_set_type      | 如何设置经验值 | One of:<br/>absolute<br/>relative | absolute | 否 | absolute - 直接设置经验值为 value<br/>relative - 在原经验值的基础上增加或减少 |

**返回数据：**

| 字段名    | 类型   | 说明       | 示例 | 备注             |
| --------- | ------ | ---------- | ---- | ---------------- |
| task_id   | 数字   | 任务ID     | 1000 |                  |
| task_gid  | 数字   | 任务组ID   | 1000 |                  |
| current_cycle | 数字 | 当前周期 | 2 |  |
| repeat_end_enabled | `true` / `false` | 已设置重复结束条件 | true |  |
| repeat_end_mode | 数字 | 重复结束模式 | 0 | `repeat_end_enabled=true` |
| repeat_end_behavior | 数字 | 重复结束后的行为 | 1 | `repeat_end_enabled=true` |
| repeat_end_inclusive | `true` / `false` | 包含结束时间 | true | `repeat_end_enabled=true` |
| repeat_target_times | 数字 | 重复结束次数 | 3 | `repeat_end_mode=0` |
| repeat_end_date | 数字 | 重复结束日期 | 1924992000000 | `repeat_end_mode=1` |
| auto_start | `true` / `false` | 自动开始 | true |  |
| reminder_enabled | `true` / `false` | 已设置提醒 | true |  |
| background_enabled | `true` / `false` | 已设置自定义背景 | false |  |

<br/>

### 任务模板

?> 需要 v1.102.0+

**方法名：**task_template

**说明：** 管理任务模板，预览或按模板创建任务。

若模板启用了自动计算经验，且手机端未隐藏自动计算奖励功能，`method=apply` 会根据 `importance`、`difficulty` 和选中的可用属性数量（去重）重新计算经验。创建负面任务时，金币和经验惩罚系数均固定为 `1`。

**示例：**

- 列出模板：`lifeup://api/task_template?method=list`
- 创建（直接指定模板参数）：`lifeup://api/task_template?method=create&name=我的模板&todo=模板任务&frequency=0`
- 创建（从已有任务生成）：`lifeup://api/task_template?method=create&name=我的模板&from_task_id=1`
- 获取模板：`lifeup://api/task_template?method=get&id=1`
- 更新模板名称：`lifeup://api/task_template?method=update&id=1&name=新名称`
- 从任务更新模板内容：`lifeup://api/task_template?method=update&id=1&from_task_id=1`
- 删除模板：`lifeup://api/task_template?method=delete&id=1`
- 修改部分字段 (`task_template.patch`) → `lifeup://api/task_template?method=update&id=1&importance=3`
- 预览 (`task_template.preview`) → `lifeup://api/task_template?method=preview&id=1`
- 创建任务 (`task_template.apply`) → `lifeup://api/task_template?method=apply&id=1`

`/info` → `capabilities` — 先检查对应能力。旧端可能忽略新参数，仍执行其他修改。

`method=update` 可重命名、从任务替换内容，或仅修改以下字段 → `todo`, `notes`, `words`, `category`, `category_id`, `importance`, `difficulty`, `exp`, `coin`, `coin_var`, `frequency`, `weekdays`。不能同时传入 `from_task_id` 或 `from_task_gid` 和局部修改字段。`todo` 不能为空白，奖励非负，`weekdays` 遵循 `edit_task` 规则。

预览按手机时区和默认设置计算，不写入任务。仅返回适用的时间字段。 每次应用都会创建新任务，子任务从未完成状态开始。

预览采用手机计算的金币值，包括自动奖励。单次和无限制模板（`frequency=0`、`frequency=-1`）会保留暂不生效的重复结束目标和行为。

移除截止时间后，模板可保留提前提醒的偏移量。重新设置截止时间前，预览不显示该提醒，应用模板也不会预约它。直接新增或编辑任务时，未设截止时间却指定 `reminder_before_deadline_ms` 会被拒绝。

| 参数 | 含义 | 取值 | 示例 | 是否必须 | 备注 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| method | 操作 | list / get / create / update / delete / preview / apply | list | 是 | - |
| id | 模板ID | 大于 0 的数字 | 1 | 否* | 以下操作必填 get/update/delete/preview/apply (`template_id`) |
| template_id | 模板ID | 大于 0 的数字 | 1 | 否* | id 的别名 |
| name | 模板名称 | 任意文本 | 我的模板 | 否* | create 必填，update 可选 |
| from_task_id | 从任务生成/更新 | 大于 0 的数字 | 1 | 否 | 用于 create/update |
| from_task_gid | 从任务组生成/更新 | 大于 0 的数字 | 1 | 否 | 用于 create/update |
| todo | 模板任务内容 | 任意文本 | 写日记 | 否* | create 且不传 from_task_id/from_task_gid 时必填 |
| notes | 模板备注 | 任意文本 | 备注 | 否 | 默认为空 |
| category | 清单ID | 大于等于 0 的数字 | 0 | 否 | 别名：category_id |
| category_id | 清单ID | 大于等于 0 的数字 | 0 | 否 | category 的别名 |
| frequency | 重复频次 | 整数 | 0 | 否 | 与 add_task 的 frequency 含义一致 |
| weekdays | 每周几 | `1,3,5` | 1,3,5 | 否 | v1.106.0+；与 add_task 相同，create 不接受 `none` |
| importance | 重要程度 | [1, 4] | 1 | 否 | - |
| difficulty | 困难程度 | [1, 4] | 1 | 否 | - |
| coin | 金币奖励 | 数字 | 10 | 否 | - |
| coin_var | 金币奖励浮动值 | 数字 | 1 | 否 | - |
| exp | 经验值奖励 | 数字 | 100 | 否 | - |
| skills | 技能ID | 多参数数组 | 1 | 否 | 支持数组（如 &skills=1&skills=2） |
| skill_ids | 技能ID | JSON数组或逗号分隔 | [1,2] | 否 | skills 的替代写法 |
| deadline | 截止时间 | 时间戳（毫秒） | 1640995200000 | 否 | - |
| start_time | 开始时间 | 时间戳（毫秒） | 1640995200000 | 否 | - |
| remind_time | 提醒时间 | 时间戳（毫秒） | 1640995200000 | 否 | - |
| words | 完成激励语 | 任意文本 | 太棒了！ | 否 | - |
| task_type | 任务类型 | [0, 4] | 0 | 否 | 0 - 普通任务<br/>1 - 计数任务<br/>2 - 负面任务<br/>3 - API任务<br/>4 - 计时任务 |
| target_times | 目标次数 | 大于 0 的整数 | 10 | 否 | 仅当 task_type 为 1(计数任务)时有效 |
| is_affect_shop_reward | 是否影响商店奖励 | true/false | false | 否 | 仅当 task_type 为 1(计数任务)时有效 |
| enable_proportional_settlement | 启用按比例结算 | true/false | false | 否 | v1.104.0+；仅当 task_type 为 1(计数任务)时有效。模板生成任务后会保留该计数任务结算设置 |
| expected_focus_minutes | 预期专注分钟数 | 大于 0 的整数 | 25 | 否 | 仅当 task_type 为 4(计时任务)时有效 |
| repeat_end_mode | 重复结束模式 | 0 或 1 | 0 | 否 | 仅对重复任务有效（frequency 非 0 / -1）<br/>0 - 按次数结束<br/>1 - 按日期结束 |
| repeat_target_times | 重复结束次数 | 大于 0 的整数 | 3 | 否 | repeat_end_mode=0 时使用（或通过该字段自动推断） |
| repeat_end_date | 重复结束日期 | 时间戳（毫秒） | 1640995200000 | 否 | repeat_end_mode=1 时使用（或通过该字段自动推断） |
| repeat_end_behavior | 重复结束后的行为 | 0 或 1 | 0 | 否 | 0 - 终止任务<br/>1 - 冻结任务 |

**返回值：**

| 字段 | 含义 | 类型 | 备注 |
| ---- | ---- | ---- | ---- |
| templates | 模板列表（JSON字符串） | 文本 | 仅 method=list |
| count | 模板数量 | 数字 | 仅 method=list |
| template | 模板详情（JSON字符串） | 文本 | 仅 method=get |
| id | 模板ID | 数字 | get/create/update/delete |
| name | 模板名称 | 文本 | get/create/update |
| success | 是否成功 | true/false | create/update/delete |
| todo | 模板任务内容 | 任意文本 | `method=preview` |
| notes | 模板备注 | 任意文本 | `method=preview` |
| time_zone | 手机时区 | 任意文本 | `method=preview` |
| subtask_count | 子任务数 | 数字 | `method=preview` |
| coin | 基础金币 | Long | `method=preview` |
| coin_var | 额外浮动值 | Long | `method=preview` |
| start_time | 开始时间 | 数字 (ms) | `method=preview` |
| deadline | 截止时间 | 数字 (ms) | `method=preview` |
| remind_time | 提醒时间 | 数字 (ms) | `method=preview` |
| task_id | 任务ID | 数字 | `method=apply` |
| task_gid | 任务组ID | 数字 | `method=apply` |

<br/>

### 历史任务操作

?> 需要 v1.98.0+

**方法名：**history_operation

**说明：**对已完成/已放弃/已过期的任务进行操作

**示例：**

- 删除历史任务：[lifeup://api/history_operation?id=1&operation=delete](lifeup://api/history_operation?id=1&operation=delete)
- 将任务标记为放弃：[lifeup://api/history_operation?id=1&operation=set_to_give_up](lifeup://api/history_operation?id=1&operation=set_to_give_up)
- 重新开始任务：[lifeup://api/history_operation?id=1&operation=restart](lifeup://api/history_operation?id=1&operation=restart)
- 撤销完成：[lifeup://api/history_operation?id=1&operation=undo_complete](lifeup://api/history_operation?id=1&operation=undo_complete)

!> 此 API 仅适用于非未完成状态的任务（已完成、已放弃或已过期）

| 参数           | 含义           | 取值                | 示例     | 是否必须 | 备注                           |
| ------------- | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| id            | 任务ID         | 大于 0 的数字      | 1        | 是       | 历史任务的ID                   |
| operation     | 操作类型       | 以下数值其一：<br/>delete<br/>complete<br/>undo_complete<br/>set_to_give_up<br/>set_to_overdue<br/>edit_completed_time<br/>restart | delete | 是 | delete - 删除任务<br/>complete - 标记为已完成<br/>undo_complete - 撤销完成<br/>set_to_give_up - 标记为放弃<br/>set_to_overdue - 标记为过期<br/>edit_completed_time - 修改完成时间<br/>restart - 重新开始任务 |
| completed_time | 完成时间       | 时间戳（毫秒）     | 1640995200000 | 否* | 仅当 operation 为 edit_completed_time 时必须提供 |

**返回数据：**

| 字段名   | 类型   | 说明     | 示例 | 备注             |
| -------- | ------ | -------- | ---- | ---------------- |
| task_id  | 数字   | 任务ID   | 1000 | 操作的任务ID     |

#### `undo_complete` 说明

> [!NOTE]
> 重复任务跨日撤销需 **v1.107.3+**。

当 `operation` 为 `undo_complete` 时：

- 不允许撤销时，调用失败，返回 `error_code=undo_not_allowed`，任务状态不变。
- 成功时仍返回 `task_id`；指定历史任务恢复为未完成。

**非重复事项：** 规则与此前版本相同。

**普通本地重复任务**（按固定周期重复——按天（含每 N 天）、每月或每年，且每期有明确期限；非艾宾浩斯、非团队、非无限重复、非无期限）：

**共用条件**（完成当天与跨日均须满足）：

- 目标须为该重复组中**最新完成的一个周期**。
- **至多一个**仍在进行中的后继，且必须是上述完成周期的**直接**后继。

- **完成当天：** 在满足上述共用条件时可撤销（其余与原规则相同）。
- **跨日**（自 v1.107.3 起）：在满足共用条件且该完成周期**本期的计划期限**尚未到达时，也可撤销。此处的「期限」指该周期安排的任务到期时间，**不等于**你实际完成时记录的时间。
- 跨日还须同时满足：
  - 重复组内不存在其他**已结束**的后续周期（已放弃、已过期或已隐藏的历史记录也算）。
  - 该后继未被编辑、冻结或再次完成。
  - 后继上没有计数进度、按比例结算、已完成的子任务，或与之关联的专注（番茄）记录。
- **不新增跨日支持**的类型：无期限、无限重复、艾宾浩斯模式、团队任务；其余既有规则不变。

重复任务撤销成功后，原周期恢复未完成，原周期的开始/期限设置不变。**跨日**撤销成功时，若已生成且未改动的直接后继会被一并删除。

<br/>

### 商店设置

**方法名：**shop_settings

**说明：**调整各种商店设置

**示例：**

- 将ATM利率设置为0.01%：[lifeup://api/shop_settings?key=atm_interest&value=0.01](lifeup://api/shop_settings?key=atm_interest&value=0.01)
- 每次点击将利率提升0.01%：[lifeup://api/shop_settings?key=atm_interest&value=0.01&set_type=relative](lifeup://api/shop_settings?key=atm_interest&value=0.01&set_type=relative)
- 读取当前商店设置：[lifeup://api/shop_settings?query=true](lifeup://api/shop_settings?query=true)

| 参数     | 含义                     | 取值                                                         | 示例         | 是否必须 | 备注                                                         |
| -------- | ------------------------ | ------------------------------------------------------------ | ------------ | -------- | ------------------------------------------------------------ |
| key      | 类型                     | 目前仅支持：<br/>atm_interest<br/>credit_interest<br/>line_of_credit<br/>discount_rate_for_returning<br/>atm_balance | atm_interest | 写入时是 | 查询时可不传                                                 |
| value    | 数值                     | 浮点数（小数点）                                             | 0.01         | 写入时是 | 仅 `query=true` 时读取当前全部设置；不传 value 仍按旧合同报缺参 |
| set_type | 如何设置数值             | 以下数值其一：<br/>absolute<br/>relative                     | absolute     | 否       | absolute - 绝对取值，即直接将目标设置为 value<br/>relative - 相对取值，在原数值的基础上增加或减少 |
| silent   | 是否沉默执行（不显示UI） | 布尔值                                                       | false        | 否       | 仅 v1.93.0-beta01（502）+ 支持<br/>默认为 false，即会显示 UI 提示 |

<br/>

### 跳转

**方法名：**goto

**说明：**跳转「人升」中的某个页面

**示例：**[lifeup://api/goto?page=lab](lifeup://api/goto?page=lab)

**解释：**跳转到实验页面

| 参数 | 含义 | 取值                                                         | 示例 | 是否必须 | 备注                                                         |
| ---- | ---- | ------------------------------------------------------------ | ---- | -------- | ------------------------------------------------------------ |
| page | 页面 | 固定以下数值其一：<br/>main<br/>setting<br/>about<br/>pomodoro<br/>feelings<br/>achievement<br/>history<br/>add_task<br/>add_achievement<br/>add_achievement_cate<br/>exp<br/>coin<br/>backup<br/>add_item<br/>lab<br/>custom_attributes<br/>pomodoro_record<br/>dlc<br/>pomodoro_record<br/>synthesis - 合成<br/>pic_manage<br/>purchase_dialog<br/>use_item_dialog<br/>task_detail<br/>new_default<br/>achievement_list - 成就清单<br/>user_achievement - 具体某个成就清单，见下文<br/> | lab  | 是       | `purchase_dialog`指购买弹窗<br/>`use_item_dialog`指使用商品弹窗<br/>其他的都是具体的大页面 |

#### 1. 跳转商品购买/使用弹窗

> `use_item_dialog`参数引入自v1.94.0版本

当 `page` 参数为 `purchase_dialog`或`use_item_dialog`时，你可以指定商品id：

示例如：`lifeup://api/goto?page=purchase_dialog&id=1`

| 参数 | 含义   | 取值          | 示例 | 是否必须 | 备注   |
| ---- | ------ | ------------- | ---- | -------- | ------ |
| id   | 商品id | 大于 0 的数字 | 1    | 是       | 商品id |

<br/>

#### 2. 跳转首页的子页面

当 `page` 参数为 `main`时，你还可以额外指定跳转的子页面：

示例如，跳转到商店页面：`lifeup://api/goto?page=main&sub_page=shop`

| 参数        | 含义       | 取值                                                         | 示例 | 是否必须 | 备注                                                         |
| ----------- | ---------- | ------------------------------------------------------------ | ---- | -------- | ------------------------------------------------------------ |
| sub_page    | 子页面名称 | 固定以下数值其一：<br/>todo<br/>shop<br/>inventory<br/>achievement<br/>status<br/>me<br/>statistic<br/>pomodoro<br/>feelings<br/>world | shop | 否       |                                                              |
| category_id | 清单id     | 数字                                                         | 0    | 否       | 如果`sub_page`为含清单列表的页面，则可以指定跳转的清单id。<br/>如商店清单、仓库清单、任务清单。 |

#### 3. 跳转任务详情

当 `page` 参数为 `task_detail`时，你还可以额外指定跳转的任务 id：

示例如，跳转到指定任务 id 为 53 的详情页面：`lifeup://api/goto?page=task_detail&task_id=53`

| 参数      | 含义     | 取值     | 示例 | 是否必须 | 备注                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| task_id   | 任务id   | 任务id   | 53   | 否*      | 任务id；如果是重复任务，每次重复，id都会更新。 |
| task_gid  | 任务组id | 任务组id | 3    | 否*      | 任务组id                                       |
| task_name | 任务名称 | 字符串   | 早起 | 否*      | 任务名称，模糊匹配一个。                       |

**注意：**

1. 三个参数只需要提供其中之一。
   - 如果同时提供多个，会有内部的优先级顺序。但这属于未定义行为，APP 不会保证顺序。

#### 4. 跳转新建成就页面

当 `page` 参数为 `add_achievement`时，你还**需要**额外指定跳转的清单 id：

示例如，跳转到指定清单 id 为 1 的新建成就页面：`lifeup://api/goto?page=add_achievement&category_id=1`

| 参数      | 含义     | 取值     | 示例 | 是否必须 | 备注                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| category_id   | 成就清单id   | 成就清单id   | 1   | 是      |  |

#### 5. 跳转具体的成就清单页面

当 `page` 参数为 `user_achievement`时，你还**需要**额外指定跳转的清单 id：

示例如，跳转到指定清单 id 为 1 的成就清单页面：`lifeup://api/goto?page=user_achievement&category_id=1`

| 参数      | 含义     | 取值     | 示例 | 是否必须 | 备注                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| category_id   | 成就清单id   | 成就清单id   | 1   | 是      |  |

#### 6. 跳转具体的合成清单页面

当 `page` 参数为 `synthesis`时，你还**可选**额外指定跳转的清单 id：

示例如，跳转到指定清单 id 为 1 的合成清单页面：`lifeup://api/goto?page=synthesis&category_id=1`

| 参数      | 含义     | 取值     | 示例 | 是否必须 | 备注                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| category_id   | 合成清单id   | 合成清单id   | 1   | 否      |  |

你还可以以筛选模式打开合成页（v1.102.0+）：

示例如，筛选「产物=商品ID 1」：`lifeup://api/goto?page=synthesis&filter_type=product&filter_item_id=1&filter_item_name=示例商品`

| 参数            | 含义       | 取值 | 示例 | 是否必须 | 备注 |
| --------------- | ---------- | ---- | ---- | -------- | ---- |
| filter_type     | 筛选类型   | product / ingredient / related | product | 否* | 需与 filter_item_id 搭配 |
| filter_item_id  | 筛选物品ID | 大于 0 的数字 | 1 | 否* | 需与 filter_type 搭配 |
| filter_item_name| 筛选物品名 | 任意文本 | 示例商品 | 否 | 可选，用于显示 |

<br/>

### 商品

#### 添加商品

?> 部分参数需要 v1.98.0+，比如`effects`、`purchase_limit`

**方法名：**add_item

**说明：**创建商品，包含自定义购买限制和使用效果等功能

**示例：**[lifeup://api/add_item?name=休息10分钟&desc=去好好休息一小段时间吧！&price=10&action_text=休息&icon=☕](lifeup://api/add_item?name=休息10分钟&desc=去好好休息一小段时间吧！&price=10&action_text=休息&icon=☕)

`/info` → `capabilities` → `item.upload_media`

云人升上传后，请传入已授予读取权限的文件 URI。图片须可解码，音效须有音轨。已有音效只传文件名，不含路径。

- `icon` / `set_icon` → `content://net.lifeupapp.lifeup.http.fileprovider/temp_files/icon.png` (jpg, jpeg, png, webp, gif)
- `effects` → `[{"type":16,"info":{"uri":"content://net.lifeupapp.lifeup.http.fileprovider/temp_files/bell.mp3"}}]` (mp3, ogg, m4a, flac, wav, aac)
- `effects` → `[{"type":16,"info":{"file_name":"bell.mp3"}}]`

`purchase_limit` → `[{"limitType":0,"limitNumber":5}]`. 任一规则无效都会拒绝整组修改。每条规则都要指定类型，次数限制还要指定数量。 → `invalid_parameter`

| 参数             | 含义           | 取值                | 示例         | 是否必须 | 备注                           |
| --------------- | -------------- | ------------------ | ------------ | -------- | ------------------------------ |
| name            | 商品名称       | 任意文本           | 休息10分钟    | 是      |                                |
| desc            | 描述           | 任意文本           | 休息一下      | 否       |                               |
| icon | 图标 | emoji、http(s) URL 或内置样例名 / `content://…` | ☕ | 否 | 存储为 `emoji_*.webp`、`lifeup_sample_*` 或 URL。商品名称里的 emoji 不会自动成为图标。 |
| price           | 价格           | [0, 999999]       | 10            | 否      | 默认为 0                       |
| stock_number    | 库存数量       | [-1, 99999]       | -1            | 否      | -1 表示无限                    |
| action_text     | 使用按钮文案   | 任意文本           | 休息          | 否      |                                |
| disable_purchase| 禁止购买       | true 或者 false    | false         | 否      | 默认为 false                   |
| disable_use     | 禁止使用       | true 或者 false    | false         | 否      | 默认为 false                   |
| category        | 分类ID         | 大于或等于 0 的数字 | 0             | 否      | 0 表示默认分类                 |
| order           | 显示顺序       | 整数              | 1             | 否       | 在分类中的排序位置              |
| purchase_limit  | 限制规则       | JSON文本          | 参见[购买限制结构](#3-购买限制结构) | 否 | 可配置购买/使用限制 |
| limit_scope     | 限制作用范围   | purchase / use / both | purchase | 否 | 仅在 `purchase_limit` 非空时生效，默认值为 `purchase` |
| effects         | 使用效果       | JSON文本          | 参见[商品效果结构](#4-商品效果结构) | 否 | 使用商品时的效果 |
| own_number      | 初始拥有数量   | 整数              | 0             | 否       | 设置初始库存数量               |
| title_color_string| 标题颜色      | 颜色字符串         | #66CCFF    | 否       | #需转义为%23 |
| unlist          | 从商店隐藏     | true 或者 false   | false         | 否       | 默认为 false                   |

**返回数据：**

| 字段名   | 类型   | 说明       | 示例  | 备注             |
| -------- | ------ | ---------- | ----- | ---------------- |
| item_id  | 数字   | 商品ID     | 1000  | 创建的商品ID     |

> [!NOTE]
> 同一次 `item` 请求若同时传入 `disable_use` 与 `effects`，**`disable_use=true` 优先**并强制不可使用；`add_item` 请避免用两种写法重复表达禁用。

<br/>

#### 调整商品

?> 需要 v1.98.0+

**方法名：**item

**说明：**对现有商品进行修改，包括价格、库存、效果等各项属性

**示例：**

- 调整价格：[lifeup://api/item?id=1&set_price=1&set_price_type=relative](lifeup://api/item?id=1&set_price=1&set_price_type=relative)
- 修改效果：[lifeup://api/item?effects=%5B%7B%22type%22%3A2%2C%22info%22%3A%7B%22min%22%3A100%2C%22max%22%3A200%7D%7D%5D&id=1](lifeup://api/item?effects=%5B%7B%22type%22%3A2%2C%22info%22%3A%7B%22min%22%3A100%2C%22max%22%3A200%7D%7D%5D&id=1)
  - effect 参数的编码前内容为：`[{"type":2,"info":{"min":100,"max":200}}]`

`/info` → `capabilities` → `item.upload_media`

云人升上传后，请传入已授予读取权限的文件 URI。图片须可解码，音效须有音轨。已有音效只传文件名，不含路径。

- `icon` / `set_icon` → `content://net.lifeupapp.lifeup.http.fileprovider/temp_files/icon.png` (jpg, jpeg, png, webp, gif)
- `effects` → `[{"type":16,"info":{"uri":"content://net.lifeupapp.lifeup.http.fileprovider/temp_files/bell.mp3"}}]` (mp3, ogg, m4a, flac, wav, aac)
- `effects` → `[{"type":16,"info":{"file_name":"bell.mp3"}}]`

`purchase_limit` → `[{"limitType":0,"limitNumber":5}]`. 任一规则无效都会拒绝整组修改。每条规则都要指定类型，次数限制还要指定数量。 → `invalid_parameter`

`/info` → `capabilities` → `item.clear_desc` → `lifeup://api/item?id=1&clear_desc=true`

`/info` → `capabilities` → `item.inventory` / `item.relist`

- `/items?inventory=true` → `ownNumber > 0`. 查询持有物品，包含已下架的商品。
- `lifeup://api/item?id=1&relist=true` → `/items?id=1` → `unlist=0`

| 参数              | 含义           | 取值                | 示例       | 是否必须 | 备注                           |
| ---------------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| id               | 商品ID         | 大于 0 的数字      | 1          | 否*      | id 和 name 必须提供其中一个    |
| name             | 商品名称       | 任意文本           | 宝箱       | 否*      | 用于模糊搜索商品，不是用于改名 |
| set_name         | 修改名称       | 任意文本           | 宝箱       | 否       | 不可为空                       |
| set_desc         | 修改描述       | 任意文本           | 获得礼物   | 否       |                               |
| clear_desc | 清空描述 | true / false | true | 否 | 省略或留空会保留原描述，清空时不能同时传非空值。 (`set_desc`) |
| set_icon | 修改图标 | emoji、http(s) URL 或内置样例名 / `content://…` | ☕ | 否 | 与 `icon` 相同。不支持的值返回 `unsupported_parameter`。 |
| set_price        | 调整价格       | 整数               | 1          | 否       |                               |
| set_price_type   | 价格调整方式   | absolute 或 relative | relative | 否       | absolute-直接设置<br/>relative-增减值 |
| own_number       | 调整拥有数量   | 整数               | 1          | 否       | 使用relative时支持负数         |
| own_number_type  | 拥有数调整方式 | absolute 或 relative | relative | 否       | absolute-直接设置<br/>relative-增减值 |
| stock_number     | 调整库存数量   | [-1, 99999]       | 1          | 否       | -1表示无限库存                 |
| stock_number_type| 库存调整方式   | absolute 或 relative | relative | 否       | absolute-直接设置<br/>relative-增减值 |
| disable_purchase | 禁止购买       | true 或者 false    | false      | 否       | 默认为 false                   |
| disable_use      | 禁止使用       | true 或者 false    | false      | 否       | 默认为 false                   |
| action_text      | 使用按钮文案   | 任意文本           | 使用       | 否       |                               |
| title_color_string| 标题颜色      | 颜色字符串         | #66CCFF    | 否       | #需要转义为%23<br/>传空值可恢复默认 |
| effects          | 使用效果       | JSON文本           | 参见[商品效果结构](#4-商品效果结构) | 否 | **省略**保留原效果；`[]` 清空；非空为整表替换。无效/未知项返回 `invalid_parameter`，不部分替换 |
| purchase_limit | 限制规则 | JSON文本 | 参见[购买限制结构](#3-购买限制结构) | 否 | `null` / `[]` → `[]` |
| limit_scope      | 限制作用范围   | purchase / use / both | purchase | 否 | 仅在传入该字段时才会更新；当 `purchase_limit` 被清空时会自动一并清空 |
| category_id      | 所属分类ID     | 大于等于 0 的数字  | 1          | 否       | 0表示默认分类                  |
| order            | 显示顺序       | 整数               | 1          | 否       | 在分类中的排序位置             |
| unlist           | 下架商品       | true 或者 false    | false      | 否       | 默认为 false                   |
| relist | 重新上架 | true / false | true | 否 | 仅限仍有持有数量的下架商品。单独按 ID 操作。 |

!> id 和 name 参数必须提供其中一个，用于定位要修改的商品

<br/>

#### 调整开箱效果

**方法名：**loot_box

**说明：**修改指定箱子的开箱效果，支持调整概率、奖励数和增加内容物。（暂不支持删除）

**示例：**[lifeup://api/loot_box?name=金币箱&sub_name=【大】袋金币&set_type=relative&probability=1&fixed=false](lifeup://api/loot_box?name=金币箱&sub_name=【大】袋金币&set_type=relative&amount=1&probability=1&fixed=false)

**解释：**增加金币箱中的【大】袋金币的比重 1 点。

| 参数        | 含义                  | 取值                                     | 示例         | 是否必须 | 备注                                                         |
| ----------- | --------------------- | ---------------------------------------- | ------------ | -------- | ------------------------------------------------------------ |
| id          | 商品id                | 大于0的数字                              | 1            | 否*      | 获取方式请查看上文 「基础知识 - 人升数据 ID」                |
| name        | 商品名称              | 任意文本                                 | 金币箱       | 否*      | 用于未知 id 时，模糊搜索商品，并非修改名称                   |
| sub_id      | 箱子内容物的 id       | 大于0的数字                              | 1            | 否*      | 箱子内容物的 id                                              |
| sub_name    | 箱子内容物的名称      | 任意文本                                 | 【大】袋金币 | 否*      | 用于箱子内容物未知 id 时，模糊搜索商品                       |
| set_type    | 调整方式（绝对/相对） | 以下数值其一：<br/>absolute<br/>relative | relative     | 否       | absolute - 绝对取值，即直接将目标设置为 value<br/>relative - 相对取值，比如在原数值的基础上增加或减少<br/>**同时作用于[amount]、[probability]两个字段** |
| amount      | 奖励数                | 数字                                     | 1            | 否       | 某个单一物品的奖励个数                                       |
| probability | 奖励比重              | 数字                                     | 1            | 否       | -                                                            |
| fixed       | 是否是固定奖励        | 布尔值                                   | true/false   | 否       | -                                                            |

**注意：**

1. 为了搜索到商品，必须提供 id 或 name 其一。
1. 为了搜索到内容物，必须提供 sub_id 或 sub_name 其一。
1. `name` 和 `sub_name` 会先完整匹配，匹配不到再模糊匹配。
1. 旧版 `loot_box` API 保持兼容语义：如果同一内容物存在多个不同数量的条目，会编辑匹配到的第一条，不能用 `sub_amount` 消歧。需要按数量精确编辑、删除或合并条目时，请使用 `loot_box/v2`。

<br/>

#### 调整开箱效果（v2）

?> 该 API 于 v1.104.2 版本引入。

**方法名：**loot_box/v2

**说明：**loot_box API 的改进版本，修改指定箱子的开箱效果，支持调整概率、奖励数、增加内容物和**删除内容物**。

**相比 v1 的改进：**
- **`sub_amount` 精准匹配**：当开箱中存在同一物品的多个不同数量条目时（如 A x1 50%、A x2 30%），用 `sub_amount` 精准定位指定条目。默认值为 `1`。匹配不到时按 `sub_id` / `sub_name` 查找商品并新增条目；如果本次请求是 `amount=0` 删除语义，则不会新增。
- **`set_type` 独立控制**：`amount_set_type` 和 `probability_set_type` 可独立设置，全局 `set_type` 作为默认回退值。
- **支持删除条目**：`amount=0`（absolute 模式）或计算后 `<=0`（relative 模式）时删除匹配到的条目。
- **重复条目合并**：如果调整 `amount` 后与同一箱子中已有的相同物品、相同数量条目重复，会合并到已有条目，并继续应用本次传入的 `probability` / `fixed`。

**示例：**[lifeup://api/loot_box/v2?name=金币箱&sub_name=【大】袋金币&sub_amount=2&probability_set_type=relative&probability=10](lifeup://api/loot_box/v2?name=金币箱&sub_name=【大】袋金币&sub_amount=2&probability_set_type=relative&probability=10)

**解释：**增加金币箱中的【大】袋金币（x2）的比重 10 点。

| 参数                 | 含义                  | 取值                                     | 示例         | 是否必须 | 备注                                                         |
| -------------------- | --------------------- | ---------------------------------------- | ------------ | -------- | ------------------------------------------------------------ |
| id                   | 商品id                | 大于0的数字                              | 1            | 否*      | 获取方式请查看上文 「基础知识 - 人升数据 ID」                |
| name                 | 商品名称              | 任意文本                                 | 金币箱       | 否*      | 用于未知 id 时，模糊搜索商品，并非修改名称                   |
| sub_id               | 箱子内容物的 id       | 大于0的数字                              | 1            | 否*      | 箱子内容物的 id。与 sub_name 同时提供时，优先使用 sub_id 匹配 |
| sub_name             | 箱子内容物的名称      | 任意文本                                 | 【大】袋金币 | 否*      | 用于箱子内容物未知 id 时，模糊搜索商品                       |
| sub_amount           | 箱子内容物数量（匹配） | 数字                                    | 2            | 否       | 精准匹配 amount 等于该值的条目，最小值为 `1`，默认 `1`。匹配不到且不是删除语义时新增条目。 |
| set_type             | 全局调整方式          | `absolute` / `relative`                  | relative     | 否       | 作为 amount_set_type 和 probability_set_type 的默认值        |
| amount_set_type      | 奖励数调整方式        | `absolute` / `relative`                  | relative     | 否       | 覆盖 set_type 对 amount 字段的设置方式                       |
| probability_set_type | 奖励比重调整方式      | `absolute` / `relative`                  | absolute     | 否       | 覆盖 set_type 对 probability 字段的设置方式                  |
| amount               | 奖励数                | 数字                                     | 1            | 否       | 某个单一物品的奖励个数。`0`（absolute）或计算后 `<=0`（relative）时删除条目 |
| probability          | 奖励比重              | 数字                                     | 1            | 否       | -                                                            |
| fixed                | 是否是固定奖励        | 布尔值                                   | true/false   | 否       | -                                                            |
| query                | 查询开箱内容          | true 或 false                            | true         | 否       | v1.105.1+。为 true 时只返回箱子条目 JSON，不修改。此时不需要 sub_id / sub_name |

**注意：**

1. 为了搜索到商品，必须提供 id 或 name 其一。
1. 为了搜索到内容物，必须提供 sub_id 或 sub_name 其一。查询箱子内容时改为提供 `query=true`，此时不需要 sub_id / sub_name。
1. 如果同时提供 `sub_id` 和 `sub_name`，`sub_id` 优先；只有未提供有效 `sub_id` 时才会使用 `sub_name`。
1. `name` 和 `sub_name` 会先完整匹配，匹配不到再模糊匹配。
1. `sub_amount` 默认值为 `1`。当开箱中存在同一物品的多个不同数量条目时，可提供 `sub_amount` 来指定要编辑的条目。匹配不到且不是删除语义时，会新增一条 `amount=sub_amount` 的内容物。
1. 删除条目：设置 `amount=0`（absolute 模式）或使用 relative 模式使计算结果 `<=0`。删除仅对匹配到的已有条目生效；如果没有匹配到已有条目，`amount=0` 不会新增内容物。
1. 如果把某个内容物的 `amount` 调整为同一箱子内已有的相同物品、相同数量条目，会合并到已有条目，并用本次请求继续覆盖 `probability` / `fixed`。
1. 当删除后开箱为空时，整个开箱效果会被软删除（商品本身保留，后续仍可重新添加开箱条目）。

<br/>

#### 使用商品

?> 该 API 于 v1.93.0-beta01（502）版本更新引入。

**方法名：**use_item

**说明：**使用指定商品。

`error_code=provider_only` — 只要传入任一商品校验参数，就必须通过已授权的 ContentProvider 调用。

**示例：**

- 打开一个金币箱：[lifeup://api/use_item?name=金币箱&use_times=1](lifeup://api/use_item?name=金币箱&use_times=1)

| 参数      | 含义       | 取值          | 示例   | 是否必须 | 备注                                                         |
| --------- | ---------- | ------------- | ------ | -------- | ------------------------------------------------------------ |
| id        | 商品id     | 大于 0 的数字 | 1      | 否*      | 获取方式请查看上文 「基础知识 - 人升数据 ID」                |
| name      | 商品名称   | 任意文本      | 金币箱 | 否*      | 用于未知 id 时，模糊搜索商品，并非修改名称                   |
| use_times | 使用的次数 | 大于 0 的数字 | 1      | 否       | 默认为 1 次<br/>对于普通商品、开箱而言，对应商品的数量<br/>对于简易合成商品，该值对应的是【合成数量】，而非消耗的商品数量 |

带校验的 `use_item`（预览）需要 `item.profile_guard`，且只能通过已授权的 ContentProvider 调用。用 `guarded_item_id` 代替 `id` 或 `name`，同时传入 `expected_profile_id` 和 `expected_item_created_at`，三个参数必须各出现一次。若不匹配，会在消耗物品前返回 `profile_mismatch` 或 `item_mismatch`。请确认 `api_result: true`、`result=0`，并核对返回的 `profile_id` 和 `item_created_at` 是否与预期一致。普通用法不变。

**返回值：**

!> 该 API 可能会由于部分原因失败，部分特殊失败原因会以返回值的形式提供。

| 参数   | 含义     | 取值 | 示例             | 是否必须 | 备注                                                         |
| ------ | -------- | ---- | ---------------- | -------- | ------------------------------------------------------------ |
| result | 结果码   | 数字 | 0                | 是       | 0 - 使用成功<br/>1- 数据库异常<br/>2 - 经验值不足限制<br/>3 - 找不到商品<br/>4 - 运行倒计时冲突<br/>5 - 库存不足<br/>6 - 商品不可使用<br/>7 - 金币限制<br/>8 - 目标库存限制<br/>9 - 属性等级限制<br/>10 - 时间限制<br/>11 - 拥有物品数量限制<br/>12 - 任务完成限制<br/>13 - 成就解锁限制<br/>14 - 周期数量限制<br/>15 - 任务周期完成限制 |
| desc   | 结果描述 | 文本 | RunningCountDown | 是       |                                                              |

<br/>

### ATM

?> 该 API 于 v1.91 +版本更新引入。

> 这里的存取款操作会进行合法校验。
>
> 如果你需要直接调整 ATM 数值，可查看上文中的「商店设置」接口。

#### 存款

**方法名：**deposit

**说明：**存款，会进行合法性校验（金币余额是否充足）。

**示例：**[lifeup://api/deposit?amount=500](lifeup://api/deposit?amount=500)

**解释：**存款 500 金币。

| 参数   | 含义     | 取值          | 示例 | 是否必须 | 备注 |
| ------ | -------- | ------------- | ---- | -------- | ---- |
| amount | 存款数量 | 大于 0 的数字 | 100  | 是       | -    |

**返回值：**

| 参数   | 含义         | 取值   | 示例 | 是否必须 | 备注 |
| ------ | ------------ | ------ | ---- | -------- | ---- |
| result | 操作是否成功 | 布尔值 | true | 是       | -    |

<br/>

#### 取款

**方法名：**withdraw

**说明：**取款，会进行合法性校验（ATM 余额是否充足）。

**示例：**[lifeup://api/withdraw?amount=500](lifeup://api/withdraw?amount=500)

**解释：**取款 500 金币。

| 参数   | 含义     | 取值          | 示例 | 是否必须 | 备注 |
| ------ | -------- | ------------- | ---- | -------- | ---- |
| amount | 取款数量 | 大于 0 的数字 | 100  | 是       | -    |

**返回值：**

| 参数   | 含义         | 取值   | 示例 | 是否必须 | 备注 |
| ------ | ------------ | ------ | ---- | -------- | ---- |
| result | 操作是否成功 | 布尔值 | true | 是       | -    |

<br/>

### 番茄钟计时

**方法名：**pomodoro_timer

**说明：**控制人升内真实的番茄倒计时或正计时。该接口与 App UI 启动同一类计时会话，
不会直接增加番茄记录或番茄数量。

**示例：**

- 启动或恢复默认工作番茄：
  [lifeup://api/pomodoro_timer?action=start&mode=countdown](lifeup://api/pomodoro_timer?action=start&mode=countdown)
- 选择任务 101 并开始正计时：
  [lifeup://api/pomodoro_timer?action=start&mode=count_up&task_id=101](lifeup://api/pomodoro_timer?action=start&mode=count_up&task_id=101)
- 暂停倒计时：
  [lifeup://api/pomodoro_timer?action=pause&mode=countdown](lifeup://api/pomodoro_timer?action=pause&mode=countdown)
- 放弃并重置番茄生命周期：
  [lifeup://api/pomodoro_timer?action=abandon&mode=countdown](lifeup://api/pomodoro_timer?action=abandon&mode=countdown)
- 跳过当前番茄周期：
  [lifeup://api/pomodoro_timer?action=skip](lifeup://api/pomodoro_timer?action=skip)
- 结算正计时但不领取番茄奖励：
  [lifeup://api/pomodoro_timer?action=complete&mode=count_up&receive_reward=false](lifeup://api/pomodoro_timer?action=complete&mode=count_up&receive_reward=false)
- 查询两种计时状态：
  [lifeup://api/pomodoro_timer?action=status](lifeup://api/pomodoro_timer?action=status)

**参数：**

| 参数 | 含义 | 取值 | 是否必须 | 备注 |
| ---- | ---- | ---- | -------- | ---- |
| action | 操作 | `start`、`pause`、`abandon`、`skip`、`complete`、`select_task`、`status` | 是 | - |
| mode | 计时模式 | `countdown`、`count_up` | `start`、`pause`、`abandon`、`complete` 必须 | `skip` 固定操作倒计时。 |
| stage | 倒计时阶段 | `work`、`short_break`、`long_break` | 否 | 仅适用于 `mode=countdown`。未传入时使用运行中、暂停中或已进入下一周期的 canonical 阶段；新生命周期从 `work` 开始。 |
| receive_reward | 是否领取番茄奖励 | `true` 或 `false` | `complete` 必须 | 严格布尔值；`complete` 仅支持 `mode=count_up`。 |
| task_id | 任务 ID | 大于 0 的整数 | 否 | 不能与 `task_gid` 或 `task_name` 同时使用。 |
| task_gid | 任务组 ID | 大于 0 的整数 | 否 | 可与 `task_name` 组合以缩小匹配范围。 |
| task_name | 任务名称 | 文本 | 否 | 优先精确匹配，再使用模糊匹配。 |
| clear_task | 清除计时任务 | `true` 或 `false` | 否 | `true` 不能与任务定位参数同时使用。 |
| expected_session_id | 目标会话 | 文本 | 否 | `action=status` → `countdown_session_id` / `count_up_session_id` |

先检查 `/info` 的 `capabilities` 是否包含 `pomodoro.expected_session_id`。 从 `action=status` 取目标模式的会话 ID，无会话时用 `idle`。省略则不检查。若会话已变，命令不执行，返回当前状态和 `applied=false`。`skip` 检查倒计时，`select_task` 默认检查当前模式。

`lifeup://api/pomodoro_timer?action=pause&mode=count_up&expected_session_id=up-1659322800000`

`select_task` 必须提供任务定位参数或 `clear_task=true`；`start` 也可以携带相同的任务选择
参数。不支持传入自定义时长：倒计时使用当前默认时长或所选任务配置的番茄时长。

`abandon&mode=countdown` 等价 App 左下角操作：放弃当前周期、重置番茄生命周期，并回到
停止的工作周期。`skip` 等价右下角操作：工作周期进入短/长休息，休息周期进入工作周期，
但不会自动开始下一周期。每次 `skip` 都是一次真实且非幂等的操作，调用方不得自动重试。

`complete&mode=count_up` 会结算真实正计时。少于 30 秒的会话会被消费，但不会创建记录；
`receive_reward=false` 时，达到记录门槛的会话仍保存为放弃记录，但不奖励番茄。

**任务切换规则：**

- 工作番茄倒计时运行中禁止切换任务。
- 正计时运行中允许切换任务，常驻通知会同步更新。
- 倒计时暂停时允许切换任务；保留已计时部分，并按新任务设置重新计算总时长。

**成功返回值：**

| 参数 | 含义 | 取值 |
| ---- | ---- | ---- |
| api_result | 接口是否成功 | 布尔值 |
| applied | 本次调用是否改变了计时状态 | 布尔值 |
| mode | 目标模式或人升当前选择的模式 | `countdown` 或 `count_up` |
| state | `mode` 对应的状态 | `running`、`paused` 或 `stopped` |
| selected_task_id | 当前计时任务 ID；未选择时为 `0` | 数字 |
| can_start_in_background | Android 当前是否允许从后台启动计时 | 布尔值 |
| countdown_state | 倒计时 canonical 状态 | `running`、`paused` 或 `stopped` |
| countdown_phase | 倒计时生命周期阶段 | `idle`、`running`、`paused`、`completing`、`completed` 或 `cancelled` |
| countdown_stage | 倒计时阶段 | `work`、`short_break` 或 `long_break` |
| countdown_session_id | 倒计时会话 ID | 文本 / `null`<br/>`countdown_state=stopped` + (`null` / HTTP `"null"`) → `expected_session_id=idle` |
| count_up_session_id | 正计时会话 ID | 文本 / `idle` |
| countdown_total_millis | 倒计时总时长 | 毫秒 |
| countdown_remaining_millis | 倒计时剩余时长 | 毫秒 |
| count_up_state | 正计时状态 | `running`、`paused` 或 `stopped` |
| count_up_elapsed_millis | 正计时已计时长 | 毫秒 |
| battery_optimization_ignored | 人升是否已忽略电池优化 | 布尔值 |

成功的 `complete` 还会返回 `record_created`、`reward_tomatoes` 和
`settled_elapsed_millis`。

重复调用已经达到目标状态的 `start`、`pause` 或 `abandon` 会成功返回
`applied=false`。mutation 调用不提供跨进程重试去重。

**错误：**

失败时返回 `api_result=false`、`error_code` 和 `error_message`。计时接口的稳定错误码包括：

- `invalid_parameter`
- `missing_required_parameter`
- `unsupported_action_for_mode`
- `task_not_found`
- `task_change_not_allowed`
- `timer_mode_locked`
- `timer_state_conflict`
- `background_start_not_allowed`
- `timer_start_failed`
- `timer_settlement_failed`

Android 12 及以上版本中，后台 ContentProvider 调用仅在人升已获准忽略电池优化时才能启动
计时；否则会在改变计时状态前返回 `background_start_not_allowed`。通过 URL Scheme Activity
打开时，人升会先进入前台再启动计时。Android 也可能阻止第三方应用从后台拉起该 Activity；
此时人升没有收到 API 调用，因此无法返回错误。

<br/>

### 番茄记录

#### 添加番茄记录

**方法名：**add_pomodoro

**说明：**添加番茄计时记录

`error_code=save_failed` — 新增番茄计时记录时保存失败。

**示例：**

- 添加时长为 25 分钟（1500000 毫秒）的计时记录，并指向名称包含学习的任务：[lifeup://api/add_pomodoro?task_name=学习&duration=1500000](lifeup://api/add_pomodoro?task_name=学习&duration=1500000)
- 添加2022-08-01 11:00:00 - 2022-08-01 12:00:00 的计时记录：[lifeup://api/add_pomodoro?start_time=1659322800000&end_time=1659326400000](lifeup://api/add_pomodoro?start_time=1659322800000&end_time=1659326400000)

**解释：**

任务id/任务组id的解释可以查看上文的「完成任务」接口。

| 参数            | 含义                   | 取值                          | 示例          | 是否必须 | 备注                                          |
| --------------- | ---------------------- | ----------------------------- | ------------- | -------- | --------------------------------------------- |
| start_time      | 计时开始时间           | 时间戳                        | 1659322800000 | 否*      | 可以百度了解时间戳的定义                      |
| duration        | 专注时长               | 数字（毫秒）<br/>需大于 30000 | 1500000       | 否*      | -                                             |
| end_time        | 计时结束时间           | 时间戳                        | 1659326400000 | 否*      | -                                             |
| reward_tomatoes | 是否奖励番茄           | true 或者 false               | true          | 否       | 默认为 false                                  |
| task_id         | 任务id                 | 大于 0 的数字                 | 1             | 否       | 获取方式请查看上文 「基础知识 - 人升数据 ID」 |
| task_gid        | 任务组id               | 大于 0 的数字                 | 1             | 否       | 不能同时传 `client_record_id` |
| task_name       | 名称                   | 任意文本                      | 学习          | 否       | 模糊搜索，只会搜索到的其中一个任务<br/> 不能同时传 `client_record_id` |
| ui              | 是否展示奖励番茄数的UI | true 或者 false               | true          | 否       | v1.94.0 引入，默认为 true                     |
| client_record_id | 客户端记录 ID | 文本 | desk-42 | 否 | `pomodoro.client_record_id` |

不传 ID 时，可只传 `start_time` 或 `duration`，结束时间默认为现在。只传 `end_time` 无效。 `0 < start_time < end_time`, `30000 < duration ≤ end_time - start_time` (ms).

先检查 `/info` 的 `capabilities` 是否包含 `pomodoro.client_record_id`。 ID 不能为空白。三个时间参数至少传两个，均为正整数（毫秒）。关联任务只能用有效的 `task_id`。重试时，若起止时间、时长、任务和 `reward_tomatoes` 一致，返回原记录和 `duplicate=true`，不重复奖励。参数不同或记录已删除时返回 `record_conflict`。 `reward_tomatoes=true` / `false`.

用相同的 `client_record_id` 和相同参数重试时，即使关联任务后来被删除，也会返回原记录的回执。新记录引用不存在或已删除的任务时返回 `task_not_found`。

`lifeup://api/add_pomodoro?client_record_id=desk-42&start_time=1659322800000&duration=1500000&task_id=101&reward_tomatoes=true`

**返回值** `{"record_id":123,"task_id":101,"tomatoes":1,"duplicate":false}`. 未关联时 `task_id=0`。`tomatoes` 是记录的番茄数，`ui` 只控制提示。

<br/>

#### 编辑番茄记录

> 该方法引入自v1.94.0

**方法名：**edit_pomodoro

**说明：** 只编辑现有记录。找不到记录时返回 `entity_not_found`。省略的时间和任务沿用原值。

`error_code=save_failed` — 更新或删除记录失败，或无法保存关联任务的变更。

**示例：**

- 编辑指定 ID 的记录，设置时长为 45 分钟（2700000 毫秒），并奖励番茄：[lifeup://api/edit_pomodoro?edit_item_id=123&duration=2700000&reward_tomatoes=true](lifeup://api/edit_pomodoro?edit_item_id=123&duration=2700000&reward_tomatoes=true)
- 根据开始和结束时间编辑记录：[lifeup://api/edit_pomodoro?start_time=1659322800000&end_time=1659326400000&edit_item_id=456](lifeup://api/edit_pomodoro?start_time=1659322800000&end_time=1659326400000&edit_item_id=456)

**参数：**

| 参数            | 含义                   | 取值            | 示例          | 是否必须 | 备注                                        |
| --------------- | ---------------------- | --------------- | ------------- | -------- | ------------------------------------------- |
| task_id         | 任务 ID                | 大于 0 的数字   | 101           | 否       | 任务的唯一标识                              |
| task_gid | 任务组 ID | 大于 0 的数字 | 5 | 否 |  |
| task_name | 任务名称 | 任意文本 | 学习 | 否 |  |
| start_time | 计时开始时间 | 时间戳 | 1659322800000 | 否 | `0 < start_time < end_time` (ms) |
| end_time | 计时结束时间 | 时间戳 | 1659326400000 | 否 |  |
| duration | 专注时长 | 数字（毫秒） | 2700000 | 否 | `30000 < duration ≤ end_time - start_time` (ms) |
| reward_tomatoes | 是否奖励番茄           | true 或者 false | true          | 否       | 默认为 false                                |
| edit_item_id    | 编辑项的 ID            | 大于 0 的数字   | 123           | 是       | 指定编辑的记录 ID                           |
| ui              | 是否展示奖励番茄数的UI | true 或者 false | true          | 否       |                                             |
| delete          | 是否删除记录           | true 或者 false | true          | 否       | v1.105.1+。软删除该番茄记录（`isDel`），与 App 内删除一致 |
| link_only | 只改任务关联 | boolean | true | 否 | 默认值 `false` |
| clear_task | 解除关联 | boolean | true | 否 | 默认值 `false` |

先检查 `/info` 的 `capabilities` 是否包含 `pomodoro.link_only`。 `link_only=true` 时传 `task_id` 可改绑，省略则保留。`clear_task=true` 可单独解绑，不能同时传 `task_id`。这两种操作都保留时长和奖励，不能同时传以下参数。 `duration`, `start_time`, `end_time`, `reward_tomatoes`, `task_gid`, `task_name`, `delete=true`.

`reward_tomatoes=true` 会先扣除原奖励（包括半颗番茄），再按整颗番茄重新计算。`link_only=true` 不结算奖励。

`lifeup://api/edit_pomodoro?edit_item_id=123&link_only=true&task_id=101`

`lifeup://api/edit_pomodoro?edit_item_id=123&clear_task=true`

**返回值** 未关联时 `task_id=0`。`tomatoes` 是记录的番茄数，`ui` 只控制提示。

- `edit_pomodoro` → `record_id`, `task_id`, `tomatoes`
- `link_only=true` / `clear_task=true` → `record_id`, `task_id`
- `delete=true` → `id`

<br/>

### 解锁成就条件

**方法名：**unlock_condition

**说明：**解锁成就条件：需要外部API调用以解锁

**示例：**

- 调用解锁 id 为 2 的解锁条件：[lifeup://api/unlock_condition?id=2](lifeup://api/unlock_condition?id=2)

| 参数 | 含义   | 取值          | 示例 | 是否必须 | 备注                                          |
| ---- | ------ | ------------- | ---- | -------- | --------------------------------------------- |
| id   | 条件id | 大于 0 的数字 | 2    | 是       | 获取方式请查看上文 「基础知识 - 人升数据 ID」 |

<br/>

### 完成 / 领取成就

?> 该 API 于 v1.105.1 版本更新引入。

**方法名：**complete_achievement

**说明：**完成手动成就并领取奖励；或领取已解锁自动成就的奖励。行为与 App 内点击完成勾选 / 领取奖励按钮一致。

**示例：**

- 完成或领取 id 为 1 的成就：[lifeup://api/complete_achievement?id=1](lifeup://api/complete_achievement?id=1)

`/info` → `capabilities` → `achievement.claim_only` → `lifeup://api/complete_achievement?id=1&claim_only=true`

只想领奖时请用 `claim_only=true`。如果手机没有明确声明支持这项能力，请勿调用，旧版可能同时解锁成就。

> [!WARNING]
> `error_code=claim_unconfirmed` — 领奖状态保存失败，奖励可能已发放。请先核对奖励，不要自动重试。

| 参数 | 含义   | 取值          | 示例 | 是否必须 | 备注                                          |
| ---- | ------ | ------------- | ---- | -------- | --------------------------------------------- |
| id   | 成就id | 大于 0 的数字 | 1    | 是       | 获取方式请查看上文 「基础知识 - 人升数据 ID」 |
| claim_only | 只领取奖励 | true / false | true | 否 | 不会解锁成就。仍锁定或无待领奖励时返回零。省略时沿用下方规则。 |

**返回数据：**

| 字段名 | 类型 | 说明 | 示例 | 备注 |
| ------ | ---- | ---- | ---- | ---- |
| id     | 数字 | 成就ID | 1 | |
| status | 数字 | 完成后的状态 | 2 | `0` 未解锁 · `1` 已解锁未领奖 · `2` 已解锁已领奖 |
| claimedCount | 数字 | 本次实际领取次数 | 0 | ≥ 0 |

**注意：**

1. 无解锁条件的手动成就：未完成时会完成并发放奖励。
2. 有解锁条件的自动成就：仅在已解锁、仍有未领奖励时发放奖励；条件未达成会失败，`error_code` 为 `achievement_not_unlocked`。
3. 已经领完奖励时调用会成功返回，`status=2`，不会重复发奖。
4. 这与 `achievement?unlocked=true` 不同。后者只改解锁状态，不发放奖励。

<br/>

### 设置步数

**方法名：**step

**说明：**设置指定日期的步数，比如可以用于搭配手环+自动化工具录入步数。并且可以用于修改历史纪录。

**示例：**

- 调整GMT+8时区下的2022-10-21的步数为9999步：[lifeup://api/step?count=9999&time=1666282995643](lifeup://api/step?count=9999&time=1666282995643)

| 参数  | 含义                 | 取值                | 示例          | 是否必须 | 备注 |
| ----- | -------------------- | ------------------- | ------------- | -------- | ---- |
| count | 步数                 | 大于或等于 0 的数字 | 9999          | 是       | -    |
| time  | 所属日期的任意时间戳 | 时间戳（ms）        | 1666282995643 | 是       | -    |

<br/>

### 编辑经验值

?> 该 API 于 v1.93.0-beta01（502）版本更新引入。

**方法名：**edit_exp

**说明：**该 API 能批量设置属性的当前经验值，能直接设置某个经验值或者某个等级。

**示例：**

> 该 API 会影响数据，为避免误触，此处不提供点击跳转。

- 将【力量】、【学识】属性的经验值重置为0：[lifeup://api/edit_exp?skills=1&skills=2&exp=0](lifeup://api/edit_exp?skills=1&skills=2&exp=0)
- 将【魅力】经验值直接调整为50级：[lifeup://api/edit_exp?skills=3&level=50](lifeup://api/edit_exp?skills=3&level=50)

| 参数   | 含义           | 取值                         | 示例 | 是否必须                               | 备注                                                         |
| ------ | -------------- | ---------------------------- | ---- | -------------------------------------- | ------------------------------------------------------------ |
| skills | 属性（技能）id | 大于 0 的数字数组            | 1    | 否                                     | 支持数组（即&skills=1&skills=2&skills=3）<br/>获取方式请查看上文 「基础知识 - 人升数据 ID」 |
| exp    | 设置的经验值   | 大于或等于 0 的数字（int32） | 9999 | 否<br/>但 exp和 level 必须提供其中一个 |                                                              |
| level  | 设置的等级     | 大于或等于 0 的数字（int32） | 50   | 否<br/>但 exp和 level 必须提供其中一个 | 代表某个等级起始的经验值<br/>并且会受自定义等级梯度的影响    |

<br/>

### 感想

?> 该 API 于 v1.93.4（536）版本更新引入。

**方法名：**feeling

**说明：**创建或更新感想。

**示例：**

- 创建一个新的感想：[lifeup://api/feeling?content=开心&time=1633036800000](lifeup://api/feeling?content=开心&time=1633036800000)
- 更新特定 id 的感想，并标记为收藏状态：[lifeup://api/feeling?id=1&is_favorite=true](lifeup://api/feeling?id=1&is_favorite=true)
- 删除感想：[lifeup://api/feeling?id=1&delete=true](lifeup://api/feeling?id=1&delete=true)

| 参数                     | 含义       | 取值                           | 示例           | 是否必须 | 备注                                                                                                   |
| ------------------------ | ---------- | ------------------------------ | -------------- | -------- | ------------------------------------------------------------------------------------------------------ |
| id                       | 感想记录id | 大于 0 的数字                  | 1              | 否       | 如果提供，则用于更新特定记录。删除时必须提供                                                           |
| content                  | 内容       | 任意文本                       | 快乐           | 否       | 用于创建记录或更新记录的内容                                                                           |
| time | 时间戳 | Unix (ms) | 1633036800000 | 否 | 记录的时间，默认为当前时间 |
| is_favorite              | 是否收藏   | true 或 false                  | true           | 否       | 标记记录是否为收藏                                                                                     |
| delete                   | 是否删除   | true 或 false                  | true           | 否       | v1.105.1+。为 true 时软删除该感想（与 App 内删除一致，会清附件）                                       |
| relate_type              | 关联类型   | 数字 0-3                       | 1              | 否       | 指定记录的关联类型<br/>0：任务<br/>1：自定义成就<br/>2：无关联<br/>3：物品使用                         |
| relate_id | 关联id | ≥ 0 | 2 | 否 | `relate_type=2` → `0` |
| usage_count | 使用次数 | ≥ 1 | 1 | 否 | 仅当 relate_type 为 3（物品使用）时有效，记录该物品的使用次数 |
| image_uris               | 图片 URI   | URI 字符串列表                 |                | 否       | 支持本地文件 URI (file://) 或 远程网络图片 (http/https)。支持数组（如 &image_uris=uri1&image_uris=uri2） |
| image_uris_update_mode | 更新模式   | append 或者 REPLACE | REPLACE | 否       | 仅当更新现有记录且提供 image_uris 时有效<br/>append：追加图片<br/>REPLACE：替换现有图片（默认）        |
| expected_update_time | 更新时间 | Unix (ms) | 1633036800000 | 否 | `/feelings` → `updateTime` |
| expected_revision | 正文和关联版本 | 文本 | r1 | 否 | `/feelings` → `revision` |
| expected_image_revision | 附件列表版本 | 文本 | r2 | 否 | `/feelings` → `imageRevision` |
| remove_image_uris | 移除图片 | URI | content://… | 否 | `/feelings` → `attachments` |

先检查 `/info` 的 `capabilities` 是否包含 `feeling.edit_fields`。 创建、更新和删除均返回 `id`。更改 `relate_type` 时须同时传 `relate_id`，解除关联用 `relate_type=2&relate_id=0`。物品使用感想填商品 ID。 `type` → `relate_type`, `relateId` → `relate_id`, `usageCount` → `usage_count`.

更新或删除时，传 `id` 和要核对的 `/feelings` 字段值。时间戳可能不变，正文和附件的版本独立。任一条件不符时重新读取，勿直接覆盖。 `error_code=invalid_parameter`, `error_message` → `feeling_revision_conflict`.

先检查 `/info` 的 `capabilities` 是否包含 `feeling.image_patch`。 按 `attachments` 中的 URI 逐个移除，先做 URL 编码，多个图片重复传参。可与 `append` 一起使用，不能与替换一起使用。

为兼容旧版，追加图片请用小写 `image_uris_update_mode=append`。传入 `image_uris` 时，指定 `REPLACE` 或省略模式都会替换图片。新版会拒绝未知模式。按版本校验删除时，若保存失败（`database_error`），感想和图片都会保留。删除成功也会保留其他感想仍在使用的图片。

`image_uris=…&image_uris_update_mode=unknown` → `invalid_parameter`

`lifeup://api/feeling?id=1&relate_type=3&relate_id=42&usage_count=1&expected_revision=r1`

`lifeup://api/feeling?id=1&expected_image_revision=r2&remove_image_uris=content%3A%2F%2Fexample.org%2Fimages%2F7`

<br/>

### 番茄数量

?> 需要 v1.98.0+

**方法名：**tomato

**说明：**调整番茄数量（增加、减少或设置指定数量）

**示例：**

- 增加1个番茄：[lifeup://api/tomato?action=increase&number=1](lifeup://api/tomato?action=increase&number=1)
- 减少2个番茄：[lifeup://api/tomato?action=decrease&number=2](lifeup://api/tomato?action=decrease&number=2)
- 设置番茄数为10：[lifeup://api/tomato?action=set&number=10](lifeup://api/tomato?action=set&number=10)

| 参数   | 含义     | 取值                                           | 示例     | 是否必须 | 备注                                                    |
| ------ | -------- | ---------------------------------------------- | -------- | -------- | ------------------------------------------------------- |
| action | 操作类型 | 以下值之一：<br/>increase<br/>decrease<br/>set | increase | 否       | increase - 增加番茄数（默认）<br/>decrease - 减少番茄数<br/>set - 设置番茄数为指定值 |
| number | 数量     | 整数                                           | 1        | 是       | 根据 action 不同含义不同：<br/>increase/decrease - 增加/减少的数量<br/>set - 设置的目标数量 |

**返回数据：**

| 字段名   | 类型 | 说明         | 示例 |
| -------- | ---- | ------------ | ---- |
| tomatoes | 整数 | 当前番茄总数 | 10   |

<br/>

### 购买物品

?> 需要 v1.98.0+

**方法名：**purchase_item

**说明：**购买指定的商品

**示例：**

- 购买ID为1的商品：[lifeup://api/purchase_item?id=1](lifeup://api/purchase_item?id=1)
- 购买名称为"生命药水"的商品：[lifeup://api/purchase_item?name=生命药水](lifeup://api/purchase_item?name=生命药水)
- 购买5个ID为1的商品：[lifeup://api/purchase_item?id=1&purchase_quantity=5](lifeup://api/purchase_item?id=1&purchase_quantity=5)

如果商品配置了 `purchase_limit`，且 `limit_scope` 包含 `purchase`，该接口也会校验这些限制。

`/info` → `capabilities` → `item.purchase_preview`

`/items` → `maxPurchaseNumber`, `purchaseLimitType`. 预计可买数量受余额、信用额度、库存和限购规则影响。仅当限购进一步降低上限时才返回限制类型。以实际购买结果为准。

当持有上限决定可买数量时，预览返回 `purchaseLimitType=30`。购买后会超出持有上限的请求返回 `result=6`。

| 参数              | 含义     | 取值              | 示例       | 是否必须 | 备注                            |
| ---------------- | -------- | ----------------- | ---------- | -------- | ------------------------------- |
| id               | 商品ID   | 大于 0 的数字      | 1         | 否*      | id 和 name 必须提供其中一个     |
| name             | 商品名称 | 任意文本           | 生命药水   | 否*      | id 和 name 必须提供其中一个     |
| purchase_quantity| 购买数量 | 大于 0 的数字      | 5         | 否       | 默认值为 1                      |

**返回数据：**

| 字段名 | 类型   | 说明     | 示例            | 备注                    |
| ------ | ------ | -------- | --------------- | ---------------------- |
| itemId | 数字   | 商品ID   | 1               | 仅购买成功时返回        |
| result | 整数   | 结果代码 | 0               | 见下方结果代码说明      |
| desc   | 文本   | 结果描述 | PurchaseSuccess | 见下方结果代码说明      |

**结果代码说明：**

| 代码 | 描述                        | 说明                          |
| ---- | -------------------------- | ----------------------------- |
| 0    | PurchaseSuccess           | 购买成功                       |
| 1    | DatabaseError             | 数据库错误                     |
| 2    | NotEnoughCoin             | 金币不足                       |
| 3    | ItemNotFound              | 商品未找到                     |
| 4    | PurchaseAndUseSuccess     | 购买并使用成功                 |
| 5    | PurchaseSuccessAndUseFailure | 购买成功但使用失败           |
| 6    | NotPurchaseable           | 因商品设置或限制条件而不可购买 |
| 7    | OutOfStock                | 商店库存不足                   |

<br/>

### 物品合成

?> 需要 v1.98.0+

**方法名：**synthesize

**说明：**使用已有的合成配方合成物品

**示例：**

- 使用ID为1的配方合成一次：[lifeup://api/synthesize?id=1](lifeup://api/synthesize?id=1)
- 使用ID为1的配方合成5次：[lifeup://api/synthesize?id=1&times=5](lifeup://api/synthesize?id=1&times=5)

**广播行为：**

- 该接口对应的是**配方合成**。
- 当开启`广播事件`且配方合成成功后，人升还会额外发送 `app.lifeup.synthesis.complete` 广播事件。
- 该广播**不会**用于 `use_item` 中的简易合成；简易合成仍然归属于 `app.lifeup.item.use`。

| 参数  | 含义     | 取值            | 示例 | 是否必须 | 备注          |
| ----- | -------- | --------------- | ---- | -------- | ------------- |
| id    | 配方ID   | 大于 0 的数字    | 1    | 是       | 合成配方的ID  |
| times | 合成次数 | 大于 0 的数字    | 5    | 否       | 默认值为 1    |

**返回数据：**

| 字段名           | 类型   | 说明         | 示例            | 备注                |
| --------------- | ------ | ------------ | --------------- | ------------------ |
| formulaId       | 数字   | 配方ID       | 1               |                    |
| result          | 整数   | 结果代码     | 0               | 见下方结果代码说明  |
| desc            | 文本   | 结果描述     | SynthesisSuccess| 见下方结果代码说明  |
| synthesisResults| 文本   | 合成结果列表 | {...}           | 仅合成成功时返回    |

**结果代码说明：**

| 代码 | 描述                 | 说明         |
| ---- | ------------------- | ------------ |
| 0    | SynthesisSuccess    | 合成成功     |
| 1    | FormulaNotFound     | 配方不存在   |
| 2    | InsufficientMaterials| 材料不足     |
| 3    | DatabaseError       | 数据库错误   |
| 4    | UnknownError        | 其他错误     |

<br/>

### 合成配方管理

?> 需要 v1.98.0+

**方法名：**synthesis_formula

**说明：**新建、修改或删除合成配方

**示例：**

- 创建新配方：[lifeup://api/synthesis_formula?inputItems=%5B%7B%22item_id%22%3A%20296%2C%20%22amount%22%3A%2088%7D%5D&outputItems=%5B%7B%22item_id%22%3A%20295%2C%20%22amount%22%3A%201%7D%5D](lifeup://api/synthesis_formula?inputItems=%5B%7B%22item_id%22%3A%20296%2C%20%22amount%22%3A%2088%7D%5D&outputItems=%5B%7B%22item_id%22%3A%20295%2C%20%22amount%22%3A%201%7D%5D)
  - 这里的 inputItems 为 `[{"item_id": 296, "amount": 88}]`
  - 这里的 outputItems 为 `[{"item_id": 295, "amount": 1}]`
- 删除配方：[lifeup://api/synthesis_formula?id=1&delete=true](lifeup://api/synthesis_formula?id=1&delete=true)

`/info` → `capabilities` → `synthesis_formula.metadata`

日常编辑只需选择清单、材料、产物和数量。名称和说明是可选的接口字段，不影响合成数量。新版保留未传字段，空字符串清除相应文本。旧版请同时提交两组物品，已有文本可能被清空。

- `lifeup://api/synthesis_formula?id=1&category=2`
- `inputItems` / `input_items`, `outputItems` / `output_items` → `[{"itemId":1,"itemCount":2}]` = `[{"item_id":1,"amount":2}]`

| 参数        | 含义       | 取值                | 示例                               | 是否必须 | 备注                   |
| ----------- | ---------- | ------------------- | ---------------------------------- | -------- | ---------------------- |
| id          | 配方ID     | 大于 0 的数字       | 1                                  | 否       | 修改或删除时必须提供   |
| delete      | 是否删除   | true 或者 false     | true                               | 否       | 仅删除配方时使用       |
| inputItems | 材料列表 | 商品数组，格式见下文 | [{"item_id":1,"amount":2}] | 否* | 仅新建时必填 |
| outputItems | 产物列表 | 商品数组，格式见下文 | [{"item_id":3,"amount":1}] | 否* | 仅新建时必填 |
| category    | 分类ID     | 大于 0 的数字       | 1                                  | 否       | 如不提供，默认为默认清单         |
| name | 配方名称 | 任意文本 | Tea | 否 | `name=` |
| desc | 配方说明 | 任意文本 | 🍵 | 否 | `desc=` |

!> inputItems 和 outputItems 的格式为 JSON 数组，每个商品包含 item_id（商品ID）和 amount（数量）两个字段，所有商品ID必须存在且数量必须大于0

**返回数据：**

| 字段名    | 类型   | 说明       | 示例        | 备注               |
| --------- | ------ | ---------- | ----------- | ------------------ |
| formulaId | 数字   | 配方ID     | 1           | 操作成功时返回     |
| result    | 整数   | 结果代码   | 0           | 见下方结果代码说明 |
| desc      | 文本   | 结果描述   | AddSuccess  | 见下方结果代码说明 |

**结果代码说明：**

| 代码 | 描述         | 说明       |
| ---- | ------------ | ---------- |
| 0    | Success      | 操作成功   |
| 1    | Failed       | 操作失败   |

<br/>

### 子任务管理

?> 需要 v1.98.0+

**方法名：**subtask

**说明：**新建或编辑子任务

**示例：**

- 为任务ID为1的主任务添加子任务：[lifeup://api/subtask?main_id=1&todo=完成作业](lifeup://api/subtask?main_id=1&todo=完成作业)
- 编辑子任务并设置奖励：[lifeup://api/subtask?main_id=1&edit_id=2&coin=10&exp=5](lifeup://api/subtask?main_id=1&edit_id=2&coin=10&exp=5)

| 参数          | 含义           | 取值                | 示例      | 是否必须 | 备注                           |
| ------------ | -------------- | ------------------ | --------- | -------- | ------------------------------ |
| main_id      | 主任务ID       | 大于 0 的数字      | 1         | 否*      | main_id、main_gid、main_name 必须提供其中一个 |
| main_gid     | 主任务组ID     | 大于 0 的数字      | 1         | 否*      | main_id、main_gid、main_name 必须提供其中一个 |
| main_name    | 主任务名称     | 任意文本           | 学习任务   | 否*      | main_id、main_gid、main_name 必须提供其中一个 |
| edit_id      | 编辑的子任务ID | 大于 0 的数字      | 2         | 否*      | 编辑时与 edit_gid、edit_name 必须提供其中一个；新建时无需提供 |
| edit_gid     | 编辑的子任务组ID| 大于 0 的数字     | 2         | 否*      | 编辑时与 edit_id、edit_name 必须提供其中一个；新建时无需提供 |
| edit_name    | 编辑的子任务名称| 任意文本          | 完成作业   | 否*      | 编辑时与 edit_id、edit_gid 必须提供其中一个；新建时无需提供 |
| todo         | 任务内容       | 任意文本           | 完成作业   | 否       | 新建时必须提供                 |
| remind_time  | 提醒时间       | 时间戳（毫秒）     | 1640995200000 | 否    | 传入 null 可清除提醒时间       |
| order        | 排序           | 整数              | 1          | 否       | 任务在列表中的排序位置          |
| coin         | 金币奖励       | [0, 999999]      | 10         | 否       | 完成任务获得的金币数量          |
| coin_var     | 金币奖励浮动值 | 整数              | 5          | 否       | 金币奖励的浮动范围             |
| exp          | 经验值奖励     | [0, 99999]       | 5          | 否       | 完成任务获得的经验值            |
| auto_use_item| 自动使用物品   | true 或者 false   | true       | 否       | 完成任务时是否自动使用物品      |
| item_id      | 物品ID         | 大于 0 的数字     | 1          | 否*      | 与 item_name 必须提供其中一个   |
| item_name    | 物品名称       | 任意文本          | 生命药水    | 否*      | 与 item_id 必须提供其中一个     |
| item_amount  | 物品数量       | 大于 0 的数字     | 1          | 否       | 仅在设置物品奖励时有效          |
| items        | 物品奖励JSON   | JSON文本          | [{"item_id":1,"amount":1}] | 否 | 可一次性设置多个物品奖励      |
| coin_set_type| 金币奖励类型   | 以下数值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接设置金币为 value<br/>relative - 在原金币值的基础上增加或减少 |
| exp_set_type | 经验值奖励类型 | 以下数值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接设置经验值为 value<br/>relative - 在原经验值的基础上增加或减少 |

**返回数据：**

| 字段名        | 类型   | 说明         | 示例 | 备注             |
| ------------ | ------ | ------------ | ---- | ---------------- |
| main_task_id | 数字   | 主任务ID     | 1    |                  |
| subtask_id   | 数字   | 子任务ID     | 2    |                  |
| subtask_gid  | 数字   | 子任务组ID   | 3    | 可能为空         |

<br/>

### 子任务操作

?> 需要 v1.98.0+

**方法名：**subtask_operation

**说明：**对子任务进行完成、撤销完成或删除操作

**示例：**

- 完成子任务：[lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=complete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=complete)
- 删除子任务：[lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=delete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=delete)
- 撤销完成子任务：[lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=undo_complete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=undo_complete)

| 参数          | 含义           | 取值                | 示例      | 是否必须 | 备注                           |
| ------------ | -------------- | ------------------ | --------- | -------- | ------------------------------ |
| main_id      | 主任务ID       | 大于 0 的数字      | 1         | 否*      | main_id、main_gid、main_name 必须提供其中一个 |
| main_gid     | 主任务组ID     | 大于 0 的数字      | 1         | 否*      | main_id、main_gid、main_name 必须提供其中一个 |
| main_name    | 主任务名称     | 任意文本           | 学习任务   | 否*      | main_id、main_gid、main_name 必须提供其中一个 |
| edit_id      | 子任务ID       | 大于 0 的数字      | 2         | 否*      | edit_id、edit_gid、edit_name 必须提供其中一个 |
| edit_gid     | 子任务组ID     | 大于 0 的数字      | 2         | 否*      | edit_id、edit_gid、edit_name 必须提供其中一个 |
| edit_name    | 子任务名称     | 任意文本           | 完成作业   | 否*      | edit_id、edit_gid、edit_name 必须提供其中一个 |
| operation    | 操作类型       | 以下数值其一：<br/>complete<br/>undo_complete<br/>delete | complete | 是 | complete - 完成任务<br/>undo_complete - 撤销完成<br/>delete - 删除任务 |

**返回数据：**

| 字段名        | 类型   | 说明         | 示例 | 备注             |
| ------------ | ------ | ------------ | ---- | ---------------- |
| main_task_id | 数字   | 主任务ID     | 1    |                  |
| subtask_id   | 数字   | 子任务ID     | 2    |                  |
| subtask_gid  | 数字   | 子任务组ID   | 3    | 可能为空         |

<br/>

### 清单管理

?> 需要 v1.98.0+

**方法名：**category

**说明：**添加或编辑各类清单（任务清单、成就清单、商店清单、合成清单）

**示例：**

- 创建任务清单：[lifeup://api/category?type=tasks&name=学习清单](lifeup://api/category?type=tasks&name=学习清单)
- 编辑商店清单：[lifeup://api/category?type=shop&edit_id=1&name=装备商店&order=1](lifeup://api/category?type=shop&edit_id=1&name=装备商店&order=1)

| 参数             | 含义           | 取值                | 示例       | 是否必须 | 备注                           |
| --------------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| type            | 清单类型       | 以下数值其一：<br/>tasks<br/>achievements<br/>shop<br/>synthesis | tasks | 是 | tasks - 任务清单<br/>achievements - 成就清单<br/>shop - 商店清单<br/>synthesis - 合成清单 |
| edit_id         | 编辑的清单ID   | 大于 0 的数字      | 1          | 否       | 编辑时必须提供                 |
| name            | 清单名称       | 任意文本           | 学习清单    | 否       | 新建时必须提供；编辑时可选      |
| order           | 排序           | 整数               | 1          | 否       | 清单在列表中的排序位置          |
| hidden          | 是否隐藏       | true 或者 false    | false      | 否       | 任务=归档；商店=商店隐藏；合成=隐藏。成就清单和合成「全部」清单不支持（会报 `unsupported_parameter`）。`false` 为重新显示 |
| inventory_hidden| 是否在仓库隐藏 | true 或者 false    | false      | 否       | 仅商店清单支持                 |
| icon_uri        | 图标URI        | emoji、http(s)、content URI 或空 | 🏆 | 否 | 仅成就清单支持。emoji 存储为 `emoji_*.webp`。空字符串清除图标。 |
| desc            | 描述           | 任意文本           | 这是描述     | 否      | 仅成就清单支持                 |
| color           | 标签颜色       | 颜色字符串         | #66CCFF     | 否      | 仅任务清单支持；#需要转义为%23  |

**返回数据：**

| 字段名 | 类型   | 说明     | 示例 | 备注             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 数字   | 清单ID   | 1000 | 新建或编辑的清单ID |

<br/>

### 成就管理

?> 需要 v1.98.0+

**方法名：**achievement

**说明：**添加或编辑自定义成就和成就子分类

`error_code=save_failed` — 更新或删除成就失败。

**示例：**

- 创建一个成就：[lifeup://api/achievement?name=收藏家&desc=收集100个物品&category_id=1](lifeup://api/achievement?name=收藏家&desc=收集100个物品&category_id=1)
  - 你可能需要将`category_id`替换成你实际可用的成就清单 id 以测试该示例
- 创建需要解锁条件的成就：[lifeup://api/achievement?name=百万富翁&conditions_json=%5B%7B%22type%22%3A7%2C%22target%22%3A1000000%7D%5D&category_id=1](lifeup://api/achievement?name=百万富翁&conditions_json=%5B%7B%22type%22%3A7%2C%22target%22%3A1000000%7D%5D&category_id=1)
  - 你可能需要将`category_id`替换成你实际可用的成就清单 id 以测试该示例
  - `conditions_json`编码前内容为`[{"type":7,"target":1000000}]`
- 编辑现有成就：[lifeup://api/achievement?edit_id=1&name=新成就名称&exp=100](lifeup://api/achievement?edit_id=1&name=新成就名称&exp=100)

#### 1. 成就参数

`/info` → `capabilities` → `achievement.condition_ids` / `achievement.secret_masked`

编辑时提交完整条件列表。沿用本成就的唯一条件 ID 且定义不变时保留进度，修改定义或不传 ID 会从零开始。省略列表保留原条件，空数组清空。

- `/achievement_conditions/1` → `_ID` → `id`
- `condition_ids=true` + `conditions_json` → `[{"id":12,"type":7,"target":1000000}]`
- `id ≤ 0` / `id ∉ /achievement_conditions/1` → `invalid_parameter`

`/achievements/{categoryId}` → `secret`, `secretMasked`, `color`, `skills`, `exp`, `coin`, `coinVariable`, `items`, `autoUseItem`, `writeFeeling`, `unclaimedCount`. 秘密成就锁定时隐藏内容和奖励，不返回条件。仅将未解锁的秘密成就改名为 `???` 时需要 `manage_secret=true`。此参数不会显示原始内容。

- `secretMasked=1` → `name="???"`, `progress=0`, `items=[]`, `unclaimedCount=0`
- `secretMasked=1` + `name=???` → `secret_achievement_masked`

| 参数          | 含义           | 取值                | 示例     | 是否必须 | 备注                           |
| ------------ | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| edit_id      | 编辑的成就ID   | 大于 0 的数字      | 1        | 否       | 编辑时必须提供                 |
| is_subcategory| 是否为子分类   | true 或者 false    | false    | 否       | 默认为 false                   |
| name         | 成就名称       | 任意文本           | 收藏家    | 否*      | 新建时必须提供                 |
| desc         | 成就描述       | 任意文本           | 收集100个物品 | 否    |                               |
| icon_uri     | 图标           | emoji、http(s)、content URI 或空 | 🏆 | 否 | 不是 `icon`。可直接传 emoji。空字符串清除图标。 |
| order        | 排序           | 整数              | 1         | 否       | 在列表中的排序位置              |
| category_id  | 所属分类ID     | 大于 0 的数字      | 1         | 否*      | 创建子分类时必须提供            |
| unlocked     | 是否解锁       | true 或者 false    | true      | 否       | true-立即解锁<br/>false-重置为未解锁 |
| unlock_time  | 解锁时间       | 时间戳（毫秒）     | 1640995200000 | 否   | 仅当成就已解锁时有效           |
| delete       | 是否删除       | true 或者 false    | false     | 否       |                                |
| secret       | 是否为隐藏成就 | true 或者 false    | false     | 否       |                                |
| manage_secret | 编辑隐藏内容 | true / false | true | 否 | `secret_achievement_masked` |
| write_feeling| 是否记录感想   | true 或者 false    | false     | 否       |                                |
| color        | 标题颜色       | 颜色字符串         | #66CCFF   | 否       | #需要转义为%23                  |
| auto_use_item| 自动使用物品   | true 或者 false    | false     | 否       |                                |
| skills       | 技能ID         | 大于 0 的数字数组   | 1         | 否       | 支持数组（如 &skills=1&skills=2）|
| exp          | 经验值奖励     | 整数              | 100       | 否       |                                |
| item_id      | 物品ID         | 大于 0 的数字      | 1         | 否*      | 与 item_name 必须提供其中一个   |
| item_name    | 物品名称       | 任意文本           | 宝箱      | 否*      | 与 item_id 必须提供其中一个     |
| item_amount  | 物品数量       | [1, 99]           | 1         | 否       | 默认为 1                       |
| items        | 物品奖励JSON   | JSON文本           | [{"item_id":1,"amount":2}] | 否 | 可一次设置多个物品奖励，格式见下文 |
| conditions_json | 解锁条件JSON | JSON文本          | [{"type":7,"target":1000000}] | 否 | 设置解锁条件，格式见下文 |
| condition_ids | 按条件 ID 编辑 | true / false | true | 否 | `conditions_json` |
| coin         | 金币奖励       | [0, 999999]      | 10         | 否       | 解锁成就时获得的金币数量        |
| coin_var     | 金币奖励浮动值 | 整数              | 5          | 否       | 金币奖励的浮动范围             |
| coin_set_type| 金币奖励类型   | 以下数值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接设置金币为 value<br/>relative - 在原金币值的基础上增加或减少 |
| exp_set_type | 经验值奖励类型 | 以下数值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接设置经验值为 value<br/>relative - 在原经验值的基础上增加或减少 |

**返回数据：**

| 字段名 | 类型   | 说明     | 示例 | 备注             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 数字   | 成就ID   | 1000 | 新建或编辑的成就ID |

#### 2. 子分类专用参数

| 参数          | 含义           | 取值                | 示例     | 是否必须 | 备注                           |
| ------------ | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| is_collapsed | 是否折叠       | true 或者 false    | false    | 否       | 仅适用于子分类                  |

子分类不支持 `icon_uri`（含 emoji），传入会返回 `unsupported_parameter`。编辑子分类必须带 `is_subcategory=true`，否则返回 `is_subcategory_required`（不再误报缺少 `edit_id`）。
**返回数据：**

| 字段名 | 类型   | 说明     | 示例 | 备注             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 数字   | 成就ID   | 1000 | 新建或编辑的成就ID (子分类) |

#### 3. 解锁条件类型说明

| 类型代码 | 含义               | 是否需要related_id | related_id类型 | target说明        |
| ------- | ------------------ | ---------------- | -------------- | ----------------- |
| 0       | 完成任务次数        | 是              | 任务ID         | 完成次数           |
| 1       | 连续完成任务次数     | 是              | 任务ID         | 连续次数           |
| 3       | 番茄数量           | 否              | -              | 番茄数量           |
| 4       | 使用人升天数        | 否              | -              | 使用天数           |
| 5       | 被点赞数           | 否              | -              | 点赞数量           |
| 6       | 连续完成天数        | 否              | -              | 连续天数           |
| 7       | 当前金币数         | 否              | -              | 金币数量           |
| 8       | 一天内金币获得数     | 否              | -              | 金币数量           |
| 9       | 任务的番茄数        | 是              | 任务ID         | 番茄数量           |
| 10      | 物品购买数         | 是              | 物品ID         | 购买次数           |
| 11      | 物品使用数         | 是              | 物品ID         | 使用次数           |
| 12      | 物品开箱获得数      | 是              | 物品ID         | 获得次数           |
| 13      | 技能达到指定等级     | 是              | 技能ID         | 等级数值           |
| 14      | 人生等级           | 否              | -              | 等级数值           |
| 15      | 物品累计获得数      | 是              | 物品ID         | 获得总次数         |
| 16      | 物品合成获得数      | 是              | 物品ID         | 合成获得次数        |
| 17      | 物品当前拥有数量     | 是              | 物品ID         | 拥有数量           |
| 18      | 任务番茄钟专注时长   | 是              | 任务ID         | 专注时长(分钟)      |
| 19      | ATM存款           | 否              | -              | 存款数量           |
| 20      | 外部API           | 否              | -              | 根据API定义        |
| 520     | 每日完成 N 个不同任务 | 否            | -              | 不同任务数（按 groupId 去重；已有类型） |
| 524     | 每日累计完成 N 次任务 | 否            | -              | 当日有效完成记录总次数（v1.104.4+） |

> 自 v1.104.4 起，类型 `520` 与 `524` 的语义如下：
>
> - 两者共享相同的完成口径与本地自然日边界（`TimeRange.today()`）。
> - 普通任务统计 `COMPLETED`，负面任务统计 `GIVE_UP`。
> - 类型 `520` 按有效 `groupId` 去重（缺失 groupId 时回退到任务记录 id）。同一无限任务当天多次完成只计 1 个不同任务。
> - 类型 `524` 按有效完成记录逐行计数。同一无限任务当天完成 5 次则 `completionCount = 5`。
> - 已有 `type=520` 的成就保持不同任务语义，无需迁移。

#### 4. JSON格式说明

##### 解锁条件 (conditions_json)

类型 `10` 表示购买指定物品的次数。`520` 按当天完成的不同任务计数，`524` 按当天完成的总次数计数。

```json
[
   {
       "type": 7,
       "related_id": null,
       "target": 1000000
   },
   {
       "type": 10,
       "related_id": 1,
       "target": 5
   },
   {
       "type": 520,
       "related_id": null,
       "target": 5
   },
   {
       "type": 524,
       "related_id": null,
       "target": 10
   }
]
```

##### 物品奖励 (items)

```json
[
    {
        "item_id": 1,
        "amount": 2
    },
    {
        "item_id": 2,
        "amount": 3
    }
]
```

<br/>

### 技能管理

?> 需要 v1.98.0+

**方法名：**skill

**说明：**新建或编辑自定义技能（属性）

**示例：**

- 创建一个技能：[lifeup://api/skill?content=编程&desc=代码能力&color=%23FF6B6B](lifeup://api/skill?content=编程&desc=代码能力&color=%23FF6B6B)
- 编辑技能经验值：[lifeup://api/skill?id=1&exp=100](lifeup://api/skill?id=1&exp=100)
- 删除技能：[lifeup://api/skill?id=1&delete=true](lifeup://api/skill?id=1&delete=true)

`/info` → `capabilities` → `skill.clear_desc` → `lifeup://api/skill?id=1&clear_desc=true`

`/info` → `capabilities` → `skill.include_hidden` → `/skills?include_hidden=true`

包含隐藏属性，排除已删除属性。将状态从 1 改为 0 可恢复显示。 `lifeup://api/skill?id=1&status=0`

| 参数         | 含义           | 取值                | 示例       | 是否必须 | 备注                           |
| ----------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| id          | 技能ID         | 大于 0 的数字      | 1          | 否       | 编辑时必须提供                 |
| content     | 技能名称       | 任意文本           | 编程        | 否*      | 新建时必须提供                 |
| desc        | 技能描述       | 任意文本           | 代码能力    | 否       |                               |
| clear_desc | 清空描述 | true / false | true | 否 | 省略或留空会保留原描述，清空时不能同时传非空值。 (`desc`) |
| icon        | 图标           | 任意文本           | 💻         | 否       | 可以使用 emoji                 |
| color       | 颜色           | 颜色字符串         | #FF6B6B    | 否       | #需要转义为%23                 |
| type        | 类型           | 整数               | 0          | 否       |                               |
| order       | 排序           | 整数               | 1          | 否       | 原始混排位置。单独传时按该位置落位，并由位置推导最终分组；与 `group_id` 一起传时，会在目标组内吸附到最接近的合法位置 |
| group_id    | 技能组ID       | 整数               | 10         | 否       | 需要 v1.103.0+；不能小于 `0`，仅 `0` 表示移到未分组区域。单独传时：新建技能会追加到目标组尾部，编辑技能若已在该组则尽量保留当前位置，否则移动到组尾；与 `order` 一起传时以 `group_id` 为主 |
| status      | 状态           | 整数               | 0          | 否       |                               |
| exp         | 经验值         | 大于或等于 0 的数字 | 100        | 否       | 技能当前经验值                 |
| delete      | 是否删除       | true 或者 false    | false      | 否       | 仅在编辑模式下有效             |

**返回数据：**

| 字段名 | 类型   | 说明     | 示例 | 备注             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 数字   | 技能ID   | 1000 | 新建或编辑的技能ID |

<br/>

### 等级规则 :id=level_define

**方法名：**level_define

**说明：**预览、切换或替换等级规则

`/info` → `capabilities` → `level_define.source` → `lifeup://api/level_define?query=true&source=custom`

| 参数 | 含义 | 示例 |
| --- | --- | --- |
| query | 只读，省略来源时读取当前规则。 | true |
| source | `query=true` → `custom` / `builtin` | custom |
| custom | 切换到自定义或内置规则。 | `true` / `false` |
| levels | 保存并启用自定义规则，优先于切换开关。区间从 1 开始，不可重叠。空档沿用前一段经验，向旧版发送前请补齐。每级经验为正整数，可生成 1 至 10000 级。 | `[{"levelStart":1,"levelEnd":10,"perLevelExp":100}]` |

返回所读规则是否自定义、当前是否启用自定义规则及区间 JSON。

- `level_define` → `custom`, `activeCustom`, `levels`
- `GET /level_defines?source=builtin` → `custom`, `activeCustom`, `levels`
- ContentProvider → `active_custom`
- `levelStart` / `level_start`, `levelEnd` / `level_end`, `perLevelExp` / `per_level_exp`
- `source` → `invalid_parameter`
- `levels` → `invalid_levels` / `invalid_level_row`
- `error_code=database_error` — 自定义规则或等级表写入失败，两者的修改均已回滚。

<br/>

### 技能组管理 :id=skill_group_management

需要 v1.103.0+

**方法名：**skill_group

**说明：**创建、编辑、删除技能组，也支持一次性提交技能组与技能的混排排序结果。

**示例：**

- 创建技能组：[lifeup://api/skill_group?content=战斗](lifeup://api/skill_group?content=战斗)
- 编辑技能组：[lifeup://api/skill_group?id=10&content=战斗&order=20&collapsed=true](lifeup://api/skill_group?id=10&content=战斗&order=20&collapsed=true)
- 删除技能组：[lifeup://api/skill_group?id=10&delete=true](lifeup://api/skill_group?id=10&delete=true)
- 混排排序：

```text
lifeup://api/skill_group?sort_json=[{"type":"skill","id":2},{"type":"group","id":10},{"type":"skill","id":3}]
```

| 参数 | 含义 | 取值 | 示例 | 是否必须 | 备注 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| id | 技能组ID | 大于 0 的数字 | 10 | 否* | 编辑或删除时必须提供 |
| content | 技能组名称 | 任意文本 | 战斗 | 否* | 新建时必须提供 |
| order | 排序值 | 整数 | 20 | 否 | 原始 `orderInCategory`；在技能与技能组的混排列表中必须唯一 |
| collapsed | 折叠状态 | true 或 false | true | 否 | 是否折叠该技能组 |
| delete | 是否删除 | true 或 false | false | 否 | 仅编辑模式下有效 |
| sort_json | 混排排序节点 | JSON 数组 | `[{"type":"skill","id":2},{"type":"group","id":10}]` | 否* | 提供后会忽略 CRUD 参数，直接按该排序计划回写。支持部分排序：未传入的节点会保持原相对顺序 |

`sort_json` 节点格式：

| 字段 | 含义 | 取值 |
| ---- | ---- | ---- |
| type | 节点类型 | `skill` / `group` |
| id | 实体 ID | 大于 0 的数字 |

**返回数据：**

| 字段名 | 类型 | 说明 | 示例 | 备注 |
| ------ | ---- | ---- | ---- | ---- |
| id | 数字 | 技能组ID | 10 | 创建 / 编辑 / 删除时返回 |
| count | 数字 | 参与排序的节点数量 | 3 | 使用 `sort_json` 时返回 |

<br/>

### 导出备份

?> 需要 v1.98.0+

**方法名：**export_backup

**说明：** 仅支持 Content Provider。每次导出单独的 ZIP，仅向实际调用方授权读取，`callingPackage` 不能指定接收者。请及时复制文件。

`error_code=backup_failed` — 备份生成失败，不返回 `backup_file_uri`。

| 参数          | 含义           | 取值            | 示例  | 是否必须 | 备注                                           |
| ------------- | -------------- | --------------- | ----- | -------- | ---------------------------------------------- |
| withMedia     | 是否包含媒体文件 | true 或者 false | true  | 否       | 是否在备份中包含媒体文件（图片、音效等）<br/>默认为 true |
| includeAccountSensitiveInfo | 包含账号敏感信息 | boolean | false | 否 | 默认值 `true` |
| includeEmojiImages | 包含表情图片 | boolean | true | 否 | 默认值 `false`, `withMedia=true` |

先检查 `/info` 的 `capabilities` 是否包含 `backup.options`。 默认包含账号敏感信息。要排除这些信息，请明确传小写 `false`，并核对回执中的实际选项。旧版可能忽略新参数。关闭媒体后不会包含表情图片。

`lifeup://api/export_backup?withMedia=true&includeAccountSensitiveInfo=false&includeEmojiImages=true`

**返回数据：**

| 字段名          | 类型   | 说明                 | 示例                                          |
| --------------- | ------ | -------------------- | --------------------------------------------- |
| backup_file_uri | 文本 | 备份文件的 URI 地址 | content://net.sarasarasa.lifeup.provider/cache/LifeUpExport-123.zip |
| withMedia | boolean | 是否包含媒体文件 | true |
| includeAccountSensitiveInfo | boolean | 包含账号敏感信息 | false |
| includeEmojiImages | boolean | 包含表情图片 | true |

<br/>

### 应用设置

?> 需要 v1.98.0+

**方法名：**app_settings

**说明：**调整应用的界面设置

**示例：**

- 启用简洁模式：[lifeup://api/app_settings?is_enable_compact_mode=true](lifeup://api/app_settings?is_enable_compact_mode=true)
- 启用 Material You 主题：[lifeup://api/app_settings?is_enable_material_you=true](lifeup://api/app_settings?is_enable_material_you=true)
- 更改设置并立即重启界面：[lifeup://api/app_settings?is_enable_compact_mode=true&restart_activities=true](lifeup://api/app_settings?is_enable_compact_mode=true&restart_activities=true)

| 参数                    | 含义              | 取值            | 示例  | 是否必须 | 备注                           |
| ---------------------- | ----------------- | --------------- | ----- | -------- | ------------------------------ |
| is_enable_compact_mode | 是否启用简洁模式   | true 或者 false | true  | 否       | 精简界面元素                    |
| is_enable_material_you | 是否启用Material You| true 或者 false | true  | 否       | 启用 Material You 主题          |
| restart_activities     | 是否重启界面       | true 或者 false | true  | 否       | 立即应用界面更改                |
| broadcast_event        | 人升实验「广播事件」 | true 或者 false | true  | 否       | 默认关闭。与设置 → 实验中的开关相同 |
| exp_punishment_factor | 经验惩罚系数 | float [0, 10] | 0.2 | 否 | 默认值 0.2 |
| coin_punishment_factor | 金币惩罚系数 | float [0, 10] | 0 | 否 | 默认值 0 |

所有参数通过校验后才会写入。系数必须为有限数字，超出范围时按 0 或 10 保存。

`lifeup://api/query?key=punishment` → `exp_factor`, `coin_factor`

**返回数据：**

| 字段名 | 类型   | 说明     | 示例 | 备注             |
| ------ | ------ | -------- | ---- | ---------------- |
| result | 整数   | 结果代码 | 0    | 0 表示设置成功   |

<br/>

### 简单查询

!> 此处的功能是用于搭配自动化工具/二次开发的。如果你需要查询完整的数据列表，可以参考我们的 LifeUp SDK、《云人升》、《人升桌面端》。

**方法名：**query

**说明：**查询参数

`error_code=provider_only` — `query?key=profile` 仅支持通过已授权的 ContentProvider 调用。

**版本：**需要 v1.90.2

**示例：**

- 查询当前金币数：[lifeup://api/query?key=coin](lifeup://api/query?key=coin)
- 查询广播事件开关：[lifeup://api/query?key=broadcast](lifeup://api/query?key=broadcast) → `{enabled}`

| 参数        | 含义       | 取值                                                         | 示例 | 是否必须                        | 备注                                                         |
| ----------- | ---------- | ------------------------------------------------------------ | ---- | ------------------------------- | ------------------------------------------------------------ |
| key         | 查询的类型 | 仅限以下数值其一：<br/>coin<br/>atm<br/>item<br/>item_id_list<br/>tomato<br/>task<br/>broadcast<br/>achievement<br/>credit_limit<br/>punishment<br/>capabilities<br/>profile | coin | 是                              | coin - 当前金币数<br/>atm - 当前 ATM 存款<br/>item - 指定 `itemId` 的商品信息<br/>item_id_list - 指定`categoryId`的商品id列表<br/>tomato - 番茄数据<br/>task - 任务信息(v1.101.0+)<br/>broadcast - 实验「广...
| achievement_id | 成就 ID | 整型 | 12 | 仅限 `key=achievement` | > 0 |
| item_id     | 商品id     | 大于 0 的数字                                                | 1    | 当 key 为 item 时，必须         | 查询的商品 id                                                |
| category_id | 清单id     | 大于或者等于 0 的数字                                        | 1    | 当 key 为 item_id_list 时，必须 | 只有当key为`item_id_list`时需要，代表查询的清单 id           |
| task_id / taskId | 任务 ID | 大于 0 的数字 | 1 | 当 key 为 task 时，三选一* | 查询的任务 ID |
| task_gid / taskGid / task_group_id / taskGroupId | 任务组 ID | 大于 0 的数字 | 1 | 当 key 为 task 时，三选一* | 查询的任务组 ID |
| task_name / taskName | 任务名称 | 任意文本 | 学习 | 当 key 为 task 时，三选一* | 模糊匹配任务名称 |
| withSubTasks | 是否包含子任务 | true 或 false | true | 否 | 仅 key 为 task 时可用，默认为 true |

通过已授权的 ContentProvider 调用 `lifeup://api/query?key=capabilities`，可获得手机支持的能力。返回字段 `capabilities` 是 JSON 数组文本。通过云人升调用时，请以 `/info` 为准。

通过已授权的 ContentProvider 调用 `lifeup://api/query?key=profile`，可获取当前存档的 UUID（`profile_id`）。可选传入正整数 `item_id`，如有对应数据，还会返回 `item_name` 和 `item_created_at`（Unix 时间戳，单位为毫秒）。

`lifeup://api/query?key=achievement&achievement_id=12`

- `achievement_id`, `name`, `desc`, `progress`, `status`, `unlocked_time`, `color`, `secret`, `secretMasked`, `unclaimedCount`, `exp`, `coin`, `coinVariable`, `items` (JSON 数组文本). 秘密成就尚未解锁时，`secretMasked=true`。不要把占位内容写回去。
- 有权限查看内容时才返回 — `skills` (JSON 数组文本), `autoUseItem`, `writeFeeling`.
- `key=credit_limit` → `value`. `key=punishment` → `exp_factor`, `coin_factor`.

**`key=task` (ContentProvider)** — 已授权的任务查询还可返回以下编辑字段。省略可选值表示未提供。

- `taskType`, `currentCycle`, `isAutoStart`, `startAtDeadline`, `isTeamTask`, `isFrozen`, `importance`, `difficulty`, `autoUseItem`, `writeFeelings`.
- `countProgressCurrent`, `countProgressTarget`, `isAffectShopReward`, `enableProportionalSettlement`, `expectedFocusMinutes`.
- `reminderBeforeStartMillis`, `reminderBeforeDeadlineMillis`.
- `repeatEndMode` (`COUNT`, `DATE`), `repeatEndBehavior` (`TERMINATE`, `FREEZE`), `repeatEndTargetCycleCount`, `repeatEndDateMillis`, `repeatEndInclusive`.

**返回值：**

当查询 coin/atm 时:

| 参数  | 含义           | 取值 | 示例 | 是否必须 | 备注 |
| ----- | -------------- | ---- | ---- | -------- | ---- |
| value | 查询返回的数值 | 数字 | 1000 | 是       |      |

当查询 item 时:

| 参数             | 含义         | 取值     | 示例      | 是否必须 | 备注                           |
| ---------------- | ------------ | -------- | --------- | -------- | ------------------------------ |
| item_id          | 商品id       | 数字     | 1         | 是       | -                              |
| name             | 名称         | 任意文本 | 商品      | 是       | -                              |
| desc             | 描述         | 任意文本 |           | 否       | -                              |
| icon             | 图标         | 任意文本 |           | 否       | -                              |
| category_id      | 类别id       | 数字     |           | 否       | -                              |
| stock_number     | 库存数量     | 数字     | -         | 是       | -1代表无限库存                 |
| own_number       | 仓库拥有数   | 数字     | 10        | 是       | -                              |
| price            | 价格         | 数字     | 100       | 是       | -                              |
| order            | 排序依据     | 数字     | 100       | 是       | 自定义排序时的权重值           |
| disable_purchase | 是否禁止购买 | true 或 false | true | 是 | -                              |
| purchase_limit   | 限制规则     | JSON文本 | [{"limitType":0,"limitNumber":5}] | 是 | 当前商品的限制列表 |
| limit_scope      | 限制作用范围 | purchase / use / both | use | 是 | 以 API 文本值返回 |
| title_color_string | 标题颜色 | string | #66CCFF | 是 |  |
| action_text | 使用按钮文案 | string | "" | 是 |  |
| unlist | 已下架 | boolean | false | 是 |  |
| disable_use | 禁止使用 | boolean | false | 是 |  |

当查询 item_id_list 时:

| 参数     | 含义                            | 取值   | 示例    | 是否必须 | 备注 |
| -------- | ------------------------------- | ------ | ------- | -------- | ---- |
| item_ids | 查询返回的商品id数组,以`,`分隔 | 字符串 | 1,2,3,4 | 是       |      |

当查询 tomato 时:

| 参数      | 含义         | 取值 | 示例 | 是否必须 | 备注 |
| --------- | ------------ | ---- | ---- | -------- | ---- |
| total     | 总番茄数量   | 数字 | 100  | 是       |      |
| available | 可用番茄数量 | 数字 | 50   | 是       |      |
| exchanged | 已兑换番茄数量 | 数字 | 50   | 是       |      |

当查询 task 时 (v1.101.0+):

| 参数           | 含义             | 取值      | 示例 | 是否必须 | 备注                           |
| -------------- | ---------------- | --------- | ---- | -------- | ------------------------------ |
| _ID            | 任务ID           | 数字      | 1    | 是       | -                              |
| _GID           | 任务组ID         | 数字      | 1    | 是       | -                              |
| name           | 任务名称         | 文本      | 学习 | 是       | -                              |
| notes          | 备注             | 文本      | -    | 否       | 可能为空                       |
| status         | 任务状态         | 数字      | 0    | 是       | 0=未完成, 1=已完成             |
| startTime      | 开始时间         | 数字      | -    | 是       | Unix时间戳(毫秒)               |
| deadline       | 截止时间         | 数字      | -    | 否       | Unix时间戳(毫秒),可能为空      |
| remindTime     | 提醒时间         | 数字      | -    | 否       | Unix时间戳(毫秒),可能为空      |
| frequency      | 重复频率         | 数字      | -    | 是       | -                              |
| weekdays       | 每周几           | 文本      | 1,3,5 | 否      | v1.106.0+；非每周几为空字符串。1=周一 … 7=周日 |
| exp            | 经验值奖励       | 数字      | -    | 是       | -                             |
| skillIds       | 技能ID列表       | JSON文本  | -    | 是       | JSON数组格式                   |
| coin           | 金币奖励         | 数字      | -    | 否       | 可能为空                       |
| coinVariable   | 随机金币奖励     | 数字      | -    | 否       | 可能为空                       |
| itemId         | 第一个奖励物品ID | 数字      | -    | 否       | 可能为空                       |
| itemCount      | 第一个奖励物品数量 | 数字    | -    | 否       | 当itemId存在时返回             |
| items          | 物品奖励列表     | JSON文本  | -    | 是       | JSON数组格式                   |
| words          | 完成励志语       | 文本      | -    | 否       | 可能为空                       |
| categoryId     | 分类ID           | 数字      | -    | 否       | 可能为空                       |
| order          | 排序             | 数字      | -    | 是       | -                              |
| name_extended  | 扩展名称         | 文本      | -    | 是       | 与name相同                     |
| subTasks       | 子任务列表       | JSON文本  | -    | 是       | JSON数组格式,见下文说明        |

**子任务(subTasks)字段说明:**

`subTasks` 字段是一个JSON数组,每个元素包含以下字段:

- `id`: 子任务ID
- `gid`: 子任务组ID
- `todo`: 子任务内容
- `status`: 子任务状态(0=未完成, 1=已完成)
- `remindTime`: 提醒时间(Unix时间戳,毫秒)
- `exp`: 经验值奖励
- `coin`: 金币奖励
- `coinVariable`: 随机金币奖励
- `items`: 物品奖励列表
- `order`: 排序
- `autoUseItem`: 是否自动使用物品

> [!NOTE]
> 上表为经 **URL Scheme Activity** 的 `query` 与**广播 extras** 返回值，**不含** `effects`、`background`，以免泄露本地图片地址。授权 Content Provider、Cloud、`detail=true` 的 MCP 读数见下节。

### 授权读数：`effects` 与任务背景 :id=authorized-read-effects-background

需要 App **v1.109.6+** 及已更新的 Cloud/SDK。

| 读数路径 | 商品 `effects` | 任务 `background` |
| -------- | -------------- | ----------------- |
| 授权 Content Provider（`query` 且 `key=item` / `key=task`） | JSON 字符串 `[{type,info}]`，与 `item` 写入相同 | JSON 字符串 `{"url","alpha","enableOutline","useLightRemarkTextColor"}`；仅**当前任务自定义背景**，不含全局/历史背景 |
| Cloud `GET /items`、`GET /tasks` 的 `data` 元素 | 结构化数组/对象（非嵌套字符串） | 同上 |
| 缺失 / `null` | **不可用**（旧端或未导出），≠ 空列表 | 读数缺失/未导出表示**不可用**（旧端或无法导出），**不能**据此断定 App 内无任务背景 |
| `[]`（仅 effects） | 无使用效果 | — |

**图标与背景 URL**

- 本地 `content://` 等 URI：经 Cloud 展示请用 `GET /files/{encodeURIComponent(uri)}`；`https://` 等远程链接可直接展示。
- 启用 Cloud 令牌时，`Authorization` **仅发送给 Cloud**，不得转发给第三方图床；展示链接不含令牌，**不能**作为 `item` / `edit_task` 的写入参数。
- MCP 在 `detail=true` 时返回 `effects`、`background`，并附加展示字段 **`iconUrl` / `backgroundUrl`**；默认紧凑列表不含这些字段。HTTP 完整字段见 [接口参考](/guide/api-reference)。

- 授权读到的效果 `info`、部分背景 URL 可能含私密查询参数；请勿对外分享或在不可信环境自动请求。
**授权读数补充（v1.109.6+）：** 授权 `query` `key=task` 与 `/tasks` 另含 `schemeFrequency`（可回写重复规则；艾宾浩斯为 `-3`，只读 `frequency` 在兼容场景下仍可能为 `1`）。

**编辑补充：** 奖励写入可用 `amount`，与读取名 `itemCount` 等价。编辑任务/子任务/成就时，引用不存在的商品 ID、非法成就条件或技能集合会被拒绝；显式空数组可清空对应集合。计数类目标的 `target_times` 须为正整数。

<br/>

### 查询属性状态 :id=query_skill

!> 此处的功能是用于搭配自动化工具/二次开发的

**方法名：**query_skill

**说明：**查询指定技能的基础信息、原始排序字段，以及等级/经验值数据。

可以由于自动化工具获取等级，自定义开发属性小部件等。

**版本:**需要 v1.90.6

**示例：**

- 查询力量属性：[lifeup://api/query_skill?id=1](lifeup://api/query_skill?id=1)

| 参数 | 含义             | 取值        | 示例 | 是否必须 | 备注                                          |
| ---- | ---------------- | ----------- | ---- | -------- | --------------------------------------------- |
| id   | 技能（属性）的id | 大于0的数字 | 1    | 是       | 获取方式请查看上文 「基础知识 - 人升数据 ID」 |

**返回值：**

| 参数                 | 含义                         | 取值   | 示例  | 是否必须 | 备注 |
| -------------------- | ---------------------------- | ------ | ----- | -------- | ---- |
| id                   | 技能ID                       | 数字   | 1     | 是       | `query_skill` 于 v1.103.0+ 增加返回 |
| name                 | 属性名称                     | 字符串 | 力量  | 是       | -    |
| order                | 原始排序值                   | 数字   | 20    | 是       | v1.103.0+ 新增；`orderInCategory` |
| group_id             | 技能组ID                     | 数字   | 10    | 是       | v1.103.0+ 新增；未分组时返回 `0` |
| status               | 状态                         | 数字   | 0     | 是       | v1.103.0+ 新增；`0` = 正常，`1` = 隐藏 |
| level                | 等级                         | 数字   | 10    | 是       | -    |
| total_exp            | 总经验值                     | 数字   | 10000 | 是       | -    |
| until_next_level_exp | 升到下一级所需的经验值       | 数字   | 99    | 是       | -    |
| current_level_exp    | 超过当前等级的已获得的经验值 | 数字   | 1000  | 是       | -    |

<br/>

### 查询技能组 :id=query_skill_group

需要 v1.103.0+

**方法名：**query_skill_group

**说明：**查询单个技能组，并返回原始排序值与折叠状态。

**示例：**

- 查询技能组：[lifeup://api/query_skill_group?id=10](lifeup://api/query_skill_group?id=10)

| 参数 | 含义 | 取值 | 示例 | 是否必须 | 备注 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| id | 技能组ID | 大于 0 的数字 | 10 | 是 | - |

**返回值：**

| 参数 | 含义 | 取值 | 示例 | 是否必须 | 备注 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| id | 技能组ID | 数字 | 10 | 是 | - |
| content | 技能组名称 | 字符串 | 战斗 | 是 | - |
| order | 原始排序值 | 数字 | 20 | 是 | `orderInCategory` |
| collapsed | 折叠状态 | 字符串 | true | 是 | 以 `true` / `false` 文本返回 |

<br/>

<br/>

### 特殊接口

#### 随机

?> 该 API 于 v1.93.0-beta02 发布。

**方法名：**random

**说明：**简单的随机接口，可以随机触发多个 API 中的其中一个。

**示例：**

- 同等概率随机显示`石头`、`剪刀`、`布`：[lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布](lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布)

- 90%概率显示`石头`、5%概率`剪刀`、5%概率`布`，：[lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布&weight=90&weight=5&weight=5](lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布&weight=90&weight=5&weight=5)

| 参数   | 含义       | 取值        | 示例                                   | 是否必须 | 备注                                                         |
| ------ | ---------- | ----------- | -------------------------------------- | -------- | ------------------------------------------------------------ |
| api    | 随机的 API | 任意文本    | lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石头 | 是       | 支持数组形式调用（即可以存在多个api参数，见上述例子）        |
| weight | 比重       | 大于0的数字 | 1                                      | 否       | 支持数组形式调用<br/><br/>如果不指定比重，默认比重都一样（概率同等均等）。<br/>如果指定比重，会按顺序分配：如第一个weight分配到第一个api参数。<br/><br/>**请确保weight参数的数量与 api 参数的数量一致，否则可能会不生效。** |

<br/>

#### 弹窗

**方法名：**confirm_dialog

**说明：**弹出一个选择弹窗，可以自定义标题、文本、积极按钮、消极按钮。点击按钮时也可以调用其他接口。

**示例：**

- [lifeup://api/confirm_dialog?title=你相信爱吗&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D相信&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D不相信](lifeup://api/confirm_dialog?title=你相信爱吗&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D相信&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D不相信)

- 其他使用场景：

  奖励二选一

  分支选择

| 参数            | 含义               | 取值            | 示例                                         | 是否必须 | 备注                                                         |
| --------------- | ------------------ | --------------- | -------------------------------------------- | -------- | ------------------------------------------------------------ |
| title           | 弹窗标题           | 任意文本        | 标题                                         | 是       | -                                                            |
| message         | 弹窗详细描述       | 任意文本        | 这是弹窗内容                                 | 否       | -                                                            |
| positive_text   | 积极按钮文案       | 任意文本        | 确定                                         | 否       | -                                                            |
| negative_text   | 消极按钮文案       | 任意文本        | 拒绝                                         | 否       | -                                                            |
| neutral_text    | 中性按钮文案       | 任意文本        | 说明                                         | 否       | -                                                            |
| positive_action | 积极按钮的链接响应 | URL（其他接口） | lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D你点了确定 | 否       | 实际上就是弹出消息接口经过转义的文本。转义规则可参考`基础知识-转义`。 |
| negative_action | 消极按钮的链接响应 | URL（其他接口） | 同上                                         | 否       | 同上                                                         |
| neutral_action  | 中性按钮的链接响应 | URL（其他接口） | 同上                                         | 否       | 同上                                                         |
| cancel_action   | 取消弹窗的链接响应 | URL（其他接口） | 同上                                         | 否       | 「取消」指的是                                               |

<br/>

#### 空接口

**方法名：**placeholder

**说明：**该接口自身不处理任何逻辑，但你可以搭配 callback、broadcast 使用。

**示例：**

- [lifeup://api/placeholder?broadcast=app.lifeup.item.rest](lifeup://api/placeholder?broadcast=app.lifeup.item.rest)

#### 变量占位符

「人升」提供了对参数的用户介入处理手段。

| 占位符                              | 含义                                                         | 示例                                                         |
| ----------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [$text\|标题]                       | 文本占位符                                                   | [$text\|输入任务名称]                                        |
| [$number\|标题]                     | 数字占位符（不含小数点）                                     | [$number\|输入价格]                                          |
| [$number\|标题\|signed]            | 数字占位符（不含小数点），并显示正负符号                     | [$number\|输入价格\|signed]                                  |
| [$decimal\|标题]                    | 数字占位符（含小数点）                                       | [$decimal\|输入ATM利率]                                       |
| [$decimal\|标题\|signed]           | 数字占位符（含小数点），并显示正负符号                       | [$decimal\|输入ATM利率\|signed]                                |
| [$item]                             | 选择商品，将被替换为商品id                                   | [$item]                                                      |
| [$task_category]                    | 选择任务清单，将被替换为任务清单id                           | [$task_category]                                             |
| [$time\|锚定时间\|偏移毫秒（可选）] | 时间占位符<br/><br/>其中锚定时间的取值有：<br/>`current`、`today`、`this_monday`、`last_monday`、`this_month`、`last_month`、`this_year`、`last_year`<br/><br/>偏移毫秒应该为整数，默认为 0 毫秒 | 今天0点：[$time\|today]<br/>明天0点：[$time\|today\|86400000] |
| [$random_number\|最小值\|最大值]    | 随机数字占位符（不含小数点）                                 | [$random_number\|0\|3000]                                    |
| [$random_decimal\|最小值\|最大值]   | 随机数字占位符（含小数点）                                   | [$random_decimal\|1.0\|2.0]                                  |

**示例1：使用时，选择物品降价1金币**

比如当你设置为某个商品降价的 api 后，**可能希望在调用的时候，再允许用户选择指定商品。**而非调用时就指定 id。

以下 api 只能让 id 为 1 的商品降价 1 金币：

```url
lifeup://api/item?id=1&set_price=-1&set_price_type=relative
```

只需要将商品 id 修改为占位符`[$item]`，就可以实现调用的时候，用户能主动选择想要降价的商品：

[lifeup://api/item?id=[$item|请选择你想要降价1金币的商品]&set_price=-1&set_price_type=relative](lifeup://api/item?id=[$item|请选择你想要降价1金币的商品]&set_price=-1&set_price_type=relative)

**示例2：任务模板，只需要输入任务名称和选择清单，即可创建提前设置好的奖励模板**

[lifeup://api/add_task?todo=[$text|输入任务名称]&notes=这是个任务的奖励模板&coin=10&coin_var=10&exp=2048&skills=1&skills=2&skills=3&category=[$task_category]](lifeup://api/add_task?todo=[$text|输入任务名称]&notes=这是个任务的奖励模板&coin=10&coin_var=10&exp=2048&skills=1&skills=2&skills=3&category=[$task_category])

<br/>

#### 结束回调

所有接口你都可以加上`callback`参数，实现调用后回调该`URL`的处理。

这也可以用于拼接多个接口，比如想要实现跳转后提示激励语：

lifeup://api/goto?page=lab + lifeup://api/toast?text=callback

可以使用`callback`参数，参考上文**基础知识-转义**，就可以写出这种的处理：

[lifeup://api/goto?page=lab&callback=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D测试callback](lifeup://api/goto?page=lab&callback=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D测试callback)

当然，你也完全可以为一个商品添加多个链接来实现该效果。

该回调更多是用于：

A应用 -> 人升 -> A应用

或

A应用 -> 人升 -> B应用

<br/>

#### Broadcast 广播返回值

!> 此处的功能是用于搭配自动化工具/二次开发的，有一定门槛。

增加这个参数，可以将 API 原本的返回值也通过广播发送出去。以便 Tasker 等自动化工具能够接收到。

broadcast 的数值相当于 Tasker 中的「收到的意图」的操作一栏的数值，你可以填写任意文本，只要这两者对应上即可。

**比如 Tasker 使用查询金币的 API（[如果你在使用MacroDroid，请查看这篇教程](https://github.com/Ayagikei/LifeUp/issues/43)）：**

[lifeup://api/query?key=coin](lifeup://api/query?key=coin)

1. 添加 broadcast 参数，让它能够广播返回值到 Tasker，可以是任意文本，比如`app.lifeup.query.coin`。

   [lifeup://api/query?key=coin&broadcast=app.lifeup.query.coin](lifeup://api/query?key=coin&broadcast=app.lifeup.query.coin)

2. 在 Tasker 中添加事件->「收到的意图」，在操作一栏填写「app.lifeup.query.coin」

3. 然后可以在 Tasker 中的任务以`%value`变量的方式接收到`value`的返回值。

4. 然后你可以在 Tasker 中判断金币数实现各种效果了。（比如根据金币数更换桌面壁纸？）

![](_media/api/broadcast_01.png ':size=30%')

![](_media/api/broadcast_02.png ':size=30%')

![](_media/api/broadcast_03.png ':size=30%')

![](_media/api/broadcast_04.png ':size=30%')

<br/>

---

## 广播事件通知

!> 此处的功能是用于搭配自动化工具/二次开发的，有一定使用知识和使用门槛。

> 1.90.2 版本我们会以广播的形式向外部发送人升的各种事件。你可以使用 Tasker 等自动化工具接收这些事件来触发 Tasker 的动作。

### 启用

默认广播事件是关闭的。

你可以在`设置`-`实验`-`开发者模式`-`广播事件`启用它。

### 示例：使用商品更换壁纸

1. 新建一个商品，名称叫做「更换壁纸」。
2. 在 Tasker 中，`配置文件`->`事件`->`系统`->`收到的意图`，在操作一栏输入`app.lifeup.item.use`，返回。
3. 点击新建任务，输入任意名称（比如更换壁纸）。
4. 点击右下角+号添加任务，选择`任务`->`If`
5. 将条件一栏调整为 `%name = 更换壁纸`。
6. 返回，`插入操作`选择`If`。
7. 再次点击右下角+号添加任务，选择`显示`->`设置壁纸`
8. （可选）`类型`更换为`全部`
9. 图像一栏，点击🔍图标，选择你想要的壁纸文件
10. 退出，检查是否已经启用了这个配置。
11. 在`人升`中使用「更换壁纸」商品，你应该能成功见到壁纸更换了

![](_media/api/broadcast_sample_01.png ':size=30%')

![](_media/api/broadcast_sample_02.png ':size=30%')

![](_media/api/broadcast_sample_03.png ':size=30%')

![](_media/api/broadcast_sample_04.png ':size=30%')

使用`空接口`+`Broadcast 广播返回值`可以以更简洁的方式实现这个效果，可以摸索下。

<br/>

### 完成任务

**名称：**app.lifeup.task.complete

**返回值：**

| 参数        | 含义           | 示例         |
| ----------- | -------------- | ------------ |
| task_id     | 任务id         | 1            |
| task_gid    | 任务组id       | 1            |
| name        | 任务名称       | 开始使用人升 |
| category_id | 任务所属清单id | 1            |

### 放弃任务

**名称：**app.lifeup.task.giveup

**返回值：**

| 参数        | 含义           | 示例            |
| ----------- | -------------- | --------------- |
| task_id     | 任务id         | 1               |
| task_gid    | 任务组id       | 1               |
| name        | 事项名称       | Getting started |
| category_id | 任务所属清单id | 1               |

### 逾期任务

**名称：**app.lifeup.task.overdue

**返回值：**

| 参数      | 含义             | 示例                            |
| --------- | ---------------- | ------------------------------- |
| task_ids  | 任务id**数组**   | [1, 2, 3]                       |
| task_gids | 任务组id**数组** | [1, 2, 3]                       |
| names     | 事项名称**数组** | [Getting started, Drink Waters] |
| task_ids_json  | 任务id**Json数组**   | [1, 2, 3]                       |
| task_gids_json | 任务组id**Json数组** | [1, 2, 3]                       |
| names_json     | 事项名称**Json数组** | ["Getting started", "Drink Waters"]                      |

### 解锁成就

**名称：**app.lifeup.achievement.unlock

**返回值：**

| 参数           | 含义     | 示例             |
| -------------- | -------- | ---------------- |
| achievement_id | 成就id   | 1                |
| name           | 成就名称 | 连续使用人升30天 |

### 购买商品

**名称：**app.lifeup.item.purchase

**返回值：**

| 参数    | 含义     | 示例       |
| ------- | -------- | ---------- |
| item_id | 商品id   | 1          |
| name    | 商品名称 | 休息10分支 |
| amount  | 购买数量 | 1          |

### 使用商品

**名称：**app.lifeup.item.use

**说明：**当普通商品使用成功，或通过商品使用流程触发的简易合成成功时发送。

**返回值：**

| 参数    | 含义     | 示例       |
| ------- | -------- | ---------- |
| item_id | 商品id   | 1          |
| name    | 商品名称 | 休息10分支 |
| amount  | 使用数量 | 1          |
| inventory_record_id | 可选的持久化库存流水 ID（Long，大于 0 时附带；可与 `GET /inventory_records` 中 `resCode = 1` 的记录对齐补拉或去重；旧版本或无记录时省略） | 42 |

### 配方合成完成

> [!NOTE]
> 该广播事件于 v1.102.8 版本发布。

**名称：**app.lifeup.synthesis.complete

**说明：**当一次配方合成成功完成时发送。

**返回值：**

| 参数         | 含义                         | 示例                                                  |
| ------------ | ---------------------------- | ----------------------------------------------------- |
| formula_id   | 配方id                       | 1                                                     |
| formula_name | 配方名称                     | 工具箱配方                                            |
| times        | 本次执行次数                 | 3                                                     |
| input_count  | 输入材料条目数               | 2                                                     |
| output_count | 产物条目数                   | 1                                                     |
| inputs_json  | 本次总消耗材料的 JSON 数组   | [{"item_id":7,"name":"木材","amount":6}]              |
| outputs_json | 本次总产出结果的 JSON 数组   | [{"item_id":9,"name":"工具箱","amount":3}]            |

**注意：**

- 仅在配方合成成功后发送。
- 材料不足、配方不存在、数据库保存失败，或关闭`广播事件`时，都不会发送该事件。
- 一次 API 调用只发送一条事件，即使 `times > 1` 也不会拆分成多条。
- `inputs_json` 和 `outputs_json` 中每个条目都使用如下结构：

```json
{
  "item_id": 7,
  "name": "木材",
  "amount": 6
}
```

- 其中 `amount` 表示**本次执行的总消耗 / 总产出**，不是单次配方量。

### 添加感想

**名称：**app.lifeup.feelings.add

**返回值：**

| 参数              | 含义                     | 示例                  |
| ----------------- | ------------------------ | --------------------- |
| feelings_id       | 感想id                   | 1                     |
| action_type       | 操作类型                 | add 或 update         |
| content           | 感想内容                 | 今天心情不错！         |
| create_time       | 创建时间戳               | 1642060800000         |
| relate_type       | 关联类型                 | 0                     |
| related_id        | 关联对象id               | 1                     |
| attachments_count | 附件数量                 | 2                     |
| attachments       | 附件数组                 | ["/path/1", "/path/2"] |

### 等级提升

**名称：**app.lifeup.level.up

**返回值：**

| 参数     | 含义     | 示例 |
| -------- | -------- | ---- |
| skill_id | 任务id   | 1    |
| name     | 名称     | 力量 |
| level    | 当前等级 | 2    |

### 等级降低

**名称：**app.lifeup.level.down

**返回值：**

| 参数     | 含义     | 示例 |
| -------- | -------- | ---- |
| skill_id | 任务id   | 1    |
| name     | 名称     | 力量 |
| level    | 当前等级 | 2    |

### 商品倒计时

**名称：**

- 开始：app.lifeup.item.countdown.start
- 停止：app.lifeup.item.countdown.stop
- 完成（正常结束）：app.lifeup.item.countdown.complete

**返回值：**

| 参数      | 含义             | 示例       |
| --------- | ---------------- | ---------- |
| item_id   | 商品id           | 1          |
| name      | 商品名称         | 学习30分钟 |
| time_left | 剩余时间（毫秒） | 30000      |

### 番茄钟生命周期

?> 该广播事件于 v1.101.0 版本发布，提供更丰富的事件数据。

**名称：**

- 开始：app.lifeup.pomodoro.start
- 暂停：app.lifeup.pomodoro.pause (v1.101.0 新增)
- 停止：app.lifeup.pomodoro.stop
- 完成（正常结束）：app.lifeup.pomodoro.complete

**说明：**当番茄钟启动、暂停、停止或完成时，系统会发送相应的广播事件，携带任务信息、计时状态等详细数据。

**返回值：**

| 参数               | 含义                        | 示例                | 备注                                                           |
| ------------------ | --------------------------- | ------------------- | -------------------------------------------------------------  |
| task_id            | 任务ID                      | 1                   | 可选，仅当番茄钟关联了任务时存在                                 |
| task_gid           | 任务组ID                    | 1                   | 可选，仅当番茄钟关联了任务时存在                                 |
| name               | 任务名称                    | 学习英语             | 番茄钟关联的任务名称或自定义名称                                |
| service_type       | 服务类型                    | 0                   | 0=专注，1=短休息，2=长休息                                     |
| service_type_label | 服务类型标签                | 专注                | 本地化的服务类型文本                                            |
| duration           | 总时长（毫秒）              | 1500000             | 专注或休息的总时长                                              |
| remaining          | 剩余时长（毫秒）            | 900000              | 当前剩余的时长                                                  |
| elapsed            | 已用时长（毫秒）            | 600000              | 已经过的时长                                                    |
| start              | 开始时间                    | 1639123456789       | Unix 时间戳（毫秒）                                                |
| event_time         | 事件触发时间                | 1639123456789       | Unix 时间戳（毫秒）                                                |
| reason             | 停止原因                    | user                | 仅 stop 事件有此字段，可能值：manual, cancel, complete, auto       |

**停止原因说明：**

`reason` 参数仅在 `app.lifeup.pomodoro.stop` 事件中存在，表示番茄钟停止的原因：

- `manual`: 用户手动停止
- `cancel`: 用户取消
- `complete`: 正常完成（注：完成时也会同时触发 `app.lifeup.pomodoro.complete` 事件）
- `auto`: 自动停止（如任务删除等）

### 正计时生命周期 :id=broadcast_positive_timing

> [!NOTE]
> 该组事件对应“正计时”功能，不同于上面的番茄钟倒计时事件。使用前同样需要先在 `设置`→`实验`→`开发者模式`→`广播事件` 中启用广播事件。

**名称：**

- 开始：app.lifeup.timing.start
- 暂停：app.lifeup.timing.pause
- 完成：app.lifeup.timing.complete
- 放弃：app.lifeup.timing.abandon

**说明：**当正计时开始、暂停、完成或主动放弃时，系统会发送对应广播。`complete` 表示本次正计时正常完成并写入记录，`abandon` 表示本次正计时被主动停止或放弃。

**返回值：**

| 参数    | 含义               | 示例          | 备注                                     |
| ------- | ------------------ | ------------- | ---------------------------------------- |
| task_id | 任务ID             | 1             | 可选，仅当正计时关联了任务时存在         |
| name    | 任务名称           | 学习英语      | 正计时关联的任务名称或自定义名称         |
| time    | 已累计时长（毫秒） | 600000        | 当前正计时已累计的总时长                 |
| start   | 开始时间           | 1639123456789 | Unix 时间戳（毫秒）                      |
| end     | 结束时间           | 1639127056789 | 仅 `complete` / `abandon` 事件中存在     |

---

## 联动

我们非常欢迎其他开发者任何形式的联动。

### 需要更多 API？

API 功能目前仅经过了一个版本的迭代。

未来我们会持续加入更多的 API，以满足更多的使用场景。

如果你有需要的 API 场景，可以在 [Github 留下 Issues](https://github.com/Ayagikei/LifeUp/issues/new/choose) 或者我们的 [QQ 频道](https://ti.qq.com/open_qq/index.html?url=https%3A%2F%2Fqun.qq.com%2Fqqweb%2Fqunpro%2Fshare%3F_wv%3D3%26_wwv%3D128%26appChannel%3Dshare%26inviteCode%3D1W7IRQv%26businessType%3D9%26from%3D246610%26biz%3Dka%23%2Fout)进行留言。

<br/>

### 如何调用

#### Android

##### 使用 SDK

请参考：https://github.com/Ayagikei/LifeUp-SDK 的 `core` 模块。

##### 不使用 SDK

```kotlin
    /**
    * 定义一个方法处理 uri
    */
    private fun call(context: Context, uriString: String){
        try {
            val intent = Intent(Intent.ACTION_VIEW).apply {
                data = Uri.parse(uriString)
            }
            context.startActivity(intent)
        }catch (e: Exception) {
            e.printStackTrace()
        }
    }

 fun xxx() {
        ...
        // 然后在合适的地方调用即可
        call(context, "lifeup://api/toast?text=你学会了调用！&type=1&isLong=true")
        ...
    }
```

<br/>

#### 网页

网页调用的话，能否触发也依赖于浏览器。常规的浏览器如夸克、Chrome、Edge都是可以的。但一些其他的系统内置的浏览器，可能会每次弹出时提醒用户“是否打开人升”。

如果你是自己开发的内嵌 WebView 应用，需要确保 WebView 能够处理 lifeup scheme。

如果你想要保证体验一致的话，可以使用「人升」里的商品链接效果，并勾选“使用内置浏览器”打开。但由于安全设置，这种方式仅支持 HTTPS 链接（不支持 HTTP）

**HTML**

直接超链接跳转即可

```htm
<a href="lifeup://api/toast?text=你学会了调用！&amp;type=1&amp;isLong=true" target="_blank" rel="noopener">点击这里调用</a>
```

**Javascript**

其实也是调用超链接

```javascript
location.href='lifeup://api/reward?type=coin&content=Wordle没猜对，安慰奖&number=1'
```

<br/>

### 应用开发者

如果你是应用开发者，且支持与「人升」联动，实现了有趣的功能和机制。

可以联系我们在应用内互相推荐应用。


<br/>

### 网页开发者

如果你是网页开发者，开发了调用「人升」API 的网页作品，欢迎在应用内通过商品的形式分享你的作品。

也可以联系我们进行互相推荐。

如果你的是静态网页，且不熟悉托管，也可以联系我们协助托管网页。

<br/>

### 任意支持 HTTP 协议的编程语言/平台

详情请查阅应用内-侧边栏-设置-实验-《云人升》。
