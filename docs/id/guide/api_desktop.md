<h1 align="center" padding="100">Klien Desktop Jaringan Lokal (API) 🖥</h1>

Kelola tugas, catatan jurnal, dan barang toko di ponsel dari Windows, Linux, atau macOS. Aplikasi desktop terhubung ke LifeUp Cloud melalui jaringan lokal.

**Ini bukan app mandiri.** Klien ini membaca data offline LifeUp dari ponsel Anda melalui akses API.

## Pratinjau LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **Versi 2.0 masih dalam pengembangan dan belum dirilis.** Pengatur waktu fokus di komputer bisa berjalan tanpa koneksi. Untuk menyinkronkan dan membaca data, hubungkan komputer ke ponsel yang sudah dipasangkan. Pada versi lama, lakukan perubahan seperti menghapus syarat berakhirnya pengulangan tugas di ponsel.

Di **Pengaturan → Bahasa**, ikuti bahasa sistem atau pilih salah satu dari 14 bahasa. Mulai ulang aplikasi untuk menerapkan perubahan.

Geser ke samping dan klik gambar untuk memperbesar. Contoh ini menggunakan antarmuka bahasa Inggris.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Gambar sebelumnya';--next:'Gambar berikutnya'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Lihat daftar, tugas, tenggat, dan hadiah di layar utama.">
    <figcaption>Lihat daftar, tugas, tenggat, dan hadiah di layar utama.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Periksa efek sebelum menggunakan voucher bermain Steam.">
    <figcaption>Periksa efek sebelum menggunakan voucher bermain Steam.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Pasangkan Steam dengan hitung mundur 30 menit.">
    <figcaption>Pasangkan Steam dengan hitung mundur 30 menit.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Buka detail perasaan untuk menyalin atau membagikannya sebagai kartu.">
    <figcaption>Buka detail perasaan untuk menyalin atau membagikannya sebagai kartu.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Jika koneksi otomatis gagal, masukkan alamat IP layanan yang tertera di LifeUp Cloud.">
    <figcaption>Jika koneksi otomatis gagal, masukkan alamat IP layanan yang tertera di LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Menjalankan Steam dengan voucher :id=desktop_effects

Di **Toko**, buat atau edit voucher Steam, lalu buka tab **Efek desktop**. Tambahkan aksi untuk membuka aplikasi, pilih instalasi Steam di komputer ini, lalu tambahkan hitung mundur `30` menit. Gunakan panah untuk mengubah urutan. **Uji** benar-benar menjalankan aksi, jadi Steam terbuka di komputer ini, tetapi voucher tidak dihabiskan. Setelah itu **simpan** seluruh item dan beli satu jika perlu. Jika Anda hanya ingin membuka Steam di komputer, kosongkan efek URL di ponsel.

1. Di **Inventaris**, pilih **Gunakan** pada voucher. Ini hanya membuka jendela konfirmasi tanpa menghabiskan voucher; efek desktop ditampilkan hanya-baca.
2. Periksa jumlah dan efeknya, lalu klik **Gunakan**. Setelah ponsel mengonfirmasi penggunaan, Steam terbuka di komputer Anda dan hitung mundur dimulai. Saat waktunya habis, Anda mendengar bunyi dan melihat pengingat. Game tetap terbuka.

Membeli saja tidak akan memicu efek. Efek berjalan sekali setiap kali Anda mengonfirmasi penggunaan di komputer ini, meskipun Anda memakai beberapa voucher sekaligus. Penggunaan di ponsel atau komputer lain tidak memicu efek di sini. Efek di ponsel tetap berjalan, jadi hindari membuka URL yang sama dua kali.

Perbarui LifeUp dan LifeUp Cloud agar `item.profile_guard` bisa mengaitkan pengaturan lokal dengan profil dan item yang tepat. Fitur dasar tetap tersedia di versi lama. Hitung mundur terpisah dari Pomodoro di ponsel. Biarkan LifeUp Desktop tetap terbuka sampai hitung mundur selesai.

Voucher belajar bisa membuka aplikasi lokal, halaman HTTP(S), file, folder, atau catatan Obsidian melalui tautan aplikasi yang didukung. Anda juga bisa menampilkan pesan khusus, menjalankan Pintasan macOS, atau mengirim permintaan HTTP POST ke webhook di alamat loopback lokal.

### Setelah tugas selesai :id=desktop_activity

Periksa level atribut atau telusuri dan beli item di toko. Di **Perasaan**, lihat foto dalam ukuran penuh atau ekspor catatan ke Markdown. Lihat fitur khusus desktop di **Pengaturan**, termasuk tindakan eksplisit yang membuka repositori publik untuk kustomisasi berbantuan AI berdasarkan [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE); kredensial atau data pengguna tidak dikirim. Ringkasan statistik menampilkan tingkat penyelesaian tugas dan waktu fokus untuk periode yang dipilih, serta diagram aktivitas opsional bila didukung: batang perolehan/kehilangan EXP berlabel dengan neto, dan diagram donat sumber item dengan legenda teks untuk perolehan serta jumlah konsumsi terpisah. Jumlah hari kumulatif tidak dipengaruhi filter tanggal. Jika data tidak muncul, pastikan kedua perangkat terhubung ke Wi-Fi yang sama dan layanan LifeUp Cloud berjalan.

<br/>

## Unduh

Semua paket desktop diterbitkan di [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> Sebelum memakai desktop, pastikan LifeUp Cloud v2.0.0 atau lebih baru.<br/>
> Jika memakai build GitHub Releases, perbarui LifeUp Cloud di `Settings` → `Labs`.<br/>
> Jika memakai build Google Play, Anda dapat memperbarui dari [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) atau [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> Beberapa browser dapat memblokir unduhan installer karena kebijakan keamanan. Pilih **Keep/Allow** (redaksi bervariasi menurut browser), atau gunakan pengunduh lain.

### Platform Instalasi

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> MSI saat ini belum ditandatangani EV, sehingga Windows dapat menampilkan peringatan «app tidak dikenali».<br/>
> Setelah memastikan file berasal dari rilis GitHub resmi, klik **More info → Run anyway**.

#### **Linux**

- Unduh dari [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) dan gunakan `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- Build macOS belum sepenuhnya diuji, dan beberapa fitur seperti **Auto Connect** mungkin tidak tersedia.

> [!TIP]
> **macOS Gatekeeper / signature**<br/>
> Build macOS saat ini belum dinotarisasi. Anda mungkin melihat peringatan «developer tidak teridentifikasi».<br/>
> Anda dapat membuka `.dmg`, memindahkan app ke Applications, lalu klik kanan app dan pilih **Open**,<br/>
> atau buka **System Settings → Privacy & Security** dan klik **Open Anyway**.<br/>
> Lihat [panduan resmi Apple](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) untuk detail.

<!-- tabs:end -->

Jika paket sementara belum tersedia, segarkan nanti. Aset rilis mungkin masih diunggah.

<br/>

## Cara memakai

### Penyiapan pertama kali

#### Prasyarat

- Ponsel dan desktop harus berada di LAN yang sama (misalnya, Wi-Fi yang sama).
- <del>Jika jaringan Anda kompleks, uji dulu apakah desktop dapat ping IP ponsel.</del>
  - Versi desktop baru mendukung deteksi IP ponsel otomatis, sehingga langkah ini sering tidak diperlukan.

#### Di ponsel

1. Perbarui LifeUp ke versi terbaru.
2. Di LifeUp, buka `Settings` → `Labs`, lalu pasang **LifeUp Cloud**.
3. Buka LifeUp Cloud dan berikan izin yang diperlukan:
   - Izin jendela mengambang / draw-over-apps
   - Izin baca data LifeUp
4. Ketuk **Start Service** di LifeUp Cloud. Saat hitung mundur selesai, komputer berbunyi dan menampilkan pengingat.

**Penyiapan tambahan yang direkomendasikan**

- Lakukan penyiapan kompatibilitas untuk LifeUp dan LifeUp Cloud, dan nonaktifkan optimisasi baterai untuk mengurangi masalah pembunuhan latar belakang.
- Jika memakai MIUI (Xiaomi/Redmi), izinkan **Display UI in background** untuk kedua app.
- Biarkan LifeUp dan LifeUp Cloud tetap berjalan.

#### Di desktop

1. Pasang app desktop dari paket rilis.
2. Di pengaturan desktop, masukkan IP layanan yang ditampilkan di LifeUp Cloud.
   - Di desktop v1.1.0+, Anda dapat mencoba **Auto Connect**.
3. Jika semuanya dikonfigurasi dengan benar, Anda seharusnya dapat melihat data LifeUp di desktop.
   - Jika gagal, tinjau kembali penyiapan tambahan di atas.

### Penggunaan berikutnya

1. Buka LifeUp dan LifeUp Cloud di ponsel.
2. Ketuk **Start Service** di LifeUp Cloud.
3. Jalankan klien desktop.

<br/>

## FAQ

<details>
<summary>Apakah saya bisa menambah Tugas dari desktop?</summary>

Ya. Build desktop saat ini mendukung pembuatan Tugas dasar.

Namun, belum semua opsi Tugas in-app lanjutan tersedia di desktop. Untuk konfigurasi kompleks, gunakan app seluler atau panggil API lewat LifeUp Cloud.

</details>

<details>
<summary>Saya mengetuk «Request LifeUp Permission» di LifeUp Cloud, tapi tidak terjadi apa-apa / API not found.</summary>

1. Jika tidak terjadi apa-apa, Anda mungkin sudah memberikan izin.
2. Jika muncul API not found, gabung beta anggota dan perbarui LifeUp ke versi beta terbaru.

</details>

<details>
<summary>Setelah ponsel terkunci beberapa saat, desktop tidak lagi bisa membaca data.</summary>

Lakukan penyiapan kompatibilitas untuk LifeUp dan LifeUp Cloud.

</details>

<details>
<summary>Saat LifeUp dan LifeUp Cloud di latar belakang, beberapa API gagal dieksekusi.</summary>

> Ini biasanya tidak memengaruhi penggunaan desktop dasar, tapi dapat memengaruhi panggilan API kustom.

Pastikan LifeUp Cloud memiliki izin jendela mengambang/draw-over-apps.

Jika Anda memakai MIUI (Xiaomi/Redmi), aktifkan juga izin **Display UI in background** untuk kedua app.

</details>

<details>
<summary>Instalasi Windows gagal dengan `Failed to launch JVM`.</summary>

Referensi: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Ini biasanya terkait konfigurasi aksesibilitas JVM lokal.

Solusi umum adalah mengomentari baris berikut di `~/.accessibility.properties`:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Setelah mengedit, mulai ulang app dan uji lagi.

> `~` berarti direktori home pengguna Anda.

</details>

<br/>

## Kontribusi

Kode sumber LifeUp Desktop tersedia dengan lisensi [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE), bukan MIT standar. Baca ketentuannya sebelum mengubah atau mendistribusikan ulang kode. Fon, ikon, dan aset lain memiliki ketentuan tersendiri.

Kode sumber:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
