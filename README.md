# Italian Musers · Fan action Lucca (Android)

App di prova: scegli Prato (A, B, C) e lato, premi Avvia e il telefono entra
nell'animazione a mosaico tricolore agganciata all'orologio.
Durante l'animazione l'app tiene lo schermo acceso, porta la luminosità al massimo
e nasconde le barre di sistema.

## Ottenere l'APK

### Strada 1: GitHub (non serve installare niente)
1. Crea un repository su GitHub e carica il contenuto di questa cartella.
2. Vai su **Actions**: parte da solo "Build APK" (5 minuti circa).
3. A fine build apri il run e scarica l'artifact `italian-musers-fan-action-apk`.
4. Dentro c'è `app-debug.apk`: mandalo al telefono Android e installalo
   (consenti "installa app sconosciute" quando lo chiede).

### Strada 2: Android Studio
1. Apri questa cartella con Android Studio e aspetta la sincronizzazione.
2. Menu **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.
3. L'APK è in `app/build/outputs/apk/debug/app-debug.apk`.

L'APK di debug va benissimo per i test. Per il Play Store serve una build firmata.

## Dove si cambia cosa
- Grafica, testi e animazioni: `app/src/main/assets/index.html`
- Nome dell'app: `app/src/main/res/values/strings.xml`
- Icona: le immagini in `app/src/main/res/mipmap-*`
