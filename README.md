# Officina della Fisica — Hub dei laboratori

## Contenuto
- `index.html`: interfaccia dell'hub.
- `catalogo.json`: catalogo centrale con sezioni, descrizioni, livelli, prerequisiti e percorsi.
- Otto cartelle disciplinari: contengono i laboratori HTML.

## Avvio
Aprire `index.html` con un browser tramite un server statico. Per esempio, con Python: `python -m http.server 8000`, poi visitare `http://localhost:8000`. Il caricamento di `catalogo.json` tramite `fetch` può essere bloccato se si apre il file direttamente con `file://`. Su GitHub Pages funziona senza configurazioni aggiuntive.

## Aggiornamento del catalogo
Per aggiungere un laboratorio: copiare il relativo file HTML nella cartella disciplinare, aggiungere una voce in `catalogo.json` e, se necessario, inserirne l'ID negli array `labs` dei percorsi tematici. I prerequisiti sono ID di altri laboratori. La difficoltà usa i valori `base`, `intermedio`, `avanzato`.

## Scelte di integrazione
I 76 file ricevuti sono stati confrontati tramite hash. Sono stati esclusi i duplicati byte per byte e le versioni superate del laboratorio sul Big Bang; è stata mantenuta la versione `corretto`. Risultano 65 laboratori canonici. I contenuti HTML sono stati copiati senza modificarne il codice interno; sono stati rinominati in modo uniforme e collocati in una sola sezione primaria. I percorsi tematici sono collegamenti trasversali e non duplicano i file.

La sezione “Fluidi e fenomeni macroscopici” è già presente nell'hub, ma non contiene ancora laboratori: è una sezione predisposta per i contenuti da sviluppare. Livelli e prerequisiti sono una prima proposta editoriale basata sugli argomenti, non una verifica analitica di ogni singolo passaggio didattico interno ai laboratori.
