# PlcUtilityTools

Qui ci sono solo le versioni compilate e firmate di PlcUtilityTools, un programma Windows per lavorare su testi, variabili e IO list dei progetti TIA Portal.

## Cosa fa
- Modifica e confronta gli elenchi testi esportati da TIA, portando testi e commenti da un progetto all'altro.
- Confronta Generatore IO list, PLC e pannello HMI e segnala gli errori.
- Genera i file PLC e HMI dalla lista I/O e analizza le variabili dai file XML.
- Legge i progetti da TIA Portal senza modificarli.
- Con "Scrivi in TIA" porta nel progetto aperto quello che genera, con anteprima e copia di sicurezza. Da usare prima su una copia del progetto.
- Controlla le utenze e prepara allarmi, elenchi testi e variabili di quelle nuove.

## Installazione
1. Scarica lo zip dall'[ultima release](https://github.com/lucacalcabrini/PlcUtilityTools-dist/releases/latest).
2. Estrailo in una cartella tua e avvia `PlcUtilityTools.exe`.

Serve Microsoft Edge WebView2 Runtime, gia' presente su Windows 10 e 11 aggiornati.

## Aggiornamenti
Il programma si aggiorna da solo: installa una versione nuova solo se la firma `.sig` e' valida.
