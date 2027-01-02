<h1 align="center" padding="100">局域网（API） 桌面端</h1>

在 Windows、Linux 或 macOS 上管理手机里的任务、感想和商店。桌面端通过局域网连接《云人升》。

**请注意：它不是独立运行的完整客户端，需要通过 API 读取你手机中《人升》的离线数据。**

## 桌面端 2.0 开发预览 :id=desktop_preview

> [!NOTE]
> **2.0 仍在开发中，尚未发布。** 专注计时器可在电脑上离线计时，同步和读取数据则需要连接已配对的手机。旧版如需移除任务的重复结束条件，请在手机上操作。

在「设置」中选择语言，重启桌面端后生效。支持跟随系统或手动选择 14 种语言。

左右滑动查看示例，点击图片可放大。

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'上一张';--next:'下一张'">
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/tasks.png" alt="我的任务、清单、截止时间和奖励一目了然。">
    <figcaption>我的任务、清单、截止时间和奖励一目了然。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/steam-use.png" alt="使用 Steam 游戏券前，先核对将要执行的效果。">
    <figcaption>使用 Steam 游戏券前，先核对将要执行的效果。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/steam-editor.png" alt="选择本机的 Steam，再加上 30 分钟倒计时。">
    <figcaption>选择本机的 Steam，再加上 30 分钟倒计时。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/feeling.png" alt="打开感想详情，将感想复制或分享为卡片。">
    <figcaption>打开感想详情，将感想复制或分享为卡片。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/connection.png" alt="自动连接失败时，手动填入《云人升》显示的服务 IP 地址。">
    <figcaption>自动连接失败时，手动填入《云人升》显示的服务 IP 地址。</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### 用一张游戏券启动 Steam :id=desktop_effects

1. 在**商店**新建或编辑一张「Steam 游戏券」，打开**桌面端扩展效果**标签页。
2. 点击**添加效果**，选择**在电脑上启动应用**，指定本机安装的 Steam。再添加**在电脑上启动倒计时**，填入 `30` 分钟。
3. 用上下箭头调整顺序，点击**保存商品**。如果先点**测试**，电脑会立即执行对应动作，但不会消耗游戏券。
4. 购买游戏券后，到**背包**里点击**使用**。在确认窗口核对数量和效果，再点**使用**。手机确认使用成功后，电脑会打开 Steam 并开始倒计时。时间到时，电脑会播放提示音并显示提醒，不会强制退出游戏。

倒计时与手机番茄钟相互独立，计时期间请保持桌面端运行。购买本身不会触发这些动作，一次使用多张券也只执行一遍。

> [!NOTE]
> 设置只保存在这台电脑，按档案和商品区分。请将《人升》和《云人升》更新到支持档案校验的版本。旧版仍可使用基础功能。在手机或另一台电脑上使用物品，不会触发本机动作。**手机端原有效果仍会执行**，请勿在两端重复配置同一个网址。

换成学习券，可以打开本机应用、HTTP(S) 网页、文件或文件夹，也可以通过受支持的应用链接打开 Obsidian 笔记。还可以显示自定义消息、运行 macOS 快捷指令，或向本机回环地址上的 Webhook 发送 HTTP POST 请求。

### 完成任务后 :id=desktop_activity

查看属性等级，或去商店挑选、购买商品。在**感想**里可以查看原图，也可以把记录导出为 Markdown。

**统计概览**按所选日期显示任务完成率和专注时长。人升和云人升支持时，还能看到经验获得与扣除的柱状图、物品来源环形图，以及直接使用、合成耗材和开启宝箱各消耗了多少件物品。累计使用天数和陪伴天数不受日期筛选影响。

在**设置**里可以了解电脑计时和桌面端扩展效果。点击「在 GitHub 查看源码」即可打开公开仓库。你可以在 [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) 许可范围内，请 AI Agent 帮你修改界面或增加统计卡片。打开仓库不会上传人升数据或访问令牌。

读不到数据时，先检查手机和电脑是否连接了同一 Wi-Fi，以及《云人升》是否已开启服务。

<br/>

---



## 下载

### 安装平台

> [!WARNING]
> 使用桌面端前，请确认《云人升》版本为 v2.0.0 及以上。<br/>
> 如果你使用的是中国大陆应用市场分发版本或 GitHub Releases 版本，可在软件 `设置` → `实验` 中更新《云人升》。<br/>
> 如果你使用的是 Google Play 版本，也可直接前往 [Google Play 页面](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) 或 [GitHub Releases 页面](https://github.com/Ayagikei/LifeUp-SDK/releases/latest) 下载。<br/>
> 浏览器安全策略可能会阻止下载。你可能需要手动允许下载可执行文件，或复制链接到其他下载器。

<!-- tabs:start -->

#### **Windows**

- **[Windows 版本](https://lifeupcdnpic.cdn.dfyun.com.cn/download/windows/stable/LifeUp-Desktop-1.2.1-windows.zip)**

> [!TIP]
> Windows SmartScreen 可能提示“无法识别的应用”。<br/>
> 请先确认文件来自官方发布，再点击“更多信息”→“仍要运行”。

#### **Linux**

- 请前往 GitHub Releases 下载：[https://github.com/Ayagikei/LifeUp-Desktop/releases](https://github.com/Ayagikei/LifeUp-Desktop/releases)

#### **macOS**

- 请前往 GitHub Releases 下载：[https://github.com/Ayagikei/LifeUp-Desktop/releases](https://github.com/Ayagikei/LifeUp-Desktop/releases)
- 自 v1.2.0 开始，现在会提供 x64 和 arm64 版本。如果你的是 Intel 架构的 Mac，请下载 x64 版本，如果是 Apple Silicon 架构的 Mac，请下载 arm64 版本。
- macOS 版本尚未完整测试，`自动连接`等部分功能可能不可用。

> [!TIP]
> macOS 版本目前未签名，安装时可能提示“身份不明开发者”。<br/>
> 你可以在系统设置中手动允许打开，详见：[打开来自身份不明开发者的 Mac App - 官方 Apple 支持 (中国)](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)

<!-- tabs:end -->

如果某个平台安装包暂时缺失，请稍后刷新。Release 资产可能仍在上传中。

<br/>



---



## 如何使用

视频教程后续补充。

使用桌面端前，需要完成以下步骤：

### 初次使用

#### 前置条件

- 手机和电脑需处于同一局域网（例如连接同一 Wi-Fi）。
- <del>⚠如果你的组网情况很复杂，请先尝试能否在电脑上 ping 通手机的 IP 地址再做尝试。</del>
  - 新版本桌面端支持自动检测手机 IP，可以跳过这一步。


<br/>

#### 手机端

1. 更新你的《人升》至最新版本

2. 在《人升》`设置` → `实验`中，找到《云人升》并下载安装。

   我们的桌面版需要它来读取数据和执行操作。

3. 运行《云人升》，授予悬浮窗权限和人升数据读取权限。

4. 在《云人升》中点击`开启服务`。



**额外步骤**

- 建议为《人升》和《云人升》都进行`兼容性配置`，关闭电池优化，减少被系统误杀，并确保锁屏后可用。
- **如果你的手机是 MIUI 系统（小米、红米），请确保你为《人升》、《云人升》都允许了「后台显示界面」权限。**
- 请确保《人升》、《云人升》都在运行。

<br/>


#### 电脑端

1. 通过上文中的下载链接，下载并安装电脑端应用。
2. 在桌面版设置页面填写《云人升》显示的服务 IP 地址。
   - **v1.1.0 版本后的桌面端，你可以尝试点击“自动连接”按钮。**
3. 配置完成后，如一切正常，你就可以在桌面版查看《人升》数据。
   - **如果失败，请回到上面的额外步骤逐项排查。**



<br/>

### 非初次使用

1. 手机上打开《人升》、《云人升》
2. 在《云人升》中点击`开启服务`
3. 运行桌面端


---



<br/>

## 常见问题

<details>
<summary>桌面端能否添加任务？</summary>

可以，当前版本已支持基础的任务添加功能。

但该功能暂未覆盖应用内的全部高级选项；如果需要复杂参数配置，仍建议在手机端操作，或通过《云人升》调用 API。

</details>

<details>
<summary>《云人升》点击“读取「人升」数据权限”后无反应，或显示 API 不存在？</summary>

1. 如果无反应，通常是因为你之前已授权，可视为成功。
2. 如果提示 API 不存在，请加入会员内测并更新《人升》到最新版本。

</details>

<details>
<summary>手机锁屏一段时间后，桌面端无法读取数据？</summary>

请为《人升》-《云人升》进行兼容性配置。

</details>

<details>
<summary>《人升》《云人升》处于后台时，部分接口无法正常调用？</summary>

> 这通常不影响桌面端基础使用，但可能影响自定义 API 调用。

请确认你已授权《云人升》悬浮窗权限。

如果你是 MIUI 系统（小米、红米），你还需要额外为这两个应用，在系统设置中，配置`后台显示界面`权限。

</details>

<details>
<summary>Windows 安装失败，显示 `Failed to launch JVM`？</summary>

同：https://github.com/Ayagikei/LifeUp-Desktop/issues/2

这通常与系统 JVM 环境配置异常有关。



常见处理方式是将 `~/.accessibility.properties` 中以下两行注释：

```
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```



修改后，程序通常可恢复正常运行。

> `~` 指用户目录路径。

</details>

---



<br/>

## 贡献

桌面端源码可查阅。修改和分发代码时，请遵守 [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE)，这不是标准 MIT 许可证。字体和图标等资源另有使用条款。

你可以在以下链接获取到源码并使用 IDEA 运行：

- [Ayagikei/LifeUp-SDK: Provide LifeUp SDK, and expose LifeUp APIs as HTTP services! (github.com)](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop (github.com)](https://github.com/Ayagikei/LifeUp-Desktop)
