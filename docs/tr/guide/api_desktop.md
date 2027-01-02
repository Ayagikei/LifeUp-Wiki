<h1 align="center" padding="100">Yerel Ağ (API) Masaüstü İstemcisi 🖥</h1>

Telefonunuzdaki görevleri, günlük kayıtlarını ve mağaza ürünlerini Windows, Linux veya macOS üzerinden yönetin. Masaüstü uygulaması LifeUp Cloud’a yerel ağ üzerinden bağlanır.

**Bağımsız bir App değildir.** API erişimiyle telefonunuzdaki LifeUp çevrimdışı verilerini okur.

## LifeUp Desktop 2.0 önizlemesi :id=desktop_preview

> [!NOTE]
> **2.0 hâlâ geliştirme aşamasında ve henüz yayımlanmadı.** Bilgisayardaki odaklanma zamanlayıcısı çevrimdışı çalışır. Verileri eşitlemek ve okumak için eşleştirilmiş telefona bağlanmanız gerekir. Eski sürümlerde, yinelenen bir görevin bitiş koşulunu kaldırma gibi işlemleri telefondan yapın.

**Ayarlar → Dil** bölümünde sistem dilini kullanabilir veya 14 dil arasından seçim yapabilirsiniz. Değişiklik için uygulamayı yeniden başlatın.

Görselleri yana kaydırın, büyütmek için tıklayın. Örnekler İngilizce arayüzü gösterir.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Önceki görsel';--next:'Sonraki görsel'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Ana ekranda listelerinizi, görevlerinizi, son tarihleri ve ödülleri bir arada görün.">
    <figcaption>Ana ekranda listelerinizi, görevlerinizi, son tarihleri ve ödülleri bir arada görün.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Steam oyun kuponunu kullanmadan önce etkileri kontrol edin.">
    <figcaption>Steam oyun kuponunu kullanmadan önce etkileri kontrol edin.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Steam’e 30 dakikalık bir geri sayım ekleyin.">
    <figcaption>Steam’e 30 dakikalık bir geri sayım ekleyin.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Bir izlenimi kart olarak kopyalamak veya paylaşmak için ayrıntılarını açın.">
    <figcaption>Bir izlenimi kart olarak kopyalamak veya paylaşmak için ayrıntılarını açın.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Otomatik bağlantı kurulamazsa LifeUp Cloud’da gösterilen hizmet IP adresini girin.">
    <figcaption>Otomatik bağlantı kurulamazsa LifeUp Cloud’da gösterilen hizmet IP adresini girin.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Kuponla Steam’i başlatma :id=desktop_effects

**Dükkan** içinde bir Steam kuponu oluşturun veya düzenleyin, ardından **Masaüstü etkileri** sekmesini açın. Uygulama açma eylemini ekleyip bu bilgisayarda yüklü Steam’i seçin ve `30` dakikalık bir geri sayım ekleyin. Sırayı değiştirmek için okları kullanın. **Test et** eylemi gerçekten çalıştırır, bu yüzden Steam bu bilgisayarda açılır ancak kupon harcanmaz. Ardından öğenin tamamını **kaydedin** ve gerekirse bir adet satın alın. Steam’i yalnızca bilgisayarınızda açmak istiyorsanız telefondaki URL efektini ayarsız bırakın.

1. **Envanter** bölümünde kuponun **Kullan** seçeneğine tıklayın. Bu yalnızca bir onay penceresi açar, kupon harcanmaz; masaüstü etkileri salt okunur olarak görünür.
2. Miktarı ve etkileri kontrol edip **Kullan** seçeneğine tıklayın. Telefon kullanımı onayladığında bilgisayarınızda Steam açılır ve geri sayım başlar. Süre dolduğunda bir ses duyar ve bir hatırlatıcı görürsünüz. Oyun açık kalır.

Satın almak tek başına etkileri tetiklemez. Bu bilgisayarda her kullanım onayında, aynı anda birden fazla kupon kullansanız bile etkiler bir kez çalışır. Telefonda veya başka bir bilgisayarda kullanım buradaki etkileri tetiklemez. Telefondaki etkiler de çalışmaya devam eder. Aynı URL’yi iki kez açmamaya dikkat edin.

Yerel ayarların `item.profile_guard` ile doğru profile ve öğeye bağlanması için LifeUp ve LifeUp Cloud’u güncelleyin. Eski sürümlerde temel işlevler çalışmaya devam eder. Geri sayım telefondaki Pomodoro’dan bağımsızdır. Bitene kadar LifeUp Desktop’ı açık tutun.

Ders çalışma kuponuyla yerel bir uygulama, HTTP(S) sayfası, dosya veya klasör açabilir ya da desteklenen bir uygulama bağlantısıyla Obsidian notuna gidebilirsiniz. Özel mesaj gösterebilir, macOS kestirmesi çalıştırabilir veya yerel geri döngü adresindeki bir webhook’a HTTP POST isteği gönderebilirsiniz.

### Görevi tamamladıktan sonra :id=desktop_activity

Özellik seviyelerinize bakın veya dükkandaki öğeleri inceleyip satın alın. **İzlenimler** bölümünde fotoğrafları tam boyutta görebilir, kayıtları Markdown olarak dışa aktarabilirsiniz. Masaüstüne özel işlevleri **Ayarlar** bölümünde inceleyebilirsiniz; burada ayrıca [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) kapsamında yapay zekâ destekli özelleştirme için genel kaynak deposunu açan açık bir işlem bulunur ve kimlik bilgisi ya da kullanıcı verisi gönderilmez. İstatistik özeti, seçilen dönemin görev tamamlama oranını ve odaklanma süresini; destekleniyorsa isteğe bağlı etkinlik grafiklerini de gösterir: net değerle birlikte etiketli EXP kazanım/kayıp çubukları ve kazanımlar için metin açıklamalı, tüketim miktarları ayrı gösterilen öğe kaynağı halka grafiği. Toplam gün sayısı tarih filtresinden etkilenmez. Veriler yüklenmezse iki cihazın aynı Wi-Fi ağında olduğunu ve LifeUp Cloud hizmetinin çalıştığını kontrol edin.

<br/>

## İndirme

Tüm masaüstü paketleri [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) üzerinde yayınlanır.

> [!WARNING]
> Masaüstünü kullanmadan önce LifeUp Cloud'un v2.0.0 veya üzeri olduğundan emin olun.<br/>
> GitHub Releases derlemesini kullanıyorsanız LifeUp Cloud'u `Settings` → `Labs` altında güncelleyin.<br/>
> Google Play derlemesini kullanıyorsanız [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) veya [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest) üzerinden güncelleyebilirsiniz.<br/>
> Bazı tarayıcılar güvenlik politikası nedeniyle yükleyici indirmelerini engelleyebilir. **Sakla/İzin ver** (tarayıcıya göre ifade değişir) seçin veya başka bir indirici kullanın.

### Kurulum platformları

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> MSI şu anda EV imzalı değil; Windows «tanınmayan App» uyarısı gösterebilir.<br/>
> Dosyanın resmi GitHub release'inden geldiğini doğruladıktan sonra **Daha fazla bilgi → Yine de çalıştır**'a tıklayın.

#### **Linux**

- [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) üzerinden `lifeup-desktop.deb` indirip kullanın.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- macOS derlemeleri henüz tam test edilmedi; **Auto Connect** gibi bazı özellikler kullanılamayabilir.

> [!TIP]
> **macOS Gatekeeper / imza**<br/>
> Mevcut macOS derlemeleri notarize edilmemiştir. «Tanınmayan geliştirici» uyarısı görebilirsiniz.<br/>
> `.dmg`'yi açıp App'i Applications'a taşıyabilir, ardından App'e sağ tıklayıp **Aç**'ı seçebilirsiniz,<br/>
> veya **System Settings → Privacy & Security** altında **Open Anyway**'e tıklayın.<br/>
> Ayrıntılar için [Apple resmi kılavuzuna](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) bakın.

<!-- tabs:end -->

Paket geçici olarak eksikse daha sonra yenileyin. Release varlıkları hâlâ yükleniyor olabilir.

<br/>

## Nasıl kullanılır

### İlk kurulum

#### Ön koşullar

- Telefonunuz ve masaüstü aynı LAN'da olmalıdır (örneğin aynı Wi-Fi).
- <del>Ağınız karmaşıksa önce masaüstünün telefon IP'sine ping atıp atamadığını test edin.</del>
  - Yeni masaüstü sürümleri otomatik telefon IP algılamasını destekler; bu adım genellikle gerekmez.

#### Telefonda

1. LifeUp'ı en son sürüme güncelleyin.
2. LifeUp'ta `Settings` → `Labs` açın, ardından **LifeUp Cloud**'u kurun.
3. LifeUp Cloud'u açın ve gerekli izinleri verin:
   - Yüzen pencere / diğer App'lerin üzerinde gösterme izni
   - LifeUp veri okuma izni
4. LifeUp Cloud'da **Start Service**'e dokunun. Geri sayım bittiğinde bilgisayar sesli uyarı verir ve bir hatırlatma gösterir.

**Önerilen ek kurulum**

- LifeUp ve LifeUp Cloud için uyumluluk yapılandırması yapın ve arka planda sonlandırma sorunlarını azaltmak için pil optimizasyonunu devre dışı bırakın.
- MIUI (Xiaomi/Redmi) kullanıyorsanız her iki App için de **Display UI in background** iznini verin.
- LifeUp ve LifeUp Cloud'u çalışır durumda tutun.

#### Masaüstünde

1. Release paketinden masaüstü App'ini kurun.
2. Masaüstü ayarlarında LifeUp Cloud'da gösterilen hizmet IP'sini girin.
   - Masaüstü v1.1.0+'da **Auto Connect** deneyebilirsiniz.
3. Her şey doğru yapılandırıldıysa masaüstünde LifeUp verilerini görebilmelisiniz.
   - Başarısız olursa yukarıdaki ek kurulumu tekrar gözden geçirin.

### Sonraki kullanımlar

1. Telefonda LifeUp ve LifeUp Cloud'u açın.
2. LifeUp Cloud'da **Start Service**'e dokunun.
3. Masaüstü istemcisini başlatın.

<br/>

## SSS

<details>
<summary>Masaüstünden Görev ekleyebilir miyim?</summary>

Evet. Mevcut masaüstü derlemesi temel Görev oluşturmayı destekler.

Ancak App içindeki gelişmiş Görev seçeneklerinin tümü henüz masaüstünde yok. Karmaşık yapılandırmalar için mobil App'i kullanın veya LifeUp Cloud üzerinden API çağırın.

</details>

<details>
<summary>LifeUp Cloud'da «Request LifeUp Permission»'a tıkladım ama hiçbir şey olmadı / API not found.</summary>

1. Hiçbir şey olmazsa izni zaten vermiş olabilirsiniz.
2. API not found görünürse üye betasına katılın ve LifeUp'ı en son beta sürümüne güncelleyin.

</details>

<details>
<summary>Telefon bir süre kilitli kaldıktan sonra masaüstü artık veri okuyamıyor.</summary>

LifeUp ve LifeUp Cloud için uyumluluk yapılandırması yapın.

</details>

<details>
<summary>LifeUp ve LifeUp Cloud arka plandayken bazı API'ler çalışmıyor.</summary>

> Bu genellikle temel masaüstü kullanımını etkilemez, ancak özel API çağrılarını etkileyebilir.

LifeUp Cloud'un yüzen pencere/diğer App'lerin üzerinde gösterme izni olduğundan emin olun.

MIUI (Xiaomi/Redmi) kullanıyorsanız her iki App için de **Display UI in background** iznini de etkinleştirin.

</details>

<details>
<summary>Windows kurulumu `Failed to launch JVM` ile başarısız oluyor.</summary>

Referans: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Bu genellikle yerel JVM erişilebilirlik yapılandırmasıyla ilgilidir.

Yaygın geçici çözüm, `~/.accessibility.properties` içinde şu satırları yorum satırı yapmak:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Düzenledikten sonra App'i yeniden başlatıp tekrar test edin.

> `~` kullanıcı ana dizininizi ifade eder.

</details>

<br/>

## Katkı

LifeUp Desktop kaynak kodu standart MIT yerine [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) lisansıyla sunulur. Kodu değiştirmeden veya yeniden dağıtmadan önce koşulları inceleyin. Yazı tipleri, simgeler ve diğer kaynaklar için ayrı koşullar geçerlidir.

Kaynak kodu:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
