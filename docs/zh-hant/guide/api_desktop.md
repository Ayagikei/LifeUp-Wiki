<h1 align="center" padding="100">區域網（API） 桌面端</h1>

在 Windows、Linux 或 macOS 上管理手機裡的任務、感想和商店。桌面端透過區域網路連線至《雲人升》。

**請注意：它不是獨立執行的完整客戶端，需要透過 API 讀取你手機中《人升》的離線資料。**

## 桌面版 2.0 開發預覽 :id=desktop_preview

> [!NOTE]
> **2.0 仍在開發中，尚未推出。** 專注計時器可在電腦上離線計時，同步和讀取資料則需要連線到已配對的手機。如需在舊版移除任務的重複結束條件，請在手機上操作。

在「設定」中選擇語言，重新啟動桌面端後生效。可跟隨系統或手動選擇 14 種語言。

左右滑動瀏覽範例，點選圖片即可放大。截圖採用簡體中文介面。

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'上一張';--next:'下一張'">
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/tasks.png" alt="在主畫面查看任務、清單、截止時間和獎勵。">
    <figcaption>在主畫面查看任務、清單、截止時間和獎勵。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/steam-use.png" alt="使用 Steam 遊戲券前，先確認要執行的效果。">
    <figcaption>使用 Steam 遊戲券前，先確認要執行的效果。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/steam-editor.png" alt="選取這台電腦上的 Steam，再加上 30 分鐘倒數計時。">
    <figcaption>選取這台電腦上的 Steam，再加上 30 分鐘倒數計時。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/feeling.png" alt="開啟感想詳細資料，將感想複製或分享為卡片。">
    <figcaption>開啟感想詳細資料，將感想複製或分享為卡片。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/zh/connection.png" alt="自動連線失敗時，手動輸入《雲人升》顯示的服務 IP 位址。">
    <figcaption>自動連線失敗時，手動輸入《雲人升》顯示的服務 IP 位址。</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### 用一張遊戲券啟動 Steam :id=desktop_effects

在**商店**新增或編輯一件「Steam 遊戲券」，並開啟**桌面端擴充效果**分頁。新增**在電腦上啟動應用程式**，選取這台電腦上安裝的 Steam，再新增倒數計時並輸入 `30` 分鐘。可用上下箭頭調整順序。**測試**會實際執行對應效果，電腦會開啟 Steam，但不會消耗遊戲券。然後**儲存**整件物品，需要時再購買一張。如果只想在電腦上啟動遊戲，手機端不必設定網址效果。

1. 在**背包**找到遊戲券，點選**使用**。此時只會開啟確認視窗，尚未消耗物品，桌面端效果以唯讀方式顯示。
2. 核對物品數量和電腦上的效果，再點選**使用**。手機確認使用成功後，電腦會開啟 Steam 並開始倒數。時間到時，電腦會播放提示音並顯示提醒，不會強制結束遊戲。

倒數計時與手機的番茄鐘相互獨立，計時期間請保持桌面端執行。購買不會觸發效果，一次使用多張券也只執行一次。

> [!NOTE]
> 設定只保存在這台電腦，依存檔與商品區分。請將 LifeUp 和雲人升更新到支援存檔驗證的版本。舊版仍可使用基本功能。在手機或其他電腦上使用物品不會觸發本機動作。**手機原本的效果仍會執行**，請勿在兩端重複設定同一個網址。

換成學習券，可以開啟本機應用程式、HTTP(S) 網頁、檔案或資料夾，也能透過支援的應用程式連結開啟 Obsidian 筆記。還可以顯示自訂訊息、執行 macOS 捷徑，或向本機回送位址上的 Webhook 傳送 HTTP POST 要求。

### 完成任務後 :id=desktop_activity

查看屬性等級，或到商店挑選、購買商品。在**感想**裡可以檢視原圖，也可以將紀錄匯出為 Markdown。

**統計概覽**會根據所選日期顯示任務完成率和專注時間。人升和雲人升支援時，還能看到經驗獲得與扣除的長條圖、物品來源環形圖，以及直接使用、合成耗材和開啟寶箱各消耗了多少件物品。累計使用天數和陪伴天數不受日期篩選影響。

在**設定**中可瞭解電腦計時和桌面端擴充效果。點選「在 GitHub 查看原始碼」即可開啟公開儲存庫。你可以在 [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) 授權範圍內，請 AI Agent 幫你調整介面或新增統計卡片。開啟儲存庫不會上傳人升資料或存取權杖。

讀不到資料時，先確認手機和電腦是否連上同一個 Wi-Fi，以及《雲人升》是否已啟動服務。

<br/>

---



## 下載

### 安裝平臺

> [!WARNING]
> 使用桌面端前，請確認《雲人升》版本為 v2.0.0 及以上。<br/>
> 如果你使用的是中國大陸應用市場分發版本或 GitHub Releases 版本，可在軟體 `設定` → `實驗` 中更新《雲人升》。<br/>
> 如果你使用的是 Google Play 版本，也可直接前往 [Google Play 頁面](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) 或 [GitHub Releases 頁面](https://github.com/Ayagikei/LifeUp-SDK/releases/latest) 下載。<br/>
> 瀏覽器安全策略可能會阻止下載。你可能需要手動允許下載可執行檔案，或複製連結到其他下載器。

<!-- tabs:start -->

#### **Windows**

- **[Windows 版本](https://lifeupcdnpic.cdn.dfyun.com.cn/download/windows/stable/LifeUp-Desktop-1.2.1-windows.zip)**

> [!TIP]
> Windows SmartScreen 可能提示“無法識別的應用”。<br/>
> 請先確認檔案來自官方釋出，再點選“更多資訊”→“仍要執行”。

#### **Linux**

- 請前往 GitHub Releases 下載：[https://github.com/Ayagikei/LifeUp-Desktop/releases](https://github.com/Ayagikei/LifeUp-Desktop/releases)

#### **macOS**

- 請前往 GitHub Releases 下載：[https://github.com/Ayagikei/LifeUp-Desktop/releases](https://github.com/Ayagikei/LifeUp-Desktop/releases)
- 自 v1.2.0 開始，現在會提供 x64 和 arm64 版本。如果你的是 Intel 架構的 Mac，請下載 x64 版本，如果是 Apple Silicon 架構的 Mac，請下載 arm64 版本。
- macOS 版本尚未完整測試，`自動連線`等部分功能可能不可用。

> [!TIP]
> macOS 版本目前未簽名，安裝時可能提示“身份不明開發者”。<br/>
> 你可以在系統設定中手動允許開啟，詳見：[開啟來自身份不明開發者的 Mac App - 官方 Apple 支援 (中國)](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)

<!-- tabs:end -->

如果某個平臺安裝包暫時缺失，請稍後重新整理。Release 資產可能仍在上傳中。

<br/>



---



## 如何使用

影片教程後續補充。

使用桌面端前，需要完成以下步驟：

### 初次使用

#### 前置條件

- 手機和電腦需處於同一區域網（例如連線同一 Wi-Fi）。
- <del>⚠如果你的組網情況很複雜，請先嚐試能否在電腦上 ping 通手機的 IP 地址再做嘗試。</del>
  - 新版本桌面端支援自動檢測手機 IP，可以跳過這一步。


<br/>

#### 手機端

1. 更新你的《人升》至最新版本

2. 在《人升》`設定` → `實驗`中，找到《雲人升》並下載安裝。

   我們的桌面版需要它來讀取資料和執行操作。

3. 執行《雲人升》，授予懸浮窗許可權和人升資料讀取許可權。

4. 在《雲人升》中點選`開啟服務`。



**額外步驟**

- 建議為《人升》和《雲人升》都進行`相容性配置`，關閉電池最佳化，減少被系統誤殺，並確保鎖屏後可用。
- **如果你的手機是 MIUI 系統（小米、紅米），請確保你為《人升》、《雲人升》都允許了「後臺顯示介面」許可權。**
- 請確保《人升》、《雲人升》都在執行。

<br/>


#### 電腦端

1. 透過上文中的下載連結，下載並安裝電腦端應用。
2. 在桌面版設定頁面填寫《雲人升》顯示的服務 IP 地址。
   - **v1.1.0 版本後的桌面端，你可以嘗試點選“自動連線”按鈕。**
3. 配置完成後，如一切正常，你就可以在桌面版檢視《人升》資料。
   - **如果失敗，請回到上面的額外步驟逐項排查。**



<br/>

### 非初次使用

1. 手機上開啟《人升》、《雲人升》
2. 在《雲人升》中點選`開啟服務`
3. 執行桌面端


---



<br/>

## 常見問題

<details>
<summary>桌面端能否新增任務？</summary>

可以，當前版本已支援基礎的任務新增功能。

但該功能暫未覆蓋應用內的全部高階選項；如果需要複雜引數配置，仍建議在手機端操作，或透過《雲人升》呼叫 API。

</details>

<details>
<summary>《雲人升》點選“讀取「人升」資料許可權”後無反應，或顯示 API 不存在？</summary>

1. 如果無反應，通常是因為你之前已授權，可視為成功。
2. 如果提示 API 不存在，請加入會員內測並更新《人升》到最新版本。

</details>

<details>
<summary>手機鎖屏一段時間後，桌面端無法讀取資料？</summary>

請為《人升》-《雲人升》進行相容性配置。

</details>

<details>
<summary>《人升》《雲人升》處於後臺時，部分介面無法正常呼叫？</summary>

> 這通常不影響桌面端基礎使用，但可能影響自定義 API 呼叫。

請確認你已授權《雲人升》懸浮窗許可權。

如果你是 MIUI 系統（小米、紅米），你還需要額外為這兩個應用，在系統設定中，配置`後臺顯示介面`許可權。

</details>

<details>
<summary>Windows 安裝失敗，顯示 `Failed to launch JVM`？</summary>

同：https://github.com/Ayagikei/LifeUp-Desktop/issues/2

這通常與系統 JVM 環境配置異常有關。



常見處理方式是將 `~/.accessibility.properties` 中以下兩行註釋：

```
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```



修改後，程式通常可恢復正常執行。

> `~` 指使用者目錄路徑。

</details>

---



<br/>

## 貢獻

桌面端原始碼可供查閱。修改與散布程式碼時，請遵守 [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE)，這不是標準 MIT 授權條款。字型和圖示等資源另有使用條款。

你可以在以下連結獲取到原始碼並使用 IDEA 執行：

- [Ayagikei/LifeUp-SDK: Provide LifeUp SDK, and expose LifeUp APIs as HTTP services! (github.com)](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop (github.com)](https://github.com/Ayagikei/LifeUp-Desktop)
