# V74 — Hardening Android e preparazione build

## Interventi effettivi
- Protocollo HELLO 74, versione Android 74, icona del gioco ricavata dalla moneta originale.
- Snapshot privati: coda indipendente per ogni socket. Al più un invio in corso e uno snapshot in attesa per peer; gli stati intermedi ancora non trasmessi vengono sostituiti dal più recente. I comandi giocatore mantengono la loro coda e la validazione sul motore originale. Le connessioni lente non trattengono la coda degli snapshot degli altri telefoni; il trasporto Bluetooth fisico rimane condiviso.
- Alla chiusura di un socket vengono invalidati gli snapshot pendenti; un rientro usa un nuovo socket. Il frame di benvenuto mantiene la precedenza tramite il lock del socket.
- Rimossa la sincronizzazione sull'intera Activity durante i broadcast; controllo epoch nel ciclo di invio. Broadcast di lobby ancora sequenziali, separati dalla coda snapshot.
- Margini di sicurezza per barre e ritagli dello schermo su Android 15+ (target SDK 35); blocco esplicito dei caricamenti di rete in entrambe le WebView. Da verificare su dispositivo reale.
- Compatibilità dichiarata API 23 preservata nella nuova classe Java, evitando l'interfaccia BiConsumer di API 24. Regolamento, texture V73 e modalità grafiche conservati.
- Workflow GitHub Actions per produrre e verificare la firma di un APK debug e raccogliere report lint. Non è una build già eseguita o firmata qui.

## Test effettuati in locale
Eseguire `bash tests/run-local.sh` con Node.js, JDK e Python/Playwright/Chromium disponibili (i test browser usano `/usr/bin/chromium`).
- Sintassi di tutti i file JS.
- Proiezione privata, carte coperte, comandi fuori turno o duplicati (Node).
- Cronometri delle chiamate e sospensione/ripresa (Node).
- Registro dei posti e sostituzione socket (Java indipendente da Android).
- Coda snapshot: 10.000 aggiornamenti accorpati, invalidazione, cancellazione, due peer con writer realmente bloccato in un thread (Java indipendente da Android).
- Poteri e votazioni Zordy, scelte multiple, conferme lettura, FIFO (Chromium/motore reale con bridge simulato).
- Recupero mano e prompt, sospensione e ripresa dei cronometri (Chromium/bridge simulato).
- UI guest: carte, revisione, input conservato, comandi, prompt, riconnessione, tre viewport landscape (Chromium/bridge simulato).

## Checklist su telefoni (da eseguire)
- [ ] Compilazione Gradle e Android Lint, verifica firma APK, installazione su due dispositivi.
- [ ] Modalità locale contro bot, avvio app in orizzontale, notch/barre/tastiera non coprono i comandi.
- [ ] Bluetooth in modalità aereo, associazione, ricerca, stanza, Pronto, avvio; poi stessa prova con 3–8 telefoni (limite hardware RFCOMM possibile).
- [ ] Una partita completa, mani diverse, carte coperte, fase di puntata, Bugiardo, poteri, scelte multiple, reazioni, Zordy, Concilio, conferme lettura.
- [ ] Disconnessione e rientro durante turno, scelta e timer; rientro dopo chiusura del guest; controllo che il posto sia preservato e nessun comando venga duplicato.
- [ ] Telefoni lenti: profilo leggero/classico, misure di memoria, frame time e consumo energetico su host e guest; stress con un collegamento lento, senza bloccare gli altri.
- [ ] Chiusura host: tutti i guest informati della perdita della partita. Ripresa dopo arresto dell'host non prevista.

## Limiti noti
Nessun SDK Android o Gradle disponibile in questo ambiente, tentativo di download fallito per risoluzione DNS. MainActivity, risorse Android e workflow non compilati qui; niente APK prodotto. Nessun test fisico, né misure di RAM/FPS/batteria. Alcuni effetti assistiti dall'Arbitro restano sull'host; nessuna migrazione dell'host, nessun recupero della partita dopo chiusura host e nessuna sostituzione automatica di chi abbandona. Una scelta obbligatoria può restare sospesa. La UI guest è una reinterpretazione mobile, non una copia integrale di tutte le finestre originali. La capienza di 8 giocatori è prevista dal codice ma non verificata su 8 telefoni. Candidata beta, non release certificata.
