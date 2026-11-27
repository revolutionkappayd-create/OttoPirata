# Otto Pirata V74 — Candidata Beta Android

**Questo ZIP contiene il progetto sorgente, non l'APK.** La build Android non è stata eseguita nell'ambiente di sviluppo (SDK/Gradle assenti e download non disponibili). I test locali hanno esito positivo; il codice nativo Android e il Bluetooth reale devono ancora essere compilati e collaudati. Usare la stessa V74 su tutti i dispositivi (protocollo HELLO 74).

## Metodo A — Compilazione automatica su GitHub (anche da Windows)

1. Estrarre lo ZIP. Creare un repository privato dedicato, oppure usare un repository di test vuoto, con GitHub Actions consentito.
2. Caricare **il contenuto** della cartella estratta, inclusa `.github/workflows/android-apk.yml`, alla radice del repository. Se si usa GitHub Desktop, aprire la cartella del repository locale, copiare tutti i file, effettuare Commit e Push. Verificare che `app/`, `tests/`, `.github/`, `build.gradle` e `settings.gradle` siano alla radice (non dentro un'ulteriore sottocartella).
3. Su GitHub aprire **Actions → Otto Pirata - APK Android → Run workflow → Run workflow**. La build può anche partire automaticamente al push dei sorgenti.
4. Aprire l'esecuzione. Se la compilazione e la verifica della firma riescono, in **Artifacts** comparirà `OttoPirata_V74_APK`. Scaricare, estrarre e trasferire `OttoPirata_V74_debug.apk` sul telefono. Il job esegue anche Android Lint dopo aver pubblicato l'APK: leggere il report in caso di errori. Il workflow è incluso ma non è stato eseguito su GitHub da questo ambiente.
5. Sul telefono consentire, solo se richiesto, l'installazione da quella specifica app (gestore file). Installare l'APK. È una build di test con firma debug, non adatta alla distribuzione pubblica. La firma può cambiare tra runner GitHub; se Android rifiuta un aggiornamento per firma diversa, disinstallare la precedente build di test (si perdono preferenze e identità della stanza), poi installare quella nuova. Non farlo durante una partita.

## Metodo B — Android Studio

1. Aprire la cartella estratta con Android Studio, installare Android SDK Platform 35, Build Tools 35.0.0 e usare JDK 17 per Gradle. Il progetto dichiara Android Gradle Plugin 8.7.3 e richiede Gradle 8.9. Non include un wrapper binario: se Android Studio non configura Gradle automaticamente, installare Gradle 8.9, oppure usare il metodo A.
2. Sincronizzare il progetto. Con Gradle 8.9 configurato, eseguire `gradle :app:assembleDebug` dalla radice. Oppure usare Build → Generate App Bundles or APKs → Generate APKs (nome del menu secondo la versione di Studio).
3. L'APK debug viene generato in `app/build/outputs/apk/debug/app-debug.apk`. Per il controllo statico nativo eseguire `gradle :app:lintDebug`.

La prima compilazione richiede Internet per scaricare strumenti e dipendenze. Il gioco installato non richiede Internet: non dichiara il permesso INTERNET. Android minimo dichiarato: 6.0 (API 23); serve un Android System WebView compatibile e aggiornato. Solo Android in questa fase.

## Primo collaudo

Installare lo stesso APK su due telefoni. Attivare modalità aereo e riattivare Bluetooth; concedere i permessi richiesti (su Android 6–11 la ricerca può richiedere anche posizione attiva). Sul primo telefono creare una stanza e accettare la richiesta di visibilità; sul secondo cercare l'host e accettare l'associazione Android se richiesta. Premere Pronto sull'ospite, poi Avvia tavolo sull'host e iniziare la partita. Provare anche l'aggiunta di bot nella configurazione del tavolo. Vedere `README_V74.md` per la checklist di collaudo e i limiti.
