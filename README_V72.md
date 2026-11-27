# Otto Pirata V72 — Reconnect Room Alpha

Progetto Android Studio completo, successore V71. Installare la stessa V72 su tutti i telefoni: il protocollo HELLO 72 non è compatibile con V71. Android SDK 35, JDK 17, minSdk 23; compilazione iniziale Gradle con Internet, partita senza Internet. Nessun APK incluso.

## Rientro e gestione delle interruzioni
- Il server RFCOMM dell'host resta in ascolto dopo l'avvio. Se il listener cade tenta di riaprirsi. I posti sono riservati per tutta la stanza, con nome, numero e identità Bluetooth associata a una credenziale casuale persistente dell'app ospite. Un nuovo dispositivo/credenziale non può occupare il posto di un pirata a partita iniziata. Un nuovo socket valido sostituisce il vecchio; la pulizia ritardata del vecchio socket non scollega quello nuovo.
- PING/PONG ogni 4 s; controllo inattività oltre 16 s, con rilevazione dipendente dallo scheduling Android. Tentativi di rientro automatico fino a sei per ciclo, con ritardo crescente; dopo un rientro riuscito il contatore riparte. I comandi non vengono accodati per l'invio al prossimo socket. Rientro manuale dall'interfaccia o dal menu «Rientra nell’ultima stanza», con indirizzo/credenziale conservati in SharedPreferences. Selezionare l'host manualmente se i permessi non sono più concessi.
- Il motore rimane sull'host: nessun ripristino artificiale o ridistribuzione. Alla riconnessione si invalida la proiezione per il posto e si invia uno stato privato aggiornato (mano, ruolo, valuta, poteri disponibili, scelta/lettura pendente). I token delle decisioni già in corso restano validi; comandi da socket sostituiti, posti offline o scelte obsolete non sono accettati. Non viene inviato un salvataggio integrale agli ospiti.
- Avviso sui telefoni e sul tavolo host con i nomi in riconnessione. Una scelta obbligatoria aspetta il proprietario. Chiamate libere/ultimatum sospendono il timer quando un giocatore offline ancora eleggibile deve poter scegliere; alla ripresa si usa il tempo residuo. Il watchdog «Ho letto» non conferma per conto di un lettore offline. Altre azioni non dipendenti dal posto offline possono continuare; niente sostituzione automatica con bot e nessun cambiamento al regolamento locale.
- Schermo mantenuto acceso durante la stanza; gestione di rotazione landscape senza ricreare l'Activity per i cambi di configurazione dichiarati. Conferma prima di uscire dall'host tramite Indietro.

## Test automatizzati eseguiti
Dalla cartella del progetto:
```
node --check app/src/main/assets/js/game.js
node --check app/src/main/assets/js/effect-call-windows.js
node tests/room-smoke.cjs
node tests/room-v72-timer.cjs
python tests/room-v71-browser.py
python tests/room-v72-browser.py
javac -d /tmp/otto72-test app/src/main/java/it/ottopirata/mobile/RoomRoster.java tests/java/RoomRosterTest.java
java -cp /tmp/otto72-test it.ottopirata.mobile.RoomRosterTest
```
I test Python richiedono Playwright e Chromium desktop (percorso /usr/bin/chromium, adattabile). I test riguardano il motore web, la proiezione e il registro Java indipendente; non compilano né emulano Android. Verificate le regressioni V71, i posti riservati, la sostituzione socket, le mani/finestre in sospeso, l'hold del watchdog e dei timer (anche durante la risoluzione di un altro effetto).

## Collaudo fisico necessario
1. Installare la V72 su almeno 2 telefoni, concedere i permessi, creare la stanza e connettersi. Pronti, avvio host, impostazione e distribuzione.
2. Spegnere il Bluetooth del guest durante una mano, riattivarlo e verificare il medesimo posto, pirata e carte, poi una mossa valida. Ripetere durante una scelta di carte, una votazione, una chiamata e «Ho letto». Controllare avviso host, cronometro residuo e che nessuna azione venga ripetuta.
3. Chiudere/riaprire l'app ospite e usare il rientro manuale. Provare anche un dispositivo non iscritto, perdita di segnale e riaccensione Bluetooth host. Ripetere con più telefoni e modalità aereo con Bluetooth acceso.

## Limiti
SDK Android/Gradle e dispositivi fisici non disponibili: nessuna compilazione APK né prova reale del trasporto, della riapertura listener o del ciclo di vita Android. Se l'host chiude l'app, perde il processo o il WebView viene distrutto, lo stato non è salvato su disco e non è recuperabile; non è prevista migrazione host. Se un ospite abbandona definitivamente durante una scelta obbligatoria la partita può rimanere in attesa; non esiste ancora un comando di sostituzione/espulsione sicuro. Il controllo di identità protegge i posti dalle normali connessioni errate, non da un host modificato o compromesso. La UI guest resta provvisoria, alcuni effetti assistiti restano sull'host. Prestazioni e massimo di sette connessioni simultanee non misurati su hardware reale.
