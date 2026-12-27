# Magazzino Marco

App Android per organizzare l’inventario: articoli, quantità, immagini, categorie, ambienti e ubicazioni. Distribuzione gratuita tramite [MDO App Store](https://github.com/mdo-video/MDO-App-Store).

## Installazione

Scarica l’APK ARM64 dalla sezione [Releases](https://github.com/mdo-video/Magazzino-Marco-App/releases). Non sono inclusi dati personali, inventari di terzi o credenziali.

## Configura il tuo archivio

1. Accedi al tuo account GitHub e crea un repository **privato** con un README iniziale.
2. Crea un fine-grained personal access token limitato a quel repository con permesso **Contents: Read and write**. Non inserire mai il token in un file pubblico.
3. Apri Magazzino Marco → Impostazioni → Collega GitHub. Inserisci `tuo-utente/nome-repository` e il token. Al primo collegamento l’app inizializza l’inventario se non esiste già.

L'app sincronizza l'inventario nel repository scelto; ciascun utilizzatore gestisce i propri permessi e dati. Senza collegamento è disponibile un’anteprima temporanea; per salvare serve un archivio configurato. La funzione Gemini, facoltativa, richiede una configurazione separata. Il token è conservato sul dispositivo tramite l'archiviazione sicura di Android.

Questo repository contiene soltanto informazioni di distribuzione e gli APK pubblicati. Non contiene il sorgente applicativo né inventari privati.
