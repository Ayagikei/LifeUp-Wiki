<h1 align="center" padding="100">Local Network (API) Desktop Client 🖥</h1>

Mit LifeUp Desktop verwaltest du Aufgaben, Tagebucheinträge und Shop-Artikel deines Smartphones unter Windows, Linux oder macOS. Die Verbindung zu LifeUp Cloud läuft über dein lokales Netzwerk.

**Es ist keine eigenständige App.** Sie liest deine LifeUp-Offline-Daten über API-Zugriff vom Telefon.

## Vorschau auf LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **Version 2.0 ist noch in Entwicklung und nicht veröffentlicht.** Der lokale Fokus-Timer läuft auch offline. Zum Synchronisieren und Lesen von Daten brauchst du eine Verbindung zum gekoppelten Handy. Nimm bei älteren Versionen Änderungen wie das Entfernen der Endbedingung einer wiederkehrenden Aufgabe auf dem Handy vor.

Unter **Einstellungen → Sprache** kannst du die Systemsprache übernehmen oder eine von 14 Sprachen wählen. Starte die App danach neu.

Seitwärts wischen oder scrollen, zum Vergrößern auf ein Bild klicken. Die Beispiele zeigen die englische Oberfläche.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Vorheriges Bild';--next:'Nächstes Bild'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Auf der Startseite siehst du Listen, Aufgaben, Fristen und Belohnungen.">
    <figcaption>Auf der Startseite siehst du Listen, Aufgaben, Fristen und Belohnungen.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Prüfe die Effekte, bevor du deinen Steam-Spielgutschein einlöst.">
    <figcaption>Prüfe die Effekte, bevor du deinen Steam-Spielgutschein einlöst.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Kombiniere Steam mit einem 30-Minuten-Countdown.">
    <figcaption>Kombiniere Steam mit einem 30-Minuten-Countdown.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Öffne die Details eines Gefühls, um es als Karte zu kopieren oder zu teilen.">
    <figcaption>Öffne die Details eines Gefühls, um es als Karte zu kopieren oder zu teilen.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Falls die automatische Verbindung fehlschlägt, gib die in LifeUp Cloud angezeigte Dienst-IP ein.">
    <figcaption>Falls die automatische Verbindung fehlschlägt, gib die in LifeUp Cloud angezeigte Dienst-IP ein.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Steam mit einem Gutschein starten :id=desktop_effects

Erstelle oder bearbeite im **Shop** einen Steam-Gutschein und öffne den Tab **Desktop-Effekte**. Füge die Aktion zum Öffnen einer App hinzu, wähle die Steam-Installation auf diesem Rechner und füge einen Countdown von `30` Minuten hinzu. Mit den Pfeilen änderst du die Reihenfolge. **Testen** führt die Aktion tatsächlich aus, Steam öffnet sich also auf diesem Rechner, der Gutschein wird aber nicht verbraucht. Speichere danach den gesamten Gegenstand und kaufe bei Bedarf einen. Wenn du Steam nur auf deinem Computer öffnen möchtest, lass den URL-Effekt am Handy leer.

1. Wähle im **Inventar** beim Gutschein **Verwenden**. Es öffnet sich nur ein Bestätigungsdialog, ohne den Gutschein zu verbrauchen; die Desktop-Effekte werden schreibgeschützt angezeigt.
2. Prüfe die Menge und die Effekte und wähle **Verwenden**. Sobald dein Handy die Verwendung bestätigt, öffnet sich Steam auf deinem Computer und der Countdown startet. Wenn die Zeit abgelaufen ist, hörst du einen Ton und siehst eine Erinnerung. Das Spiel bleibt geöffnet.

Der Kauf allein löst die Effekte nie aus. Pro bestätigter Verwendung auf diesem Rechner laufen sie einmal, auch bei mehreren Gutscheinen auf einmal. Eine Verwendung am Handy oder an einem anderen Rechner löst hier nichts aus. Die Effekte am Handy bleiben aktiv. Achte darauf, dieselbe URL nicht doppelt zu öffnen.

Aktualisiere LifeUp und LifeUp Cloud, damit `item.profile_guard` die lokalen Einstellungen dem richtigen Profil und Gegenstand zuordnen kann. Grundfunktionen bleiben mit älteren Versionen verfügbar. Der Countdown läuft unabhängig vom Pomodoro-Timer am Handy. Lass LifeUp Desktop bis zum Ende geöffnet.

Ein Lerngutschein kann eine lokale App, eine HTTP(S)-Seite, eine Datei oder einen Ordner öffnen oder per unterstütztem App-Link eine Obsidian-Notiz aufrufen. Du kannst auch eine eigene Nachricht anzeigen, einen macOS-Kurzbefehl ausführen oder einen HTTP-POST an einen Webhook auf der lokalen Loopback-Adresse senden.

### Nach der Aufgabe :id=desktop_activity

Prüfe deine Attributstufen oder stöbere und kaufe im Shop. Unter **Gefühle** kannst du Bilder in voller Größe ansehen und Einträge als Markdown exportieren. Die **Einstellungen** stellen die Desktop-Funktionen vor, einschließlich einer ausdrücklichen Aktion, die das öffentliche Quellcode-Repository für KI-gestützte Anpassung unter [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) öffnet; es werden keine Zugangsdaten oder Nutzerdaten gesendet. Die Statistik zeigt die Abschlussquote der Aufgaben und die Fokuszeit für den gewählten Zeitraum sowie optionale Aktivitätsdiagramme, sofern unterstützt: beschriftete Balken für EXP-Gewinn/-Verlust samt Netto und ein Donut-Diagramm der Gegenstandsquellen mit Textlegende für Zugänge und getrennten Verbrauchsmengen. Die Gesamtzahl der Tage ist davon unabhängig. Fehlen Daten, prüfe, ob beide Geräte im selben WLAN sind und der LifeUp Cloud-Dienst läuft.

<br/>

## Download

Alle Desktop-Pakete werden auf [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) veröffentlicht.

> [!WARNING]
> Stelle vor der Desktop-Nutzung sicher, dass LifeUp Cloud v2.0.0 oder höher ist.<br/>
> Bei der GitHub-Releases-Version aktualisiere LifeUp Cloud unter `Settings` → `Labs`.<br/>
> Bei der Google-Play-Version kannst du über [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) oder [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest) aktualisieren.<br/>
> Manche Browser blockieren Installer-Downloads aus Sicherheitsgründen. Wähle **Behalten/Zulassen** (Formulierung je nach Browser) oder nutze einen anderen Downloader.

### Installation Platforms

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> Die MSI ist derzeit nicht EV-signiert; Windows kann eine Warnung „Unbekannte App“ anzeigen.<br/>
> Nachdem du bestätigt hast, dass die Datei vom offiziellen GitHub-Release stammt, klicke **Weitere Informationen → Trotzdem ausführen**.

#### **Linux**

- Lade von [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) herunter und nutze `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- macOS-Builds sind noch nicht vollständig getestet; einige Funktionen wie **Auto Connect** sind möglicherweise nicht verfügbar.

> [!TIP]
> **macOS Gatekeeper / Signatur**<br/>
> Aktuelle macOS-Builds sind nicht notarisiert. Du siehst ggf. eine Warnung „Unbekannter Entwickler“.<br/>
> Öffne die `.dmg`, verschiebe die App nach Programme, rechtsklicke die App und wähle **Öffnen**,<br/>
> oder gehe zu **Systemeinstellungen → Datenschutz & Sicherheit** und klicke **Trotzdem öffnen**.<br/>
> Details siehe [Apples offizielle Anleitung](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac).

<!-- tabs:end -->

Fehlt ein Paket vorübergehend, lade die Seite später neu. Release-Assets werden ggf. noch hochgeladen.

<br/>

## Nutzung

### Ersteinrichtung

#### Voraussetzungen

- Telefon und Desktop müssen im selben LAN sein (z. B. dasselbe Wi-Fi).
- <del>Bei komplexem Netzwerk zuerst testen, ob der Desktop die Telefon-IP pingen kann.</del>
  - Neuere Desktop-Versionen unterstützen automatische Telefon-IP-Erkennung — oft nicht mehr nötig.

#### Am Telefon

1. LifeUp auf die neueste Version aktualisieren.
2. In LifeUp `Settings` → `Labs` öffnen und **LifeUp Cloud** installieren.
3. LifeUp Cloud öffnen und erforderliche Berechtigungen erteilen:
   - Schwebendes Fenster / Über andere Apps einblenden
   - LifeUp-Daten lesen
4. In LifeUp Cloud **Start Service** tippen. Am Ende des Countdowns ertönt ein Signal und der Computer zeigt eine Erinnerung an.

**Empfohlene Zusatzeinrichtung**

- Kompatibilitätskonfiguration für LifeUp und LifeUp Cloud; Akkuoptimierung deaktivieren, um Hintergrund-Kills zu reduzieren.
- Bei MIUI (Xiaomi/Redmi) für beide Apps **Display UI in background** erlauben.
- LifeUp und LifeUp Cloud laufen lassen.

#### Am Desktop

1. Desktop-App aus dem Release-Paket installieren.
2. In den Desktop-Einstellungen die in LifeUp Cloud angezeigte Service-IP eintragen.
   - Ab Desktop v1.1.0+: **Auto Connect** ausprobieren.
3. Bei korrekter Konfiguration solltest du LifeUp-Daten am Desktop sehen.
   - Bei Fehlern die Zusatzeinrichtung oben prüfen.

### Wiederholte Nutzung

1. LifeUp und LifeUp Cloud am Telefon öffnen.
2. In LifeUp Cloud **Start Service** tippen.
3. Desktop-Client starten.

<br/>

## FAQ

<details>
<summary>Kann ich Aufgaben vom Desktop hinzufügen?</summary>

Ja. Die aktuelle Desktop-Version unterstützt grundlegendes Anlegen von Aufgaben.

Noch nicht alle erweiterten In-App-Aufgabenoptionen sind am Desktop verfügbar. Für komplexe Konfigurationen nutze die mobile App oder rufe APIs über LifeUp Cloud auf.

</details>

<details>
<summary>Ich habe in LifeUp Cloud „Request LifeUp Permission“ getippt, aber nichts passiert / API not found.</summary>

1. Wenn nichts passiert, hast du die Berechtigung ggf. schon erteilt.
2. Bei „API not found“: Member-Beta beitreten und LifeUp auf die neueste Beta aktualisieren.

</details>

<details>
<summary>Nach längerer Telefonsperre kann der Desktop keine Daten mehr lesen.</summary>

Kompatibilitätskonfiguration für LifeUp und LifeUp Cloud durchführen.

</details>

<details>
<summary>Wenn LifeUp und LifeUp Cloud im Hintergrund sind, schlagen einige APIs fehl.</summary>

> Das betrifft meist nicht die grundlegende Desktop-Nutzung, kann aber eigene API-Aufrufe beeinträchtigen.

Stelle sicher, dass LifeUp Cloud die Berechtigung Schwebendes Fenster / Über andere Apps einblenden hat.

Bei MIUI (Xiaomi/Redmi) zusätzlich **Display UI in background** für beide Apps aktivieren.

</details>

<details>
<summary>Windows-Installation schlägt fehl mit `Failed to launch JVM`.</summary>

Referenz: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Das hängt meist mit der lokalen JVM-Zugänglichkeitskonfiguration zusammen.

Häufiger Workaround: diese Zeilen in `~/.accessibility.properties` auskommentieren:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Nach dem Bearbeiten App neu starten und erneut testen.

> `~` ist dein Benutzer-Home-Verzeichnis.

</details>

<br/>

## Mitwirken

Der Quellcode von LifeUp Desktop ist unter [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE) verfügbar. Das ist nicht die Standard-MIT-Lizenz. Beachte die Bedingungen, wenn du den Code änderst oder weitergibst. Für Schriften, Symbole und andere Ressourcen gelten eigene Bedingungen.

Quellcode:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
