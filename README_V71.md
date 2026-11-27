# Otto Pirata V71 — Effects Room Alpha

Progetto Android Studio completo, aggiornamento della V70. SDK 35, JDK 17, stesso applicationId. Non contiene un APK compilato. Per giocare in locale Bluetooth, installare la stessa versione su tutti i telefoni; usare il menu Crea stanza / Unisciti, pronti e avvio host. L'host conserva il motore originale, i client usano ancora l'interfaccia nativa testuale provvisoria.

## Modifiche
- 34 finestre di scelta del motore instradate esplicitamente al proprietario: assegnazione/cambio pirata, carte, bersagli, Giudice, Zordy e spareggio, Concilio, conferme di reazioni, selezione di effetti. Aggiunto il ramo remoto per la conferma di una prenotazione. Le scelte sono gestite dai callback originali del motore, non da una copia delle regole.
- Poteri diretti presentati al client quando il motore è disponibile, con validazione del posto, utilizzi, fase e bersagli; i poteri liberi sono per ora avviabili da remoto soltanto negli intervalli in cui il motore è disponibile, non durante tutte le animazioni originali.
- Chiamate libere, ultimatum e passaggio al motore originale; i timer restano sull'host. Ogni client vede soltanto le proprie chiamate. Conferma «Ho letto» pubblica dal rispettivo telefono; watchdog originale di 20 secondi conservato.
- Identità delle richieste, revisione separata per postazione, controllo campi e pulsanti, rifiuto di replay e comandi fuori posto. Le finestre private instradate sono nascoste visivamente sull'host. Disabilitati passaggio del dispositivo e sblocco della mano remota nell'interfaccia host.
- Stato deduplicato per postazione, campionamento 350 ms, aggiornamento del cronometro senza ricostruire i controlli se non cambiano gli altri dati. Nessun nuovo framework o dipendenza runtime.

## Test ripetibili
- `node --check app/src/main/assets/js/game.js`
- `node tests/room-smoke.cjs` — proiezione privata, comandi ordinari e controlli (motore simulato).
- `python tests/room-v71-browser.py` — Python Playwright + Chromium desktop (`/usr/bin/chromium`), HTML/CSS/JS effettivi caricati inline senza rete, stato di partita predisposto. Verifica scelte multiple, campo select, token errati, voto reale Zordy con maggioranza, conferme pubbliche, coda FIFO con motore chiamate reale. Non è una partita completa e non prova il trasporto Bluetooth.

## Limiti da affrontare
- Nessuna compilazione Android o prova fisica Bluetooth; SDK non disponibile nell'ambiente di sviluppo. Nessuna garanzia di 7 client contemporanei su ogni chipset.
- Non tutti i percorsi di poteri e reazioni sono collaudati; l'Arbitro e alcuni percorsi assistiti restano sull'host, così come gestione avanzata del mercato e avanzamento dei round. Non c'è ancora una replica grafica completa del tavolo sui client. Non c'è protezione crittografica contro un host modificato: l'host contiene l'intero stato.
- Non è implementata la riconnessione; un client che si scollega durante una scelta obbligatoria può lasciare il motore in attesa. Il successivo lavoro V72 deve risolvere disconnessione, timeout e ripresa, e aggiungere riscontro degli errori dei comandi.
- Nessuna misura su telefoni di fascia bassa; l'ottimizzazione è progettuale e da profilare su hardware reale.
