<h1 align="center" padding="100">Local Network (API) Desktop Client 🖥</h1>

Manage tasks, journal entries and shop items from your phone on Windows, Linux or macOS. The desktop client connects to LifeUp Cloud over your local network.

**It is not a standalone app.** It reads your LifeUp offline data from your phone through API access.

## LifeUp Desktop 2.0 preview :id=desktop_preview

> [!NOTE]
> **2.0 is still in development and hasn’t been released.** The focus timer works offline. Reading and syncing data requires a connection to your paired phone. On older versions, use your phone to remove repeat end conditions.

In **Settings → Language**, follow the system or choose one of 14 languages. Restart Desktop to apply the change.

Swipe or scroll sideways. Click an image to zoom.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Previous slide';--next:'Next slide'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="See your lists, tasks, deadlines and rewards together on the home screen.">
    <figcaption>See your lists, tasks, deadlines and rewards together on the home screen.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Review the effects before using your Steam voucher.">
    <figcaption>Review the effects before using your Steam voucher.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Pair Steam with a 30-minute countdown.">
    <figcaption>Pair Steam with a 30-minute countdown.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Open a feeling’s details to copy or share it as a card.">
    <figcaption>Open a feeling’s details to copy or share it as a card.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="If Auto Connect fails, enter the service IP shown in LifeUp Cloud.">
    <figcaption>If Auto Connect fails, enter the service IP shown in LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Use a voucher to start Steam :id=desktop_effects

1. Create or edit a Steam voucher in the **Shop** and open the **Desktop effects** tab.
2. Add an action to launch Steam on this computer, then add a `30`-minute countdown.
3. Use the arrows to change the order and click **Save item**. **Test** runs the selected action immediately without spending a voucher.
4. Buy a voucher if needed, then click **Use** in **Inventory**. Check the quantity and effects before confirming. Once your phone confirms the item was used, your computer opens Steam and starts the countdown. When time is up, you hear a sound and see a reminder. The game stays open.

Keep Desktop running until the countdown ends. This timer is separate from Pomodoro on your phone. A purchase alone never runs the effects. Using several vouchers together runs them once.

> [!NOTE]
> Settings stay on this computer and are tied to a particular save and item. Update LifeUp and LifeUp Cloud to versions that support profile checks. Older versions still work for basic features. Using a voucher on your phone or on another computer does not launch anything here. **Phone effects still run**, so avoid configuring the same URL on both devices.

For a study voucher, open a local app, an HTTP(S) page, a supported app link such as an Obsidian note, or a file or folder. You can also show a custom message, run a macOS Shortcut or send an HTTP POST to a local loopback webhook.

### After a task :id=desktop_activity

Check your attribute levels, browse the Shop or buy an item. In **Feelings**, open a photo at full size or export entries to Markdown.

**Statistics** shows task completion and focus time for the selected dates. With compatible versions of LifeUp and LifeUp Cloud, a bar chart compares XP earned and lost, and a donut chart shows where your items came from. Separate counts show items used directly, crafting materials consumed and boxes opened. Lifetime days are independent of the date range.

**Settings** explains desktop timers and item effects. Select **View source on GitHub** to open the public repository. You can ask an AI agent permitted by [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) to adapt the interface or add a stats card. Opening the repository does not upload LifeUp data or your access token.

If your data won’t load, check that both devices are on the same Wi-Fi and the LifeUp Cloud service is running.

<br/>

## Download

All desktop packages are published on [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> Before using desktop, make sure LifeUp Cloud is v2.0.0 or above.<br/>
> If you use the GitHub Releases build, update LifeUp Cloud in `Settings` → `Labs`.<br/>
> If you use the Google Play build, you can update from [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) or [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> Some browsers may block installer downloads due to security policy. Choose **Keep/Allow** (wording varies by browser), or use another downloader.

### Installation Platforms

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> The MSI is not currently EV-signed, so Windows may show an "unrecognized app" warning.<br/>
> After confirming the file is from the official GitHub release, click **More info → Run anyway**.

#### **Linux**

- Download from [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) and use `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- macOS builds are not fully tested yet, and some features like **Auto Connect** may be unavailable.

> [!TIP]
> **macOS Gatekeeper / signature**<br/>
> Current macOS builds are not notarized. You may see an "unidentified developer" warning.<br/>
> You can open the `.dmg`, move the app to Applications, then right-click the app and choose **Open**,<br/>
> or go to **System Settings → Privacy & Security** and click **Open Anyway**.<br/>
> See [Apple’s official guide](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) for details.

<!-- tabs:end -->

If a package is temporarily missing, refresh later. Release assets may still be uploading.

<br/>

## How to use

### First-time setup

#### Prerequisites

- Your phone and desktop must be on the same LAN (for example, same Wi-Fi).
- <del>If your network is complex, first test whether desktop can ping your phone IP.</del>
  - New desktop versions support automatic phone IP detection, so this is often unnecessary.

#### On your phone

1. Update LifeUp to the latest version.
2. In LifeUp, open `Settings` → `Labs`, then install **LifeUp Cloud**.
3. Open LifeUp Cloud and grant required permissions:
   - Floating window / draw-over-apps permission
   - LifeUp data read permission
4. Tap **Start Service** in LifeUp Cloud.

**Recommended additional setup**

- Do compatibility setup for both LifeUp and LifeUp Cloud, and disable battery optimization to reduce background kill issues.
- If you use MIUI (Xiaomi/Redmi), allow **Display UI in background** for both apps.
- Keep both LifeUp and LifeUp Cloud running.

#### On desktop

1. Install the desktop app from the release package.
2. In desktop settings, enter the service IP shown in LifeUp Cloud.
   - In desktop v1.1.0+, you can try **Auto Connect**.
3. If everything is configured correctly, you should be able to view LifeUp data on desktop.
   - If it fails, revisit the additional setup above.

### Non-first use

1. Open LifeUp and LifeUp Cloud on your phone.
2. Tap **Start Service** in LifeUp Cloud.
3. Launch the desktop client.

<br/>

## FAQ

<details>
<summary>Can I add tasks from desktop?</summary>

Yes. The current desktop build supports basic task creation.

However, not all advanced in-app task options are available on desktop yet. For complex configurations, use the mobile app or call APIs via LifeUp Cloud.

</details>

<details>
<summary>I clicked "Request LifeUp Permission" in LifeUp Cloud, but nothing happened / API not found.</summary>

1. If nothing happens, you may already have granted it.
2. If API not found appears, join member beta and update LifeUp to the latest beta version.

</details>

<details>
<summary>After phone lock for a while, desktop can no longer read data.</summary>

Do compatibility setup for both LifeUp and LifeUp Cloud.

</details>

<details>
<summary>When LifeUp and LifeUp Cloud are in background, some APIs fail to execute.</summary>

> This usually does not affect basic desktop usage, but may affect custom API calls.

Make sure LifeUp Cloud has floating window/draw-over-apps permission.

If you are on MIUI (Xiaomi/Redmi), also enable the **Display UI in background** permission for both apps.

</details>

<details>
<summary>Windows install fails with `Failed to launch JVM`.</summary>

Reference: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

This is usually related to local JVM accessibility configuration.

A common workaround is to comment out these lines in `~/.accessibility.properties`:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

After editing, restart the app and test again.

> `~` means your user home directory.

</details>

<br/>

## Contribution

LifeUp Desktop’s source is available under [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE), not standard MIT. Review its terms before modifying or redistributing the code. Fonts, icons and other assets have separate terms.

Source code:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
