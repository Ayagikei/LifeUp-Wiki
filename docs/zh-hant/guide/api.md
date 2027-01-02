<h1 align="center" padding="100">開放介面與呼叫</h1>

<p align="center">動手創造無限可能性！</p>

> [!NOTE]
> **2027-01-02** 開發中的介面以人升 1.109.7 與雲人升 4.0.0 分支為準。各管道推出的時間不同。 先用 `GET /info` 查看字串陣列 `capabilities`。舊版沒有回傳某項功能時，請保留原值，別用寫入操作測試。換手機或重新連線後請再查詢。

?> 在 v1.90 版本中，`人升`既開放了多種功能介面，歡迎任意外部應用聯動。<br/>亦提供了商品的“連結”效果，使用者可以直接使用商品來呼叫外部應用或者《人升》的介面。<br/>這可以使你的`人升`獲得無限的可能性，但也需要你有一定的學習理解和動手能力。

**2027/01/02**

本文的 API 引數和定義基於 **v1.109.7（開發中）** 編寫。

使用最新契約前，請將 App 更新到對應建置；若暫未收到推送，可切換更新渠道到【會員內測-嚐鮮版】。

> [!TIP]
> **AI 與 MCP——使用這套介面最強的方式。** 《人升》提供了官方的 [MCP 伺服器與 Skills](/guide/api_mcp.md)（需要配合《雲人升》）。在 Cursor、Claude Desktop、Codex 或任意 MCP 客戶端裡裝好後，AI Agent 就能透過區域網路連接你的手機，用自然語言直接操作你的資料：排序今天的待辦、拆解統計、按屬性等級設計任務，甚至一句話搭建完整的主題化遊戲化體系——全程不需要寫程式。由於 MCP 是開放的，你也可以基於它自製客戶端（例如做一個自己的網頁版）。上手請看 **[MCP 與 Skills](/guide/api_mcp.md)**。

## 場景示例

| 呼叫方                                    | 場景                                                         | 備註     |
| ----------------------------------------- | ------------------------------------------------------------ | -------- |
|**人升 ->外部應用**<br/>商品的“連結”效果 | **使用商品後：**<br/>1. 使用瀏覽器訪問某個網頁<br/>2. 跳轉微信掃一掃，或指定小程式<br/>3. 自動新增記賬記錄（[如《錢跡》支援記賬介面](http://docs.qianjiapp.com/plugin/auto_tasker.html)）<br/>4. 儲存自動化工具 Tasker 配置（甚至分享到櫥窗），使用後自動將配置匯入 Tasker<br/>5. 使用 Tasker 隨機切換桌面桌布<br/>6. 觸發 Tasker 顯示自己編寫的互動 UI 邏輯<br/>7. ... （只要外部應用支援該方法呼叫）<br/> | 任意使用者都可呼叫<br/>Tasker 是一款自動化工具，並且它支援將配置匯出成 Uri |
|**人升 ->人升**<br/>商品的“連結”效果     | **使用商品後：**<br/>1. 開啟人升某個頁面<br/>2. 提升 ATM 利率<br/>3. 彈窗讓使用者選擇商品，降低商品價格（降價券）<br/>4. 觸發某個任務完成<br/>5. 彈出自定義的激勵語訊息<br/>6. 創造任務獎勵模板，只需要輸入名稱即可自動建立任務<br/>7. 彈窗詢問使用者的分支選擇，創造情景化的小互動<br/>8. 更多應用內的操作... | 👑僅限會員使用 |
|**外部應用/網頁 ->人升**                 | **配置自動化工具：**<br/>1. 判斷每天第一次開啟手機的時間，完成早起任務，或者直接觸發“晚起”懲罰<br/>2. 每背完 25 個單詞，刷一次特定的 NFC 卡片，自動打卡任務<br/>3. GPS 判斷到達某個新地方，解鎖“新地點”成就<br/>4. 每天連線打工 WIFI 時，觸發解鎖條件進度增長。累計 20 天的時候，解鎖「打工人」成就<br/>5. 每天首次連線家裏 WIFI 時，獎勵自己“到家”金幣<br/>6. 捕獲其他番茄或專注軟體的通知，自動將計時記錄到人升中<br/>7. 捕獲運動類、背單詞類軟體的完成或結束通知，自動發放「力量」、「學識」經驗值<br/>8. 在自己設定的時間段內，每開一次手機，觸發一次懲罰<br/>9. ...<br>**外部應用聯動/自己開發應用：**<br/>1. 若不滿意「人升」的番茄鍾：可以自己開發計時軟體，可以是網頁應用或安卓應用，透過介面與「人升」聯動，以新增計時記錄或新增獎勵<br/>2. 改動一些智力小遊戲（如下文中有個 Wordle 例子），成功完成遊戲時，觸發「人升」傳送獎勵<br/>3. 開發應用與「人升」聯動實現應用鎖功能 | 👑僅限會員使用 |

<br/>換種說法，上述所有場景其實都是「事件」觸發了「操作」。

而`人升`本次更新是提供了「使用商品」這個事件觸發點，然後是提供了各式各樣的「操作」（獎勵、完成任務等等）。

如果你需要

- 點選網頁按鈕
- 刷 NFC 卡片
- 每天起床第一次解鎖螢幕

這種觸發事件，就需要使用到外部的自動化工具，或者透過程式設計實現。

如果是應用內的指標事件，你可以透過搭配成就來實現。

**如果你想實現，力量達到5級後，提升 ATM 利率0.01%。就可以透過功能組合實現：**

> 成就跟蹤力量等級 -> 達到5級後，自動解鎖成就 -> 獲取特殊商品獎勵 -> 使用後提升 ATM 利率。

諸如番茄鍾專注時長之類的場景也能舉一反三。

**人升1.90.2更新將會增加一系列「廣播事件通知」，但這些事件需要由自動化工具或者外部應用接收。**

可以用來實現：

使用商品後，觸發 Tasker 等自動化工具切換桌面桌布。

完成任務後，觸發 Tasker 等自動化工具開啟某個 App。

**換種說法，就是 1.90.2 版本之前，只能由「Tasker的事件」觸發「人升的操作」。**

**而在 1.90.2 版本，可以實現「人升的事件」觸發「Tasker的操作」。**

Tasker 擁有著極高的許可權，可以實現操作更換桌布、解除安裝應用、提升音量、選擇開啟指定 app 等等操作。甚至可以自己無程式設計基礎編寫 UI 互動邏輯。

---

## 使用建議

**如果你不熟悉網路或計算機基礎知識，**你可以直接在櫥窗搜尋、進貨相關的商品；也可以嘗試根據示例或者其他人的商品，編輯引數。

**如果你熟悉相關基礎知識，**可以嘗試閱讀下述的介面文件，自己編輯出所需的效果。並且搭配自動化軟體（如 Tasker）使用，即便不會編輯 Tasker 的配置，只要你能成功安裝 Tasker，也能在櫥窗或者其他社羣匯入其他人分享的自動化配置。

**如果你有程式設計基礎，**可以嘗試開發網頁、安卓應用與人升聯動。這個網頁就是個超簡單的例子。或者編寫自動化工具的配置，分享給大家！

<br/>
如果你在使用途中遇到了任何關於 API 自身的問題，歡迎隨時反饋~

但如果你是使用外部工具如 Tasker、獲取外部應用的 API，或者學習程式設計遇到了困難，**我們僅提供有限支援**。因為這並非我們職責，我們需要將有限的時間投入到《人升》的維護開發中。如需長時間支援，請走付費諮詢流程~感謝理解。

---

## 呼叫外部 APP

如果你想要在「人升」中呼叫外部應用，只需要為商品新增“連結”效果，並**輸入網頁或應用專屬連結**，再使用該商品即可完成呼叫。

### 示例

**以下是一些示例，你可以把這些連結新增到「人升」中任意商品的「連結」使用效果裡觸發，也可以直接在這裏點選確認效果：**

- 瀏覽器開啟百度:<https://www.baidu.com>
- 微信：[weixin://](weixin://)
- <del>微信掃一掃（可能失效了）：[weixin://scanqrcode](weixin://scanqrcode)</del>
- 支付寶掃一掃：[alipayqr://platformapi/startapp?saId=10000007](alipayqr://platformapi/startapp?saId=10000007)
- 支付寶螞蟻森林：[alipays://platformapi/startapp?appId=60000002](alipays://platformapi/startapp?appId=60000002)
- 支付寶高德地圖：[alipays://platformapi/startapp?appId=2018070960585195](alipays://platformapi/startapp?appId=2018070960585195)
- 支付寶記賬：[alipay://platformapi/startapp?appId=20000168](alipay://platformapi/startapp?appId=20000168)
- QQ：[mqq://](mqq://)
- 網易雲：[orpheuswidget://](orpheuswidget://)
- 網易雲聽歌識曲：[orpheuswidget://recognize](orpheuswidget://recognize)
- 錢跡的自動化記賬介面：[自動化記賬介面 · 錢跡使用者指南 (qianjiapp.com)](http://docs.qianjiapp.com/plugin/auto_tasker.html)
- ...

理論上，只要外部 APP 開放了對應的連結，你就可以透過使用商品的方式進行跳轉。

**這些連結與「人升」無關，「人升」只提供跳轉功能。**

**因此我們不會也沒人力維護連結列表。**

**但由於「世界」-「櫥窗」已支援上傳連結類商品，你可以搜尋櫥窗是否有你想要的商品。**

<br/>

### 如何獲取上述 URL 連結

> 獲取其他應用的 URL 連結並不屬於**人升**的功能、會員的權益或者開發者的職責，此處僅為簡單介紹。

**常規方式**

- 使用網路搜尋`URL Schemes`的方式搜尋你需要的應用連結。
- 在「人升」`世界`-`櫥窗`搜尋應用，檢視是否有人已經分享過連結。
- 查詢對應的應用使用文件，查閱或諮詢開發者有沒有提供。
- 諮詢對應的開發者。

<br/>

**非常規方式**

> 透過這種方式獲取的 URL 不一定能夠正常或穩定使用。

- 檢視對應的 H5 網頁跳轉應用的網頁原始碼。
- 使用技術手段檢視 AndroidManifest 檔案。

<br/>

**透過第三方高許可權 APP 做跳板**

比如 Anywhere（方法由使用者 @喵喵喵 貢獻），可以在**酷安**下載。

\>>需要的app：***Anywhere-***，*當前Activity*

\>>>方法：使用 Anywhere- 的 活動列表——選擇需要開啟的活動——點選即可自動製作卡片——然後長按卡片——自動生成了卡片的URL——長按複製入人升商品使用中即可(不需要鎖定Anywhere-在後臺)

\>>>> *Anywhere-*：一般用app(Launcher)就可以直接開啟選中的app，還可以直接制卡快捷搜尋看看 **捷徑社羣** 裡有沒有app的直接URL，有的話就直接把appURL直接輸入人升連結中就行。(一個一個活動試也是有用的)

\>>>>> *當前Activity*：使用 *當前Activity* 可以檢視當前活動的名稱，以便在Anywhere- 中選擇活動。

---

## 呼叫人升

如果你：

- 需要在「人升」中呼叫「人升」的介面，也是隻需要為商品新增“連結”效果，並**輸入網頁或應用專屬連結**，再使用該商品即可完成呼叫。
- 透過網頁呼叫，則只需要超鏈接跳轉我們的介面連結即可。
- 透過自己開發的 APP 呼叫，只需要使用 Intent 跳轉對應的介面連結即可。
- 透過自動化工具（如 Tasker）呼叫，在合適的地方填入對應的介面連結即可。

### 連結🔗

**一些例子：**

當你點選下面這個連結，「人升」會彈出提示“你學會了呼叫！”。

[lifeup://api/toast?text=你學會了呼叫！&type=1&isLong=true](lifeup://api/toast?text=你學會了呼叫！&type=1&isLong=true)

當你點選下面這個連結，「人升」中會獲得一個金幣，並且獲得原因為“學習API呼叫”。

[lifeup://api/reward?type=coin&content=學習API呼叫&number=1](lifeup://api/reward?type=coin&content=學習API呼叫&number=1)

當你把連結複製到商品的“連結”效果中，使用商品也能夠觸發類似的效果。

### 外部網頁🌐（Wordle）

**一個外部應用聯動的例子：**

[Wordle Clone (lifeupapp.fun)](https://wiki.lifeupapp.fun/zh-cn/example/wordle/index.html)

Wordle 是猜單詞的小遊戲：猜長度為 5 的單詞。橙黃色代表答案的單詞中包含該字母。綠色代表包含且位置正確。

**該版本的 Wordle 支援與「人升」聯動：**

1. 當你猜中了單詞，能夠獲得 10 點金幣。並且有對應的獲得原因。
2. 當你最終也沒猜中單詞，會有安慰獎 1 點金幣。

![](_media/api/wordle.png ':size=30%')

<br/>

### 自動化工具-Tasker

**與 Tasker 聯動的例子：**

?> Tasker 是一款付費的自動化工具，需要從 Google Play 或官網付費獲取正版。如果你沒有對應的渠道，也可以試試下方的 MacroDroid。

> Tasker 呼叫的方式是，選擇`操作類別`-`程式`-`快捷方式`。在快捷方式一欄輸入 lifeup:// 開頭的連結即可。

每天 5 點後第一次解鎖螢幕，能觸發完成一個名稱包含“起床”的任務。

**注意：你需要先自己建立這個名字包含“起床”的每日任務。**

如果你已經安裝了 Tasker，[點選這裏可以匯入已經配置好的任務。](taskerproject://H4sIAAAAAAAAAKVWTW/TQBA9p78iskRPxV7biZNQxyiFHCpFCLVVLxzQKt6kWxzHsrdBvRWEVFS1KkgIIW6IigKqWi6IEvFv2qThxF9g1rv5atyKlEs8nje7fjtv3ir2Co6ekPA+ZjgdhUVFSbstWlR0Jc1aRcVSkaojxZlJ2Q/DZo16JC4KIDYNJd0iRcXgaMquupgRR7cslLFMlMnqRt7WRJLDZBQ2MlnTMG2NDOCah+uRAytEwFPUdUzD1uDB3xrURY4OBXHAM36DON2T/c7Bl4ujo/PTre7Rh97hx99vnv35tds7/NTZf9053u2+fHW2tdv7/qPT3jnb2rM1voqvLreIz+KzVJs+Gj0JHKXpAlWEEByAh7xeixfE4TID1v2letJSKztcmbLvNX2XMtr0KzQSn6Q1UT6Cif0kEVPCKdtbi5xbPnnq4k1b4y8y3wwcHZoDD5kIAbO1sF9ha4OdBQltjIU4UnwQLq0mtU2U2ZxG5qoXOCzcIJDzgknhdTNv5tE/CG9eEr6QKHz24vnP3vHB+Wm7++6k+/bbxfsXMAgADHVeoQ0ylFn0orbmgEDwK94aDjCC3/iNxRiTGIsx1hD94nsltGudVFm/Xevoym4ZOSOHCmPd8jFseN5ud/a2e9tfOzufxcQCeyzpB9SNwAZzvCFxzJOMB3p+jneFiWTMiRPhMXd0TIhBoOfHqQCJjJWxcnrBmsKfIAY3n9QkCCn3B1CCgCdK1cEM4yqTPciNeiKbKYx6YpmFojqsD2d+MOiAirJF6VEo40bDXlFBijaBGddg5jhma4JrAm09gbaZQ6O0I+LUsBfBeEcys7Dhu9It8Vmk/VahKk7Ctwdm9glTXerXPRpV11Tsu2GTuiqL7191qVwpr5YerDxeLS0tlhYq5WVn1mPz0ApYUQpDvCmuZ222zuZhQqbc62YUbrPNgDiPKuu4hVUP+3VV8JmegNhJ3k28O/JaEv2bGAp9MBQerZGN4I6m4YCCEo3AI4zc5QYpimt9MC4j0oJXgcikFwpJXkAoa6IrvYAsM1/IXfZC4f+8kLuBFxK7oyebZQpDjGGZa7CsxMwEzJKYPmGyvhLiKf5nODN/AQAzsyt1CAAA)

![](_media/api/tasker_01.png ':size=30%')

![](_media/api/tasker_02.png ':size=30%')

<br/>

### 自動化工具-MacroDroid

**MacroDroid 的呼叫方式：**

> MacroDroid 也是一款自動化工具，它可以免費下載，UI也更加易用。

1. 增加宏，然後設定你所需要的條件（或者稍後設定）
2. 新增`動作`
3. 選擇`應用程式`
4. 選擇`開啟網站`
5. 在`輸入網址`一欄輸入 `lifeup://` 開頭的 URL 地址
6. 【取消勾選】下面的所有可選項，比如不要勾選`URL引數編碼`...
7. 儲存即可，可以點選該動作，然後選擇`測試`動作進行驗證

<br/>

> 你可以透過新建`觸發器 - 裝置事件 - 收到 Intent`，向「動作框」中填入下方`廣播事件通知`對應的名稱，來呼叫人升中功能多樣的傳入廣播觸發功能。(intent Extra 中，Extra 名稱對應`返回值引數`)
> 對於引數取值為「JSON文字」的複合型資料型別，你可以透過新建`動作 - 網路互動 - HTTP 請求`，參考開放介面中「雲人升」文件中的配置資訊進行配置

**透過該功能，無論你是否會開發，你都可以無限擴充套件人升的可能性！**

具體呼叫規則請看下文。

---

## 基礎知識

### 基礎知識 - 示例

人升的 API 是以 URL Scheme 的方式提供的。

URL（Uniform Resource Locator，統一資源定位符）是用於定位網際網路上資源的地址。它的結構通常包括以下部分：

```
scheme://host/path?query
```

- scheme: 指定協議，例如 http、https 或應用自定義的 Scheme（如 lifeup://）。
- host: 資源所在的伺服器地址（在自定義 URL Scheme 中可以省略）。
- path: 資源在伺服器上的路徑。
- query: 查詢引數，通常用於傳遞資料。

<br/>

URL 並不算是程式語言，它只是一個描述資源的地址。跟網址其實是類似的，它也能實現跳轉到 app 內的某一個頁面。

在人升的 API 中，一個 URL 基本可以代表一個應用內的操作，比如以下這個示例就是讓「人升」彈出一個提示：

| 型別     | 說明                                                         |
| -------- | ------------------------------------------------------------ |
| 示例     | [lifeup://api/toast?text=你學會了呼叫！&type=1&isLong=true](lifeup://api/toast?text=你學會了呼叫！&type=1&isLong=true) |
| 介面格式 | 固定字首/方法名?引數1=數值1&引數2=數值2                      |
| 固定字首 | lifeup://api/                                                |
| 方法名   | toast                                                        |
| 引數     | ?text=你學會了呼叫！&type=1&isLong=true                      |

<br/>

### 基礎知識 - URL 轉義（編碼）

URL 中的某些字元，如空格或特殊符號，不能直接在 URL 中使用。又或者是一些符號有特殊含義：比如`&`一般作為引數的拼接，`:`、`/`是URL的基本組成成分，它們作為一個引數的值時，就需要進行轉義（編碼）操作，以便程式將它們認為是一個值。

爲了確保 URL 可以正確傳輸和解析，需要對這些字元進行編碼。URL 編碼將這些字元轉換為百分號 % 開頭的編碼值。

| 特殊字元 | 代表含義                     | 替換內容 |
| :------- | :--------------------------- | :------- |
| +        | URL 中+號表示空格            | +        |
| 空格     | URL中的空格可以用+號或者編碼 | %20      |
| /        | 分隔目錄和子目錄             | %2F      |
| ?        | 分隔實際的URL和引數          | %3F      |
| %        | 指定特殊字元                 | %        |
| #        | 表示書籤                     | %23      |
| &        | URL 中指定的引數間的分隔符   | %26      |
| =        | URL 中指定引數的值           | %3D      |

比如上述例子中的文字內容，如果要最終提示的文字是：`?text=你學會了呼叫！`

則需要替換文字中的特殊符號`?`和`=`為，最終效果為：

[lifeup://api/toast?text=%3Ftext%3D你學會了呼叫！&type=1&isLong=true](lifeup://api/toast?text=%3Ftext%3D你學會了呼叫！&type=1&isLong=true)

<br/>

!> 手動處理編碼問題十分容易出錯，僅適用於簡單場景。複雜場景請考慮使用對應的開發工具或者庫，它們將自動為你處理編碼。🧑‍💻

大多數現代開發工具和庫都會自動處理 URL 編碼和解碼，因此開發者只需確保傳遞的資料格式正確。

<br/>

**這是一個用 JS 實現的簡單編碼工具：**

這個工具會將中文、空格、各種符號編碼。

<iframe src="guide/html/url_encoded.html" frameborder="0" scrolling="no" width="90%"> </iframe>

2024/10/04更新：

由於編碼方面太容易出現問題， 市面上也很少面向普通使用者的URL Builder（構造工具），我們嘗試使用 AI 協助開發了一款 URL 構造器。

在其中，你只需要按照 API 定義填入 API 名稱、引數名稱（鍵）和引數數值即可。

[點選這裏跳轉到工具](https://wiki.lifeupapp.fun/zh-cn/guide/html/url-builder-parser.html)

<br/>

### 基礎知識 - URL 巢狀

有些 API 支援將 完整的 URL 作為查詢引數傳遞，這被稱為巢狀 URL。巢狀 URL 必須經過額外的**兩次**URL 編碼，以確保它們在整個 URL 中正確解析。具體來說，巢狀的 URL 中的特殊字元不僅需要進行常規編碼，還需要對包含的 URL 本身進行額外的編碼。

在這個例子中，我們希望透過 lifeup://api/random 介面，隨機呼叫顯示“石頭”、“剪刀”或“布”的 toast 介面。爲了實現這一目標，

1. **原始URL**

其實這是由一層巢狀實現的 API。其中作為引數的三個原始 API 為三個 `toast` API 呼叫，它們分別用於顯示“石頭”、“剪刀”和“布”：

- lifeup://api/toast?text=石頭
- lifeup://api/toast?text=剪刀
- lifeup://api/toast?text=布

2. **第一次 URL 編碼**

因為我們將這些 API 呼叫作為引數傳遞給 lifeup://api/random，所以需要對巢狀的 URL 進行第一次編碼。主要是對特殊字元（如 :、/、? 和 =）進行編碼。

- lifeup://api/toast?text=石頭 -> lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭
- lifeup://api/toast?text=剪刀 -> lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀
- lifeup://api/toast?text=布 -> lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布

3. **組合巢狀 URL**

接下來，將這三個編碼後的 URL 作為 lifeup://api/random 的查詢引數傳遞

```
lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布
```

<br/>

### 基礎知識 - 複雜場景下 URL 應如何編寫？

我們設計這套 API 的初衷是爲了讓社羣開發者能夠利用《人升》作為基礎平臺，進行二次開發和擴充套件更多的功能。例如，開發者可以獲取《人升》的資料，來設計個性化的小部件、人物形象等擴充套件內容。

隨著開發的推進，我們發現《人升》的商品和效果可以很好地與 API 融合。爲了降低使用門檻，讓更多使用者輕鬆體驗 API 的功能並參與開發的樂趣，我們增加了一些簡化的 API 機制。這些機制讓使用者即便對 URL 概念瞭解不深，也能輕鬆實現一些簡單的 API 呼叫：

- 商品呼叫 API（無需外部呼叫）
- 應用內顯示資料 ID（無需透過介面獲取 ID）
- 模糊搜尋商品名稱（ID 可選）
- 輸入、隨機佔位符，彈窗 API（無需外部開發或自動化工具即可實現簡單互動）

這些機制的目的是幫助使用者「快速體驗 API」，它們適用於簡單的場景，而不適合複雜的條件控制或邏輯操作。如果我們在《人升》中加入過多的基礎控制邏輯，它就會逐漸變成一個“自動化工具”或“程式設計軟體”，這並非我們 API 的設計初衷。

API 的核心價值在於開放介面，主要面向外部開發，而非僅限於內部使用。它的主要應用場景包括：

- 無需程式設計門檻的快速體驗：使用者可以輕鬆呼叫商品的使用效果
- 無需程式設計門檻的自動化應用：透過 Tasker、Macrodroid 等自動化工具整合
- Android 開發：提供 SDK 支援
- 跨裝置開發（桌面端）：支援雲人昇平臺

<br/>

雖然這些簡化機制讓更多使用者體驗到了 API 的便利，但也帶來了某些誤解。爲了避免錯誤的理解和資訊傳播，我們在這裏做一些澄清：

> 1. URL 機制設計不合理，一會需要編碼，一會又不需要編碼。

URL 和編碼標準是由網際網路標準規定的，並非《人升》的獨特設計。具體細節請參考：[https://en.wikipedia.org/wiki/Percent-encoding](https://en.wikipedia.org/wiki/Percent-encoding)

編碼的需求非常明確：在 URL 中，每一個查詢引數的“值”都需要進行編碼。這是標準化的要求，不是偶然現象。

> 2. URL 引數順序影響執行邏輯。

絕大多數情況下，URL 引數的順序是無關緊要的，不會影響 API 的執行邏輯。解析是基於引數名稱，而不是順序。

目前只有隨機（`random`） API 的比重引數與順序有關。

> 3. URL 不能巢狀超過兩層。

實際上，URL 可以根據需要進行多層巢狀，巢狀層級沒有限制。錯誤的巢狀通常是因為沒有正確理解 URL 規範。

> 4. URL 中的中文千萬不要編碼，否則會出錯。

根據規範，URL 中的中文字符是需要編碼的。然而，由於 Android 的 API 容錯機制，即使未編碼的中文也能正確解析，但爲了相容性和標準化，建議始終進行編碼。

---

**建議：** 對於複雜的 URL 場景，請使用程式或工具來協助生成正確的 URL，以避免不必要的錯誤。如果希望更好地利用 API，建議多瞭解一些 URL 規範，這樣能夠更準確地編寫和除錯 API。

<br/>

### 基礎知識 - 人升資料 ID

「人升」中的資料儲存基本都會有一個唯一 id。

下述的部分介面支援修改**指定**的商品、完成**指定**的任務。

爲了讓「人升」能找到對應的資料，你需要為其提供 id。

**你可以啟用「設定」-「實驗」-「開發者模式」，即可在應用內的各個詳情頁面檢視到資料的原始id。**

比如力量（1），它的屬性id就是1。

#### 事項 id

可以在事項詳情頁面檢視。

id：如果是重複任務，每次重複，id都會更新。

gid: 事項組id，針對同一個重複任務，其 gid 都不會發生變化。

#### 清單 id

開啟「開發者模式」後，在「選擇清單」彈窗檢視。

#### 屬性 id

開啟「開發者模式」後，在「自定義屬性」頁面檢視。

#### 商品 id

「開發者模式」，然後點選商品檢視詳情檢視。

#### 成就條件 id

為成就自定義解鎖條件「需要外部API呼叫以解鎖」後，可以在詳情頁面看到條件id

<br/>

### 基礎知識 - 名稱匹配規則

當介面支援透過名稱查詢任務、商品或子任務時，會先嚐試忽略大小寫的完整名稱匹配；如果沒有完整匹配，纔會回退到包含關係的模糊匹配。

例如同時存在「金幣」和「金幣箱」時，傳入 `name=金幣` 會優先匹配「金幣」，而不是較早出現在搜索結果中的「金幣箱」。

如果同名或近似名稱可能造成歧義，仍建議優先傳入對應的 id。

<br/>

### 基礎知識 - 返回值

有一部分介面可能會有返回值。

**如果你是在開發 Android 應用，**可以用`onActivityResult`方法接收返回值。

**如果你是用 Tasker 等自動化應用：**

一般這類應用沒法接收 Activity 型別的返回值。所以你需要增加一個 broadcast 引數，然後使用`收到的意圖`事件來接收返回值。

詳情可以檢視下文的 broadcast 廣播引數。

<br/>

### 基礎知識 - 未列出的參數

URL Scheme 只處理各介面參數表裡列出的 query 參數。未列入的參數會被忽略，請求仍可能成功。請以各介面參數表為準。

### 基礎知識 - 排序依據（order）

部分 API 介面提供了排序依據（`order`）的設定欄位：

`order` 欄位用於確定專案在列表中的相對排序。

**注意：`order` 的數值本身並無獨立意義，只有在與其他專案進行對比時才發揮作用**。

因此，更新 `order` 欄位時，建議您 **同時對多個專案的 `order` 值進行交換或對整個列表的 `order` 值進行重新排序**，以確保排序結果的可預測性。

**請勿僅更新單個專案的 `order` 值**，因為這將導致排序結果不可預期。

此外，App 的內部排序邏輯可能會根據不同版本隨時進行調整，單次更新 `order` 值無法保證在未來版本中的一致性或預期效果。

### 基礎知識 - JSON 數據結構

?> 需要 v1.98.0+

本節介紹 API 中常用的 JSON 數據結構。

#### 1. 物品獎勵結構

用於指定物品獎勵的 JSON 陣列，每個物品包含 ID 和數量。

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

#### 2. 成就解鎖條件結構

條件類型 `7` 表示目前金幣數達到 `target`。這項條件不需要關聯對象，其他類型的 `related_id` 請見條件表。

```json
[
    {
        "type": 7,
        "related_id": null,
        "target": 1000000
    }
]
```

#### 3. 購買限制結構

`purchase_limit` 是一個 JSON 陣列，其中每個物件代表一條限制規則。

| 欄位 | 含義 | 型別 | 是否必須 | 備註 |
| ---- | ---- | ---- | -------- | ---- |
| limitType | 限制類型 | 數字 | 是 | 見下方型別表 |
| limitNumber | 主要數值 | 數字 | 否* | 用於次數/區間類規則 |
| maxNumber | 區間上限 | 數字 | 否 | 用於屬性等級區間、擁有物品數量區間 |
| limitId | 關聯目標 ID | 數字 | 否* | 屬性 / 物品 / 任務 / 任務週期 / 成就類規則需要 |
| extendInfo | 擴充套件資訊 | 字串 | 否 | 用於時間類規則；欄位值本身是一個 JSON 字串 |

**型別定義**

| limitType | 含義 | 必填欄位 / 說明 |
| --------- | ---- | --------------- |
| 0 | 每日週期數量限制 | `limitNumber`：每天最多次數 |
| 1 | 每週週期數量限制 | `limitNumber`：每週最多次數 |
| 2 | 每月週期數量限制 | `limitNumber`：每月最多次數 |
| 3 | 每年週期數量限制 | `limitNumber`：每年最多次數 |
| 10 | 屬性等級限制 | `limitId`：屬性 ID<br/>`limitNumber`：最低等級<br/>`maxNumber`：可選，最高等級 |
| 20 | 每日時間段限制 | `extendInfo`：`{"startMinuteOfDay":540,"endMinuteOfDay":1320}` |
| 21 | 每週幾限制 | `extendInfo`：`{"weekdays":[1,2,3,4,5]}`<br/>週一 = 1，週日 = 7 |
| 22 | 絕對時間段限制 | `extendInfo`：`{"startMillis":1710000000000,"endMillis":1710086400000}` |
| 23 | 月份限制 | `extendInfo`：`{"months":[1,6,12]}` |
| 24 | 每月日期限制 | `extendInfo`：`{"daysOfMonth":[1,15,31]}` |
| 30 | 擁有某物品數量限制 | `limitId`：目標物品 ID<br/>`limitNumber`：最小擁有數量<br/>`maxNumber`：可選，最大擁有數量 |
| 31 | 完成某任務限制 | `limitId`：任務 ID |
| 32 | 解鎖某成就限制 | `limitId`：成就 ID |
| 33 | 按任務週期完成限制 | `limitId`：重複任務組 ID（`groupId`）<br/>按該任務組最新已開始週期是否完成來判定 |

**說明**

- 為相容舊寫法，可以不傳 `maxNumber` 與 `extendInfo`。
- `limitType=33` 時，`limitId` 不是任務 ID，而是重複任務的 `groupId`。
- `extendInfo` 本身是字串欄位，因此透過 URL 呼叫 API 時，內部 JSON 字串通常還需要額外轉義/編碼一次。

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

#### 4. 商品效果結構

效果類型 `2` 會增加金幣。以下範例的獎勵範圍是 100 到 200 金幣。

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

#### 效果型別說明

?> v1.102.0+ 新增了 10-16 等效果型別，並增強了金幣/經驗值效果引數（支援 min/max 隨機與正負變動等）。

| 型別程式碼 | 含義 | 引數說明 |
| ------- | ---- | ------- |
| 0 | 無特殊效果 | 無需引數 |
| 1 | 不可使用 | 無需引數 |
| 2 | 增加金幣 | min: 最小金幣數<br/>max: 最大金幣數（可選，不填則等於min）<br/>using_limit: 是否應用系統限制（可選） |
| 3 | 減少金幣 | min: 最小金幣數<br/>max: 最大金幣數（可選，不填則等於min）<br/>using_limit: 是否應用系統限制（可選） |
| 4 | 增加經驗值 | ids: 技能ID陣列<br/>value: 經驗值（舊寫法，等同 min）<br/>min: 最小經驗值（value 不存在時可用）<br/>max: 最大經驗值（可選，不填則等於min/value）<br/>using_limit: 是否使用限制（可選，預設false） |
| 5 | 減少經驗值 | ids: 技能ID陣列<br/>value: 經驗值（舊寫法，等同 min）<br/>min: 最小經驗值（value 不存在時可用）<br/>max: 最大經驗值（可選，不填則等於min/value）<br/>using_limit: 是否使用限制（可選，預設false） |
| 6 | 簡易合成 | require_number: 需求數量<br/>item_id: 物品ID |
| 7 | 開箱 | items: 物品陣列，每個物品包含：<br/>- item_id: 物品ID<br/>- amount: 數量<br/>- probability: 機率<br/>- is_fixed_reward: 是否固定獎勵 |
| 8 | 倒計時 | seconds: 倒計時秒數 |
| 9 | 網頁連結 | url: 連結地址<br/>use_web_view: 是否使用內建瀏覽器（可選，預設false） |
| 10 | 記錄感想 | 無需引數 |
| 11 | 變動金幣（可增可減） | min: 最小金幣數（可為負）<br/>max: 最大金幣數（可選，不填則等於min）<br/>using_limit: 是否應用系統限制（可選） |
| 12 | 變動經驗值（可增可減） | ids: 技能ID陣列<br/>value: 經驗值（舊寫法，等同 min）<br/>min: 最小經驗值（可為負）<br/>max: 最大經驗值（可選，不填則等於min/value）<br/>using_limit: 是否使用限制（可選，預設false） |
| 13 | 增加物品庫存 | item_id: 目標物品ID<br/>min: 最小庫存變動<br/>max: 最大庫存變動（可選，不填則等於min）<br/>using_limit: 是否應用庫存限制（可選） |
| 14 | 減少物品庫存 | item_id: 目標物品ID<br/>min: 最小庫存變動<br/>max: 最大庫存變動（可選，不填則等於min）<br/>using_limit: 是否應用庫存限制（可選） |
| 15 | 變動物品庫存（可增可減） | item_id: 目標物品ID<br/>min: 最小庫存變動（可為負）<br/>max: 最大庫存變動（可選，不填則等於min）<br/>using_limit: 是否應用庫存限制（可選） |
| 16 | 播放音效 | file_name: 本地音效檔名（優先）<br/>uri: 匯入音效的 Uri（可替代 file_name）<br/>display_name: 顯示名稱（可選） |

**效果示例：**

增加隨機金幣：

```json
{
    "type": 2,
    "info": {
        "min": 100,
        "max": 200
    }
}
```

增加經驗值：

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

隨機增減金幣：

```json
{
    "type": 11,
    "info": {
        "min": -10,
        "max": 20
    }
}
```

隨機增減目標物品庫存：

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
        "display_name": "API測試音效",
        "uri": "android.resource://net.sarasarasa.lifeup/raw/bellringing"
    }
}
```

開箱效果：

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

## 介面文件

### 彈出訊息

**方法名：**toast

**說明：**彈出各種樣式的訊息

**示例：**[[lifeup://api/toast?text=好好生活，好好吃飯！&type=1&isLong=true](lifeup://api/toast?text=好好生活，好好吃飯！&type=1&isLong=true)](lifeup://api/goto?page=lab)

**解釋：**以獎勵樣式彈出提示“好好生活，好好吃飯！”，並且顯示較長時間。

> 點選示例的連結可以測試效果

| 引數   | 含義             | 取值            | 示例           | 是否必須 | 備註                                                         |
| ------ | ---------------- | --------------- | -------------- | -------- | ------------------------------------------------------------ |
| text   | 要提示的文字訊息 | 任意文字        | 你學會了呼叫！ | 是       |                                                              |
| type   | 文字樣式型別     | 數字從0到6其一  | 1              | 否       | 0 - 普通樣式<br/>1 - 獎勵樣式<br/>2 - 番茄樣式<br/>3 - 成功樣式<br/>4 - 提示樣式<br/>5 - 警告樣式<br/>6 - 錯誤樣式 |
| isLong | 顯示時長         | true 或者 false | true           | 否       | true - 長<br/>false - 短                                     |

<br/>

### 獎勵

**方法名：**reward

**說明：**直接提供獎勵，可定製獎勵理由

**示例：**

- 獲得 1 點金幣，獲得原因為「學習API呼叫」。且原因會在金幣詳情頁面展示：

  [lifeup://api/reward?type=coin&content=學習API呼叫&number=1](lifeup://api/reward?type=coin&content=學習API呼叫&number=1)

- 獲得 300 點「學識、創造力」經驗值，獲得原因為「學習API呼叫」。且原因會在經驗值詳情頁面展示：

  [lifeup://api/reward?type=exp&content=學習API呼叫&number=300&skills=2&skills=6](lifeup://api/reward?type=exp&content=學習API呼叫&number=300&skills=2&skills=6)

- 獲得 1 個模糊匹配「金幣」商品，獲得原因為「學習API呼叫」。且原因會在倉庫歷史頁面展示：

  [lifeup://api/reward?type=item&content=學習API呼叫&number=1&item_name=金幣](lifeup://api/reward?type=item&content=學習API呼叫&number=1&item_name=金幣)

| 引數      | 含義             | 取值                                   | 示例        | 是否必須 | 備註                                                         |
| --------- | ---------------- | -------------------------------------- | ----------- | -------- | ------------------------------------------------------------ |
| type      | 獎勵型別         | 目前僅支援：<br/>coin<br/>exp<br/>item | coin        | 是       | coin - 金幣<br/>exp - 經驗值<br/>item - 商品                 |
| content   | 獎勵原因         | 任意文字                               | 學習API呼叫 | 是       | -                                                            |
| skills    | 技能（屬性）     | 大於 0 的數字陣列                      | 1           | 否       | 僅當 type 為 exp 時可用<br/>支援陣列（如&skills=1&skills=2&skills=3）<br/>獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |
| number    | 獎勵數量         | 大於 0 的數字                          | 1           | 是       | 如果是金幣，取值最大為999999<br/>如果是經驗值，取值最大為99999<br/>如果是商品，取值最大為999999（超出按上限發放）<br/>開啟「設定 → 實驗室 → 減少應用限制」後，金幣/商品上限為999999999，經驗值上限為99999999 |
| item_id   | 商品id           | 大於 0 的數字                          | 1           | 否*      | 僅當 type 為 item 時可用                                     |
| item_name | 商品名稱         | 任意文字                               | 金幣        | 否*      | 僅當 type 為 item 時可用，模糊匹配                           |
| silent    | 是否要禁用UI提示 | true 或者 false                        | false       | 否       | 預設為 false                                                 |

<br/>

### 懲罰

**方法名：**penalty

**說明：**直接提供懲罰，可定製懲罰理由

**示例：** *基本同獎勵介面

- 懲罰 1 點金幣，獲得原因為「睡了懶覺」。且原因會在金幣詳情頁面展示：

  [lifeup://api/penalty?type=coin&content=睡了懶覺&number=1](lifeup://api/penalty?type=coin&content=睡了懶覺&number=1)

- 懲罰 300 點「力量」經驗值，原因為「睡了懶覺」。且原因會在經驗值詳情頁面展示：

  [lifeup://api/penalty?type=exp&content=睡了懶覺&number=300&skills=1](lifeup://api/penalty?type=exp&content=睡了懶覺&number=300&skills=1)

- 懲罰 1 個模糊匹配「金幣」商品，原因為「睡了懶覺」。且原因會在倉庫歷史頁面展示：

  [lifeup://api/penalty?type=item&content=睡了懶覺&number=1&item_name=金幣](lifeup://api/penalty?type=item&content=睡了懶覺&number=1&item_name=金幣)

| 引數      | 含義             | 取值                                   | 示例     | 是否必須 | 備註                                                         |
| --------- | ---------------- | -------------------------------------- | -------- | -------- | ------------------------------------------------------------ |
| type      | 懲罰型別         | 目前僅支援：<br/>coin<br/>exp<br/>item | coin     | 是       | coin - 金幣<br/>exp - 經驗值<br/>item - 商品                 |
| content   | 懲罰原因         | 任意文字                               | 睡了懶覺 | 是       | -                                                            |
| skills    | 技能（屬性）     | 大於 0 的數字陣列                      | 1        | 否       | 僅當 type 為 exp 時可用<br/>支援陣列（如&skills=1&skills=2&skills=3）<br/>獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |
| number    | 獎勵數量         | 大於 0 的數字                          | 1        | 是       | 如果是金幣，取值最大為999999<br/>如果是經驗值，取值最大為99999<br/>如果是商品，取值最大為999999（超出按上限發放）<br/>開啟「設定 → 實驗室 → 減少應用限制」後，金幣/商品上限為999999999，經驗值上限為99999999 |
| item_id   | 商品id           | 大於 0 的數字                          | 1        | 否*      | 僅當 type 為 item 時可用                                     |
| item_name | 商品名稱         | 任意文字                               | 金幣     | 否*      | 僅當 type 為 item 時可用，模糊匹配                           |
| silent    | 是否要禁用UI提示 | true 或者 false                        | false    | 否       | 預設為 false                                                 |

<br/>

### 編輯金幣

**方法名：**edit_coin

**說明：**直接編輯使用者的金幣餘額。金幣數量將被設定為指定的值。變更原因可自定義，並將顯示在金幣歷史記錄中。

**示例：**

- 將金幣設定為1000，原因為"API調整"：<a href="lifeup://api/edit_coin?coin=1000&content=API調整">lifeup://api/edit_coin?coin=1000&content=API調整</a>
- 靜默將金幣設定為500：<a href="lifeup://api/edit_coin?coin=500&silent=true">lifeup://api/edit_coin?coin=500&silent=true</a>

| 引數 | 含義 | 取值 | 示例 | 是否必須 | 備註 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| coin | 目標金幣數量 | 大於等於0的數字 | 1000 | 是 | 操作後的最終金幣餘額，最大值為999999 |
| content | 變更原因 | 任意文字 | API調整 | 否 | 如未提供則使用系統預設原因 |
| reason | 變更原因（別名） | 任意文字 | API調整 | 否 | content引數的別名 |
| silent | 禁用UI通知 | true或false | false | 否 | 預設為false，設定為true時不顯示提示訊息 |

<br/>

### 任務

#### 新增任務

?> 部分引數需要 v1.98.0+

**方法名：**add_task

**說明：**直接新增一個任務

透過 API 建立負面任務（`task_type=2`）時，`coin_penalty_factor` 和 `exp_penalty_factor` 均固定為 `1`，即使請求或模板指定了 `0` 或其他值也不例外。

**示例：**
[lifeup://api/add_task?todo=這是自動新增的任務&notes=備註&coin=10&coin_var=1&exp=2048&skills=1&skills=2&skills=3&category=0&item_name=金幣](lifeup://api/add_task?todo=這是自動新增的任務&notes=備註&coin=10&coin_var=1&exp=2048&skills=1&skills=2&skills=3&category=0&item_name=金幣)

`lifeup://api/add_task?todo=Yoga&frequency=1&deadline=1924992000000&reminder_before_deadline_ms=600000&repeat_end_mode=0&repeat_target_times=3&repeat_end_behavior=1`

`task.auto_rewards` — 可將其中一個或兩個參數設為 `true`。依本次儲存的 `importance` 和 `difficulty` 計算獎勵，經驗值也取決於選取的可用屬性（`skills`）數量，重複的屬性只計一次。只儲存計算結果，不儲存開關。省略或傳入 `false` 時沿用原有數值規則。

例如，屬性 2 可用時，以下請求會儲存 70 金幣和 390 經驗值。

`lifeup://api/add_task?todo=Study&importance=4&difficulty=2&skills=2&auto_coin=true&auto_exp=true`

`/info` → `capabilities` — 請先確認支援對應功能。舊版可能忽略新參數，仍執行其他變更。

- 指定時間 `remind_time`、兩種相對提醒與清除提醒只能擇一。相對提醒需要對應時間，0 代表準時提醒。
- 指定模式會決定採用哪個正值。未指定時，新增優先採用傳入的日期，編輯優先採用正整數次數。只傳 0 不會清除規則。 預設終止重複並包含結束時間。

| 引數             | 含義           | 取值                | 示例       | 是否必須 | 備註                           |
| --------------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| todo            | 任務內容       | 任意文字           | 寫日記     | 是       |                               |
| notes           | 備註           | 任意文字           | 備註       | 否       | 預設為空                       |
| coin            | 金幣獎勵       | 大於等於0的數字    | 10        | 否       | 預設為 0，受系統限制約束        |
| coin_var        | 金幣獎勵浮動值  | 大於等於 0 的數字  | 1         | 否       | 預設為 0；如大於 0，則在 [coin, coin+coin_var] 範圍內隨機 |
| auto_coin | 本次自動計算金幣 | `true`, `false` | true | 否 | 覆寫 `coin`，並將 `coin_var` 設為 0。 |
| auto_exp | 本次自動計算經驗值 | `true`, `false` | true | 否 | 覆寫 `exp`。沒有可用屬性時為 0。 |
| exp             | 經驗值獎勵     | 大於等於0的數字    | 100       | 否       | 預設為 0，受系統限制約束        |
| skills          | 技能ID         | 大於 0 的數字陣列   | 1         | 否       | 支援陣列（如 &skills=1&skills=2）|
| category        | 清單ID         | 大於等於 0 的數字   | 0         | 否       | 預設為 0（預設清單）；不能選擇智慧清單 |
| frequency       | 重複頻次       | 整數               | 0         | 否       | 預設為 0（單次）<br/>0 - 單次<br/>1 - 每日<br/>N (N>1) - 每 N 日<br/>-1 - 無限<br/>-3 - 艾賓浩斯（需v1.99.1）<br/>-4 - 每月<br/>-5 - 每年 |
| weekdays        | 每週幾         | `1,3,5` 或 `none` | 1,3,5     | 否       | v1.106.0+；1=週一 … 7=週日，列出**要重複**的星期。出現時 frequency 須省略或為 1。add 不接受 `none`；edit 傳 `none` 清回每日。七天都給時按每日處理 |
| importance      | 重要程度       | [1, 4]            | 1         | 否       | 預設為 1                       |
| difficulty      | 困難程度       | [1, 4]            | 1         | 否       | 預設為 1                       |
| deadline        | 截止時間       | 時間戳（毫秒）     | 1640995200000 | 否    |                               |
| no_deadline     | 無期限         | true/false         | true      | 否       | v1.104.0+；僅對重複任務有效，傳入 `&no_deadline=true` 時會清除具體截止時間 |
| color           | 標籤顏色       | 顏色字串         | #66CCFF    | 否       | #需要轉義為%23                 |
| background_url  | 背景圖片URL    | 網路地址URL        | http://example.com/bg.jpg | 否 | 必須是可訪問的網路圖片地址    |
| background_alpha| 背景透明度     | [0, 1] 之間的浮點數 | 0.5        | 否      | 預設為 1.0                    |
| enable_outline  | 啟用文字輪廓   | true 或者 false    | false      | 否       | 僅當設定 background_url 時有效，為文字新增輪廓以提高可讀性 |
| use_light_remark_text_color | 使用淺色備註文字 | true 或者 false | false | 否 | 僅當設定 background_url 時有效，使用淺色顯示備註文字 |
| start_time      | 開始時間       | 時間戳（毫秒）     | 1640995200000 | 否     | 任務開始時間                  |
| auto_use_item   | 自動使用獎勵物品| true 或者 false   | false      | 否       | 完成任務時自動使用獎勵物品      |
| remind_time     | 提醒時間       | 時間戳（毫秒）     | 1640995200000 | 否    | 任務提醒時間                  |
| reminder_before_start_ms | 開始前提醒 | ≥ 0 ms | 0 | 否 | `task.relative_reminder` |
| reminder_before_deadline_ms | 截止前提醒 | ≥ 0 ms | 600000 | 否 | `task.relative_reminder` |
| pin             | 置頂           | true 或者 false    | false     | 否       | 將任務置頂顯示                 |
| words           | 完成激勵語     | 任意文字           | 太棒了！   | 否       | 任務完成時顯示的激勵文字       |
| frozen          | 是否凍結       | true 或者 false    | false     | 否       | 預設為 false                   |
| freeze_until    | 凍結截止時間   | 時間戳（毫秒）     | 1640995200000 | 否    | 僅當 frozen 為 true 時生效     |
| coin_penalty_factor | 金幣懲罰係數| [0, 100) 之間的浮點數 | 0.5    | 否       |                               |
| exp_penalty_factor | 經驗懲罰係數 | [0, 100) 之間的浮點數 | 0.5    | 否       |                               |
| write_feelings  | 是否啟用感想   | true 或者 false    | false     | 否       | 預設為 false                   |
| item_id         | 物品ID         | 大於 0 的數字      | 1         | 否*      | 與 item_name 必須提供其中一個   |
| item_name       | 物品名稱       | 任意文字           | 寶箱      | 否*      | 與 item_id 必須提供其中一個     |
| item_amount     | 物品數量       | [1, 99]           | 1         | 否       | 預設為 1                       |
| items           | 物品獎勵       | JSON文字           | 參見[物品獎勵結構](#1-物品獎勵結構) | 否 | 可一次性設定多個物品獎勵 |
| task_type       | 任務型別       | [0, 4]            | 0         | 否       | 需v1.99.1, 0 - 普通任務<br/>1 - 計數任務<br/>2 - 負面任務<br/>3 - API任務<br/>4 - 計時任務（v1.102.0+） |
| target_times    | 目標次數       | 大於0的整數        | 1         | 否       | 僅當 task_type 為1(計數任務)時有效 |
| is_affect_shop_reward | 是否影響商店獎勵 | true/false      | false    | 否       | 當 task_type 為1(計數任務)時有效，是否影響商品的獎勵計算         |
| enable_proportional_settlement | 啟用按比例結算 | true/false | false | 否 | v1.104.0+；僅當 task_type 為1(計數任務)時有效。開啟後，計數進度結算會按完成比例發放獎勵，最終完成不會重複發放已結算獎勵 |
| expected_focus_minutes | 預期專注分鐘數 | 大於 0 的整數 | 25 | 否 | 僅當 task_type 為4(計時任務)時有效；預設 25（v1.102.0+） |
| repeat_end_mode | 重複結束模式 | 0 或 1 | 0 | 否 | 僅對重複任務有效（frequency 非 0 / -1）<br/>0 - 按次數結束<br/>1 - 按日期結束（v1.102.0+） |
| repeat_target_times | 重複結束次數 | 大於 0 的整數 | 3 | 否 | repeat_end_mode=0 時使用（或透過該欄位自動推斷）；注意不要與 target_times（計數任務目標次數）混淆（v1.102.0+） |
| repeat_end_date | 重複結束日期 | 時間戳（毫秒） | 1640995200000 | 否 | repeat_end_mode=1 時使用（或透過該欄位自動推斷）（v1.102.0+） |
| repeat_end_behavior | 重複結束後的行為 | 0 或 1 | 0 | 否 | 0 - 終止任務<br/>1 - 凍結任務（v1.102.0+） |
| repeat_end_inclusive | 包含結束時間 | `true` / `false` | true | 否 | `repeat_end_mode=1`<br/>`task.repeat_end_mode` |

**返回資料：**

| 欄位名   | 型別   | 說明       | 示例 | 備註             |
| -------- | ------ | ---------- | ---- | ---------------- |
| task_id  | 數字   | 任務ID     | 1000 |                  |
| task_gid | 數字   | 任務組ID   | 1000 |                  |

<br/>

#### 完成任務

**方法名：**complete

**說明：**觸發任務完成，只會搜索到未完成的任務

**示例：**

- 完成id為1的任務：[lifeup://api/complete?id=1](lifeup://api/complete?id=1)
- 完成「任務組id」為1的任務：[lifeup://api/complete?gid=1](lifeup://api/complete?gid=1)
- 根據名字搜尋任務並完成：[lifeup://api/complete?name=開始使用&ui=true](lifeup://api/complete?name=開始使用&ui=true)

**解釋：**

每個任務都有一個 id。

對於重複任務而言，每次重複id都會重新整理，但「任務組id」會保持不變。

id 的獲取方法為「實驗」頁面開啟「開發者模式」，然後在「任務詳情」頁面即可檢視。

| 引數                      | 含義                     | 取值                                     | 示例     | 是否必須 | 備註                                                         |
| ------------------------- | ------------------------ | ---------------------------------------- | -------- | -------- | ------------------------------------------------------------ |
| id                        | 任務id                   | 大於 0 的數字                            | 1        | 否*      | 任務id；如果是重複任務，每次重複，id都會更新。               |
| gid                       | 任務組id                 | 大於 0 的數字                            | 1        | 否*      | 任務組id；                                                   |
| name                      | 名稱                     | 任意文字                                 | 睡覺     | 否*      | 模糊搜尋，只會完成搜索到的其中一個任務                       |
| ui                        | 是否展示彈窗UI           | true 或 false                            | true     | 否       | 預設為 false，只在後臺顯示一條訊息                           |
| count                     | 計數值                   | 數字                                     | 1        | 否       | 僅適用於計數任務，請搭配`count_set_type`引數使用             |
| count_set_type            | 如何設定計數值           | 以下數值其一：<br/>absolute<br/>relative | absolute | 否       | 預設值為relative<br/>absolute - 絕對取值，即直接將目標設定為 value<br/>relative - 相對取值，在原數值的基礎上增加或減少 |
| count_force_sum_up        | 是否強制結算計數任務獎勵 | true 或 false                            | true     | 否       |                                                              |
| reward_factor             | 獎勵係數                 | 大於0的浮點數                            | 1.1      | 否       | 不適用於計數任務<br/>獎勵係數會影響獎勵的經驗值、金幣數值（暫不影響商品數量） |

`/info` → `capabilities` → `complete.freeze`. 一般本機重複任務達到結束條件時，`repeat_end_behavior=1` 會建立並凍結下一期，0 則停止重複。

`lifeup://api/complete?gid=1&ui=false`

`ui=false` 同步完成任務時（含計數任務實際結算完成），會回傳 `id` 和 `operation=complete`。僅更新進度時沒有這份回傳資料。若產生下一期，還會回傳其 `next_task_id` 和凍結狀態 `next_frozen`。

懲罰任務會被放棄，回傳 `id`、`operation=give_up` 和 `desc`。

**注意：**

1. 爲了能夠匹配到任務，id、gid、name 必須提供其一。
2. 計時任務不支援透過該介面手動完成（v1.102.0+）。

<br/>

#### 放棄任務

**方法名：**give_up

**說明：**觸發任務放棄

**示例：**

- 根據名字搜尋任務並放棄：[lifeup://api/give_up?name=早起](lifeup://api/give_up?name=早起)

**解釋：**

| 引數 | 含義     | 取值          | 示例 | 是否必須 | 備註                                           |
| ---- | -------- | ------------- | ---- | -------- | ---------------------------------------------- |
| id   | 任務id   | 大於 0 的數字 | 1    | 否*      | 任務id；如果是重複任務，每次重複，id都會更新。 |
| gid  | 任務組id | 大於 0 的數字 | 1    | 否*      | 任務組id；                                     |
| name | 名稱     | 任意文字      | 早起 | 否*      | 模糊搜尋，僅會對搜索到的其中一個任務執行放棄操作 |

**注意：**

1. 爲了能夠匹配到任務，id、gid、name 必須提供其一。
2. 已經完成的任務不可放棄。

<br/>

#### 凍結任務

**方法名：**freeze

**說明：**觸發任務凍結，只適用於重複任務

**示例：**

- 根據名字搜尋任務並凍結：[lifeup://api/freeze?name=早起](lifeup://api/freeze?name=早起)

**解釋：**

| 引數 | 含義        | 取值          | 示例          | 是否必須 | 備註                                           |
| ---- | ----------- | ------------- | ------------- | -------- | ---------------------------------------------- |
| id   | 任務id      | 大於 0 的數字 | 1             | 否*      | 任務id；如果是重複任務，每次重複，id都會更新。 |
| gid  | 任務組id    | 大於 0 的數字 | 1             | 否*      | 任務組id；                                     |
| name | 名稱        | 任意文字      | 早起          | 否*      | 模糊搜尋，僅會對搜索到的其中一個任務執行凍結操作 |
| time | 凍結直至... | 時間戳        | 1661688800682 | 否       | -                                              |

**注意：**

1. 爲了能夠匹配到任務，id、gid、name 必須提供其一。

<br/>

#### 解凍任務

**方法名：**unfreeze

**說明：**觸發任務解凍

**示例：**

- 根據名字搜尋任務並解凍：[lifeup://api/unfreeze?name=早起](lifeup://api/unfreeze?name=早起)

**解釋：**

| 引數 | 含義     | 取值          | 示例 | 是否必須 | 備註                                           |
| ---- | -------- | ------------- | ---- | -------- | ---------------------------------------------- |
| id   | 任務id   | 大於 0 的數字 | 1    | 否*      | 任務id；如果是重複任務，每次重複，id都會更新。 |
| gid  | 任務組id | 大於 0 的數字 | 1    | 否*      | 任務組id；                                     |
| name | 名稱     | 任意文字      | 早起 | 否*      | 模糊搜尋，僅會對搜索到的其中一個任務執行解凍操作 |

**注意：**

1. 爲了能夠匹配到任務，id、gid、name 必須提供其一。

<br/>

#### 刪除任務

**方法名：**delete_task

**說明：**觸發任務刪除

**示例：**

- 根據名字搜尋任務並刪除：[lifeup://api/delete_task?name=早起](lifeup://api/delete_task?name=早起)

**解釋：**

| 引數 | 含義     | 取值          | 示例 | 是否必須 | 備註                                           |
| ---- | -------- | ------------- | ---- | -------- | ---------------------------------------------- |
| id   | 任務id   | 大於 0 的數字 | 1    | 否*      | 任務id；如果是重複任務，每次重複，id都會更新。 |
| gid  | 任務組id | 大於 0 的數字 | 1    | 否*      | 任務組id；                                     |
| name | 名稱     | 任意文字      | 早起 | 否*      | 模糊搜尋，僅會對搜索到的其中一個任務執行刪除操作 |

**注意：**

1. 爲了能夠匹配到任務，id、gid、name 必須提供其一。

<br/>

### 編輯任務

?> 需要 v1.98.0+

**方法名：**edit_task

**說明：**編輯已有任務的內容和屬性

**示例：**
[lifeup://api/edit_task?id=1&todo=修改後的任務內容&notes=備註&coin=10&exp=20&skills=1&skills=2&category=0](lifeup://api/edit_task?id=1&todo=修改後的任務內容&notes=備註&coin=10&exp=20&skills=1&skills=2&category=0)

`lifeup://api/edit_task?id=1&auto_start=true&clear_reminder=true`

`task.auto_rewards` — 可將其中一個或兩個參數設為 `true`。依本次儲存的 `importance` 和 `difficulty` 計算獎勵，經驗值也取決於選取的可用屬性（`skills`）數量，重複的屬性只計一次。只儲存計算結果，不儲存開關。省略或傳入 `false` 時沿用原有數值規則。

以下範例只重新計算金幣。日後編輯時如需重新計算，請再次傳入對應參數。

`lifeup://api/edit_task?id=1&difficulty=3&auto_coin=true`

每月或每年重複的任務變更日期後，下個週期沿用新日期。選擇月底會繼續在月底重複。

`/info` → `capabilities` — 請先確認支援對應功能。舊版可能忽略新參數，仍執行其他變更。

- 指定時間 `remind_time`、兩種相對提醒與清除提醒只能擇一。相對提醒需要對應時間，0 代表準時提醒。
- 指定模式會決定採用哪個正值。未指定時，新增優先採用傳入的日期，編輯優先採用正整數次數。只傳 0 不會清除規則。 次數不得小於目前週期。省略結束行為或邊界時沿用原值，無原值時預設終止並包含結束時間。
- 數值欄位必須是有效數字，開關請傳入 `true` 或 `false`。例如 `repeat_target_times=abc` 會回傳 `invalid_parameter`，同一請求中的標題與獎勵也不會儲存。
- `task.edit_fields` — 省略的欄位會保留原值。`skills=` 和 `items=[]` 分別清空屬性和物品獎勵。變更計數目標或獎勵可能重設進度並收回已結算的獎勵。 若變更目標次數或屬性導致按比例結算的進度重設，已發放的經驗會從原屬性扣回。
- 未完成且未凍結的任務會依儲存後算出的時間排定提醒。移除截止時間後，原截止提醒失效。
- 本機任務若設為「截止當天開始」，修改 `deadline` 會同步重算開始時間和相對提醒。只有傳入 `start_time` 或 `auto_start=true` 才會切換開始模式。

| 引數                | 含義           | 取值                | 示例     | 是否必須 | 備註                           |
| ------------------ | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| id                 | 任務ID         | 大於 0 的數字      | 1        | 否*      | id、gid、name 必須提供其中一個  |
| gid                | 任務組ID       | 大於 0 的數字      | 1        | 否*      | id、gid、name 必須提供其中一個  |
| name               | 任務名稱       | 任意文字           | 寫日記    | 否*      | id、gid、name 必須提供其中一個  |
| todo               | 任務內容       | 任意文字           | 寫週記    | 否       |                               |
| notes              | 備註           | 任意文字           | 備註內容  | 否       |                               |
| coin               | 金幣獎勵       | 大於等於0的數字     | 10       | 否       | 完成任務獲得的金幣數量，受系統限制約束         |
| coin_var           | 金幣浮動值     | 大於 0 的數字      | 1        | 否       | 獎勵將在 [coin, coin+coin_var] 範圍內隨機 |
| auto_coin | 本次自動計算金幣 | `true`, `false` | true | 否 | 覆寫 `coin`，並將 `coin_var` 設為 0。 |
| auto_exp | 本次自動計算經驗值 | `true`, `false` | true | 否 | 覆寫 `exp`。沒有可用屬性時為 0。 |
| exp                | 經驗值獎勵     | 大於等於0的數字     | 20       | 否       | 完成任務獲得的經驗值，受系統限制約束           |
| skills             | 技能ID         | 大於 0 的數字陣列   | 1        | 否       | 支援陣列（如 &skills=1&skills=2）|
| category           | 列表ID         | 大於或等於 0 的數字 | 0        | 否       | 0 表示預設列表，不能選擇智慧列表 |
| frequency       | 重複頻次       | 整數               | 0         | 否       | 預設為 0（單次）<br/>0 - 單次<br/>1 - 每日<br/>N (N>1) - 每 N 日<br/>-1 - 無限<br/>-3 - 艾賓浩斯（需v1.99.1）<br/>-4 - 每月<br/>-5 - 每年 |
| weekdays        | 每週幾         | `1,3,5` 或 `none` | 1,3,5     | 否       | v1.106.0+；與 add_task 相同。省略則不改；`none` 清回每日；改 frequency 為非 1 時會清掉每週幾 |
| importance         | 重要程度       | [1, 4]            | 1        | 否       | 預設為 1                       |
| difficulty         | 難度等級       | [1, 4]            | 2        | 否       | 預設為 1                       |
| deadline           | 截止時間       | 時間戳（毫秒）     | 1640995200000 | 否 |                               |
| no_deadline        | 無期限         | true/false         | true     | 否       | v1.104.0+；僅對重複任務有效，傳入 `&no_deadline=true` 時會清除具體截止時間 |
| remind_time        | 提醒時間       | 時間戳（毫秒）     | 1640995200000 | 否 |                               |
| reminder_before_start_ms | 開始前提醒 | ≥ 0 ms | 0 | 否 | `task.relative_reminder` |
| reminder_before_deadline_ms | 截止前提醒 | ≥ 0 ms | 600000 | 否 | `task.relative_reminder` |
| clear_reminder | 清除提醒 | `true` / `false` | true | 否 | 傳入 `remind_time=null` 會保留原提醒。<br/>`edit_task.clear_reminder` |
| auto_start | 恢復自動開始 | `true` / `false` | true | 否 | 僅適用於非艾賓浩斯的本機任務。 不可同時傳入 `start_time`<br/>`edit_task.auto_start` |
| clear_background | 清除背景 | `true` / `false` | true | 否 | 不可同時傳入 `background_url`, `background_alpha`, `enable_outline`, `use_light_remark_text_color`<br/>`edit_task.clear_background` |
| start_time         | 開始時間       | 時間戳（毫秒）     | 1640995200000 | 否 |                               |
| color              | 標籤顏色       | 顏色字串         | #66CCFF  | 否       | #需要轉義為%23                 |
| background_url     | 背景圖片URL    | 網路地址URL        | http://example.com/bg.jpg | 否 |                    |
| background_alpha   | 背景透明度     | [0, 1] 之間的浮點數 | 0.5      | 否       |                               |
| enable_outline | 啟用文字輪廓 | true 或者 false | false | 否 | 可單獨調整現有背景的樣式 |
| use_light_remark_text_color | 使用淺色備註文字 | true 或者 false | false | 否 | 可單獨調整現有背景的樣式 |
| item_id            | 物品ID         | 大於 0 的數字      | 1        | 否*      | 與 item_name 必須提供其中一個  |
| item_name          | 物品名稱       | 任意文字           | 寶箱      | 否*      | 與 item_id 必須提供其中一個    |
| item_amount        | 物品數量       | [1, 99]           | 1        | 否       | 預設為 1                       |
| items              | 物品獎勵JSON   | JSON文字           | [{"item_id":1,"amount":1}] | 否 | 可一次設定多個物品獎勵 |
| auto_use_item      | 自動使用物品   | true 或者 false    | false    | 否       |                               |
| frozen             | 是否凍結       | true 或者 false    | false    | 否       | 預設為 false                  |
| freeze_until       | 凍結截止時間   | 時間戳（毫秒）     | 1640995200000 | 否 | 僅當 frozen 為 true 時生效    |
| coin_penalty_factor| 金幣懲罰係數   | [0, 100) 之間的浮點數 | 0.5    | 否       |                               |
| exp_penalty_factor | 經驗懲罰係數   | [0, 100) 之間的浮點數 | 0.5    | 否       |                               |
| write_feelings     | 是否啟用感想   | true 或者 false    | false    | 否       |                               |
| pin                | 是否置頂       | true 或者 false    | false    | 否       |                               |
| words              | 完成激勵語     | 任意文字           | 太棒了！  | 否       | 任務完成時顯示的激勵文字       |
| task_type       | 任務型別       | [0, 4]            | 0         | 否       | 需v1.99.1, 0 - 普通任務<br/>1 - 計數任務<br/>2 - 負面任務<br/>3 - API任務<br/>4 - 計時任務（v1.102.0+） |
| target_times    | 目標次數       | 大於0的整數        | 1         | 否       | 僅當 task_type 為1(計數任務)時有效 |
| is_affect_shop_reward | 是否影響商店獎勵 | true/false      | false    | 否       | 當 task_type 為1(計數任務)時有效，是否影響商品的獎勵計算         |
| enable_proportional_settlement | 啟用按比例結算 | true/false | false | 否 | v1.104.0+；僅當 task_type 為1(計數任務)時有效。編輯現有計數任務時，可單獨傳入該引數來開關按比例結算；改變該設定或獎勵配置時，可能按應用內規則重置/回滾已結算進度 |
| expected_focus_minutes | 預期專注分鐘數 | 大於 0 的整數 | 25 | 否 | 僅當 task_type 為4(計時任務)時有效；預設 25（v1.102.0+） |
| repeat_end_mode | 重複結束模式 | 0 或 1 | 0 | 否 | 0 → `repeat_target_times`, 1 → `repeat_end_date`. `task.repeat_end_mode` |
| repeat_target_times | 重複結束次數 | 大於 0 的整數 | 3 | 否 | `repeat_end_mode=0`, ≥ `current_cycle` (v1.102.0+) |
| repeat_end_date | 重複結束日期 | 時間戳（毫秒） | 1640995200000 | 否 | 僅對重複任務有效（frequency 非 0 / -1）（v1.102.0+） |
| repeat_end_behavior | 重複結束後的行為 | 0 或 1 | 0 | 否 | 0 - 終止任務<br/>1 - 凍結任務（v1.102.0+） |
| repeat_end_inclusive | 包含結束時間 | `true` / `false` | true | 否 | `repeat_end_mode=1`<br/>`task.repeat_end_mode` |
| clear_repeat_end | 清除重複結束條件 | `true` / `false` | true | 否 | 僅適用於非艾賓浩斯的本機任務。清除結束條件還須為未完成的任務。 不可同時傳入 `repeat_target_times`, `repeat_end_*`<br/>`edit_task.clear_repeat_end` |
| coin_set_type     | 如何設定金幣值 | One of:<br/>absolute<br/>relative | absolute | 否 | absolute - 直接設定金幣為 value<br/>relative - 在原金幣值的基礎上增加或減少 |
| exp_set_type      | 如何設定經驗值 | One of:<br/>absolute<br/>relative | absolute | 否 | absolute - 直接設定經驗值為 value<br/>relative - 在原經驗值的基礎上增加或減少 |

**返回資料：**

| 欄位名    | 型別   | 說明       | 示例 | 備註             |
| --------- | ------ | ---------- | ---- | ---------------- |
| task_id   | 數字   | 任務ID     | 1000 |                  |
| task_gid  | 數字   | 任務組ID   | 1000 |                  |
| current_cycle | 數字 | 目前週期 | 2 |  |
| repeat_end_enabled | `true` / `false` | 已設定重複結束條件 | true |  |
| repeat_end_mode | 數字 | 重複結束模式 | 0 | `repeat_end_enabled=true` |
| repeat_end_behavior | 數字 | 重複結束後的行為 | 1 | `repeat_end_enabled=true` |
| repeat_end_inclusive | `true` / `false` | 包含結束時間 | true | `repeat_end_enabled=true` |
| repeat_target_times | 數字 | 重複結束次數 | 3 | `repeat_end_mode=0` |
| repeat_end_date | 數字 | 重複結束日期 | 1924992000000 | `repeat_end_mode=1` |
| auto_start | `true` / `false` | 自動開始 | true |  |
| reminder_enabled | `true` / `false` | 已設定提醒 | true |  |
| background_enabled | `true` / `false` | 已設定自訂背景 | false |  |

<br/>

### 任務模板

?> 需要 v1.102.0+

**方法名：**task_template

**說明：** 管理任務模板、預覽或依模板建立任務。

若模板啟用了自動計算經驗值，且手機端未隱藏自動計算獎勵功能，`method=apply` 會依 `importance`、`difficulty` 和選取的可用屬性數量（不計重複）重新計算經驗值。建立負面任務時，金幣和經驗懲罰係數均固定為 `1`。

**示例：**

- 列出模板：`lifeup://api/task_template?method=list`
- 建立（直接指定模板引數）：`lifeup://api/task_template?method=create&name=我的模板&todo=模板任務&frequency=0`
- 建立（從已有任務生成）：`lifeup://api/task_template?method=create&name=我的模板&from_task_id=1`
- 獲取模板：`lifeup://api/task_template?method=get&id=1`
- 更新模板名稱：`lifeup://api/task_template?method=update&id=1&name=新名稱`
- 從任務更新模板內容：`lifeup://api/task_template?method=update&id=1&from_task_id=1`
- 刪除模板：`lifeup://api/task_template?method=delete&id=1`
- 修改部分欄位 (`task_template.patch`) → `lifeup://api/task_template?method=update&id=1&importance=3`
- 預覽 (`task_template.preview`) → `lifeup://api/task_template?method=preview&id=1`
- 建立任務 (`task_template.apply`) → `lifeup://api/task_template?method=apply&id=1`

`/info` → `capabilities` — 請先確認支援對應功能。舊版可能忽略新參數，仍執行其他變更。

`method=update` 可重新命名、以任務取代內容，或只修改以下欄位 → `todo`, `notes`, `words`, `category`, `category_id`, `importance`, `difficulty`, `exp`, `coin`, `coin_var`, `frequency`, `weekdays`。不可同時傳入 `from_task_id` 或 `from_task_gid` 與局部修改欄位。`todo` 不可空白，獎勵不得為負，`weekdays` 遵循 `edit_task` 規則。

預覽依手機時區和預設值計算，不會寫入任務。只回傳適用的時間欄位。 每次套用都會建立新任務，子任務一律從未完成狀態開始。

預覽採用手機計算的金幣值，包含自動獎勵。單次和無限制模板（`frequency=0`、`frequency=-1`）會保留暫不生效的重複結束目標和行為。

移除截止時間後，模板可保留提前提醒的偏移量。重新設定截止時間前，預覽不會顯示該提醒，套用模板也不會排定提醒。直接新增或編輯任務時，若未設截止時間卻指定 `reminder_before_deadline_ms`，請求會遭拒。

| 引數 | 含義 | 取值 | 示例 | 是否必須 | 備註 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| method | 操作 | list / get / create / update / delete / preview / apply | list | 是 | - |
| id | 模板ID | 大於 0 的數字 | 1 | 否* | 以下操作必填 get/update/delete/preview/apply (`template_id`) |
| template_id | 模板ID | 大於 0 的數字 | 1 | 否* | id 的別名 |
| name | 模板名稱 | 任意文字 | 我的模板 | 否* | create 必填，update 選填 |
| from_task_id | 從任務生成/更新 | 大於 0 的數字 | 1 | 否 | 用於 create/update |
| from_task_gid | 從任務組生成/更新 | 大於 0 的數字 | 1 | 否 | 用於 create/update |
| todo | 模板任務內容 | 任意文字 | 寫日記 | 否* | create 且不傳 from_task_id/from_task_gid 時必填 |
| notes | 模板備註 | 任意文字 | 備註 | 否 | 預設為空 |
| category | 清單ID | 大於等於 0 的數字 | 0 | 否 | 別名：category_id |
| category_id | 清單ID | 大於等於 0 的數字 | 0 | 否 | category 的別名 |
| frequency | 重複頻次 | 整數 | 0 | 否 | 與 add_task 的 frequency 含義一致 |
| weekdays | 每週幾 | `1,3,5` | 1,3,5 | 否 | v1.106.0+；與 add_task 相同，create 不接受 `none` |
| importance | 重要程度 | [1, 4] | 1 | 否 | - |
| difficulty | 困難程度 | [1, 4] | 1 | 否 | - |
| coin | 金幣獎勵 | 數字 | 10 | 否 | - |
| coin_var | 金幣獎勵浮動值 | 數字 | 1 | 否 | - |
| exp | 經驗值獎勵 | 數字 | 100 | 否 | - |
| skills | 技能ID | 多引數陣列 | 1 | 否 | 支援陣列（如 &skills=1&skills=2） |
| skill_ids | 技能ID | JSON陣列或逗號分隔 | [1,2] | 否 | skills 的替代寫法 |
| deadline | 截止時間 | 時間戳（毫秒） | 1640995200000 | 否 | - |
| start_time | 開始時間 | 時間戳（毫秒） | 1640995200000 | 否 | - |
| remind_time | 提醒時間 | 時間戳（毫秒） | 1640995200000 | 否 | - |
| words | 完成激勵語 | 任意文字 | 太棒了！ | 否 | - |
| task_type | 任務型別 | [0, 4] | 0 | 否 | 0 - 普通任務<br/>1 - 計數任務<br/>2 - 負面任務<br/>3 - API任務<br/>4 - 計時任務 |
| target_times | 目標次數 | 大於 0 的整數 | 10 | 否 | 僅當 task_type 為 1(計數任務)時有效 |
| is_affect_shop_reward | 是否影響商店獎勵 | true/false | false | 否 | 僅當 task_type 為 1(計數任務)時有效 |
| enable_proportional_settlement | 啟用按比例結算 | true/false | false | 否 | v1.104.0+；僅當 task_type 為 1(計數任務)時有效。模板生成任務後會保留該計數任務結算設定 |
| expected_focus_minutes | 預期專注分鐘數 | 大於 0 的整數 | 25 | 否 | 僅當 task_type 為 4(計時任務)時有效 |
| repeat_end_mode | 重複結束模式 | 0 或 1 | 0 | 否 | 僅對重複任務有效（frequency 非 0 / -1）<br/>0 - 按次數結束<br/>1 - 按日期結束 |
| repeat_target_times | 重複結束次數 | 大於 0 的整數 | 3 | 否 | repeat_end_mode=0 時使用（或透過該欄位自動推斷） |
| repeat_end_date | 重複結束日期 | 時間戳（毫秒） | 1640995200000 | 否 | repeat_end_mode=1 時使用（或透過該欄位自動推斷） |
| repeat_end_behavior | 重複結束後的行為 | 0 或 1 | 0 | 否 | 0 - 終止任務<br/>1 - 凍結任務 |

**返回值：**

| 欄位 | 含義 | 型別 | 備註 |
| ---- | ---- | ---- | ---- |
| templates | 模板列表（JSON字串） | 文字 | 僅 method=list |
| count | 模板數量 | 數字 | 僅 method=list |
| template | 模板詳情（JSON字串） | 文字 | 僅 method=get |
| id | 模板ID | 數字 | get/create/update/delete |
| name | 模板名稱 | 文字 | get/create/update |
| success | 是否成功 | true/false | create/update/delete |
| todo | 模板任務內容 | 任意文字 | `method=preview` |
| notes | 模板備註 | 任意文字 | `method=preview` |
| time_zone | 手機時區 | 任意文字 | `method=preview` |
| subtask_count | 子任務數 | 數字 | `method=preview` |
| coin | 基本金幣 | Long | `method=preview` |
| coin_var | 額外浮動值 | Long | `method=preview` |
| start_time | 開始時間 | 數字 (ms) | `method=preview` |
| deadline | 截止時間 | 數字 (ms) | `method=preview` |
| remind_time | 提醒時間 | 數字 (ms) | `method=preview` |
| task_id | 任務ID | 數字 | `method=apply` |
| task_gid | 任務組ID | 數字 | `method=apply` |

<br/>

### 歷史任務操作

?> 需要 v1.98.0+

**方法名：**history_operation

**說明：**對已完成/已放棄/已過期的任務進行操作

**示例：**

- 刪除歷史任務：[lifeup://api/history_operation?id=1&operation=delete](lifeup://api/history_operation?id=1&operation=delete)
- 將任務標記為放棄：[lifeup://api/history_operation?id=1&operation=set_to_give_up](lifeup://api/history_operation?id=1&operation=set_to_give_up)
- 重新開始任務：[lifeup://api/history_operation?id=1&operation=restart](lifeup://api/history_operation?id=1&operation=restart)
- 撤銷完成：[lifeup://api/history_operation?id=1&operation=undo_complete](lifeup://api/history_operation?id=1&operation=undo_complete)

!> 此 API 僅適用於非未完成狀態的任務（已完成、已放棄或已過期）

| 引數           | 含義           | 取值                | 示例     | 是否必須 | 備註                           |
| ------------- | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| id            | 任務ID         | 大於 0 的數字      | 1        | 是       | 歷史任務的ID                   |
| operation     | 操作型別       | 以下數值其一：<br/>delete<br/>complete<br/>undo_complete<br/>set_to_give_up<br/>set_to_overdue<br/>edit_completed_time<br/>restart | delete | 是 | delete - 刪除任務<br/>complete - 標記為已完成<br/>undo_complete - 撤銷完成<br/>set_to_give_up - 標記為放棄<br/>set_to_overdue - 標記為過期<br/>edit_completed_time - 修改完成時間<br/>restart - 重新開始任務 |
| completed_time | 完成時間       | 時間戳（毫秒）     | 1640995200000 | 否* | 僅當 operation 為 edit_completed_time 時必須提供 |

**返回資料：**

| 欄位名   | 型別   | 說明     | 示例 | 備註             |
| -------- | ------ | -------- | ---- | ---------------- |
| task_id  | 數字   | 任務ID   | 1000 | 操作的任務ID     |

#### `undo_complete` 說明

> [!NOTE]
> 重複任務跨日撤銷需 **v1.107.3+**。

當 `operation` 為 `undo_complete` 時：

- 不允許撤銷時，呼叫失敗，返回 `error_code=undo_not_allowed`，任務狀態不變。
- 成功時仍返回 `task_id`；指定歷史任務恢復為未完成。

**非重複事項：** 規則與此前版本相同。

**普通本地重複任務**（按固定週期重複——按天（含每 N 天）、每月或每年，且每期有明確期限；非艾賓浩斯、非團隊、非無限重複、非無期限）：

**共用條件**（完成當天與跨日均須滿足）：

- 目標須為該重複組中**最新完成的一個週期**。
- **至多一個**仍在進行中的後繼，且必須是上述完成週期的**直接**後繼。

- **完成當天：** 在滿足上述共用條件時可撤銷（其餘與原規則相同）。
- **跨日**（自 v1.107.3 起）：在滿足共用條件且該完成週期**本期的計畫期限**尚未到達時，也可撤銷。此處的「期限」指該週期安排的任務到期時間，**不等於**你實際完成時記錄的時間。
- 跨日還須同時滿足：
  - 重複組內不存在其他**已結束**的後續週期（已放棄、已過期或已隱藏的歷史記錄也算）。
  - 該後繼未被編輯、凍結或再次完成。
  - 後繼上沒有計數進度、按比例結算、已完成的子任務，或與之關聯的專注（番茄）記錄。
- **不新增跨日支援**的類型：無期限、無限重複、艾賓浩斯模式、團隊任務；其餘既有規則不變。

重複任務撤銷成功後，原週期恢復未完成，原週期的開始／期限設定不變。**跨日**撤銷成功時，若已生成且未改動的直接後繼會被一併刪除。

<br/>

### 商店設定

**方法名：**shop_settings

**說明：**調整各種商店設定

**示例：**

- 將ATM利率設定為0.01%：[lifeup://api/shop_settings?key=atm_interest&value=0.01](lifeup://api/shop_settings?key=atm_interest&value=0.01)
- 每次點選將利率提升0.01%：[lifeup://api/shop_settings?key=atm_interest&value=0.01&set_type=relative](lifeup://api/shop_settings?key=atm_interest&value=0.01&set_type=relative)
- 讀取當前商店設定：[lifeup://api/shop_settings?query=true](lifeup://api/shop_settings?query=true)

| 引數     | 含義                     | 取值                                                         | 示例         | 是否必須 | 備註                                                         |
| -------- | ------------------------ | ------------------------------------------------------------ | ------------ | -------- | ------------------------------------------------------------ |
| key      | 型別                     | 目前僅支援：<br/>atm_interest<br/>credit_interest<br/>line_of_credit<br/>discount_rate_for_returning<br/>atm_balance | atm_interest | 寫入時是 | 查詢時可不傳                                                 |
| value    | 數值                     | 浮點數（小數點）                                             | 0.01         | 寫入時是 | 僅 `query=true` 時讀取當前全部設定；不傳 value 仍按舊合同報缺參 |
| set_type | 如何設定數值             | 以下數值其一：<br/>absolute<br/>relative                     | absolute     | 否       | absolute - 絕對取值，即直接將目標設定為 value<br/>relative - 相對取值，在原數值的基礎上增加或減少 |
| silent   | 是否沉默執行（不顯示UI） | 布林值                                                       | false        | 否       | 僅 v1.93.0-beta01（502）+ 支援<br/>預設為 false，即會顯示 UI 提示 |

<br/>

### 跳轉

**方法名：**goto

**說明：**跳轉「人升」中的某個頁面

**示例：**[lifeup://api/goto?page=lab](lifeup://api/goto?page=lab)

**解釋：**跳轉到實驗頁面

| 引數 | 含義 | 取值                                                         | 示例 | 是否必須 | 備註                                                         |
| ---- | ---- | ------------------------------------------------------------ | ---- | -------- | ------------------------------------------------------------ |
| page | 頁面 | 固定以下數值其一：<br/>main<br/>setting<br/>about<br/>pomodoro<br/>feelings<br/>achievement<br/>history<br/>add_task<br/>add_achievement<br/>add_achievement_cate<br/>exp<br/>coin<br/>backup<br/>add_item<br/>lab<br/>custom_attributes<br/>pomodoro_record<br/>dlc<br/>pomodoro_record<br/>synthesis - 合成<br/>pic_manage<br/>purchase_dialog<br/>use_item_dialog<br/>task_detail<br/>new_default<br/>achievement_list - 成就清單<br/>user_achievement - 具體某個成就清單，見下文<br/> | lab  | 是       | `purchase_dialog`指購買彈窗<br/>`use_item_dialog`指使用商品彈窗<br/>其他的都是具體的大頁面 |

#### 1. 跳轉商品購買/使用彈窗

> `use_item_dialog`引數引入自v1.94.0版本

當 `page` 引數為 `purchase_dialog`或`use_item_dialog`時，你可以指定商品id：

示例如：`lifeup://api/goto?page=purchase_dialog&id=1`

| 引數 | 含義   | 取值          | 示例 | 是否必須 | 備註   |
| ---- | ------ | ------------- | ---- | -------- | ------ |
| id   | 商品id | 大於 0 的數字 | 1    | 是       | 商品id |

<br/>

#### 2. 跳轉首頁的子頁面

當 `page` 引數為 `main`時，你還可以額外指定跳轉的子頁面：

示例如，跳轉到商店頁面：`lifeup://api/goto?page=main&sub_page=shop`

| 引數        | 含義       | 取值                                                         | 示例 | 是否必須 | 備註                                                         |
| ----------- | ---------- | ------------------------------------------------------------ | ---- | -------- | ------------------------------------------------------------ |
| sub_page    | 子頁面名稱 | 固定以下數值其一：<br/>todo<br/>shop<br/>inventory<br/>achievement<br/>status<br/>me<br/>statistic<br/>pomodoro<br/>feelings<br/>world | shop | 否       |                                                              |
| category_id | 清單id     | 數字                                                         | 0    | 否       | 如果`sub_page`為含清單列表的頁面，則可以指定跳轉的清單id。<br/>如商店清單、倉庫清單、任務清單。 |

#### 3. 跳轉任務詳情

當 `page` 引數為 `task_detail`時，你還可以額外指定跳轉的任務 id：

示例如，跳轉到指定任務 id 為 53 的詳情頁面：`lifeup://api/goto?page=task_detail&task_id=53`

| 引數      | 含義     | 取值     | 示例 | 是否必須 | 備註                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| task_id   | 任務id   | 任務id   | 53   | 否*      | 任務id；如果是重複任務，每次重複，id都會更新。 |
| task_gid  | 任務組id | 任務組id | 3    | 否*      | 任務組id                                       |
| task_name | 任務名稱 | 字串   | 早起 | 否*      | 任務名稱，模糊匹配一個。                       |

**注意：**

1. 三個引數只需要提供其中之一。
   - 如果同時提供多個，會有內部的優先順序順序。但這屬於未定義行為，APP 不會保證順序。

#### 4. 跳轉新建成就頁面

當 `page` 引數為 `add_achievement`時，你還**需要**額外指定跳轉的清單 id：

示例如，跳轉到指定清單 id 為 1 的新建成就頁面：`lifeup://api/goto?page=add_achievement&category_id=1`

| 引數      | 含義     | 取值     | 示例 | 是否必須 | 備註                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| category_id   | 成就清單id   | 成就清單id   | 1   | 是      |  |

#### 5. 跳轉具體的成就清單頁面

當 `page` 引數為 `user_achievement`時，你還**需要**額外指定跳轉的清單 id：

示例如，跳轉到指定清單 id 為 1 的成就清單頁面：`lifeup://api/goto?page=user_achievement&category_id=1`

| 引數      | 含義     | 取值     | 示例 | 是否必須 | 備註                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| category_id   | 成就清單id   | 成就清單id   | 1   | 是      |  |

#### 6. 跳轉具體的合成清單頁面

當 `page` 引數為 `synthesis`時，你還**可選**額外指定跳轉的清單 id：

示例如，跳轉到指定清單 id 為 1 的合成清單頁面：`lifeup://api/goto?page=synthesis&category_id=1`

| 引數      | 含義     | 取值     | 示例 | 是否必須 | 備註                                           |
| --------- | -------- | -------- | ---- | -------- | ---------------------------------------------- |
| category_id   | 合成清單id   | 合成清單id   | 1   | 否      |  |

你還可以以篩選模式開啟合成頁（v1.102.0+）：

示例如，篩選「產物=商品ID 1」：`lifeup://api/goto?page=synthesis&filter_type=product&filter_item_id=1&filter_item_name=示例商品`

| 引數            | 含義       | 取值 | 示例 | 是否必須 | 備註 |
| --------------- | ---------- | ---- | ---- | -------- | ---- |
| filter_type     | 篩選型別   | product / ingredient / related | product | 否* | 需與 filter_item_id 搭配 |
| filter_item_id  | 篩選物品ID | 大於 0 的數字 | 1 | 否* | 需與 filter_type 搭配 |
| filter_item_name| 篩選物品名 | 任意文字 | 示例商品 | 否 | 可選，用於顯示 |

<br/>

### 商品

#### 新增商品

?> 部分引數需要 v1.98.0+，比如`effects`、`purchase_limit`

**方法名：**add_item

**說明：**建立商品，包含自定義購買限制和使用效果等功能

**示例：**[lifeup://api/add_item?name=休息10分鐘&desc=去好好休息一小段時間吧！&price=10&action_text=休息&icon=☕](lifeup://api/add_item?name=休息10分鐘&desc=去好好休息一小段時間吧！&price=10&action_text=休息&icon=☕)

`/info` → `capabilities` → `item.upload_media`

使用雲人升上傳後，請傳入已授予讀取權限的檔案 URI。圖片須可解碼，音效須有音軌。既有音效只填檔名，不含路徑。

- `icon` / `set_icon` → `content://net.lifeupapp.lifeup.http.fileprovider/temp_files/icon.png` (jpg, jpeg, png, webp, gif)
- `effects` → `[{"type":16,"info":{"uri":"content://net.lifeupapp.lifeup.http.fileprovider/temp_files/bell.mp3"}}]` (mp3, ogg, m4a, flac, wav, aac)
- `effects` → `[{"type":16,"info":{"file_name":"bell.mp3"}}]`

`purchase_limit` → `[{"limitType":0,"limitNumber":5}]`. 只要有一條規則無效，整組變更就會被拒絕。每條規則都要指定類型，次數限制還要指定數量。 → `invalid_parameter`

| 引數             | 含義           | 取值                | 示例         | 是否必須 | 備註                           |
| --------------- | -------------- | ------------------ | ------------ | -------- | ------------------------------ |
| name            | 商品名稱       | 任意文字           | 休息10分鐘    | 是      |                                |
| desc            | 描述           | 任意文字           | 休息一下      | 否       |                               |
| icon | 圖示 | emoji、http(s) URL 或內建樣例名 / `content://…` | ☕ | 否 | 儲存為 `emoji_*.webp`、`lifeup_sample_*` 或 URL。商品名稱裡的 emoji 不會自動成為圖示。 |
| price           | 價格           | [0, 999999]       | 10            | 否      | 預設為 0                       |
| stock_number    | 庫存數量       | [-1, 99999]       | -1            | 否      | -1 表示無限                    |
| action_text     | 使用按鈕文案   | 任意文字           | 休息          | 否      |                                |
| disable_purchase| 禁止購買       | true 或者 false    | false         | 否      | 預設為 false                   |
| disable_use     | 禁止使用       | true 或者 false    | false         | 否      | 預設為 false                   |
| category        | 分類ID         | 大於或等於 0 的數字 | 0             | 否      | 0 表示預設分類                 |
| order           | 顯示順序       | 整數              | 1             | 否       | 在分類中的排序位置              |
| purchase_limit  | 限制規則       | JSON文字          | 參見[購買限制結構](#3-購買限制結構) | 否 | 可配置購買/使用限制 |
| limit_scope     | 限制作用範圍   | purchase / use / both | purchase | 否 | 僅在 `purchase_limit` 非空時生效，預設值為 `purchase` |
| effects         | 使用效果       | JSON文字          | 參見[商品效果結構](#4-商品效果結構) | 否 | 使用商品時的效果 |
| own_number      | 初始擁有數量   | 整數              | 0             | 否       | 設定初始庫存數量               |
| title_color_string| 標題顏色      | 顏色字串         | #66CCFF    | 否       | #需跳脫為%23 |
| unlist          | 從商店隱藏     | true 或者 false   | false         | 否       | 預設為 false                   |

**返回資料：**

| 欄位名   | 型別   | 說明       | 示例  | 備註             |
| -------- | ------ | ---------- | ----- | ---------------- |
| item_id  | 數字   | 商品ID     | 1000  | 建立的商品ID     |

> [!NOTE]
> 同一次 `item` 請求若同時傳入 `disable_use` 與 `effects`，**`disable_use=true` 優先**並強制不可使用；`add_item` 請避免用兩種寫法重複表達禁用。

<br/>

#### 調整商品

?> 需要 v1.98.0+

**方法名：**item

**說明：**對現有商品進行修改，包括價格、庫存、效果等各項屬性

**示例：**

- 調整價格：[lifeup://api/item?id=1&set_price=1&set_price_type=relative](lifeup://api/item?id=1&set_price=1&set_price_type=relative)
- 修改效果：[lifeup://api/item?effects=%5B%7B%22type%22%3A2%2C%22info%22%3A%7B%22min%22%3A100%2C%22max%22%3A200%7D%7D%5D&id=1](lifeup://api/item?effects=%5B%7B%22type%22%3A2%2C%22info%22%3A%7B%22min%22%3A100%2C%22max%22%3A200%7D%7D%5D&id=1)
  - effect 引數的編碼前內容為：`[{"type":2,"info":{"min":100,"max":200}}]`

`/info` → `capabilities` → `item.upload_media`

使用雲人升上傳後，請傳入已授予讀取權限的檔案 URI。圖片須可解碼，音效須有音軌。既有音效只填檔名，不含路徑。

- `icon` / `set_icon` → `content://net.lifeupapp.lifeup.http.fileprovider/temp_files/icon.png` (jpg, jpeg, png, webp, gif)
- `effects` → `[{"type":16,"info":{"uri":"content://net.lifeupapp.lifeup.http.fileprovider/temp_files/bell.mp3"}}]` (mp3, ogg, m4a, flac, wav, aac)
- `effects` → `[{"type":16,"info":{"file_name":"bell.mp3"}}]`

`purchase_limit` → `[{"limitType":0,"limitNumber":5}]`. 只要有一條規則無效，整組變更就會被拒絕。每條規則都要指定類型，次數限制還要指定數量。 → `invalid_parameter`

`/info` → `capabilities` → `item.clear_desc` → `lifeup://api/item?id=1&clear_desc=true`

`/info` → `capabilities` → `item.inventory` / `item.relist`

- `/items?inventory=true` → `ownNumber > 0`. 查詢持有物品，包含已下架的商品。
- `lifeup://api/item?id=1&relist=true` → `/items?id=1` → `unlist=0`

| 引數              | 含義           | 取值                | 示例       | 是否必須 | 備註                           |
| ---------------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| id               | 商品ID         | 大於 0 的數字      | 1          | 否*      | id 和 name 必須提供其中一個    |
| name             | 商品名稱       | 任意文字           | 寶箱       | 否*      | 用於模糊搜尋商品，不是用於改名 |
| set_name         | 修改名稱       | 任意文字           | 寶箱       | 否       | 不可為空                       |
| set_desc         | 修改描述       | 任意文字           | 獲得禮物   | 否       |                               |
| clear_desc | 清除描述 | true / false | true | 否 | 省略或留空會保留原描述，清除時不可同時傳入非空值。 (`set_desc`) |
| set_icon | 修改圖示 | emoji、http(s) URL 或內建樣例名 / `content://…` | ☕ | 否 | 與 `icon` 相同。不支援的值返回 `unsupported_parameter`。 |
| set_price        | 調整價格       | 整數               | 1          | 否       |                               |
| set_price_type   | 價格調整方式   | absolute 或 relative | relative | 否       | absolute-直接設定<br/>relative-增減值 |
| own_number       | 調整擁有數量   | 整數               | 1          | 否       | 使用relative時支援負數         |
| own_number_type  | 擁有數調整方式 | absolute 或 relative | relative | 否       | absolute-直接設定<br/>relative-增減值 |
| stock_number     | 調整庫存數量   | [-1, 99999]       | 1          | 否       | -1表示無限庫存                 |
| stock_number_type| 庫存調整方式   | absolute 或 relative | relative | 否       | absolute-直接設定<br/>relative-增減值 |
| disable_purchase | 禁止購買       | true 或者 false    | false      | 否       | 預設為 false                   |
| disable_use      | 禁止使用       | true 或者 false    | false      | 否       | 預設為 false                   |
| action_text      | 使用按鈕文案   | 任意文字           | 使用       | 否       |                               |
| title_color_string| 標題顏色      | 顏色字串         | #66CCFF    | 否       | #需要轉義為%23<br/>傳空值可恢復預設 |
| effects          | 使用效果       | JSON文字           | 參見[商品效果結構](#4-商品效果結構) | 否 | **省略**保留原效果；`[]` 清空；非空為整表替換。無效/未知項返回 `invalid_parameter`，不部分替換 |
| purchase_limit | 限制規則 | JSON文字 | 參見[購買限制結構](#3-購買限制結構) | 否 | `null` / `[]` → `[]` |
| limit_scope      | 限制作用範圍   | purchase / use / both | purchase | 否 | 僅在傳入該欄位時纔會更新；當 `purchase_limit` 被清空時會自動一併清空 |
| category_id      | 所屬分類ID     | 大於等於 0 的數字  | 1          | 否       | 0表示預設分類                  |
| order            | 顯示順序       | 整數               | 1          | 否       | 在分類中的排序位置             |
| unlist           | 下架商品       | true 或者 false    | false      | 否       | 預設為 false                   |
| relist | 重新上架 | true / false | true | 否 | 僅限仍持有的下架商品。請單獨以 ID 操作。 |

!> id 和 name 引數必須提供其中一個，用於定位要修改的商品

<br/>

#### 調整開箱效果

**方法名：**loot_box

**說明：**修改指定箱子的開箱效果，支援調整機率、獎勵數和增加內容物。（暫不支援刪除）

**示例：**[lifeup://api/loot_box?name=金幣箱&sub_name=【大】袋金幣&set_type=relative&probability=1&fixed=false](lifeup://api/loot_box?name=金幣箱&sub_name=【大】袋金幣&set_type=relative&amount=1&probability=1&fixed=false)

**解釋：**增加金幣箱中的【大】袋金幣的比重 1 點。

| 引數        | 含義                  | 取值                                     | 示例         | 是否必須 | 備註                                                         |
| ----------- | --------------------- | ---------------------------------------- | ------------ | -------- | ------------------------------------------------------------ |
| id          | 商品id                | 大於0的數字                              | 1            | 否*      | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」                |
| name        | 商品名稱              | 任意文字                                 | 金幣箱       | 否*      | 用於未知 id 時，模糊搜尋商品，並非修改名稱                   |
| sub_id      | 箱子內容物的 id       | 大於0的數字                              | 1            | 否*      | 箱子內容物的 id                                              |
| sub_name    | 箱子內容物的名稱      | 任意文字                                 | 【大】袋金幣 | 否*      | 用於箱子內容物未知 id 時，模糊搜尋商品                       |
| set_type    | 調整方式（絕對/相對） | 以下數值其一：<br/>absolute<br/>relative | relative     | 否       | absolute - 絕對取值，即直接將目標設定為 value<br/>relative - 相對取值，比如在原數值的基礎上增加或減少<br/>**同時作用於[amount]、[probability]兩個欄位** |
| amount      | 獎勵數                | 數字                                     | 1            | 否       | 某個單一物品的獎勵個數                                       |
| probability | 獎勵比重              | 數字                                     | 1            | 否       | -                                                            |
| fixed       | 是否是固定獎勵        | 布林值                                   | true/false   | 否       | -                                                            |

**注意：**

1. 爲了搜索到商品，必須提供 id 或 name 其一。
1. 爲了搜索到內容物，必須提供 sub_id 或 sub_name 其一。
1. `name` 和 `sub_name` 會先完整匹配，匹配不到再模糊匹配。
1. 舊版 `loot_box` API 保持相容語義：如果同一內容物存在多個不同數量的條目，會編輯匹配到的第一條，不能用 `sub_amount` 消歧。需要按數量精確編輯、刪除或合併條目時，請使用 `loot_box/v2`。

<br/>

#### 調整開箱效果（v2）

?> 該 API 於 v1.104.2 版本引入。

**方法名：**loot_box/v2

**說明：**loot_box API 的改進版本，修改指定箱子的開箱效果，支援調整機率、獎勵數、增加內容物和**刪除內容物**。

**相比 v1 的改進：**
- **`sub_amount` 精準匹配**：當開箱中存在同一物品的多個不同數量條目時（如 A x1 50%、A x2 30%），用 `sub_amount` 精準定位指定條目。預設值為 `1`。匹配不到時按 `sub_id` / `sub_name` 查詢商品並新增條目；如果本次請求是 `amount=0` 刪除語義，則不會新增。
- **`set_type` 獨立控制**：`amount_set_type` 和 `probability_set_type` 可獨立設定，全域性 `set_type` 作為預設回退值。
- **支援刪除條目**：`amount=0`（absolute 模式）或計算後 `<=0`（relative 模式）時刪除匹配到的條目。
- **重複條目合併**：如果調整 `amount` 後與同一箱子中已有的相同物品、相同數量條目重複，會合併到已有條目，並繼續應用本次傳入的 `probability` / `fixed`。

**示例：**[lifeup://api/loot_box/v2?name=金幣箱&sub_name=【大】袋金幣&sub_amount=2&probability_set_type=relative&probability=10](lifeup://api/loot_box/v2?name=金幣箱&sub_name=【大】袋金幣&sub_amount=2&probability_set_type=relative&probability=10)

**解釋：**增加金幣箱中的【大】袋金幣（x2）的比重 10 點。

| 引數                 | 含義                  | 取值                                     | 示例         | 是否必須 | 備註                                                         |
| -------------------- | --------------------- | ---------------------------------------- | ------------ | -------- | ------------------------------------------------------------ |
| id                   | 商品id                | 大於0的數字                              | 1            | 否*      | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」                |
| name                 | 商品名稱              | 任意文字                                 | 金幣箱       | 否*      | 用於未知 id 時，模糊搜尋商品，並非修改名稱                   |
| sub_id               | 箱子內容物的 id       | 大於0的數字                              | 1            | 否*      | 箱子內容物的 id。與 sub_name 同時提供時，優先使用 sub_id 匹配 |
| sub_name             | 箱子內容物的名稱      | 任意文字                                 | 【大】袋金幣 | 否*      | 用於箱子內容物未知 id 時，模糊搜尋商品                       |
| sub_amount           | 箱子內容物數量（匹配） | 數字                                    | 2            | 否       | 精準匹配 amount 等於該值的條目，最小值為 `1`，預設 `1`。匹配不到且不是刪除語義時新增條目。 |
| set_type             | 全域性調整方式          | `absolute` / `relative`                  | relative     | 否       | 作為 amount_set_type 和 probability_set_type 的預設值        |
| amount_set_type      | 獎勵數調整方式        | `absolute` / `relative`                  | relative     | 否       | 覆蓋 set_type 對 amount 欄位的設定方式                       |
| probability_set_type | 獎勵比重調整方式      | `absolute` / `relative`                  | absolute     | 否       | 覆蓋 set_type 對 probability 欄位的設定方式                  |
| amount               | 獎勵數                | 數字                                     | 1            | 否       | 某個單一物品的獎勵個數。`0`（absolute）或計算後 `<=0`（relative）時刪除條目 |
| probability          | 獎勵比重              | 數字                                     | 1            | 否       | -                                                            |
| fixed                | 是否是固定獎勵        | 布林值                                   | true/false   | 否       | -                                                            |
| query                | 查詢開箱內容          | true 或 false                            | true         | 否       | v1.105.1+。為 true 時只返回箱子條目 JSON，不修改。此時不需要 sub_id / sub_name |

**注意：**

1. 爲了搜索到商品，必須提供 id 或 name 其一。
1. 爲了搜索到內容物，必須提供 sub_id 或 sub_name 其一。查詢箱子內容時改為提供 `query=true`，此時不需要 sub_id / sub_name。
1. 如果同時提供 `sub_id` 和 `sub_name`，`sub_id` 優先；只有未提供有效 `sub_id` 時纔會使用 `sub_name`。
1. `name` 和 `sub_name` 會先完整匹配，匹配不到再模糊匹配。
1. `sub_amount` 預設值為 `1`。當開箱中存在同一物品的多個不同數量條目時，可提供 `sub_amount` 來指定要編輯的條目。匹配不到且不是刪除語義時，會新增一條 `amount=sub_amount` 的內容物。
1. 刪除條目：設定 `amount=0`（absolute 模式）或使用 relative 模式使計算結果 `<=0`。刪除僅對匹配到的已有條目生效；如果沒有匹配到已有條目，`amount=0` 不會新增內容物。
1. 如果把某個內容物的 `amount` 調整為同一箱子內已有的相同物品、相同數量條目，會合併到已有條目，並用本次請求繼續覆蓋 `probability` / `fixed`。
1. 當刪除後開箱為空時，整個開箱效果會被軟刪除（商品本身保留，後續仍可重新新增開箱條目）。

<br/>

#### 使用商品

?> 該 API 於 v1.93.0-beta01（502）版本更新引入。

**方法名：**use_item

**說明：**使用指定商品。

`error_code=provider_only` — 只要傳入任一商品驗證參數，就必須透過已授權的 ContentProvider 呼叫。

**示例：**

- 開啟一個金幣箱：[lifeup://api/use_item?name=金幣箱&use_times=1](lifeup://api/use_item?name=金幣箱&use_times=1)

| 引數      | 含義       | 取值          | 示例   | 是否必須 | 備註                                                         |
| --------- | ---------- | ------------- | ------ | -------- | ------------------------------------------------------------ |
| id        | 商品id     | 大於 0 的數字 | 1      | 否*      | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」                |
| name      | 商品名稱   | 任意文字      | 金幣箱 | 否*      | 用於未知 id 時，模糊搜尋商品，並非修改名稱                   |
| use_times | 使用的次數 | 大於 0 的數字 | 1      | 否       | 預設為 1 次<br/>對於普通商品、開箱而言，對應商品的數量<br/>對於簡易合成商品，該值對應的是【合成數量】，而非消耗的商品數量 |

具備驗證功能的 `use_item`（預覽版）需要 `item.profile_guard`，且只能透過已授權的 ContentProvider 呼叫。請以 `guarded_item_id` 取代 `id` 或 `name`，並一併傳入 `expected_profile_id` 和 `expected_item_created_at`，三個參數都必須各出現一次。若資料不符，會在消耗物品前傳回 `profile_mismatch` 或 `item_mismatch`。請確認 `api_result: true`、`result=0`，並核對傳回的 `profile_id` 和 `item_created_at` 是否符合預期。一般用法不變。

**返回值：**

!> 該 API 可能會由於部分原因失敗，部分特殊失敗原因會以返回值的形式提供。

| 引數   | 含義     | 取值 | 示例             | 是否必須 | 備註                                                         |
| ------ | -------- | ---- | ---------------- | -------- | ------------------------------------------------------------ |
| result | 結果碼   | 數字 | 0                | 是       | 0 - 使用成功<br/>1- 資料庫異常<br/>2 - 經驗值不足限制<br/>3 - 找不到商品<br/>4 - 執行倒計時衝突<br/>5 - 庫存不足<br/>6 - 商品不可使用<br/>7 - 金幣限制<br/>8 - 目標庫存限制<br/>9 - 屬性等級限制<br/>10 - 時間限制<br/>11 - 擁有物品數量限制<br/>12 - 任務完成限制<br/>13 - 成就解鎖限制<br/>14 - 週期數量限制<br/>15 - 任務週期完成限制 |
| desc   | 結果描述 | 文字 | RunningCountDown | 是       |                                                              |

<br/>

### ATM

?> 該 API 於 v1.91 +版本更新引入。

> 這裏的存取款操作會進行合法校驗。
>
> 如果你需要直接調整 ATM 數值，可檢視上文中的「商店設定」介面。

#### 存款

**方法名：**deposit

**說明：**存款，會進行合法性校驗（金幣餘額是否充足）。

**示例：**[lifeup://api/deposit?amount=500](lifeup://api/deposit?amount=500)

**解釋：**存款 500 金幣。

| 引數   | 含義     | 取值          | 示例 | 是否必須 | 備註 |
| ------ | -------- | ------------- | ---- | -------- | ---- |
| amount | 存款數量 | 大於 0 的數字 | 100  | 是       | -    |

**返回值：**

| 引數   | 含義         | 取值   | 示例 | 是否必須 | 備註 |
| ------ | ------------ | ------ | ---- | -------- | ---- |
| result | 操作是否成功 | 布林值 | true | 是       | -    |

<br/>

#### 取款

**方法名：**withdraw

**說明：**取款，會進行合法性校驗（ATM 餘額是否充足）。

**示例：**[lifeup://api/withdraw?amount=500](lifeup://api/withdraw?amount=500)

**解釋：**取款 500 金幣。

| 引數   | 含義     | 取值          | 示例 | 是否必須 | 備註 |
| ------ | -------- | ------------- | ---- | -------- | ---- |
| amount | 取款數量 | 大於 0 的數字 | 100  | 是       | -    |

**返回值：**

| 引數   | 含義         | 取值   | 示例 | 是否必須 | 備註 |
| ------ | ------------ | ------ | ---- | -------- | ---- |
| result | 操作是否成功 | 布林值 | true | 是       | -    |

<br/>

### 番茄鍾計時

**方法名：**pomodoro_timer

**說明：**控制人升內真實的番茄倒計時或正計時。該介面與 App UI 啟動同一類計時會話，
不會直接增加番茄記錄或番茄數量。

**示例：**

- 啟動或恢復預設工作番茄：
  [lifeup://api/pomodoro_timer?action=start&mode=countdown](lifeup://api/pomodoro_timer?action=start&mode=countdown)
- 選擇任務 101 並開始正計時：
  [lifeup://api/pomodoro_timer?action=start&mode=count_up&task_id=101](lifeup://api/pomodoro_timer?action=start&mode=count_up&task_id=101)
- 暫停倒計時：
  [lifeup://api/pomodoro_timer?action=pause&mode=countdown](lifeup://api/pomodoro_timer?action=pause&mode=countdown)
- 放棄並重置番茄生命週期：
  [lifeup://api/pomodoro_timer?action=abandon&mode=countdown](lifeup://api/pomodoro_timer?action=abandon&mode=countdown)
- 跳過當前番茄週期：
  [lifeup://api/pomodoro_timer?action=skip](lifeup://api/pomodoro_timer?action=skip)
- 結算正計時但不領取番茄獎勵：
  [lifeup://api/pomodoro_timer?action=complete&mode=count_up&receive_reward=false](lifeup://api/pomodoro_timer?action=complete&mode=count_up&receive_reward=false)
- 查詢兩種計時狀態：
  [lifeup://api/pomodoro_timer?action=status](lifeup://api/pomodoro_timer?action=status)

**引數：**

| 引數 | 含義 | 取值 | 是否必須 | 備註 |
| ---- | ---- | ---- | -------- | ---- |
| action | 操作 | `start`、`pause`、`abandon`、`skip`、`complete`、`select_task`、`status` | 是 | - |
| mode | 計時模式 | `countdown`、`count_up` | `start`、`pause`、`abandon`、`complete` 必須 | `skip` 固定操作倒計時。 |
| stage | 倒計時階段 | `work`、`short_break`、`long_break` | 否 | 僅適用於 `mode=countdown`。未傳入時使用執行中、暫停中或已進入下一週期的 canonical 階段；新生命週期從 `work` 開始。 |
| receive_reward | 是否領取番茄獎勵 | `true` 或 `false` | `complete` 必須 | 嚴格布林值；`complete` 僅支援 `mode=count_up`。 |
| task_id | 任務 ID | 大於 0 的整數 | 否 | 不能與 `task_gid` 或 `task_name` 同時使用。 |
| task_gid | 任務組 ID | 大於 0 的整數 | 否 | 可與 `task_name` 組合以縮小匹配範圍。 |
| task_name | 任務名稱 | 文字 | 否 | 優先精確匹配，再使用模糊匹配。 |
| clear_task | 清除計時任務 | `true` 或 `false` | 否 | `true` 不能與任務定位引數同時使用。 |
| expected_session_id | 指定的計時工作階段 | 文字 | 否 | `action=status` → `countdown_session_id` / `count_up_session_id` |

請先確認 `/info` 的 `capabilities` 包含 `pomodoro.expected_session_id`。 用 `action=status` 取得指定模式的工作階段 ID，沒有工作階段時用 `idle`。省略則不檢查。若工作階段已變更，會略過指令並回傳目前狀態與 `applied=false`。`skip` 檢查倒數計時，`select_task` 預設檢查目前的模式。

`lifeup://api/pomodoro_timer?action=pause&mode=count_up&expected_session_id=up-1659322800000`

`select_task` 必須提供任務定位引數或 `clear_task=true`；`start` 也可以攜帶相同的任務選擇
引數。不支援傳入自定義時長：倒計時使用當前預設時長或所選任務配置的番茄時長。

`abandon&mode=countdown` 等價 App 左下角操作：放棄當前週期、重置番茄生命週期，並回到
停止的工作週期。`skip` 等價右下角操作：工作週期進入短/長休息，休息週期進入工作週期，
但不會自動開始下一週期。每次 `skip` 都是一次真實且非冪等的操作，呼叫方不得自動重試。

`complete&mode=count_up` 會結算真實正計時。少於 30 秒的會話會被消費，但不會建立記錄；
`receive_reward=false` 時，達到記錄門檻的會話仍儲存為放棄記錄，但不獎勵番茄。

**任務切換規則：**

- 工作番茄倒計時執行中禁止切換任務。
- 正計時執行中允許切換任務，常駐通知會同步更新。
- 倒計時暫停時允許切換任務；保留已計時部分，並按新任務設定重新計算總時長。

**成功返回值：**

| 引數 | 含義 | 取值 |
| ---- | ---- | ---- |
| api_result | 介面是否成功 | 布林值 |
| applied | 本次呼叫是否改變了計時狀態 | 布林值 |
| mode | 目標模式或人升當前選擇的模式 | `countdown` 或 `count_up` |
| state | `mode` 對應的狀態 | `running`、`paused` 或 `stopped` |
| selected_task_id | 當前計時任務 ID；未選擇時為 `0` | 數字 |
| can_start_in_background | Android 當前是否允許從後臺啟動計時 | 布林值 |
| countdown_state | 倒計時 canonical 狀態 | `running`、`paused` 或 `stopped` |
| countdown_phase | 倒計時生命週期階段 | `idle`、`running`、`paused`、`completing`、`completed` 或 `cancelled` |
| countdown_stage | 倒計時階段 | `work`、`short_break` 或 `long_break` |
| countdown_session_id | 倒計時會話 ID | 文字 / `null`<br/>`countdown_state=stopped` + (`null` / HTTP `"null"`) → `expected_session_id=idle` |
| count_up_session_id | 正計時工作階段 ID | 文字 / `idle` |
| countdown_total_millis | 倒計時總時長 | 毫秒 |
| countdown_remaining_millis | 倒計時剩餘時長 | 毫秒 |
| count_up_state | 正計時狀態 | `running`、`paused` 或 `stopped` |
| count_up_elapsed_millis | 正計時已計時長 | 毫秒 |
| battery_optimization_ignored | 人升是否已忽略電池最佳化 | 布林值 |

成功的 `complete` 還會返回 `record_created`、`reward_tomatoes` 和
`settled_elapsed_millis`。

重複呼叫已經達到目標狀態的 `start`、`pause` 或 `abandon` 會成功返回
`applied=false`。mutation 呼叫不提供跨程序重試去重。

**錯誤：**

失敗時返回 `api_result=false`、`error_code` 和 `error_message`。計時介面的穩定錯誤碼包括：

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

Android 12 及以上版本中，後臺 ContentProvider 呼叫僅在人升已獲准忽略電池最佳化時才能啟動
計時；否則會在改變計時狀態前返回 `background_start_not_allowed`。透過 URL Scheme Activity
開啟時，人升會先進入前臺再啟動計時。Android 也可能阻止第三方應用從後臺拉起該 Activity；
此時人升沒有收到 API 呼叫，因此無法返回錯誤。

<br/>

### 番茄記錄

#### 新增番茄記錄

**方法名：**add_pomodoro

**說明：**新增番茄計時記錄

`error_code=save_failed` — 新增番茄計時紀錄時儲存失敗。

**示例：**

- 新增時長為 25 分鐘（1500000 毫秒）的計時記錄，並指向名稱包含學習的任務：[lifeup://api/add_pomodoro?task_name=學習&duration=1500000](lifeup://api/add_pomodoro?task_name=學習&duration=1500000)
- 新增2022-08-01 11:00:00 - 2022-08-01 12:00:00 的計時記錄：[lifeup://api/add_pomodoro?start_time=1659322800000&end_time=1659326400000](lifeup://api/add_pomodoro?start_time=1659322800000&end_time=1659326400000)

**解釋：**

任務id/任務組id的解釋可以檢視上文的「完成任務」介面。

| 引數            | 含義                   | 取值                          | 示例          | 是否必須 | 備註                                          |
| --------------- | ---------------------- | ----------------------------- | ------------- | -------- | --------------------------------------------- |
| start_time      | 計時開始時間           | 時間戳                        | 1659322800000 | 否*      | 可以百度瞭解時間戳的定義                      |
| duration        | 專注時長               | 數字（毫秒）<br/>需大於 30000 | 1500000       | 否*      | -                                             |
| end_time        | 計時結束時間           | 時間戳                        | 1659326400000 | 否*      | -                                             |
| reward_tomatoes | 是否獎勵番茄           | true 或者 false               | true          | 否       | 預設為 false                                  |
| task_id         | 任務id                 | 大於 0 的數字                 | 1             | 否       | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |
| task_gid        | 任務組id               | 大於 0 的數字                 | 1             | 否       | 不可同時傳入 `client_record_id` |
| task_name       | 名稱                   | 任意文字                      | 學習          | 否       | 模糊搜尋，只會搜索到的其中一個任務<br/> 不可同時傳入 `client_record_id` |
| ui              | 是否展示獎勵番茄數的UI | true 或者 false               | true          | 否       | v1.94.0 引入，預設為 true                     |
| client_record_id | 用戶端紀錄 ID | 文字 | desk-42 | 否 | `pomodoro.client_record_id` |

未傳 ID 時，可只傳 `start_time` 或 `duration`，結束時間預設為現在。只傳 `end_time` 無效。 `0 < start_time < end_time`, `30000 < duration ≤ end_time - start_time` (ms).

請先確認 `/info` 的 `capabilities` 包含 `pomodoro.client_record_id`。 ID 不可為空白。三個時間參數至少傳兩個，皆為正整數（毫秒）。關聯任務只能用有效的 `task_id`。重試時，若起訖時間、時長、任務和 `reward_tomatoes` 相同，會回傳原紀錄及 `duplicate=true`，不重複發放獎勵。參數不同或紀錄已刪除時會回傳 `record_conflict`。 `reward_tomatoes=true` / `false`.

以相同的 `client_record_id` 和參數重試時，即使關聯的任務後來已刪除，仍會回傳原紀錄的結果。新紀錄指定不存在或已刪除的任務時會回傳 `task_not_found`。

`lifeup://api/add_pomodoro?client_record_id=desk-42&start_time=1659322800000&duration=1500000&task_id=101&reward_tomatoes=true`

**回傳值** `{"record_id":123,"task_id":101,"tomatoes":1,"duplicate":false}`. 未關聯時 `task_id=0`。`tomatoes` 是紀錄的番茄數，`ui` 只控制提示。

<br/>

#### 編輯番茄記錄

> 該方法引入自v1.94.0

**方法名：**edit_pomodoro

**說明：** 只能編輯現有紀錄。找不到紀錄時會回傳 `entity_not_found`。省略的時間和任務沿用原值。

`error_code=save_failed` — 更新或刪除紀錄失敗，或無法儲存關聯任務的變更。

**示例：**

- 編輯指定 ID 的記錄，設定時長為 45 分鐘（2700000 毫秒），並獎勵番茄：[lifeup://api/edit_pomodoro?edit_item_id=123&duration=2700000&reward_tomatoes=true](lifeup://api/edit_pomodoro?edit_item_id=123&duration=2700000&reward_tomatoes=true)
- 根據開始和結束時間編輯記錄：[lifeup://api/edit_pomodoro?start_time=1659322800000&end_time=1659326400000&edit_item_id=456](lifeup://api/edit_pomodoro?start_time=1659322800000&end_time=1659326400000&edit_item_id=456)

**引數：**

| 引數            | 含義                   | 取值            | 示例          | 是否必須 | 備註                                        |
| --------------- | ---------------------- | --------------- | ------------- | -------- | ------------------------------------------- |
| task_id         | 任務 ID                | 大於 0 的數字   | 101           | 否       | 任務的唯一標識                              |
| task_gid | 任務組 ID | 大於 0 的數字 | 5 | 否 |  |
| task_name | 任務名稱 | 任意文字 | 學習 | 否 |  |
| start_time | 計時開始時間 | 時間戳 | 1659322800000 | 否 | `0 < start_time < end_time` (ms) |
| end_time | 計時結束時間 | 時間戳 | 1659326400000 | 否 |  |
| duration | 專注時長 | 數字（毫秒） | 2700000 | 否 | `30000 < duration ≤ end_time - start_time` (ms) |
| reward_tomatoes | 是否獎勵番茄           | true 或者 false | true          | 否       | 預設為 false                                |
| edit_item_id    | 編輯項的 ID            | 大於 0 的數字   | 123           | 是       | 指定編輯的記錄 ID                           |
| ui              | 是否展示獎勵番茄數的UI | true 或者 false | true          | 否       |                                             |
| delete          | 是否刪除記錄           | true 或者 false | true          | 否       | v1.105.1+。軟刪除該番茄記錄（`isDel`），與 App 內刪除一致 |
| link_only | 只變更任務關聯 | boolean | true | 否 | 預設值 `false` |
| clear_task | 解除關聯 | boolean | true | 否 | 預設值 `false` |

請先確認 `/info` 的 `capabilities` 包含 `pomodoro.link_only`。 `link_only=true` 時可用 `task_id` 變更關聯，省略則保留。可單獨用 `clear_task=true` 解除關聯，不能同時傳 `task_id`。兩種操作都會保留時長和獎勵，不能同時傳入以下參數。 `duration`, `start_time`, `end_time`, `reward_tomatoes`, `task_gid`, `task_name`, `delete=true`.

`reward_tomatoes=true` 會先扣除原獎勵（含半顆番茄），再以整顆番茄重新計算。`link_only=true` 不會結算獎勵。

`lifeup://api/edit_pomodoro?edit_item_id=123&link_only=true&task_id=101`

`lifeup://api/edit_pomodoro?edit_item_id=123&clear_task=true`

**回傳值** 未關聯時 `task_id=0`。`tomatoes` 是紀錄的番茄數，`ui` 只控制提示。

- `edit_pomodoro` → `record_id`, `task_id`, `tomatoes`
- `link_only=true` / `clear_task=true` → `record_id`, `task_id`
- `delete=true` → `id`

<br/>

### 解鎖成就條件

**方法名：**unlock_condition

**說明：**解鎖成就條件：需要外部API呼叫以解鎖

**示例：**

- 呼叫解鎖 id 為 2 的解鎖條件：[lifeup://api/unlock_condition?id=2](lifeup://api/unlock_condition?id=2)

| 引數 | 含義   | 取值          | 示例 | 是否必須 | 備註                                          |
| ---- | ------ | ------------- | ---- | -------- | --------------------------------------------- |
| id   | 條件id | 大於 0 的數字 | 2    | 是       | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |

<br/>

### 完成 / 領取成就

?> 該 API 於 v1.105.1 版本更新引入。

**方法名：**complete_achievement

**說明：**完成手動成就並領取獎勵；或領取已解鎖自動成就的獎勵。行為與 App 內點選完成勾選 / 領取獎勵按鈕一致。

**示例：**

- 完成或領取 id 為 1 的成就：[lifeup://api/complete_achievement?id=1](lifeup://api/complete_achievement?id=1)

`/info` → `capabilities` → `achievement.claim_only` → `lifeup://api/complete_achievement?id=1&claim_only=true`

只想領獎時請用 `claim_only=true`。如果手機未明確宣告支援這項功能，請勿呼叫，舊版可能同時解鎖成就。

> [!WARNING]
> `error_code=claim_unconfirmed` — 領獎狀態儲存失敗，獎勵可能已發放。請先核對獎勵，不要自動重試。

| 引數 | 含義   | 取值          | 示例 | 是否必須 | 備註                                          |
| ---- | ------ | ------------- | ---- | -------- | --------------------------------------------- |
| id   | 成就id | 大於 0 的數字 | 1    | 是       | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |
| claim_only | 只領取獎勵 | true / false | true | 否 | 不會解鎖成就。仍鎖定或沒有待領獎勵時回傳零。省略時沿用下方規則。 |

**返回資料：**

| 欄位名 | 型別 | 說明 | 示例 | 備註 |
| ------ | ---- | ---- | ---- | ---- |
| id     | 數字 | 成就ID | 1 | |
| status | 數字 | 完成後的狀態 | 2 | `0` 未解鎖 · `1` 已解鎖未領獎 · `2` 已解鎖已領獎 |
| claimedCount | 數字 | 本次實際領取次數 | 0 | ≥ 0 |

**注意：**

1. 無解鎖條件的手動成就：未完成時會完成併發放獎勵。
2. 有解鎖條件的自動成就：僅在已解鎖、仍有未領獎勵時發放獎勵；條件未達成會失敗，`error_code` 為 `achievement_not_unlocked`。
3. 已經領完獎勵時呼叫會成功返回，`status=2`，不會重複發獎。
4. 這與 `achievement?unlocked=true` 不同。後者只改解鎖狀態，不發放獎勵。

<br/>

### 設定步數

**方法名：**step

**說明：**設定指定日期的步數，比如可以用於搭配手環+自動化工具錄入步數。並且可以用於修改歷史紀錄。

**示例：**

- 調整GMT+8時區下的2022-10-21的步數為9999步：[lifeup://api/step?count=9999&time=1666282995643](lifeup://api/step?count=9999&time=1666282995643)

| 引數  | 含義                 | 取值                | 示例          | 是否必須 | 備註 |
| ----- | -------------------- | ------------------- | ------------- | -------- | ---- |
| count | 步數                 | 大於或等於 0 的數字 | 9999          | 是       | -    |
| time  | 所屬日期的任意時間戳 | 時間戳（ms）        | 1666282995643 | 是       | -    |

<br/>

### 編輯經驗值

?> 該 API 於 v1.93.0-beta01（502）版本更新引入。

**方法名：**edit_exp

**說明：**該 API 能批次設定屬性的當前經驗值，能直接設定某個經驗值或者某個等級。

**示例：**

> 該 API 會影響資料，為避免誤觸，此處不提供點選跳轉。

- 將【力量】、【學識】屬性的經驗值重置為0：[lifeup://api/edit_exp?skills=1&skills=2&exp=0](lifeup://api/edit_exp?skills=1&skills=2&exp=0)
- 將【魅力】經驗值直接調整為50級：[lifeup://api/edit_exp?skills=3&level=50](lifeup://api/edit_exp?skills=3&level=50)

| 引數   | 含義           | 取值                         | 示例 | 是否必須                               | 備註                                                         |
| ------ | -------------- | ---------------------------- | ---- | -------------------------------------- | ------------------------------------------------------------ |
| skills | 屬性（技能）id | 大於 0 的數字陣列            | 1    | 否                                     | 支援陣列（即&skills=1&skills=2&skills=3）<br/>獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |
| exp    | 設定的經驗值   | 大於或等於 0 的數字（int32） | 9999 | 否<br/>但 exp和 level 必須提供其中一個 |                                                              |
| level  | 設定的等級     | 大於或等於 0 的數字（int32） | 50   | 否<br/>但 exp和 level 必須提供其中一個 | 代表某個等級起始的經驗值<br/>並且會受自定義等級梯度的影響    |

<br/>

### 感想

?> 該 API 於 v1.93.4（536）版本更新引入。

**方法名：**feeling

**說明：**建立或更新感想。

**示例：**

- 建立一個新的感想：[lifeup://api/feeling?content=開心&time=1633036800000](lifeup://api/feeling?content=開心&time=1633036800000)
- 更新特定 id 的感想，並標記為收藏狀態：[lifeup://api/feeling?id=1&is_favorite=true](lifeup://api/feeling?id=1&is_favorite=true)
- 刪除感想：[lifeup://api/feeling?id=1&delete=true](lifeup://api/feeling?id=1&delete=true)

| 引數                     | 含義       | 取值                           | 示例           | 是否必須 | 備註                                                                                                   |
| ------------------------ | ---------- | ------------------------------ | -------------- | -------- | ------------------------------------------------------------------------------------------------------ |
| id                       | 感想記錄id | 大於 0 的數字                  | 1              | 否       | 如果提供，則用於更新特定記錄。刪除時必須提供                                                           |
| content                  | 內容       | 任意文字                       | 快樂           | 否       | 用於建立記錄或更新記錄的內容                                                                           |
| time | 時間戳 | Unix (ms) | 1633036800000 | 否 | 記錄的時間，預設為當前時間 |
| is_favorite              | 是否收藏   | true 或 false                  | true           | 否       | 標記記錄是否為收藏                                                                                     |
| delete                   | 是否刪除   | true 或 false                  | true           | 否       | v1.105.1+。為 true 時軟刪除該感想（與 App 內刪除一致，會清附件）                                       |
| relate_type              | 關聯型別   | 數字 0-3                       | 1              | 否       | 指定記錄的關聯型別<br/>0：任務<br/>1：自定義成就<br/>2：無關聯<br/>3：物品使用                         |
| relate_id | 關聯id | ≥ 0 | 2 | 否 | `relate_type=2` → `0` |
| usage_count | 使用次數 | ≥ 1 | 1 | 否 | 僅當 relate_type 為 3（物品使用）時有效，記錄該物品的使用次數 |
| image_uris               | 圖片 URI   | URI 字串列表                 |                | 否       | 支援本地檔案 URI (file://) 或 遠端網路圖片 (http/https)。支援陣列（如 &image_uris=uri1&image_uris=uri2） |
| image_uris_update_mode | 更新模式   | append 或者 REPLACE | REPLACE | 否       | 僅當更新現有記錄且提供 image_uris 時有效<br/>append：追加圖片<br/>REPLACE：替換現有圖片（預設）        |
| expected_update_time | 更新時間 | Unix (ms) | 1633036800000 | 否 | `/feelings` → `updateTime` |
| expected_revision | 內文與關聯版本 | 文字 | r1 | 否 | `/feelings` → `revision` |
| expected_image_revision | 附件清單版本 | 文字 | r2 | 否 | `/feelings` → `imageRevision` |
| remove_image_uris | 移除圖片 | URI | content://… | 否 | `/feelings` → `attachments` |

請先確認 `/info` 的 `capabilities` 包含 `feeling.edit_fields`。 建立、更新及刪除皆回傳 `id`。變更 `relate_type` 時須一併傳入 `relate_id`，解除關聯請用 `relate_type=2&relate_id=0`。物品使用感想請填商品 ID。 `type` → `relate_type`, `relateId` → `relate_id`, `usageCount` → `usage_count`.

更新或刪除時，傳入 `id` 及要核對的 `/feelings` 欄位值。時間戳記可能不變，內文及附件的版本各自獨立。任一條件不符時請重新讀取，避免直接覆寫。 `error_code=invalid_parameter`, `error_message` → `feeling_revision_conflict`.

請先確認 `/info` 的 `capabilities` 包含 `feeling.image_patch`。 依 `attachments` 中的 URI 逐一移除，請先做 URL 編碼，每張圖片各傳一次參數。可搭配 `append`，不能搭配取代操作。

為相容舊版，追加圖片請用小寫 `image_uris_update_mode=append`。傳入 `image_uris` 時，指定 `REPLACE` 或省略模式都會取代圖片。新版會拒絕未知模式。核對版本後刪除時，若儲存失敗（`database_error`），感想和圖片都會保留。刪除成功也會保留其他感想仍在使用的圖片。

`image_uris=…&image_uris_update_mode=unknown` → `invalid_parameter`

`lifeup://api/feeling?id=1&relate_type=3&relate_id=42&usage_count=1&expected_revision=r1`

`lifeup://api/feeling?id=1&expected_image_revision=r2&remove_image_uris=content%3A%2F%2Fexample.org%2Fimages%2F7`

<br/>

### 番茄數量

?> 需要 v1.98.0+

**方法名：**tomato

**說明：**調整番茄數量（增加、減少或設定指定數量）

**示例：**

- 增加1個番茄：[lifeup://api/tomato?action=increase&number=1](lifeup://api/tomato?action=increase&number=1)
- 減少2個番茄：[lifeup://api/tomato?action=decrease&number=2](lifeup://api/tomato?action=decrease&number=2)
- 設定番茄數為10：[lifeup://api/tomato?action=set&number=10](lifeup://api/tomato?action=set&number=10)

| 引數   | 含義     | 取值                                           | 示例     | 是否必須 | 備註                                                    |
| ------ | -------- | ---------------------------------------------- | -------- | -------- | ------------------------------------------------------- |
| action | 操作型別 | 以下值之一：<br/>increase<br/>decrease<br/>set | increase | 否       | increase - 增加番茄數（預設）<br/>decrease - 減少番茄數<br/>set - 設定番茄數為指定值 |
| number | 數量     | 整數                                           | 1        | 是       | 根據 action 不同含義不同：<br/>increase/decrease - 增加/減少的數量<br/>set - 設定的目標數量 |

**返回資料：**

| 欄位名   | 型別 | 說明         | 示例 |
| -------- | ---- | ------------ | ---- |
| tomatoes | 整數 | 當前番茄總數 | 10   |

<br/>

### 購買物品

?> 需要 v1.98.0+

**方法名：**purchase_item

**說明：**購買指定的商品

**示例：**

- 購買ID為1的商品：[lifeup://api/purchase_item?id=1](lifeup://api/purchase_item?id=1)
- 購買名稱為"生命藥水"的商品：[lifeup://api/purchase_item?name=生命藥水](lifeup://api/purchase_item?name=生命藥水)
- 購買5個ID為1的商品：[lifeup://api/purchase_item?id=1&purchase_quantity=5](lifeup://api/purchase_item?id=1&purchase_quantity=5)

如果商品配置了 `purchase_limit`，且 `limit_scope` 包含 `purchase`，該介面也會校驗這些限制。

`/info` → `capabilities` → `item.purchase_preview`

`/items` → `maxPurchaseNumber`, `purchaseLimitType`. 預計可購買的數量受餘額、信用額度、庫存與限購規則影響。限購進一步降低上限時才會回傳限制類型。請以實際購買結果為準。

當持有上限決定可購買數量時，預覽會回傳 `purchaseLimitType=30`。購買後會超出持有上限的請求會回傳 `result=6`。

| 引數              | 含義     | 取值              | 示例       | 是否必須 | 備註                            |
| ---------------- | -------- | ----------------- | ---------- | -------- | ------------------------------- |
| id               | 商品ID   | 大於 0 的數字      | 1         | 否*      | id 和 name 必須提供其中一個     |
| name             | 商品名稱 | 任意文字           | 生命藥水   | 否*      | id 和 name 必須提供其中一個     |
| purchase_quantity| 購買數量 | 大於 0 的數字      | 5         | 否       | 預設值為 1                      |

**返回資料：**

| 欄位名 | 型別   | 說明     | 示例            | 備註                    |
| ------ | ------ | -------- | --------------- | ---------------------- |
| itemId | 數字   | 商品ID   | 1               | 僅購買成功時返回        |
| result | 整數   | 結果程式碼 | 0               | 見下方結果程式碼說明      |
| desc   | 文字   | 結果描述 | PurchaseSuccess | 見下方結果程式碼說明      |

**結果程式碼說明：**

| 程式碼 | 描述                        | 說明                          |
| ---- | -------------------------- | ----------------------------- |
| 0    | PurchaseSuccess           | 購買成功                       |
| 1    | DatabaseError             | 資料庫錯誤                     |
| 2    | NotEnoughCoin             | 金幣不足                       |
| 3    | ItemNotFound              | 商品未找到                     |
| 4    | PurchaseAndUseSuccess     | 購買並使用成功                 |
| 5    | PurchaseSuccessAndUseFailure | 購買成功但使用失敗           |
| 6    | NotPurchaseable           | 因商品設定或限制條件而不可購買 |
| 7    | OutOfStock                | 商店庫存不足                   |

<br/>

### 物品合成

?> 需要 v1.98.0+

**方法名：**synthesize

**說明：**使用已有的合成配方合成物品

**示例：**

- 使用ID為1的配方合成一次：[lifeup://api/synthesize?id=1](lifeup://api/synthesize?id=1)
- 使用ID為1的配方合成5次：[lifeup://api/synthesize?id=1&times=5](lifeup://api/synthesize?id=1&times=5)

**廣播行為：**

- 該介面對應的是**配方合成**。
- 當開啟`廣播事件`且配方合成成功後，人升還會額外發送 `app.lifeup.synthesis.complete` 廣播事件。
- 該廣播**不會**用於 `use_item` 中的簡易合成；簡易合成仍然歸屬於 `app.lifeup.item.use`。

| 引數  | 含義     | 取值            | 示例 | 是否必須 | 備註          |
| ----- | -------- | --------------- | ---- | -------- | ------------- |
| id    | 配方ID   | 大於 0 的數字    | 1    | 是       | 合成配方的ID  |
| times | 合成次數 | 大於 0 的數字    | 5    | 否       | 預設值為 1    |

**返回資料：**

| 欄位名           | 型別   | 說明         | 示例            | 備註                |
| --------------- | ------ | ------------ | --------------- | ------------------ |
| formulaId       | 數字   | 配方ID       | 1               |                    |
| result          | 整數   | 結果程式碼     | 0               | 見下方結果程式碼說明  |
| desc            | 文字   | 結果描述     | SynthesisSuccess| 見下方結果程式碼說明  |
| synthesisResults| 文字   | 合成結果列表 | {...}           | 僅合成成功時返回    |

**結果程式碼說明：**

| 程式碼 | 描述                 | 說明         |
| ---- | ------------------- | ------------ |
| 0    | SynthesisSuccess    | 合成成功     |
| 1    | FormulaNotFound     | 配方不存在   |
| 2    | InsufficientMaterials| 材料不足     |
| 3    | DatabaseError       | 資料庫錯誤   |
| 4    | UnknownError        | 其他錯誤     |

<br/>

### 合成配方管理

?> 需要 v1.98.0+

**方法名：**synthesis_formula

**說明：**新建、修改或刪除合成配方

**示例：**

- 建立新配方：[lifeup://api/synthesis_formula?inputItems=%5B%7B%22item_id%22%3A%20296%2C%20%22amount%22%3A%2088%7D%5D&outputItems=%5B%7B%22item_id%22%3A%20295%2C%20%22amount%22%3A%201%7D%5D](lifeup://api/synthesis_formula?inputItems=%5B%7B%22item_id%22%3A%20296%2C%20%22amount%22%3A%2088%7D%5D&outputItems=%5B%7B%22item_id%22%3A%20295%2C%20%22amount%22%3A%201%7D%5D)
  - 這裏的 inputItems 為 `[{"item_id": 296, "amount": 88}]`
  - 這裏的 outputItems 為 `[{"item_id": 295, "amount": 1}]`
- 刪除配方：[lifeup://api/synthesis_formula?id=1&delete=true](lifeup://api/synthesis_formula?id=1&delete=true)

`/info` → `capabilities` → `synthesis_formula.metadata`

一般編輯只需選擇清單、材料、產物和數量。名稱和說明是選填的 API 欄位，不影響合成數量。新版保留未傳欄位，空字串會清除對應文字。舊版請同時傳送兩組物品，原有文字可能被清除。

- `lifeup://api/synthesis_formula?id=1&category=2`
- `inputItems` / `input_items`, `outputItems` / `output_items` → `[{"itemId":1,"itemCount":2}]` = `[{"item_id":1,"amount":2}]`

| 引數        | 含義       | 取值                | 示例                               | 是否必須 | 備註                   |
| ----------- | ---------- | ------------------- | ---------------------------------- | -------- | ---------------------- |
| id          | 配方ID     | 大於 0 的數字       | 1                                  | 否       | 修改或刪除時必須提供   |
| delete      | 是否刪除   | true 或者 false     | true                               | 否       | 僅刪除配方時使用       |
| inputItems | 材料列表 | 商品陣列，格式見下文 | [{"item_id":1,"amount":2}] | 否* | 僅新增時必填 |
| outputItems | 產物列表 | 商品陣列，格式見下文 | [{"item_id":3,"amount":1}] | 否* | 僅新增時必填 |
| category    | 分類ID     | 大於 0 的數字       | 1                                  | 否       | 如不提供，預設為預設清單         |
| name | 配方名稱 | 任意文字 | Tea | 否 | `name=` |
| desc | 配方說明 | 任意文字 | 🍵 | 否 | `desc=` |

!> inputItems 和 outputItems 的格式為 JSON 陣列，每個商品包含 item_id（商品ID）和 amount（數量）兩個欄位，所有商品ID必須存在且數量必須大於0

**返回資料：**

| 欄位名    | 型別   | 說明       | 示例        | 備註               |
| --------- | ------ | ---------- | ----------- | ------------------ |
| formulaId | 數字   | 配方ID     | 1           | 操作成功時返回     |
| result    | 整數   | 結果程式碼   | 0           | 見下方結果程式碼說明 |
| desc      | 文字   | 結果描述   | AddSuccess  | 見下方結果程式碼說明 |

**結果程式碼說明：**

| 程式碼 | 描述         | 說明       |
| ---- | ------------ | ---------- |
| 0    | Success      | 操作成功   |
| 1    | Failed       | 操作失敗   |

<br/>

### 子任務管理

?> 需要 v1.98.0+

**方法名：**subtask

**說明：**新建或編輯子任務

**示例：**

- 為任務ID為1的主任務新增子任務：[lifeup://api/subtask?main_id=1&todo=完成作業](lifeup://api/subtask?main_id=1&todo=完成作業)
- 編輯子任務並設定獎勵：[lifeup://api/subtask?main_id=1&edit_id=2&coin=10&exp=5](lifeup://api/subtask?main_id=1&edit_id=2&coin=10&exp=5)

| 引數          | 含義           | 取值                | 示例      | 是否必須 | 備註                           |
| ------------ | -------------- | ------------------ | --------- | -------- | ------------------------------ |
| main_id      | 主任務ID       | 大於 0 的數字      | 1         | 否*      | main_id、main_gid、main_name 必須提供其中一個 |
| main_gid     | 主任務組ID     | 大於 0 的數字      | 1         | 否*      | main_id、main_gid、main_name 必須提供其中一個 |
| main_name    | 主任務名稱     | 任意文字           | 學習任務   | 否*      | main_id、main_gid、main_name 必須提供其中一個 |
| edit_id      | 編輯的子任務ID | 大於 0 的數字      | 2         | 否*      | 編輯時與 edit_gid、edit_name 必須提供其中一個；新建時無需提供 |
| edit_gid     | 編輯的子任務組ID| 大於 0 的數字     | 2         | 否*      | 編輯時與 edit_id、edit_name 必須提供其中一個；新建時無需提供 |
| edit_name    | 編輯的子任務名稱| 任意文字          | 完成作業   | 否*      | 編輯時與 edit_id、edit_gid 必須提供其中一個；新建時無需提供 |
| todo         | 任務內容       | 任意文字           | 完成作業   | 否       | 新建時必須提供                 |
| remind_time  | 提醒時間       | 時間戳（毫秒）     | 1640995200000 | 否    | 傳入 null 可清除提醒時間       |
| order        | 排序           | 整數              | 1          | 否       | 任務在列表中的排序位置          |
| coin         | 金幣獎勵       | [0, 999999]      | 10         | 否       | 完成任務獲得的金幣數量          |
| coin_var     | 金幣獎勵浮動值 | 整數              | 5          | 否       | 金幣獎勵的浮動範圍             |
| exp          | 經驗值獎勵     | [0, 99999]       | 5          | 否       | 完成任務獲得的經驗值            |
| auto_use_item| 自動使用物品   | true 或者 false   | true       | 否       | 完成任務時是否自動使用物品      |
| item_id      | 物品ID         | 大於 0 的數字     | 1          | 否*      | 與 item_name 必須提供其中一個   |
| item_name    | 物品名稱       | 任意文字          | 生命藥水    | 否*      | 與 item_id 必須提供其中一個     |
| item_amount  | 物品數量       | 大於 0 的數字     | 1          | 否       | 僅在設定物品獎勵時有效          |
| items        | 物品獎勵JSON   | JSON文字          | [{"item_id":1,"amount":1}] | 否 | 可一次性設定多個物品獎勵      |
| coin_set_type| 金幣獎勵型別   | 以下數值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接設定金幣為 value<br/>relative - 在原金幣值的基礎上增加或減少 |
| exp_set_type | 經驗值獎勵型別 | 以下數值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接設定經驗值為 value<br/>relative - 在原經驗值的基礎上增加或減少 |

**返回資料：**

| 欄位名        | 型別   | 說明         | 示例 | 備註             |
| ------------ | ------ | ------------ | ---- | ---------------- |
| main_task_id | 數字   | 主任務ID     | 1    |                  |
| subtask_id   | 數字   | 子任務ID     | 2    |                  |
| subtask_gid  | 數字   | 子任務組ID   | 3    | 可能為空         |

<br/>

### 子任務操作

?> 需要 v1.98.0+

**方法名：**subtask_operation

**說明：**對子任務進行完成、撤銷完成或刪除操作

**示例：**

- 完成子任務：[lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=complete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=complete)
- 刪除子任務：[lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=delete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=delete)
- 撤銷完成子任務：[lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=undo_complete](lifeup://api/subtask_operation?main_id=1&edit_id=2&operation=undo_complete)

| 引數          | 含義           | 取值                | 示例      | 是否必須 | 備註                           |
| ------------ | -------------- | ------------------ | --------- | -------- | ------------------------------ |
| main_id      | 主任務ID       | 大於 0 的數字      | 1         | 否*      | main_id、main_gid、main_name 必須提供其中一個 |
| main_gid     | 主任務組ID     | 大於 0 的數字      | 1         | 否*      | main_id、main_gid、main_name 必須提供其中一個 |
| main_name    | 主任務名稱     | 任意文字           | 學習任務   | 否*      | main_id、main_gid、main_name 必須提供其中一個 |
| edit_id      | 子任務ID       | 大於 0 的數字      | 2         | 否*      | edit_id、edit_gid、edit_name 必須提供其中一個 |
| edit_gid     | 子任務組ID     | 大於 0 的數字      | 2         | 否*      | edit_id、edit_gid、edit_name 必須提供其中一個 |
| edit_name    | 子任務名稱     | 任意文字           | 完成作業   | 否*      | edit_id、edit_gid、edit_name 必須提供其中一個 |
| operation    | 操作型別       | 以下數值其一：<br/>complete<br/>undo_complete<br/>delete | complete | 是 | complete - 完成任務<br/>undo_complete - 撤銷完成<br/>delete - 刪除任務 |

**返回資料：**

| 欄位名        | 型別   | 說明         | 示例 | 備註             |
| ------------ | ------ | ------------ | ---- | ---------------- |
| main_task_id | 數字   | 主任務ID     | 1    |                  |
| subtask_id   | 數字   | 子任務ID     | 2    |                  |
| subtask_gid  | 數字   | 子任務組ID   | 3    | 可能為空         |

<br/>

### 清單管理

?> 需要 v1.98.0+

**方法名：**category

**說明：**新增或編輯各類清單（任務清單、成就清單、商店清單、合成清單）

**示例：**

- 建立任務清單：[lifeup://api/category?type=tasks&name=學習清單](lifeup://api/category?type=tasks&name=學習清單)
- 編輯商店清單：[lifeup://api/category?type=shop&edit_id=1&name=裝備商店&order=1](lifeup://api/category?type=shop&edit_id=1&name=裝備商店&order=1)

| 引數             | 含義           | 取值                | 示例       | 是否必須 | 備註                           |
| --------------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| type            | 清單型別       | 以下數值其一：<br/>tasks<br/>achievements<br/>shop<br/>synthesis | tasks | 是 | tasks - 任務清單<br/>achievements - 成就清單<br/>shop - 商店清單<br/>synthesis - 合成清單 |
| edit_id         | 編輯的清單ID   | 大於 0 的數字      | 1          | 否       | 編輯時必須提供                 |
| name            | 清單名稱       | 任意文字           | 學習清單    | 否       | 新建時必須提供；編輯時可選      |
| order           | 排序           | 整數               | 1          | 否       | 清單在列表中的排序位置          |
| hidden          | 是否隱藏       | true 或者 false    | false      | 否       | 任務=歸檔；商店=商店隱藏；合成=隱藏。成就清單和合成「全部」清單不支援（會報 `unsupported_parameter`）。`false` 為重新顯示 |
| inventory_hidden| 是否在倉庫隱藏 | true 或者 false    | false      | 否       | 僅商店清單支援                 |
| icon_uri        | 圖示URI        | emoji、http(s)、content URI 或空 | 🏆 | 否 | 僅成就清單支援。emoji 儲存為 `emoji_*.webp`。空字串清除圖示。 |
| desc            | 描述           | 任意文字           | 這是描述     | 否      | 僅成就清單支援                 |
| color           | 標籤顏色       | 顏色字串         | #66CCFF     | 否      | 僅任務清單支援；#需要轉義為%23  |

**返回資料：**

| 欄位名 | 型別   | 說明     | 示例 | 備註             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 數字   | 清單ID   | 1000 | 新建或編輯的清單ID |

<br/>

### 成就管理

?> 需要 v1.98.0+

**方法名：**achievement

**說明：**新增或編輯自定義成就和成就子分類

`error_code=save_failed` — 更新或刪除成就失敗。

**示例：**

- 建立一個成就：[lifeup://api/achievement?name=收藏家&desc=收集100個物品&category_id=1](lifeup://api/achievement?name=收藏家&desc=收集100個物品&category_id=1)
  - 你可能需要將`category_id`替換成你實際可用的成就清單 id 以測試該示例
- 建立需要解鎖條件的成就：[lifeup://api/achievement?name=百萬富翁&conditions_json=%5B%7B%22type%22%3A7%2C%22target%22%3A1000000%7D%5D&category_id=1](lifeup://api/achievement?name=百萬富翁&conditions_json=%5B%7B%22type%22%3A7%2C%22target%22%3A1000000%7D%5D&category_id=1)
  - 你可能需要將`category_id`替換成你實際可用的成就清單 id 以測試該示例
  - `conditions_json`編碼前內容為`[{"type":7,"target":1000000}]`
- 編輯現有成就：[lifeup://api/achievement?edit_id=1&name=新成就名稱&exp=100](lifeup://api/achievement?edit_id=1&name=新成就名稱&exp=100)

#### 1. 成就引數

`/info` → `capabilities` → `achievement.condition_ids` / `achievement.secret_masked`

編輯時送出完整條件清單。沿用此成就的唯一條件 ID 且定義不變時保留進度，變更定義或省略 ID 會從零開始。省略清單保留原條件，空陣列會清除全部條件。

- `/achievement_conditions/1` → `_ID` → `id`
- `condition_ids=true` + `conditions_json` → `[{"id":12,"type":7,"target":1000000}]`
- `id ≤ 0` / `id ∉ /achievement_conditions/1` → `invalid_parameter`

`/achievements/{categoryId}` → `secret`, `secretMasked`, `color`, `skills`, `exp`, `coin`, `coinVariable`, `items`, `autoUseItem`, `writeFeeling`, `unclaimedCount`. 秘密成就鎖定時會隱藏內容和獎勵，不會回傳條件。只有將未解鎖的秘密成就改名為 `???` 時才需要 `manage_secret=true`。此參數不會顯示原始內容。

- `secretMasked=1` → `name="???"`, `progress=0`, `items=[]`, `unclaimedCount=0`
- `secretMasked=1` + `name=???` → `secret_achievement_masked`

| 引數          | 含義           | 取值                | 示例     | 是否必須 | 備註                           |
| ------------ | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| edit_id      | 編輯的成就ID   | 大於 0 的數字      | 1        | 否       | 編輯時必須提供                 |
| is_subcategory| 是否為子分類   | true 或者 false    | false    | 否       | 預設為 false                   |
| name         | 成就名稱       | 任意文字           | 收藏家    | 否*      | 新建時必須提供                 |
| desc         | 成就描述       | 任意文字           | 收集100個物品 | 否    |                               |
| icon_uri     | 圖示           | emoji、http(s)、content URI 或空 | 🏆 | 否 | 不是 `icon`。可直接傳 emoji。空字串清除圖示。 |
| order        | 排序           | 整數              | 1         | 否       | 在列表中的排序位置              |
| category_id  | 所屬分類ID     | 大於 0 的數字      | 1         | 否*      | 建立子分類時必須提供            |
| unlocked     | 是否解鎖       | true 或者 false    | true      | 否       | true-立即解鎖<br/>false-重置為未解鎖 |
| unlock_time  | 解鎖時間       | 時間戳（毫秒）     | 1640995200000 | 否   | 僅當成就已解鎖時有效           |
| delete       | 是否刪除       | true 或者 false    | false     | 否       |                                |
| secret       | 是否為隱藏成就 | true 或者 false    | false     | 否       |                                |
| manage_secret | 編輯隱藏內容 | true / false | true | 否 | `secret_achievement_masked` |
| write_feeling| 是否記錄感想   | true 或者 false    | false     | 否       |                                |
| color        | 標題顏色       | 顏色字串         | #66CCFF   | 否       | #需要轉義為%23                  |
| auto_use_item| 自動使用物品   | true 或者 false    | false     | 否       |                                |
| skills       | 技能ID         | 大於 0 的數字陣列   | 1         | 否       | 支援陣列（如 &skills=1&skills=2）|
| exp          | 經驗值獎勵     | 整數              | 100       | 否       |                                |
| item_id      | 物品ID         | 大於 0 的數字      | 1         | 否*      | 與 item_name 必須提供其中一個   |
| item_name    | 物品名稱       | 任意文字           | 寶箱      | 否*      | 與 item_id 必須提供其中一個     |
| item_amount  | 物品數量       | [1, 99]           | 1         | 否       | 預設為 1                       |
| items        | 物品獎勵JSON   | JSON文字           | [{"item_id":1,"amount":2}] | 否 | 可一次設定多個物品獎勵，格式見下文 |
| conditions_json | 解鎖條件JSON | JSON文字          | [{"type":7,"target":1000000}] | 否 | 設定解鎖條件，格式見下文 |
| condition_ids | 依條件 ID 編輯 | true / false | true | 否 | `conditions_json` |
| coin         | 金幣獎勵       | [0, 999999]      | 10         | 否       | 解鎖成就時獲得的金幣數量        |
| coin_var     | 金幣獎勵浮動值 | 整數              | 5          | 否       | 金幣獎勵的浮動範圍             |
| coin_set_type| 金幣獎勵型別   | 以下數值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接設定金幣為 value<br/>relative - 在原金幣值的基礎上增加或減少 |
| exp_set_type | 經驗值獎勵型別 | 以下數值其一：<br/>absolute<br/>relative | absolute | 否 | absolute - 直接設定經驗值為 value<br/>relative - 在原經驗值的基礎上增加或減少 |

**返回資料：**

| 欄位名 | 型別   | 說明     | 示例 | 備註             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 數字   | 成就ID   | 1000 | 新建或編輯的成就ID |

#### 2. 子分類專用引數

| 引數          | 含義           | 取值                | 示例     | 是否必須 | 備註                           |
| ------------ | -------------- | ------------------ | -------- | -------- | ------------------------------ |
| is_collapsed | 是否摺疊       | true 或者 false    | false    | 否       | 僅適用於子分類                  |

子分類不支援 `icon_uri`（含 emoji），傳入會返回 `unsupported_parameter`。編輯子分類必須帶 `is_subcategory=true`，否則返回 `is_subcategory_required`（不再誤報缺少 `edit_id`）。
**返回資料：**

| 欄位名 | 型別   | 說明     | 示例 | 備註             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 數字   | 成就ID   | 1000 | 新建或編輯的成就ID (子分類) |

#### 3. 解鎖條件型別說明

| 型別程式碼 | 含義               | 是否需要related_id | related_id型別 | target說明        |
| ------- | ------------------ | ---------------- | -------------- | ----------------- |
| 0       | 完成任務次數        | 是              | 任務ID         | 完成次數           |
| 1       | 連續完成任務次數     | 是              | 任務ID         | 連續次數           |
| 3       | 番茄數量           | 否              | -              | 番茄數量           |
| 4       | 使用人昇天數        | 否              | -              | 使用天數           |
| 5       | 被點贊數           | 否              | -              | 點贊數量           |
| 6       | 連續完成天數        | 否              | -              | 連續天數           |
| 7       | 當前金幣數         | 否              | -              | 金幣數量           |
| 8       | 一天內金幣獲得數     | 否              | -              | 金幣數量           |
| 9       | 任務的番茄數        | 是              | 任務ID         | 番茄數量           |
| 10      | 物品購買數         | 是              | 物品ID         | 購買次數           |
| 11      | 物品使用數         | 是              | 物品ID         | 使用次數           |
| 12      | 物品開箱獲得數      | 是              | 物品ID         | 獲得次數           |
| 13      | 技能達到指定等級     | 是              | 技能ID         | 等級數值           |
| 14      | 人生等級           | 否              | -              | 等級數值           |
| 15      | 物品累計獲得數      | 是              | 物品ID         | 獲得總次數         |
| 16      | 物品合成獲得數      | 是              | 物品ID         | 合成獲得次數        |
| 17      | 物品當前擁有數量     | 是              | 物品ID         | 擁有數量           |
| 18      | 任務番茄鍾專注時長   | 是              | 任務ID         | 專注時長(分鐘)      |
| 19      | ATM存款           | 否              | -              | 存款數量           |
| 20      | 外部API           | 否              | -              | 根據API定義        |
| 520     | 每日完成 N 個不同任務 | 否            | -              | 不同任務數（按 groupId 去重；已有型別） |
| 524     | 每日累計完成 N 次任務 | 否            | -              | 當日有效完成記錄總次數（v1.104.4+） |

> 自 v1.104.4 起，型別 `520` 與 `524` 的語義如下：
>
> - 兩者共享相同的完成口徑與本地自然日邊界（`TimeRange.today()`）。
> - 普通任務統計 `COMPLETED`，負面任務統計 `GIVE_UP`。
> - 型別 `520` 按有效 `groupId` 去重（缺失 groupId 時回退到任務記錄 id）。同一無限任務當天多次完成只計 1 個不同任務。
> - 型別 `524` 按有效完成記錄逐行計數。同一無限任務當天完成 5 次則 `completionCount = 5`。
> - 已有 `type=520` 的成就保持不同任務語義，無需遷移。

#### 4. JSON格式說明

##### 解鎖條件 (conditions_json)

類型 `10` 表示購買指定物品的次數。`520` 計算當天完成的不同任務數，`524` 計算當天完成的總次數。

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

##### 物品獎勵 (items)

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

**說明：**新建或編輯自定義技能（屬性）

**示例：**

- 建立一個技能：[lifeup://api/skill?content=程式設計&desc=程式碼能力&color=%23FF6B6B](lifeup://api/skill?content=程式設計&desc=程式碼能力&color=%23FF6B6B)
- 編輯技能經驗值：[lifeup://api/skill?id=1&exp=100](lifeup://api/skill?id=1&exp=100)
- 刪除技能：[lifeup://api/skill?id=1&delete=true](lifeup://api/skill?id=1&delete=true)

`/info` → `capabilities` → `skill.clear_desc` → `lifeup://api/skill?id=1&clear_desc=true`

`/info` → `capabilities` → `skill.include_hidden` → `/skills?include_hidden=true`

包含隱藏屬性，排除已刪除的屬性。將狀態從 1 改成 0 可恢復顯示。 `lifeup://api/skill?id=1&status=0`

| 引數         | 含義           | 取值                | 示例       | 是否必須 | 備註                           |
| ----------- | -------------- | ------------------ | ---------- | -------- | ------------------------------ |
| id          | 技能ID         | 大於 0 的數字      | 1          | 否       | 編輯時必須提供                 |
| content     | 技能名稱       | 任意文字           | 程式設計        | 否*      | 新建時必須提供                 |
| desc        | 技能描述       | 任意文字           | 程式碼能力    | 否       |                               |
| clear_desc | 清除描述 | true / false | true | 否 | 省略或留空會保留原描述，清除時不可同時傳入非空值。 (`desc`) |
| icon        | 圖示           | 任意文字           | 💻         | 否       | 可以使用 emoji                 |
| color       | 顏色           | 顏色字串         | #FF6B6B    | 否       | #需要轉義為%23                 |
| type        | 型別           | 整數               | 0          | 否       |                               |
| order       | 排序           | 整數               | 1          | 否       | 原始混排位置。單獨傳時按該位置落位，並由位置推導最終分組；與 `group_id` 一起傳時，會在目標組內吸附到最接近的合法位置 |
| group_id    | 技能組ID       | 整數               | 10         | 否       | 需要 v1.103.0+；不能小於 `0`，僅 `0` 表示移到未分組區域。單獨傳時：新建技能會追加到目標組尾部，編輯技能若已在該組則儘量保留當前位置，否則移動到組尾；與 `order` 一起傳時以 `group_id` 為主 |
| status      | 狀態           | 整數               | 0          | 否       |                               |
| exp         | 經驗值         | 大於或等於 0 的數字 | 100        | 否       | 技能當前經驗值                 |
| delete      | 是否刪除       | true 或者 false    | false      | 否       | 僅在編輯模式下有效             |

**返回資料：**

| 欄位名 | 型別   | 說明     | 示例 | 備註             |
| ------ | ------ | -------- | ---- | ---------------- |
| id     | 數字   | 技能ID   | 1000 | 新建或編輯的技能ID |

<br/>

### 等級規則 :id=level_define

**方法名：**level_define

**說明：**預覽、切換或取代等級規則

`/info` → `capabilities` → `level_define.source` → `lifeup://api/level_define?query=true&source=custom`

| 引數 | 含義 | 示例 |
| --- | --- | --- |
| query | 唯讀，省略來源時讀取目前的規則。 | true |
| source | `query=true` → `custom` / `builtin` | custom |
| custom | 切換至自訂或內建規則。 | `true` / `false` |
| levels | 儲存並啟用自訂規則，優先於切換選項。區間從 1 開始，不得重疊。空缺沿用前一區間的經驗值，傳送至舊版前請補齊。每級經驗值為正整數，可產生 1 至 10000 級。 | `[{"levelStart":1,"levelEnd":10,"perLevelExp":100}]` |

回傳所讀規則是否為自訂、目前是否啟用自訂規則及區間 JSON。

- `level_define` → `custom`, `activeCustom`, `levels`
- `GET /level_defines?source=builtin` → `custom`, `activeCustom`, `levels`
- ContentProvider → `active_custom`
- `levelStart` / `level_start`, `levelEnd` / `level_end`, `perLevelExp` / `per_level_exp`
- `source` → `invalid_parameter`
- `levels` → `invalid_levels` / `invalid_level_row`
- `error_code=database_error` — 自訂規則或等級表寫入失敗，兩者皆已還原。

<br/>

### 技能組管理 :id=skill_group_management

需要 v1.103.0+

**方法名：**skill_group

**說明：**建立、編輯、刪除技能組，也支援一次性提交技能組與技能的混排排序結果。

**示例：**

- 建立技能組：[lifeup://api/skill_group?content=戰鬥](lifeup://api/skill_group?content=戰鬥)
- 編輯技能組：[lifeup://api/skill_group?id=10&content=戰鬥&order=20&collapsed=true](lifeup://api/skill_group?id=10&content=戰鬥&order=20&collapsed=true)
- 刪除技能組：[lifeup://api/skill_group?id=10&delete=true](lifeup://api/skill_group?id=10&delete=true)
- 混排排序：

```text
lifeup://api/skill_group?sort_json=[{"type":"skill","id":2},{"type":"group","id":10},{"type":"skill","id":3}]
```

| 引數 | 含義 | 取值 | 示例 | 是否必須 | 備註 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| id | 技能組ID | 大於 0 的數字 | 10 | 否* | 編輯或刪除時必須提供 |
| content | 技能組名稱 | 任意文字 | 戰鬥 | 否* | 新建時必須提供 |
| order | 排序值 | 整數 | 20 | 否 | 原始 `orderInCategory`；在技能與技能組的混排列表中必須唯一 |
| collapsed | 摺疊狀態 | true 或 false | true | 否 | 是否摺疊該技能組 |
| delete | 是否刪除 | true 或 false | false | 否 | 僅編輯模式下有效 |
| sort_json | 混排排序節點 | JSON 陣列 | `[{"type":"skill","id":2},{"type":"group","id":10}]` | 否* | 提供後會忽略 CRUD 引數，直接按該排序計劃回寫。支援部分排序：未傳入的節點會保持原相對順序 |

`sort_json` 節點格式：

| 欄位 | 含義 | 取值 |
| ---- | ---- | ---- |
| type | 節點型別 | `skill` / `group` |
| id | 實體 ID | 大於 0 的數字 |

**返回資料：**

| 欄位名 | 型別 | 說明 | 示例 | 備註 |
| ------ | ---- | ---- | ---- | ---- |
| id | 數字 | 技能組ID | 10 | 建立 / 編輯 / 刪除時返回 |
| count | 數字 | 參與排序的節點數量 | 3 | 使用 `sort_json` 時返回 |

<br/>

### 匯出備份

?> 需要 v1.98.0+

**方法名：**export_backup

**說明：** 僅支援 Content Provider。每次匯出獨立的 ZIP，僅授權實際呼叫端讀取，無法用 `callingPackage` 指定接收者。請儘快複製檔案。

`error_code=backup_failed` — 備份建立失敗，不會回傳 `backup_file_uri`。

| 引數          | 含義           | 取值            | 示例  | 是否必須 | 備註                                           |
| ------------- | -------------- | --------------- | ----- | -------- | ---------------------------------------------- |
| withMedia     | 是否包含媒體檔案 | true 或者 false | true  | 否       | 是否在備份中包含媒體檔案（圖片、音效等）<br/>預設為 true |
| includeAccountSensitiveInfo | 包含帳號敏感資訊 | boolean | false | 否 | 預設值 `true` |
| includeEmojiImages | 包含表情圖片 | boolean | true | 否 | 預設值 `false`, `withMedia=true` |

請先確認 `/info` 的 `capabilities` 包含 `backup.options`。 預設包含帳號敏感資訊。若要排除，請明確傳入小寫 `false`，並核對回傳的實際選項。舊版可能忽略新參數。關閉媒體後不會包含表情圖片。

`lifeup://api/export_backup?withMedia=true&includeAccountSensitiveInfo=false&includeEmojiImages=true`

**返回資料：**

| 欄位名          | 型別   | 說明                 | 示例                                          |
| --------------- | ------ | -------------------- | --------------------------------------------- |
| backup_file_uri | 文字 | 備份檔案的 URI 地址 | content://net.sarasarasa.lifeup.provider/cache/LifeUpExport-123.zip |
| withMedia | boolean | 是否包含媒體檔案 | true |
| includeAccountSensitiveInfo | boolean | 包含帳號敏感資訊 | false |
| includeEmojiImages | boolean | 包含表情圖片 | true |

<br/>

### 應用設定

?> 需要 v1.98.0+

**方法名：**app_settings

**說明：**調整應用的介面設定

**示例：**

- 啟用簡潔模式：[lifeup://api/app_settings?is_enable_compact_mode=true](lifeup://api/app_settings?is_enable_compact_mode=true)
- 啟用 Material You 主題：[lifeup://api/app_settings?is_enable_material_you=true](lifeup://api/app_settings?is_enable_material_you=true)
- 更改設定並立即重啟介面：[lifeup://api/app_settings?is_enable_compact_mode=true&restart_activities=true](lifeup://api/app_settings?is_enable_compact_mode=true&restart_activities=true)

| 引數                    | 含義              | 取值            | 示例  | 是否必須 | 備註                           |
| ---------------------- | ----------------- | --------------- | ----- | -------- | ------------------------------ |
| is_enable_compact_mode | 是否啟用簡潔模式   | true 或者 false | true  | 否       | 精簡介面元素                    |
| is_enable_material_you | 是否啟用Material You| true 或者 false | true  | 否       | 啟用 Material You 主題          |
| restart_activities     | 是否重啟介面       | true 或者 false | true  | 否       | 立即應用介面更改                |
| broadcast_event        | 人升實驗「廣播事件」 | true 或者 false | true  | 否       | 預設關閉。與設定 → 實驗中的開關相同 |
| exp_punishment_factor | 經驗懲罰係數 | float [0, 10] | 0.2 | 否 | 預設值 0.2 |
| coin_punishment_factor | 金幣懲罰係數 | float [0, 10] | 0 | 否 | 預設值 0 |

所有參數通過驗證後才會寫入。係數必須是有限數值，超出範圍時會以 0 或 10 儲存。

`lifeup://api/query?key=punishment` → `exp_factor`, `coin_factor`

**返回資料：**

| 欄位名 | 型別   | 說明     | 示例 | 備註             |
| ------ | ------ | -------- | ---- | ---------------- |
| result | 整數   | 結果程式碼 | 0    | 0 表示設定成功   |

<br/>

### 簡單查詢

!> 此處的功能是用於搭配自動化工具/二次開發的。如果你需要查詢完整的資料列表，可以參考我們的 LifeUp SDK、《雲人升》、《人升桌面端》。

**方法名：**query

**說明：**查詢引數

`error_code=provider_only` — `query?key=profile` 僅支援透過已授權的 ContentProvider 呼叫。

**版本：**需要 v1.90.2

**示例：**

- 查詢當前金幣數：[lifeup://api/query?key=coin](lifeup://api/query?key=coin)
- 查詢廣播事件開關：[lifeup://api/query?key=broadcast](lifeup://api/query?key=broadcast) → `{enabled}`

| 引數        | 含義       | 取值                                                         | 示例 | 是否必須                        | 備註                                                         |
| ----------- | ---------- | ------------------------------------------------------------ | ---- | ------------------------------- | ------------------------------------------------------------ |
| key         | 查詢的型別 | 僅限以下數值其一：<br/>coin<br/>atm<br/>item<br/>item_id_list<br/>tomato<br/>task<br/>broadcast<br/>achievement<br/>credit_limit<br/>punishment<br/>capabilities<br/>profile | coin | 是                              | coin - 當前金幣數<br/>atm - 當前 ATM 存款<br/>item - 指定 `itemId` 的商品資訊<br/>item_id_list - 指定`categoryId`的商品id列表<br/>tomato - 番茄資料<br/>task - 任務資訊(v1.101.0+)<br/>broadcast - 實驗「廣...
| achievement_id | 成就 ID | 整數 | 12 | 僅限 `key=achievement` | > 0 |
| item_id     | 商品id     | 大於 0 的數字                                                | 1    | 當 key 為 item 時，必須         | 查詢的商品 id                                                |
| category_id | 清單id     | 大於或者等於 0 的數字                                        | 1    | 當 key 為 item_id_list 時，必須 | 只有當key為`item_id_list`時需要，代表查詢的清單 id           |
| task_id / taskId | 任務 ID | 大於 0 的數字 | 1 | 當 key 為 task 時，三選一* | 查詢的任務 ID |
| task_gid / taskGid / task_group_id / taskGroupId | 任務組 ID | 大於 0 的數字 | 1 | 當 key 為 task 時，三選一* | 查詢的任務組 ID |
| task_name / taskName | 任務名稱 | 任意文字 | 學習 | 當 key 為 task 時，三選一* | 模糊匹配任務名稱 |
| withSubTasks | 是否包含子任務 | true 或 false | true | 否 | 僅 key 為 task 時可用，預設為 true |

透過已授權的 ContentProvider 呼叫 `lifeup://api/query?key=capabilities`，即可取得手機支援的功能。`capabilities` 會以 JSON 陣列文字回傳。使用雲人升時請以 `/info` 為準。

透過已授權的 ContentProvider 呼叫 `lifeup://api/query?key=profile`，可取得目前存檔的 UUID（`profile_id`）。也可以傳入正整數 `item_id`，如有對應資料，還會傳回 `item_name` 和 `item_created_at`（Unix 時間戳記，單位為毫秒）。

`lifeup://api/query?key=achievement&achievement_id=12`

- `achievement_id`, `name`, `desc`, `progress`, `status`, `unlocked_time`, `color`, `secret`, `secretMasked`, `unclaimedCount`, `exp`, `coin`, `coinVariable`, `items` (JSON 陣列文字). 秘密成就尚未解鎖時，`secretMasked=true`。請勿將佔位內容寫回。
- 僅在可查看內容時回傳 — `skills` (JSON 陣列文字), `autoUseItem`, `writeFeeling`.
- `key=credit_limit` → `value`. `key=punishment` → `exp_factor`, `coin_factor`.

**`key=task` (ContentProvider)** — 已授權的任務查詢也可回傳下列編輯欄位。省略的選填值代表未提供。

- `taskType`, `currentCycle`, `isAutoStart`, `startAtDeadline`, `isTeamTask`, `isFrozen`, `importance`, `difficulty`, `autoUseItem`, `writeFeelings`.
- `countProgressCurrent`, `countProgressTarget`, `isAffectShopReward`, `enableProportionalSettlement`, `expectedFocusMinutes`.
- `reminderBeforeStartMillis`, `reminderBeforeDeadlineMillis`.
- `repeatEndMode` (`COUNT`, `DATE`), `repeatEndBehavior` (`TERMINATE`, `FREEZE`), `repeatEndTargetCycleCount`, `repeatEndDateMillis`, `repeatEndInclusive`.

**返回值：**

當查詢 coin/atm 時:

| 引數  | 含義           | 取值 | 示例 | 是否必須 | 備註 |
| ----- | -------------- | ---- | ---- | -------- | ---- |
| value | 查詢返回的數值 | 數字 | 1000 | 是       |      |

當查詢 item 時:

| 引數             | 含義         | 取值     | 示例      | 是否必須 | 備註                           |
| ---------------- | ------------ | -------- | --------- | -------- | ------------------------------ |
| item_id          | 商品id       | 數字     | 1         | 是       | -                              |
| name             | 名稱         | 任意文字 | 商品      | 是       | -                              |
| desc             | 描述         | 任意文字 |           | 否       | -                              |
| icon             | 圖示         | 任意文字 |           | 否       | -                              |
| category_id      | 類別id       | 數字     |           | 否       | -                              |
| stock_number     | 庫存數量     | 數字     | -         | 是       | -1代表無限庫存                 |
| own_number       | 倉庫擁有數   | 數字     | 10        | 是       | -                              |
| price            | 價格         | 數字     | 100       | 是       | -                              |
| order            | 排序依據     | 數字     | 100       | 是       | 自定義排序時的權重值           |
| disable_purchase | 是否禁止購買 | true 或 false | true | 是 | -                              |
| purchase_limit   | 限制規則     | JSON文字 | [{"limitType":0,"limitNumber":5}] | 是 | 當前商品的限制列表 |
| limit_scope      | 限制作用範圍 | purchase / use / both | use | 是 | 以 API 文字值返回 |
| title_color_string | 標題顏色 | string | #66CCFF | 是 |  |
| action_text | 使用按鈕文字 | string | "" | 是 |  |
| unlist | 已下架 | boolean | false | 是 |  |
| disable_use | 禁止使用 | boolean | false | 是 |  |

當查詢 item_id_list 時:

| 引數     | 含義                            | 取值   | 示例    | 是否必須 | 備註 |
| -------- | ------------------------------- | ------ | ------- | -------- | ---- |
| item_ids | 查詢返回的商品id陣列,以`,`分隔 | 字串 | 1,2,3,4 | 是       |      |

當查詢 tomato 時:

| 引數      | 含義         | 取值 | 示例 | 是否必須 | 備註 |
| --------- | ------------ | ---- | ---- | -------- | ---- |
| total     | 總番茄數量   | 數字 | 100  | 是       |      |
| available | 可用番茄數量 | 數字 | 50   | 是       |      |
| exchanged | 已兌換番茄數量 | 數字 | 50   | 是       |      |

當查詢 task 時 (v1.101.0+):

| 引數           | 含義             | 取值      | 示例 | 是否必須 | 備註                           |
| -------------- | ---------------- | --------- | ---- | -------- | ------------------------------ |
| _ID            | 任務ID           | 數字      | 1    | 是       | -                              |
| _GID           | 任務組ID         | 數字      | 1    | 是       | -                              |
| name           | 任務名稱         | 文字      | 學習 | 是       | -                              |
| notes          | 備註             | 文字      | -    | 否       | 可能為空                       |
| status         | 任務狀態         | 數字      | 0    | 是       | 0=未完成, 1=已完成             |
| startTime      | 開始時間         | 數字      | -    | 是       | Unix時間戳(毫秒)               |
| deadline       | 截止時間         | 數字      | -    | 否       | Unix時間戳(毫秒),可能為空      |
| remindTime     | 提醒時間         | 數字      | -    | 否       | Unix時間戳(毫秒),可能為空      |
| frequency      | 重複頻率         | 數字      | -    | 是       | -                              |
| weekdays       | 每週幾           | 文字      | 1,3,5 | 否      | v1.106.0+；非每週幾為空字串。1=週一 … 7=週日 |
| exp            | 經驗值獎勵       | 數字      | -    | 是       | -                             |
| skillIds       | 技能ID列表       | JSON文字  | -    | 是       | JSON陣列格式                   |
| coin           | 金幣獎勵         | 數字      | -    | 否       | 可能為空                       |
| coinVariable   | 隨機金幣獎勵     | 數字      | -    | 否       | 可能為空                       |
| itemId         | 第一個獎勵物品ID | 數字      | -    | 否       | 可能為空                       |
| itemCount      | 第一個獎勵物品數量 | 數字    | -    | 否       | 當itemId存在時返回             |
| items          | 物品獎勵列表     | JSON文字  | -    | 是       | JSON陣列格式                   |
| words          | 完成勵志語       | 文字      | -    | 否       | 可能為空                       |
| categoryId     | 分類ID           | 數字      | -    | 否       | 可能為空                       |
| order          | 排序             | 數字      | -    | 是       | -                              |
| name_extended  | 副檔名稱         | 文字      | -    | 是       | 與name相同                     |
| subTasks       | 子任務列表       | JSON文字  | -    | 是       | JSON陣列格式,見下文說明        |

**子任務(subTasks)欄位說明:**

`subTasks` 欄位是一個JSON陣列,每個元素包含以下欄位:

- `id`: 子任務ID
- `gid`: 子任務組ID
- `todo`: 子任務內容
- `status`: 子任務狀態(0=未完成, 1=已完成)
- `remindTime`: 提醒時間(Unix時間戳,毫秒)
- `exp`: 經驗值獎勵
- `coin`: 金幣獎勵
- `coinVariable`: 隨機金幣獎勵
- `items`: 物品獎勵列表
- `order`: 排序
- `autoUseItem`: 是否自動使用物品

> [!NOTE]
> 上表為經 **URL Scheme Activity** 的 `query` 與**廣播 extras** 返回值，**不含** `effects`、`background`，以免洩露本地圖片位址。授權 Content Provider、Cloud、`detail=true` 的 MCP 讀數見下節。

### 授權讀數：`effects` 與任務背景 :id=authorized-read-effects-background

需要 App **v1.109.6+** 及已更新的 Cloud/SDK。

| 讀數路徑 | 商品 `effects` | 任務 `background` |
| -------- | -------------- | ----------------- |
| 授權 Content Provider（`query` 且 `key=item` / `key=task`） | JSON 字串 `[{type,info}]`，與 `item` 寫入相同 | JSON 字串 `{"url","alpha","enableOutline","useLightRemarkTextColor"}`；僅**當前任務自訂背景**，不含全域/歷史背景 |
| Cloud `GET /items`、`GET /tasks` 的 `data` 元素 | 結構化陣列/物件（非嵌套字串） | 同上 |
| 欄位缺失或為 `null` | **無法取得**（舊版或未匯出），不等於空清單 | 舊版或匯出限制可能導致無法取得 `background`；**不能**據此判定任務沒有自訂背景 |
| `[]`（僅 effects） | 無使用效果 | — |

**圖示與背景 URL**

- 本地 `content://` 等 URI：經 Cloud 展示請用 `GET /files/{encodeURIComponent(uri)}`；`https://` 等遠端連結可直接展示。
- 啟用 Cloud 令牌時，`Authorization` **僅傳送給 Cloud**，不得轉發給第三方圖床；展示連結不含令牌，**不能**作為 `item` / `edit_task` 的寫入參數。
- MCP 在 `detail=true` 時返回 `effects`、`background`，並附加展示欄位 **`iconUrl` / `backgroundUrl`**；預設精簡列表不含這些欄位。HTTP 完整欄位見 [介面參考](/guide/api-reference)。

- 授權讀到的效果 `info`、部分背景 URL 可能含私密查詢參數；請勿對外分享或在不可信環境自動請求。

**授權讀數補充（v1.109.6+）：** 授權 `query` `key=task` 與 `/tasks` 另含 `schemeFrequency`（可回寫重複規則；艾賓浩斯為 `-3`，只讀 `frequency` 在相容情境下仍可能為 `1`）。

**編輯補充：** 獎勵寫入可用 `amount`，與讀取名 `itemCount` 等價。編輯任務/子任務/成就時，引用不存在的商品 ID、非法成就條件或技能集合會被拒絕；顯式空陣列可清空對應集合。計數類目標的 `target_times` 須為正整數。

<br/>

### 查詢屬性狀態 :id=query_skill

!> 此處的功能是用於搭配自動化工具/二次開發的

**方法名：**query_skill

**說明：**查詢指定技能的基礎資訊、原始排序欄位，以及等級/經驗值資料。

可以由於自動化工具獲取等級，自定義開發屬性小部件等。

**版本:**需要 v1.90.6

**示例：**

- 查詢力量屬性：[lifeup://api/query_skill?id=1](lifeup://api/query_skill?id=1)

| 引數 | 含義             | 取值        | 示例 | 是否必須 | 備註                                          |
| ---- | ---------------- | ----------- | ---- | -------- | --------------------------------------------- |
| id   | 技能（屬性）的id | 大於0的數字 | 1    | 是       | 獲取方式請檢視上文 「基礎知識 - 人升資料 ID」 |

**返回值：**

| 引數                 | 含義                         | 取值   | 示例  | 是否必須 | 備註 |
| -------------------- | ---------------------------- | ------ | ----- | -------- | ---- |
| id                   | 技能ID                       | 數字   | 1     | 是       | `query_skill` 於 v1.103.0+ 增加返回 |
| name                 | 屬性名稱                     | 字串 | 力量  | 是       | -    |
| order                | 原始排序值                   | 數字   | 20    | 是       | v1.103.0+ 新增；`orderInCategory` |
| group_id             | 技能組ID                     | 數字   | 10    | 是       | v1.103.0+ 新增；未分組時返回 `0` |
| status               | 狀態                         | 數字   | 0     | 是       | v1.103.0+ 新增；`0` = 正常，`1` = 隱藏 |
| level                | 等級                         | 數字   | 10    | 是       | -    |
| total_exp            | 總經驗值                     | 數字   | 10000 | 是       | -    |
| until_next_level_exp | 升到下一級所需的經驗值       | 數字   | 99    | 是       | -    |
| current_level_exp    | 超過當前等級的已獲得的經驗值 | 數字   | 1000  | 是       | -    |

<br/>

### 查詢技能組 :id=query_skill_group

需要 v1.103.0+

**方法名：**query_skill_group

**說明：**查詢單個技能組，並返回原始排序值與摺疊狀態。

**示例：**

- 查詢技能組：[lifeup://api/query_skill_group?id=10](lifeup://api/query_skill_group?id=10)

| 引數 | 含義 | 取值 | 示例 | 是否必須 | 備註 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| id | 技能組ID | 大於 0 的數字 | 10 | 是 | - |

**返回值：**

| 引數 | 含義 | 取值 | 示例 | 是否必須 | 備註 |
| ---- | ---- | ---- | ---- | -------- | ---- |
| id | 技能組ID | 數字 | 10 | 是 | - |
| content | 技能組名稱 | 字串 | 戰鬥 | 是 | - |
| order | 原始排序值 | 數字 | 20 | 是 | `orderInCategory` |
| collapsed | 摺疊狀態 | 字串 | true | 是 | 以 `true` / `false` 文字返回 |

<br/>

<br/>

### 特殊介面

#### 隨機

?> 該 API 於 v1.93.0-beta02 釋出。

**方法名：**random

**說明：**簡單的隨機介面，可以隨機觸發多個 API 中的其中一個。

**示例：**

- 同等機率隨機顯示`石頭`、`剪刀`、`布`：[lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布](lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布)

- 90%機率顯示`石頭`、5%機率`剪刀`、5%機率`布`，：[lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布&weight=90&weight=5&weight=5](lifeup://api/random?api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D剪刀&api=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D布&weight=90&weight=5&weight=5)

| 引數   | 含義       | 取值        | 示例                                   | 是否必須 | 備註                                                         |
| ------ | ---------- | ----------- | -------------------------------------- | -------- | ------------------------------------------------------------ |
| api    | 隨機的 API | 任意文字    | lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D石頭 | 是       | 支援陣列形式呼叫（即可以存在多個api引數，見上述例子）        |
| weight | 比重       | 大於0的數字 | 1                                      | 否       | 支援陣列形式呼叫<br/><br/>如果不指定比重，預設比重都一樣（機率同等均等）。<br/>如果指定比重，會按順序分配：如第一個weight分配到第一個api引數。<br/><br/>**請確保weight引數的數量與 api 引數的數量一致，否則可能會不生效。** |

<br/>

#### 彈窗

**方法名：**confirm_dialog

**說明：**彈出一個選擇彈窗，可以自定義標題、文字、積極按鈕、消極按鈕。點選按鈕時也可以呼叫其他介面。

**示例：**

- [lifeup://api/confirm_dialog?title=你相信愛嗎&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D相信&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D不相信](lifeup://api/confirm_dialog?title=你相信愛嗎&positive_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D相信&negative_action=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D不相信)

- 其他使用場景：

  獎勵二選一

  分支選擇

| 引數            | 含義               | 取值            | 示例                                         | 是否必須 | 備註                                                         |
| --------------- | ------------------ | --------------- | -------------------------------------------- | -------- | ------------------------------------------------------------ |
| title           | 彈窗標題           | 任意文字        | 標題                                         | 是       | -                                                            |
| message         | 彈窗詳細描述       | 任意文字        | 這是彈窗內容                                 | 否       | -                                                            |
| positive_text   | 積極按鈕文案       | 任意文字        | 確定                                         | 否       | -                                                            |
| negative_text   | 消極按鈕文案       | 任意文字        | 拒絕                                         | 否       | -                                                            |
| neutral_text    | 中性按鈕文案       | 任意文字        | 說明                                         | 否       | -                                                            |
| positive_action | 積極按鈕的連結響應 | URL（其他介面） | lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D你點了確定 | 否       | 實際上就是彈出訊息介面經過轉義的文字。轉義規則可參考`基礎知識-轉義`。 |
| negative_action | 消極按鈕的連結響應 | URL（其他介面） | 同上                                         | 否       | 同上                                                         |
| neutral_action  | 中性按鈕的連結響應 | URL（其他介面） | 同上                                         | 否       | 同上                                                         |
| cancel_action   | 取消彈窗的連結響應 | URL（其他介面） | 同上                                         | 否       | 「取消」指的是                                               |

<br/>

#### 空介面

**方法名：**placeholder

**說明：**該介面自身不處理任何邏輯，但你可以搭配 callback、broadcast 使用。

**示例：**

- [lifeup://api/placeholder?broadcast=app.lifeup.item.rest](lifeup://api/placeholder?broadcast=app.lifeup.item.rest)

#### 變數佔位符

「人升」提供了對引數的使用者介入處理手段。

| 佔位符                              | 含義                                                         | 示例                                                         |
| ----------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [$text\|標題]                       | 文字佔位符                                                   | [$text\|輸入任務名稱]                                        |
| [$number\|標題]                     | 數字佔位符（不含小數點）                                     | [$number\|輸入價格]                                          |
| [$number\|標題\|signed]            | 數字佔位符（不含小數點），並顯示正負符號                     | [$number\|輸入價格\|signed]                                  |
| [$decimal\|標題]                    | 數字佔位符（含小數點）                                       | [$decimal\|輸入ATM利率]                                       |
| [$decimal\|標題\|signed]           | 數字佔位符（含小數點），並顯示正負符號                       | [$decimal\|輸入ATM利率\|signed]                                |
| [$item]                             | 選擇商品，將被替換為商品id                                   | [$item]                                                      |
| [$task_category]                    | 選擇任務清單，將被替換為任務清單id                           | [$task_category]                                             |
| [$time\|錨定時間\|偏移毫秒（可選）] | 時間佔位符<br/><br/>其中錨定時間的取值有：<br/>`current`、`today`、`this_monday`、`last_monday`、`this_month`、`last_month`、`this_year`、`last_year`<br/><br/>偏移毫秒應該為整數，預設為 0 毫秒 | 今天0點：[$time\|today]<br/>明天0點：[$time\|today\|86400000] |
| [$random_number\|最小值\|最大值]    | 隨機數字佔位符（不含小數點）                                 | [$random_number\|0\|3000]                                    |
| [$random_decimal\|最小值\|最大值]   | 隨機數字佔位符（含小數點）                                   | [$random_decimal\|1.0\|2.0]                                  |

**示例1：使用時，選擇物品降價1金幣**

比如當你設定為某個商品降價的 api 後，**可能希望在呼叫的時候，再允許使用者選擇指定商品。**而非呼叫時就指定 id。

以下 api 只能讓 id 為 1 的商品降價 1 金幣：

```url
lifeup://api/item?id=1&set_price=-1&set_price_type=relative
```

只需要將商品 id 修改爲佔位符`[$item]`，就可以實現呼叫的時候，使用者能主動選擇想要降價的商品：

[lifeup://api/item?id=[$item|請選擇你想要降價1金幣的商品]&set_price=-1&set_price_type=relative](lifeup://api/item?id=[$item|請選擇你想要降價1金幣的商品]&set_price=-1&set_price_type=relative)

**示例2：任務模板，只需要輸入任務名稱和選擇清單，即可建立提前設定好的獎勵模板**

[lifeup://api/add_task?todo=[$text|輸入任務名稱]&notes=這是個任務的獎勵模板&coin=10&coin_var=10&exp=2048&skills=1&skills=2&skills=3&category=[$task_category]](lifeup://api/add_task?todo=[$text|輸入任務名稱]&notes=這是個任務的獎勵模板&coin=10&coin_var=10&exp=2048&skills=1&skills=2&skills=3&category=[$task_category])

<br/>

#### 結束回撥

所有介面你都可以加上`callback`引數，實現呼叫後回撥該`URL`的處理。

這也可以用於拼接多個介面，比如想要實現跳轉後提示激勵語：

lifeup://api/goto?page=lab + lifeup://api/toast?text=callback

可以使用`callback`引數，參考上文**基礎知識-轉義**，就可以寫出這種的處理：

[lifeup://api/goto?page=lab&callback=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D測試callback](lifeup://api/goto?page=lab&callback=lifeup:%2F%2Fapi%2Ftoast%3Ftext%3D測試callback)

當然，你也完全可以為一個商品新增多個連結來實現該效果。

該回調更多是用於：

A應用 -> 人升 -> A應用

或

A應用 -> 人升 -> B應用

<br/>

#### Broadcast 廣播返回值

!> 此處的功能是用於搭配自動化工具/二次開發的，有一定門檻。

增加這個引數，可以將 API 原本的返回值也透過廣播發送出去。以便 Tasker 等自動化工具能夠接收到。

broadcast 的數值相當於 Tasker 中的「收到的意圖」的操作一欄的數值，你可以填寫任意文字，只要這兩者對應上即可。

**比如 Tasker 使用查詢金幣的 API（[如果你在使用MacroDroid，請檢視這篇教程](https://github.com/Ayagikei/LifeUp/issues/43)）：**

[lifeup://api/query?key=coin](lifeup://api/query?key=coin)

1. 新增 broadcast 引數，讓它能夠廣播返回值到 Tasker，可以是任意文字，比如`app.lifeup.query.coin`。

   [lifeup://api/query?key=coin&broadcast=app.lifeup.query.coin](lifeup://api/query?key=coin&broadcast=app.lifeup.query.coin)

2. 在 Tasker 中新增事件->「收到的意圖」，在操作一欄填寫「app.lifeup.query.coin」

3. 然後可以在 Tasker 中的任務以`%value`變數的方式接收到`value`的返回值。

4. 然後你可以在 Tasker 中判斷金幣數實現各種效果了。（比如根據金幣數更換桌面桌布？）

![](_media/api/broadcast_01.png ':size=30%')

![](_media/api/broadcast_02.png ':size=30%')

![](_media/api/broadcast_03.png ':size=30%')

![](_media/api/broadcast_04.png ':size=30%')

<br/>

---

## 廣播事件通知

!> 此處的功能是用於搭配自動化工具/二次開發的，有一定使用知識和使用門檻。

> 1.90.2 版本我們會以廣播的形式向外部發送人升的各種事件。你可以使用 Tasker 等自動化工具接收這些事件來觸發 Tasker 的動作。

### 啟用

預設廣播事件是關閉的。

你可以在`設定`-`實驗`-`開發者模式`-`廣播事件`啟用它。

### 示例：使用商品更換桌布

1. 新建一個商品，名稱叫做「更換桌布」。
2. 在 Tasker 中，`配置檔案`->`事件`->`系統`->`收到的意圖`，在操作一欄輸入`app.lifeup.item.use`，返回。
3. 點選新建任務，輸入任意名稱（比如更換桌布）。
4. 點選右下角+號新增任務，選擇`任務`->`If`
5. 將條件一欄調整為 `%name = 更換桌布`。
6. 返回，`插入操作`選擇`If`。
7. 再次點選右下角+號新增任務，選擇`顯示`->`設定桌布`
8. （可選）`型別`更換為`全部`
9. 影象一欄，點選🔍圖示，選擇你想要的桌布檔案
10. 退出，檢查是否已經啟用了這個配置。
11. 在`人升`中使用「更換桌布」商品，你應該能成功見到桌布更換了

![](_media/api/broadcast_sample_01.png ':size=30%')

![](_media/api/broadcast_sample_02.png ':size=30%')

![](_media/api/broadcast_sample_03.png ':size=30%')

![](_media/api/broadcast_sample_04.png ':size=30%')

使用`空介面`+`Broadcast 廣播返回值`可以以更簡潔的方式實現這個效果，可以摸索下。

<br/>

### 完成任務

**名稱：**app.lifeup.task.complete

**返回值：**

| 引數        | 含義           | 示例         |
| ----------- | -------------- | ------------ |
| task_id     | 任務id         | 1            |
| task_gid    | 任務組id       | 1            |
| name        | 任務名稱       | 開始使用人升 |
| category_id | 任務所屬清單id | 1            |

### 放棄任務

**名稱：**app.lifeup.task.giveup

**返回值：**

| 引數        | 含義           | 示例            |
| ----------- | -------------- | --------------- |
| task_id     | 任務id         | 1               |
| task_gid    | 任務組id       | 1               |
| name        | 事項名稱       | Getting started |
| category_id | 任務所屬清單id | 1               |

### 逾期任務

**名稱：**app.lifeup.task.overdue

**返回值：**

| 引數      | 含義             | 示例                            |
| --------- | ---------------- | ------------------------------- |
| task_ids  | 任務id**陣列**   | [1, 2, 3]                       |
| task_gids | 任務組id**陣列** | [1, 2, 3]                       |
| names     | 事項名稱**陣列** | [Getting started, Drink Waters] |
| task_ids_json  | 任務id**Json陣列**   | [1, 2, 3]                       |
| task_gids_json | 任務組id**Json陣列** | [1, 2, 3]                       |
| names_json     | 事項名稱**Json陣列** | ["Getting started", "Drink Waters"]                      |

### 解鎖成就

**名稱：**app.lifeup.achievement.unlock

**返回值：**

| 引數           | 含義     | 示例             |
| -------------- | -------- | ---------------- |
| achievement_id | 成就id   | 1                |
| name           | 成就名稱 | 連續使用人升30天 |

### 購買商品

**名稱：**app.lifeup.item.purchase

**返回值：**

| 引數    | 含義     | 示例       |
| ------- | -------- | ---------- |
| item_id | 商品id   | 1          |
| name    | 商品名稱 | 休息10分支 |
| amount  | 購買數量 | 1          |

### 使用商品

**名稱：**app.lifeup.item.use

**說明：**當普通商品使用成功，或透過商品使用流程觸發的簡易合成成功時傳送。

**返回值：**

| 引數    | 含義     | 示例       |
| ------- | -------- | ---------- |
| item_id | 商品id   | 1          |
| name    | 商品名稱 | 休息10分支 |
| amount  | 使用數量 | 1          |
| inventory_record_id | 選填的持久化庫存流水 ID（Long，大於 0 時附帶；可與 `GET /inventory_records` 中 `resCode = 1` 的紀錄對齊補拉或去重；舊版本或無紀錄時省略） | 42 |

### 配方合成完成

> [!NOTE]
> 該廣播事件於 v1.102.8 版本釋出。

**名稱：**app.lifeup.synthesis.complete

**說明：**當一次配方合成成功完成時傳送。

**返回值：**

| 引數         | 含義                         | 示例                                                  |
| ------------ | ---------------------------- | ----------------------------------------------------- |
| formula_id   | 配方id                       | 1                                                     |
| formula_name | 配方名稱                     | 工具箱配方                                            |
| times        | 本次執行次數                 | 3                                                     |
| input_count  | 輸入材料條目數               | 2                                                     |
| output_count | 產物條目數                   | 1                                                     |
| inputs_json  | 本次總消耗材料的 JSON 陣列   | [{"item_id":7,"name":"木材","amount":6}]              |
| outputs_json | 本次總產出結果的 JSON 陣列   | [{"item_id":9,"name":"工具箱","amount":3}]            |

**注意：**

- 僅在配方合成成功後傳送。
- 材料不足、配方不存在、資料庫儲存失敗，或關閉`廣播事件`時，都不會發送該事件。
- 一次 API 呼叫只發送一條事件，即使 `times > 1` 也不會拆分成多條。
- `inputs_json` 和 `outputs_json` 中每個條目都使用如下結構：

```json
{
  "item_id": 7,
  "name": "木材",
  "amount": 6
}
```

- 其中 `amount` 表示**本次執行的總消耗 / 總產出**，不是單次配方量。

### 新增感想

**名稱：**app.lifeup.feelings.add

**返回值：**

| 引數              | 含義                     | 示例                  |
| ----------------- | ------------------------ | --------------------- |
| feelings_id       | 感想id                   | 1                     |
| action_type       | 操作型別                 | add 或 update         |
| content           | 感想內容                 | 今天心情不錯！         |
| create_time       | 建立時間戳               | 1642060800000         |
| relate_type       | 關聯型別                 | 0                     |
| related_id        | 關聯物件id               | 1                     |
| attachments_count | 附件數量                 | 2                     |
| attachments       | 附件陣列                 | ["/path/1", "/path/2"] |

### 等級提升

**名稱：**app.lifeup.level.up

**返回值：**

| 引數     | 含義     | 示例 |
| -------- | -------- | ---- |
| skill_id | 任務id   | 1    |
| name     | 名稱     | 力量 |
| level    | 當前等級 | 2    |

### 等級降低

**名稱：**app.lifeup.level.down

**返回值：**

| 引數     | 含義     | 示例 |
| -------- | -------- | ---- |
| skill_id | 任務id   | 1    |
| name     | 名稱     | 力量 |
| level    | 當前等級 | 2    |

### 商品倒計時

**名稱：**

- 開始：app.lifeup.item.countdown.start
- 停止：app.lifeup.item.countdown.stop
- 完成（正常結束）：app.lifeup.item.countdown.complete

**返回值：**

| 引數      | 含義             | 示例       |
| --------- | ---------------- | ---------- |
| item_id   | 商品id           | 1          |
| name      | 商品名稱         | 學習30分鐘 |
| time_left | 剩餘時間（毫秒） | 30000      |

### 番茄鍾生命週期

?> 該廣播事件於 v1.101.0 版本釋出，提供更豐富的事件資料。

**名稱：**

- 開始：app.lifeup.pomodoro.start
- 暫停：app.lifeup.pomodoro.pause (v1.101.0 新增)
- 停止：app.lifeup.pomodoro.stop
- 完成（正常結束）：app.lifeup.pomodoro.complete

**說明：**當番茄鍾啟動、暫停、停止或完成時，系統會發送相應的廣播事件，攜帶任務資訊、計時狀態等詳細資料。

**返回值：**

| 引數               | 含義                        | 示例                | 備註                                                           |
| ------------------ | --------------------------- | ------------------- | -------------------------------------------------------------  |
| task_id            | 任務ID                      | 1                   | 可選，僅當番茄鐘關聯了任務時存在                                 |
| task_gid           | 任務組ID                    | 1                   | 可選，僅當番茄鐘關聯了任務時存在                                 |
| name               | 任務名稱                    | 學習英語             | 番茄鐘關聯的任務名稱或自定義名稱                                |
| service_type       | 服務型別                    | 0                   | 0=專注，1=短休息，2=長休息                                     |
| service_type_label | 服務型別標籤                | 專注                | 本地化的服務型別文字                                            |
| duration           | 總時長（毫秒）              | 1500000             | 專注或休息的總時長                                              |
| remaining          | 剩餘時長（毫秒）            | 900000              | 當前剩餘的時長                                                  |
| elapsed            | 已用時長（毫秒）            | 600000              | 已經過的時長                                                    |
| start              | 開始時間                    | 1639123456789       | Unix 時間戳（毫秒）                                                |
| event_time         | 事件觸發時間                | 1639123456789       | Unix 時間戳（毫秒）                                                |
| reason             | 停止原因                    | user                | 僅 stop 事件有此欄位，可能值：manual, cancel, complete, auto       |

**停止原因說明：**

`reason` 引數僅在 `app.lifeup.pomodoro.stop` 事件中存在，表示番茄鐘停止的原因：

- `manual`: 使用者手動停止
- `cancel`: 使用者取消
- `complete`: 正常完成（注：完成時也會同時觸發 `app.lifeup.pomodoro.complete` 事件）
- `auto`: 自動停止（如任務刪除等）

### 正計時生命週期 :id=broadcast_positive_timing

> [!NOTE]
> 該組事件對應“正計時”功能，不同於上面的番茄鍾倒計時事件。使用前同樣需要先在 `設定`→`實驗`→`開發者模式`→`廣播事件` 中啟用廣播事件。

**名稱：**

- 開始：app.lifeup.timing.start
- 暫停：app.lifeup.timing.pause
- 完成：app.lifeup.timing.complete
- 放棄：app.lifeup.timing.abandon

**說明：**當正計時開始、暫停、完成或主動放棄時，系統會發送對應廣播。`complete` 表示本次正計時正常完成並寫入記錄，`abandon` 表示本次正計時被主動停止或放棄。

**返回值：**

| 引數    | 含義               | 示例          | 備註                                     |
| ------- | ------------------ | ------------- | ---------------------------------------- |
| task_id | 任務ID             | 1             | 可選，僅當正計時關聯了任務時存在         |
| name    | 任務名稱           | 學習英語      | 正計時關聯的任務名稱或自定義名稱         |
| time    | 已累計時長（毫秒） | 600000        | 當前正計時已累計的總時長                 |
| start   | 開始時間           | 1639123456789 | Unix 時間戳（毫秒）                      |
| end     | 結束時間           | 1639127056789 | 僅 `complete` / `abandon` 事件中存在     |

---

## 聯動

我們非常歡迎其他開發者任何形式的聯動。

### 需要更多 API？

API 功能目前僅經過了一個版本的迭代。

未來我們會持續加入更多的 API，以滿足更多的使用場景。

如果你有需要的 API 場景，可以在 [Github 留下 Issues](https://github.com/Ayagikei/LifeUp/issues/new/choose) 或者我們的 [QQ 頻道](https://ti.qq.com/open_qq/index.html?url=https%3A%2F%2Fqun.qq.com%2Fqqweb%2Fqunpro%2Fshare%3F_wv%3D3%26_wwv%3D128%26appChannel%3Dshare%26inviteCode%3D1W7IRQv%26businessType%3D9%26from%3D246610%26biz%3Dka%23%2Fout)進行留言。

<br/>

### 如何呼叫

#### Android

##### 使用 SDK

請參考：https://github.com/Ayagikei/LifeUp-SDK 的 `core` 模組。

##### 不使用 SDK

```kotlin
    /**
    * 定義一個方法處理 uri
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
        // 然後在合適的地方呼叫即可
        call(context, "lifeup://api/toast?text=你學會了呼叫！&type=1&isLong=true")
        ...
    }
```

<br/>

#### 網頁

網頁呼叫的話，能否觸發也依賴於瀏覽器。常規的瀏覽器如夸克、Chrome、Edge都是可以的。但一些其他的系統內建的瀏覽器，可能會每次彈出時提醒使用者“是否開啟人升”。

如果你是自己開發的內嵌 WebView 應用，需要確保 WebView 能夠處理 lifeup scheme。

如果你想要保證體驗一致的話，可以使用「人升」裡的商品連結效果，並勾選“使用內建瀏覽器”開啟。但由於安全設定，這種方式僅支援 HTTPS 連結（不支援 HTTP）

**HTML**

直接超鏈接跳轉即可

```htm
<a href="lifeup://api/toast?text=你學會了呼叫！&amp;type=1&amp;isLong=true" target="_blank" rel="noopener">點選這裏呼叫</a>
```

**Javascript**

其實也是呼叫超鏈接

```javascript
location.href='lifeup://api/reward?type=coin&content=Wordle沒猜對，安慰獎&number=1'
```

<br/>

### 應用開發者

如果你是應用開發者，且支援與「人升」聯動，實現了有趣的功能和機制。

可以聯絡我們在應用內互相推薦應用。


<br/>

### 網頁開發者

如果你是網頁開發者，開發了呼叫「人升」API 的網頁作品，歡迎在應用內透過商品的形式分享你的作品。

也可以聯絡我們進行互相推薦。

如果你的是靜態網頁，且不熟悉託管，也可以聯絡我們協助託管網頁。

<br/>

### 任意支援 HTTP 協議的程式語言/平臺

詳情請查閱應用內-側邊欄-設定-實驗-《雲人升》。
