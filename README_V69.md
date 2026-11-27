# Otto Pirata V69 — Room alpha Android
Aprire questa cartella in Android Studio, sincronizzare Gradle (SDK 35, JDK 17), compilare APK debug e installarlo sui telefoni. Internet serve eventualmente per scaricare le dipendenze di build, non durante il gioco.

1. Host: crea stanza, concedi permessi e conferma visibilità Bluetooth (300 secondi).
2. Client: unisciti, scegli il telefono host, conferma eventuale associazione Android e premi Pronto.
3. Host: quando tutti sono pronti, avvia tavolo condiviso. I nomi vengono precompilati nella configurazione originale; premi Salpa.
4. I client vedono una proiezione pubblica del tavolo (round, fase, turno, monete, numero di carte, carte scoperte). I comandi restano sul telefono host. Non è ancora multiplayer indipendente: nessuna mano personale remota, nessun comando remoto, nessuna riconnessione a partita avviata. Il numero di connessioni simultanee effettivo dipende dai dispositivi.

Verifiche eseguite: sintassi JavaScript con Node; non compilato Android (SDK assente), nessuna prova Bluetooth reale. La modalità locale rimane disponibile. Il profilo CSS riduce compositing decorativo senza modificare regole o tempi di gioco.
