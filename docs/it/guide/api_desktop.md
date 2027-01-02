<h1 align="center" padding="100">Client desktop (API) rete locale 🖥</h1>

Gestisci le attività, il diario e gli articoli del negozio del telefono da Windows, Linux o macOS. Il client si collega a LifeUp Cloud tramite la rete locale.

**Non è un'app autonoma.** Legge i dati offline di LifeUp dal telefono tramite accesso API.

## Anteprima di LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **La versione 2.0 è in sviluppo e non è ancora stata pubblicata.** Il timer di concentrazione funziona anche offline sul computer. Per sincronizzare e leggere i dati devi connetterti al telefono associato. Con le versioni precedenti, esegui sul telefono modifiche come la rimozione della condizione di fine di un’attività ricorrente.

In **Impostazioni → Lingua** puoi seguire la lingua del sistema o scegliere fra 14 lingue. Riavvia l’app per applicare la modifica.

Scorri le immagini in orizzontale e fai clic per ingrandirle. Gli esempi sono in inglese.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'Immagine precedente';--next:'Immagine successiva'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="Nella schermata principale trovi elenchi, attività, scadenze e ricompense.">
    <figcaption>Nella schermata principale trovi elenchi, attività, scadenze e ricompense.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="Controlla gli effetti prima di usare il buono per giocare su Steam.">
    <figcaption>Controlla gli effetti prima di usare il buono per giocare su Steam.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="Abbina Steam a un conto alla rovescia di 30 minuti.">
    <figcaption>Abbina Steam a un conto alla rovescia di 30 minuti.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="Apri i dettagli di una riflessione per copiarla o condividerla come scheda.">
    <figcaption>Apri i dettagli di una riflessione per copiarla o condividerla come scheda.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="Se la connessione automatica non riesce, inserisci l’IP del servizio indicato in LifeUp Cloud.">
    <figcaption>Se la connessione automatica non riesce, inserisci l’IP del servizio indicato in LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### Avviare Steam con un buono :id=desktop_effects

Nel **Negozio**, crea o modifica un buono Steam e apri la scheda **Effetti desktop**. Aggiungi l’azione per aprire un’app, scegli l’installazione di Steam su questo computer e aggiungi un conto alla rovescia di `30` minuti. Le frecce cambiano l’ordine. **Prova** esegue davvero l’azione, quindi Steam si apre su questo computer, ma il buono non viene consumato. Poi **salva** l’oggetto intero e, se serve, acquistane uno. Se vuoi aprire Steam solo sul computer, lascia vuoto l’effetto URL sul telefono.

1. Nell’**Inventario**, seleziona **Usa** sul buono. Si apre solo una finestra di conferma senza consumarlo; gli effetti desktop sono mostrati in sola lettura.
2. Controlla quantità ed effetti, poi fai clic su **Usa**. Dopo la conferma dell’utilizzo da parte del telefono, Steam si apre sul computer e parte il conto alla rovescia. Allo scadere senti un suono e vedi un promemoria. Il gioco resta aperto.

Il solo acquisto non attiva mai gli effetti. Gli effetti si attivano una volta per ogni utilizzo confermato su questo computer, anche con più buoni insieme. Usare il buono sul telefono o su un altro computer non li attiva qui. Gli effetti sul telefono restano attivi: evita di aprire due volte lo stesso URL.

Aggiorna LifeUp e LifeUp Cloud per consentire a `item.profile_guard` di associare le impostazioni locali al profilo e all’oggetto corretti. Le funzioni di base restano disponibili nelle versioni precedenti. Il conto alla rovescia è indipendente dal Pomodoro del telefono. Tieni aperto LifeUp Desktop fino alla fine.

Un buono studio può aprire un’app locale, una pagina HTTP(S), un file, una cartella o una nota di Obsidian tramite un link supportato dall’app. Puoi anche mostrare un messaggio personalizzato, eseguire un comando rapido di macOS o inviare una richiesta HTTP POST a un webhook sull’indirizzo di loopback locale.

### Dopo un compito :id=desktop_activity

Controlla i livelli degli attributi o sfoglia il negozio per acquistare oggetti. In **Riflessioni**, visualizza le foto a grandezza naturale o esporta le voci in Markdown. Le **Impostazioni** presentano le funzioni per computer, inclusa un’azione esplicita che apre il repository pubblico per la personalizzazione assistita dall’IA ai sensi della [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE); non vengono inviate credenziali né dati utente. Le statistiche mostrano la percentuale di attività completate e il tempo di concentrazione nel periodo scelto, oltre a grafici di attività facoltativi quando supportati: barre etichettate di guadagno/perdita EXP con il netto, e un grafico ad anello delle fonti degli oggetti con legenda testuale per i guadagni e quantità di consumo separate. Il totale dei giorni non dipende dal periodo selezionato. Se i dati non si caricano, verifica che i dispositivi siano sulla stessa rete Wi-Fi e che il servizio LifeUp Cloud sia attivo.

<br/>

## Download

Tutti i pacchetti desktop sono pubblicati su [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> Prima di usare il desktop, assicurati che LifeUp Cloud sia v2.0.0 o superiore.<br/>
> Se usi la build GitHub Releases, aggiorna LifeUp Cloud in `Settings` → `Labs`.<br/>
> Se usi la build Google Play, puoi aggiornare da [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) o [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> Alcuni browser possono bloccare il download dell'installer per policy di sicurezza. Scegli **Mantieni/Consenti** (il testo varia per browser) o usa un altro downloader.

### Piattaforme di installazione

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> L'MSI non è attualmente firmato EV, quindi Windows può mostrare un avviso «app non riconosciuta».<br/>
> Dopo aver confermato che il file proviene dal release ufficiale GitHub, clicca **Altre informazioni → Esegui comunque**.

#### **Linux**

- Scarica da [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) e usa `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- Le build macOS non sono ancora completamente testate; alcune funzioni come **Auto Connect** possono non essere disponibili.

> [!TIP]
> **Gatekeeper / firma macOS**<br/>
> Le build macOS attuali non sono notarizzate. Può comparire un avviso «sviluppatore non identificato».<br/>
> Puoi aprire il `.dmg`, spostare l'app in Applicazioni, poi fare clic destro sull'app e scegliere **Apri**,<br/>
> oppure andare in **Impostazioni di sistema → Privacy e sicurezza** e cliccare **Apri comunque**.<br/>
> Vedi la [guida ufficiale Apple](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) per i dettagli.

<!-- tabs:end -->

Se un pacchetto manca temporaneamente, riprova più tardi. Gli asset del release possono essere ancora in upload.

<br/>

## Come usare

### Configurazione iniziale

#### Prerequisiti

- Telefono e desktop devono essere sulla stessa LAN (ad esempio, la stessa Wi-Fi).
- <del>Se la rete è complessa, verifica prima se il desktop riesce a fare ping all'IP del telefono.</del>
  - Le versioni recenti del desktop supportano il rilevamento automatico dell'IP del telefono, quindi spesso non serve.

#### Sul telefono

1. Aggiorna LifeUp all'ultima versione.
2. In LifeUp, apri `Settings` → `Labs`, poi installa **LifeUp Cloud**.
3. Apri LifeUp Cloud e concedi i permessi richiesti:
   - Permesso finestra flottante / disegna sopra altre app
   - Permesso lettura dati LifeUp
4. Tocca **Start Service** in LifeUp Cloud. Al termine del conto alla rovescia il computer emette un suono e mostra un promemoria.

**Configurazione aggiuntiva consigliata**

- Esegui la configurazione di compatibilità sia per LifeUp che per LifeUp Cloud, e disabilita l'ottimizzazione batteria per ridurre chiusure in background.
- Se usi MIUI (Xiaomi/Redmi), consenti **Display UI in background** per entrambe le app.
- Mantieni LifeUp e LifeUp Cloud in esecuzione.

#### Sul desktop

1. Installa l'app desktop dal pacchetto release.
2. Nelle impostazioni desktop, inserisci l'IP del servizio mostrato in LifeUp Cloud.
   - Nel desktop v1.1.0+, puoi provare **Auto Connect**.
3. Se tutto è configurato correttamente, dovresti vedere i dati LifeUp sul desktop.
   - Se fallisce, rivedi la configurazione aggiuntiva sopra.

### Uso successivo

1. Apri LifeUp e LifeUp Cloud sul telefono.
2. Tocca **Start Service** in LifeUp Cloud.
3. Avvia il client desktop.

<br/>

## FAQ

<details>
<summary>Posso aggiungere Compiti dal desktop?</summary>

Sì. La build desktop attuale supporta la creazione base di Compiti.

Tuttavia, non tutte le opzioni avanzate Compiti in-app sono ancora disponibili sul desktop. Per configurazioni complesse, usa l'App mobile o chiama le API tramite LifeUp Cloud.

</details>

<details>
<summary>Ho cliccato «Request LifeUp Permission» in LifeUp Cloud, ma non è successo nulla / API not found.</summary>

1. Se non succede nulla, potresti averlo già concesso.
2. Se compare API not found, unisciti alla beta membri e aggiorna LifeUp all'ultima versione beta.

</details>

<details>
<summary>Dopo il blocco del telefono per un po', il desktop non legge più i dati.</summary>

Esegui la configurazione di compatibilità sia per LifeUp che per LifeUp Cloud.

</details>

<details>
<summary>Quando LifeUp e LifeUp Cloud sono in background, alcune API non si eseguono.</summary>

> Di solito non influisce sull'uso base del desktop, ma può influire sulle chiamate API personalizzate.

Assicurati che LifeUp Cloud abbia il permesso finestra flottante/disegna sopra altre app.

Se usi MIUI (Xiaomi/Redmi), abilita anche il permesso **Display UI in background** per entrambe le app.

</details>

<details>
<summary>L'installazione Windows fallisce con `Failed to launch JVM`.</summary>

Riferimento: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

Di solito è legato alla configurazione locale di accessibilità JVM.

Un workaround comune è commentare queste righe in `~/.accessibility.properties`:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

Dopo la modifica, riavvia l'app e riprova.

> `~` indica la home directory dell'utente.

</details>

<br/>

## Contributo

Il codice sorgente di LifeUp Desktop è disponibile con licenza [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE), diversa dalla MIT standard. Consulta le condizioni prima di modificare o ridistribuire il codice. Font, icone e altre risorse hanno condizioni proprie.

Codice sorgente:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
