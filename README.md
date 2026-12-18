# Pocket Mimic — Legal

Informativa privacy bilingue (IT/EN) per Pocket Mimic: 5e companion, Android, package `com.pocketmimic.app`.

## Pubblicazione su GitHub Pages

1. Inserire i contenuti di questo archivio **nella radice** di `Pocket-Mimic/pocket-mimic-legal`, branch `main`, inclusa `.nojekyll`.
2. Fare commit e push.
3. In **Settings → Pages**, scegliere **Deploy from a branch**, `main`, `/ (root)`, quindi **Save**.
4. Attendere il deploy e aprire l'URL mostrato da GitHub Pages. L'indirizzo atteso è `https://pocket-mimic.github.io/pocket-mimic-legal/privacy/`. Verificare che funzioni anche senza login.
5. Inserire lo stesso URL in AdMob Privacy & messaging, Google Play Console (App content → Privacy policy) e nella variabile EAS `EXPO_PUBLIC_PRIVACY_POLICY_URL` (preview e production).

Sito statico puro, nessun framework, script, tracker o dipendenza. Le lingue sono nello stesso documento, con ancore #en e #it; usare l'URL senza ancora per le console.

## Verifica prima della release pubblica

Il testo è una prima versione operativa basata sulla documentazione tecnica dell'app e della monetizzazione, non un parere legale. Confermare la corrispondenza con l'AAB reale e con le configurazioni effettive:

- Titolare Leonard Montagna (Italia) e recapito privacy pubblico confermati.
- Firebase: verificare la configurazione effettiva di conservazione Analytics (2 o 14 mesi), Google Signals, raccolte automatiche, Crashlytics, destinatari e impostazioni privacy.
- AdMob: verificare UMP regionale, revoca, partner, permessi identificativi, raccolta effettiva, personalizzazione e trattamento dei minori. Non dichiarare l'assenza di annunci se il binario li supporta e li mostra.
- Play Billing: verificare che la build effettiva non conservi o trasmetta ricevute/token al backend Pocket Mimic, coerentemente con la soluzione client descritta dalla PR #302.
- Ko-fi: il paragrafo è condizionale; non abilita il collegamento. Verificare la conformità Google Play e i gestori effettivi prima di abilitarlo.
- Confermare la base giuridica delle operazioni, i tempi di conservazione effettivi, i trasferimenti internazionali e gli eventuali obblighi relativi ai minori con una valutazione adeguata; aggiornare entrambe le versioni linguistiche se necessario.
- Compilare la sezione Data safety sulla base della build finale. La pagina non sostituisce le dichiarazioni Store, la configurazione UMP o la verifica fiscale.

## Fonti tecniche

- Repository applicativo: documenti `docs/ARCHITECTURE.md`, `docs/FIREBASE-TELEMETRY.md`, `docs/ANDROID-MONETIZATION.md`; PR #302.
- [Google Play: privacy policy](https://support.google.com/googleplay/android-developer/answer/9859455)
- [Google Mobile Ads: data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure)
- [Firebase: privacy and security](https://firebase.google.com/support/privacy)
- [Google Analytics: retention](https://support.google.com/analytics/answer/7667196)
- [GDPR, art. 13](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
