# Otto Pirata V73 — Mobile UI Alpha

## Novità
- Postazione ospite in WebView dedicata, senza caricare il motore completo o i mazzi nascosti. Layout landscape a due colonne: ciurma, tavola, mano privata; sulla destra pirata, poteri, reazioni, scelte e puntate. Texture del gioco, semi colorati, retro per carte coperte, evidenziazione del giocatore di turno e del proprio posto. La carta personale si gioca con due tocchi (selezione e conferma); i poteri e le altre azioni usano pulsanti espliciti. La vista si adatta a schermi corti; mano e ciurma scorrono orizzontalmente, pannello laterale verticalmente.
- Il bridge Android trasferisce lo stato ricevuto esclusivamente alla WebView ospite, usa JSON quotato, verifica sessione/socket, limita la lunghezza dei comandi e blocca navigazioni. Nessuna dipendenza web remota. La WebView ospite non possiede il motore, non riceve il mazzo completo; i dati pubblici e privati sono ancora calcolati sull'host. I testi di nomi e prompt sono inseriti come testo, non HTML. La versione di protocollo è 73 per evitare mescolanza con client precedenti.
- Aggiornamenti indipendenti di ciurma, tavola, mano, lettura, scelte, chiamate, poteri e puntate. I secondi del cronometro aggiornano solo il testo: non distruggono i controlli o i valori digitati. I comandi ordinari usano l'ultima revisione disponibile, non quella catturata alla creazione del pulsante. I token e la validazione dell'host restano invariati. In riconnessione i controlli sono bloccati da un overlay e la vista si riattiva dopo uno snapshot valido; il posto resta riservato come V72.
- Menu principale: selezione persistente Grafica Leggera/Classica (predefinita Leggera). Sul guest il profilo leggero usa tavolo uniforme e meno ombre; sull'host riduce ulteriormente ombre, filtri e testo decorativo rispetto alle regole mobile già presenti. La modalità Classica ripristina più texture/decori, non ripristina le texture sorgenti a piena risoluzione; restano le precedenti regole responsive. Non cambiano le animazioni funzionali o la durata delle finestre di gioco.
- Texture ridimensionate: carte e retro max 720×1008, legni/pelli max 1080×360, tavolo max 1200×675; moneta WebP 384×384 conservata. Rimossa la copia PNG non referenziata. Risorse grafiche su disco da 8.800.913 a 1.944.346 byte (−77,9%); pixel WebP complessivi da 22.167.256 a 8.369.901 (−62,2%). Sono misure dei file, non misure di RAM, batteria o FPS effettivi.
- Motore host: costruzione della lista pubblica di carte una sola volta per pubblicazione; controllo condiviso dell'azionabilità fra i destinatari. Conservato il polling V72 a 350 ms, con deduplicazione degli snapshot, per non perdere transizioni asincrone dei poteri. Le regole e le precedenze non sono state cambiate.

## Verifiche ripetibili
```
node --check app/src/main/assets/js/game.js
node --check app/src/main/assets/js/guest.js
node tests/room-smoke.cjs
node tests/room-v72-timer.cjs
python tests/room-v71-browser.py
python tests/room-v72-browser.py
python tests/room-v73-guest.py
javac -d /tmp/otto73-test app/src/main/java/it/ottopirata/mobile/RoomRoster.java tests/java/RoomRosterTest.java
java -cp /tmp/otto73-test it.ottopirata.mobile.RoomRosterTest
```
I test Node e Chromium verificano la proiezione privata, la non divulgazione di carte coperte, i comandi, i token, votazioni e riconnessione. Il test guest usa snapshot di prova e un bridge simulato; verifica invio dei comandi con revisione aggiornata, mantenimento della selezione della carta e della quantità mentre si aggiorna lo stato, prompt, letture, recupero UI, trattamento letterale dei nomi, layout 640×320 / 740×360 / 960×540. Richiede Playwright e Chromium desktop. Il test Java verifica solo RoomRoster, non MainActivity o Android.

## Collaudo fisico (non eseguito)
Installare una build V73 su almeno due telefoni, creare stanza, avviare partita e testare tutto il ciclo in modalità aereo con Bluetooth acceso. Provare le modalità grafiche, un telefono con risorse limitate, la tastiera durante le puntate, più di due telefoni e una disconnessione durante una scelta. Misurare frame time, RAM e batteria usando Android Studio Profiler. Verificare eventuali limiti di RFCOMM del dispositivo host.

## Limiti
Non è un APK: SDK Android/Gradle e telefoni fisici non sono disponibili nell'ambiente di sviluppo. Il bridge MainActivity e la grafica in Android WebView non sono stati compilati o collaudati su Android. La UI guest è una reinterpretazione mobile delle texture originali, non una copia identica delle carte riccamente illustrate o della tavola host; il testo delle scelte speciali è reso con controlli generici, senza riprodurre tutte le finestre originali. La lobby resta nativa e semplice. Restano i limiti V72: perdita dell'host, nessuna migrazione, abbandono definitivo durante scelta obbligatoria, alcuni effetti assistiti dall'Arbitro, massimo di sette connessioni simultanee non collaudato. Nessuna garanzia di fluidità o consumo su hardware reale prima delle misurazioni. Il profilo leggero non cambia la logica del gioco.
