# KitchenMetrics — falle, miglioramenti e suggerimenti futuri

5 dicembre 2026 · Michael

La parte scientifica di KitchenMetrics è solida; le falle vere stanno nell'archivio dei dati, nella protezione dei dati e nella manutenibilità del codice. L'analisi riguarda la versione 2.2.0 (commit `7bf827a`); la suite di test è stata eseguita su una copia separata, senza modificare il progetto.

## Cosa è stato verificato

**113 suite, 42.506 controlli superati, 0 falliti.** Una sola suite, `docs_current.test.js`, va in errore invece di fallire in modo pulito: quando git non risponde, la riga 229 usa comunque la data mancante. Il caso si presenta in una copia senza la cartella `.git`.

Punti di forza confermati sul codice:

- ogni numero porta la sua fonte e c'è un oracolo per ogni motore;
- le date sono calcolate bene, sul giorno locale e non in UTC;
- c'è un controllo degli inserimenti HTML (`innerhtml_audit`);
- c'è un motore di mutation testing (`tools/mutation`).

## Falle in ordine di gravità

| Gravità | Falla                                    | Dove                                  |
|---------|------------------------------------------|---------------------------------------|
| Alta    | Archivio dati che non regge la crescita  | core.js, haccp.js:8264                |
| Alta    | PIN del Vault debole e backup in chiaro  | vault.js:180, KitchenMetricsBridge.kt |
| Media   | WebView più esposta del necessario       | MainActivity.kt:252                   |
| Media   | Avvio pesante e codice monolitico        | index.html, haccp.js, i18n.js         |
| Bassa   | Suite di test più piccola di come appare | tests/, .github/workflows/tests.yml   |
| Bassa   | Pacchetto condiviso non pulito           | radice del progetto                   |
| Bassa   | Piccoli errori aperti                    | core.js:633, README.md                |

### 1. L'archivio dei dati non regge la crescita

Tutti i dati stanno in localStorage, copiato in SharedPreferences su Android: registri HACCP, magazzino, Vault e operatori, 73 chiavi in tutto.

- I registri HACCP crescono per anni, perché la legge chiede di conservarli.
- Le foto delle pulizie (1024 px, JPEG al 70%, circa 100–200 KB l'una) finiscono dentro i record in base64 (`haccp.js:8264`).
- localStorage nella WebView ha un limite di qualche MB.
- SharedPreferences tiene tutto in RAM e a ogni salvataggio riscrive l'intero file; il file dei dati demo pesa già 1,5 MB.

Con una foto di pulizia al giorno lo spazio finisce in settimane, e ogni salvataggio rallenta.

**Rimedio:** SQLite (plugin Capacitor) per i registri, e foto come file veri. Il ponte nativo sa già salvare file (`saveManualFile`).

### 2. Il PIN del Vault si indovina in un attimo e il backup è in chiaro

- Il PIN (4–8 cifre) è trasformato con djb2 a 32 bit (`vault.js:180`): provare tutte le combinazioni richiede pochi secondi. L'app lo dichiara onestamente ("non è crittografia"), ma resta un punto debole.
- Il backup completo (clienti del Vault, operatori, HACCP) viene copiato in chiaro in `Documenti/KitchenMetrics/Backup/` (`loadPublicBackupMirror`). Da lì lo leggono il PC via USB, i gestori di file e le app di sincronizzazione cloud del telefono. Il backup automatico di Google era stato chiuso proprio per evitare questo.

**Rimedio:** caricare l'app con `WebViewAssetLoader` (`https://appassets.androidplatform.net`) invece di `file:///android_asset`. Diventa un contesto sicuro e WebCrypto funziona; il motivo scritto per usare djb2 è proprio che WebCrypto non è disponibile da `file://`. A quel punto:

- PIN con PBKDF2;
- backup e Vault cifrati con AES-GCM e una frase segreta;
- `allowFileAccess=true` non serve più.

### 3. La WebView è più esposta del necessario

- `shouldOverrideUrlLoading` termina con `else -> false` (`MainActivity.kt:252`): schemi sconosciuti vengono caricati dentro la WebView.
- Il ponte `AndroidBridge` espone salvataggio ed eliminazione di file.
- Con 312 `innerHTML`, 393 `onclick` in linea e 1.133 stili in linea, oggi non si può applicare una Content Security Policy.

**Rimedio:** bloccare tutto ciò che non è asset locale, poi spostare progressivamente gli `onclick` in listener per poter attivare la CSP.

### 4. Avvio pesante e codice monolitico

- All'avvio vengono letti 53 script in sequenza, circa 4,7 MB di JavaScript, più `index.html` da 680 KB. Solo `i18n.js` pesa 1,3 MB e `haccp.js` 800 KB.
- Circa 875 funzioni e 70 variabili stanno nello stesso spazio globale: due nomi uguali si sovrascrivono in silenzio.
- La roadmap lo prevede già (punto P3 di `TODO-2026-11-29.md`).

**Rimedio:** caricare i pannelli solo quando si aprono e introdurre un build step offline e deterministico (es. esbuild) con moduli ES.

### 5. La suite di test è più piccola di come appare

- L'81% dei controlli (34.360 su 42.506) viene da una sola suite, la traduzione (`i18n.test.html`).
- I test end-to-end sono 6, eseguiti su 2 browser.
- La CI su GitHub lancia solo `run_all.js`: niente Playwright, niente `./gradlew test` o lint Android, e Node 20 contro il 22 usato in locale.

**Rimedio:** aggiungere alla CI e2e, gradle e lint, e dichiarare i conteggi anche senza la parte i18n.

### 6. Il pacchetto condiviso non è pulito

- `CLAUDE.md` e `ONBOARDING-AI.md` rimandano a `STATO-E-DEBITI.md` e `TODO.md`, che nella copia risultano cancellati (git status: `D`).
- La copia contiene i carteggi privati `*-LOCAL`, una PDF di Gmail, `dev-fixtures-LOCAL`, un video WhatsApp da 58 MB e tutta la storia git (777 commit). Nella storia non risultano chiavi o password.

**Rimedio:** uno script che prepara il pacchetto condiviso escludendo `*-LOCAL`, `.git` e i file multimediali.

### 7. Piccoli errori aperti

- Bug P0 ancora presente: su iOS il promemoria aggiornamenti mostra il link di Google Play (`core.js:633`).
- Il README indica v2.1.0, il codice è alla 2.2.0.
- `docs/planning/HANDOFF-AI.md` supera i 120 KB: per un'IA conviene un riepilogo breve più l'archivio.

## Suggerimenti futuri per la Cucina Intelligente

Tutte le proposte rispettano il principio di un telefono senza internet.

1. **Registro HACCP a prova di manomissione.** Ogni record porta l'impronta SHA-256 del precedente, a catena, ed è esportabile per ASL e NAS con l'impronta finale. Davanti a un ispettore vale più di qualsiasi grafica. Richiede il contesto sicuro della falla 2.
2. **Sonde e frigo via Bluetooth** (già in roadmap P2). Il registro delle temperature si compila da solo, e un controllo avvisa per batterie scariche o sonde mute.
3. **Notifiche locali** per lotti in scadenza, frigo fuori range, olio da cambiare e registri mancanti, più un briefing di apertura cucina.
4. **Voce a mani libere** con il riconoscimento offline del sistema operativo, e **timer per ogni cestello**: oggi in `fryer_service.js` non c'è nessun timer.
5. **Foto di DDT, fatture ed etichette** che precompilano il ricevimento merci, sempre con stato "da confermare" da parte di una persona. Così resta rispettata la regola sugli allergeni da scheda tecnica verificata.
6. **Ricerca nel manuale HACCP e nelle norme con numero di pagina**, con BM25 in JavaScript sul telefono, senza nessun modello.
7. **Più dispositivi senza internet:** un tablet o un piccolo box in cucina che sincronizza gli altri telefoni in rete locale. È l'alternativa offline al modulo multi-sede previsto in P3.
8. **Sezione 3D del pezzo** con le isoterme che avanzano durante la cottura, con three.js incluso nell'app e quindi offline.

## Da dove partire

Le prime due falle, archivio e cifratura, vanno affrontate per prime: sono quelle che possono far perdere o esporre i dati di un cliente vero. Le altre migliorano la qualità senza rischi immediati.

- [ ] Spostare registri HACCP e foto in SQLite e file
- [ ] Passare a `WebViewAssetLoader` e cifrare PIN, Vault e backup
- [ ] Chiudere gli schemi sconosciuti nella WebView
- [ ] Aggiungere e2e, gradle e lint alla CI
- [ ] Preparare lo script del pacchetto condiviso
