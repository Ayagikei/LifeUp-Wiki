<h1 align="center" padding="100">ローカルネットワーク（API）デスクトップクライアント 🖥</h1>

Windows、Linux、macOS からスマートフォンのタスク、日記、ショップのアイテムを管理できます。デスクトップ版はローカルネットワーク経由で LifeUp Cloud に接続します。

**スタンドアロン App ではありません。** API 経由で端末内の LifeUp オフラインデータを読み取ります。

## LifeUp Desktop 2.0 のプレビュー :id=desktop_preview

> [!NOTE]
> **2.0 は開発中で、まだリリースされていません。** パソコンの集中タイマーはオフラインでも使えます。同期やデータの読み取りにはペアリング済みのスマートフォンとの接続が必要です。旧バージョンでは、タスクの繰り返し終了条件の削除などはスマートフォンで行ってください。

「設定」の「言語」で、システム設定に従うか、14 言語から選べます。変更は再起動後に反映されます。

横にスワイプして画像を切り替え、クリックして拡大できます。画面例は英語です。

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'前の画像';--next:'次の画像'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="ホーム画面でリスト、タスク、期限、報酬をまとめて確認できます。">
    <figcaption>ホーム画面でリスト、タスク、期限、報酬をまとめて確認できます。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Steam ゲーム券を使う前に効果を確認します。">
    <figcaption>Steam ゲーム券を使う前に効果を確認します。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="このパソコンの Steam と 30 分のカウントダウンを組み合わせます。">
    <figcaption>このパソコンの Steam と 30 分のカウントダウンを組み合わせます。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="気分の詳細を開き、カードとしてコピーまたは共有します。">
    <figcaption>気分の詳細を開き、カードとしてコピーまたは共有します。</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="自動接続できない場合は LifeUp Cloud に表示されたサービスの IP アドレスを入力します。">
    <figcaption>自動接続できない場合は LifeUp Cloud に表示されたサービスの IP アドレスを入力します。</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### ゲーム券で Steam を起動する :id=desktop_effects

**ショップ**で Steam ゲーム券を新規作成するか編集し、**デスクトップ効果**タブを開きます。**アプリを開く**アクションを追加してこのパソコンにインストールした Steam を選び、`30` 分のカウントダウンを追加します。順序は矢印で変更できます。**テスト**はアクションを実際に実行するので、このパソコンで Steam が起動しますが、券は消費されません。次にアイテム全体を**保存**し、必要なら 1 枚購入します。このパソコンで Steam だけを起動したい場合は、スマートフォン側の URL 効果を設定しないでください。

1. **インベントリ**で券の**使用**を選びます。確認ウィンドウが開くだけで、まだ消費されません。デスクトップ効果は読み取り専用で表示されます。
2. 数量と効果を確認して**使用**をクリックします。スマートフォンで使用が確認されると、このパソコンで Steam が起動し、カウントダウンが始まります。時間になると通知音とリマインダーが表示されます。ゲームは終了しません。

購入だけでは効果は実行されません。このパソコンで使用を確定するたびに、複数枚まとめて使っても効果は 1 回だけ実行されます。スマートフォンや別のパソコンで使っても、ここでは実行されません。スマートフォン側の効果も引き続き実行されるので、同じ URL を両方で開かないようにしましょう。

LifeUp と LifeUp Cloud を更新すると、`item.profile_guard` でローカル設定を該当のプロフィールとアイテムに紐付けられます。旧版でも基本機能は使えます。カウントダウンはスマートフォンのポモドーロとは別です。終了まで LifeUp Desktop を起動しておいてください。

勉強券なら、ローカルアプリ、HTTP(S) ページ、ファイルやフォルダーを開いたり、対応するアプリリンクで Obsidian のノートを開いたりできます。カスタムメッセージの表示、macOS のショートカットの実行、ループバックアドレス上の Webhook への HTTP POST 送信も可能です。

### タスクが終わったら :id=desktop_activity

属性のレベルを確認したり、ショップでアイテムを探して購入したりできます。**気分**では画像を原寸で表示し、記録を Markdown に書き出せます。**設定**でデスクトップ版独自の機能を紹介しています。また、明示的な操作から公開ソースリポジトリを開き、[MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) の下で AI 支援によるカスタマイズを行えます。認証情報やユーザーデータは送信されません。統計の概要では選択期間のタスク達成率と集中時間に加え、対応時は任意のアクティビティグラフを表示します。ラベル付きの EXP 増減バー（純増減付き）と、獲得のテキスト凡例および個別の消費数量を示すアイテム入手元のドーナツグラフです。累計日数は期間を変更しても変わりません。データが表示されない場合は、両端末が同じ Wi-Fi に接続され、LifeUp Cloud のサービスが起動しているか確認してください。

<br/>

## ダウンロード

デスクトップ向けパッケージはすべて [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) で公開しています。

> [!WARNING]
> デスクトップを使う前に、LifeUp Cloud が v2.0.0 以上であることを確認してください。<br/>
> GitHub Releases 版を使う場合は、`設定` → `ラボ` で LifeUp Cloud を更新してください。<br/>
> Google Play 版を使う場合は、[Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) または [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest) から更新できます。<br/>
> ブラウザのセキュリティポリシーによりインストーラーのダウンロードがブロックされる場合があります。**保持／許可**（表記はブラウザにより異なります）を選ぶか、別のダウンローダーをご利用ください。

### インストールプラットフォーム

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> MSI は現在 EV 署名されていないため、Windows が「認識されていない App」の警告を表示する場合があります。<br/>
> ファイルが公式 GitHub リリース由来であることを確認したうえで、**詳細情報 → とにかく実行** をクリックしてください。

#### **Linux**

- [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) から `lifeup-desktop.deb` をダウンロードして使用します。

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- macOS 版は十分にテストされていません。**Auto Connect** など一部機能が利用できない場合があります。

> [!TIP]
> **macOS Gatekeeper / 署名**<br/>
> 現在の macOS ビルドは公証（notarize）されていません。「開発元を確認できない」警告が表示される場合があります。<br/>
> `.dmg` を開き App をアプリケーションフォルダへ移動したあと、App を右クリックして **開く** を選ぶか、<br/>
> **システム設定 → プライバシーとセキュリティ** で **このまま開く** をクリックしてください。<br/>
> 詳細は [Apple 公式ガイド](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) を参照してください。

<!-- tabs:end -->

パッケージが一時的に欠けている場合は、後でページを更新してください。リリースアセットのアップロード中の可能性があります。

<br/>

## 使い方

### 初回セットアップ

#### 前提条件

- 端末とデスクトップは同一 LAN 上にある必要があります（例：同じ Wi-Fi）。
- <del>ネットワーク構成が複雑な場合は、まずデスクトップから端末 IP へ ping できるか試してください。</del>
  - 新しいデスクトップ版は端末 IP の自動検出に対応しているため、多くの場合は不要です。

#### 端末側

1. LifeUp を最新版に更新します。
2. LifeUp で `設定` → `ラボ` を開き、**LifeUp Cloud** をインストールします。
3. LifeUp Cloud を開き、必要な権限を付与します：
   - フローティングウィンドウ／他のアプリの上に重ねて表示する権限
   - LifeUp データ読み取り権限
4. LifeUp Cloud で **Start Service** をタップします。 カウントダウンが終わるとパソコンで通知音が鳴り、リマインダーが表示されます。

**推奨する追加設定**

- LifeUp と LifeUp Cloud の両方で互換性設定を行い、バッテリー最適化を無効にしてバックグラウンド終了を減らします。
- MIUI（Xiaomi/Redmi）を使う場合は、両 App で **Display UI in background** を許可してください。
- LifeUp と LifeUp Cloud の両方を起動したままにします。

#### デスクトップ側

1. リリースパッケージからデスクトップ App をインストールします。
2. デスクトップ設定で、LifeUp Cloud に表示されるサービス IP を入力します。
   - デスクトップ v1.1.0 以降では **Auto Connect** を試せます。
3. 設定が正しければ、デスクトップで LifeUp データを閲覧できるはずです。
   - 失敗する場合は、上記の追加設定を見直してください。

### 2 回目以降

1. 端末で LifeUp と LifeUp Cloud を開きます。
2. LifeUp Cloud で **Start Service** をタップします。
3. デスクトップクライアントを起動します。

<br/>

## FAQ

<details>
<summary>デスクトップからタスクを追加できますか？</summary>

はい。現在のデスクトップ版は基本的なタスク作成に対応しています。

ただし、App 内の高度なタスクオプションのすべてがデスクトップで使えるわけではありません。複雑な設定はモバイル App を使うか、LifeUp Cloud 経由で API を呼び出してください。

</details>

<details>
<summary>LifeUp Cloud で「Request LifeUp Permission」をタップしたが反応がない／API not found と表示される</summary>

1. 反応がない場合、すでに権限を付与済みの可能性があります。
2. API not found と表示される場合は、メンバーベータに参加し、LifeUp を最新ベータ版に更新してください。

</details>

<details>
<summary>端末をロックしたあとしばらくすると、デスクトップからデータを読めなくなる</summary>

LifeUp と LifeUp Cloud の両方で互換性設定を行ってください。

</details>

<details>
<summary>LifeUp と LifeUp Cloud がバックグラウンドにあるとき、一部 API の実行に失敗する</summary>

> 基本的なデスクトップ利用には通常影響しませんが、カスタム API 呼び出しには影響する場合があります。

LifeUp Cloud にフローティングウィンドウ／他のアプリの上に重ねて表示する権限があることを確認してください。

MIUI（Xiaomi/Redmi）の場合は、両 App で **Display UI in background** 権限も有効にしてください。

</details>

<details>
<summary>Windows のインストールが `Failed to launch JVM` で失敗する</summary>

参考：[Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

ローカルの JVM アクセシビリティ設定に関連することが多いです。

一般的な回避策は、`~/.accessibility.properties` の次の行をコメントアウトすることです：

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

編集後、App を再起動して再度お試しください。

> `~` はユーザーのホームディレクトリを意味します。

</details>

<br/>

## 貢献

デスクトップ版のソースコードは閲覧できます。変更や再配布には、標準の MIT ライセンスとは異なる [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) の条件が適用されます。フォントやアイコンなどには個別の利用条件があります。

ソースコード：

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
