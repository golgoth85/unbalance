# Unbalanced — roadmap

Ramo operativo `main`. Riordino documentale del 18 dicembre 2026.

## 2026-11-23 — verifica rapida prima della cancellazione MOVE/GATHER

- Richiesta del proprietario: la verifica checksum integrale prima di cancellare la sorgente rendeva i MOVE molto più lenti e la UI sembrava ferma. Nuova politica: istantanea dei file regolari già presenti sulla destinazione presa subito prima di rsync; dopo la copia confronto rapido senza `-c` su tutto l'albero (file mancanti, dimensione, data, metadati, xattr) e checksum solo sui file dell'istantanea (`--files-from` con separatore NUL, `--ignore-missing-args`). I file scritti nell'esecuzione sono coperti dal checksum di trasferimento di rsync.
- Checksum completo quando l'istantanea manca (rimozione da cronologia, comandi legacy, errore di lettura) o con la nuova impostazione `FULL_VERIFY` (Settings → Rsync Flags → «Verifica checksum completa», spenta di default, endpoint protetto `PUT /api/config/fullVerify`). STOP interrompe istantanea e verifica.
- UI: durante la verifica la riga di stato del trasferimento indica il tipo di controllo e il numero di file preesistenti da rileggere.
- Release [2026.11.23.1](https://github.com/golgoth85/unbalance/releases/tag/2026.11.23.1) pubblicata dal commit main `7ce5263f1990459a35f14b92e1d9a4774b1561fd`; digest di `.tgz`, `.plg`, `SHA256SUMS` uguali ai file locali. Durante la pubblicazione la release è risultata per pochi minuti «latest» senza asset: messa in bozza, completata e ripubblicata.
- 2026-11-23 21:54: aggiornamento eseguito dal proprietario dal gestore plugin. Verifica reale di sola lettura: `/api/health` 2026.11.23.1 stato 0, `/api/config` espone `fullVerify` (false), pagina principale HTTP 200 e bundle UI servito con l'opzione «Verifica checksum completa». Primo MOVE con la verifica rapida non ancora osservato.

## Prossimi passi

Nessun altro intervento pianificato in questa versione della roadmap. Per modifiche a MOVE/GATHER preservare il ripiego sul checksum completo.

## Per approfondire

[Dettagli e storico](ROADMAP-DETTAGLI.md) — Review dalla prima all’ottava, installazione manuale e verifiche della .9. Le istruzioni storiche sui percorsi di prova non sostituiscono le regole della workspace.
