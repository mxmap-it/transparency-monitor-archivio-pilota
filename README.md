> **Archivio.** Dal 1/12/2026 i dati del Transparency Monitor stanno nella cartella `data/` del repository unico
> https://github.com/mxmap-it/transparency-monitor (codice, metodo e dati insieme). Questo repository resta in sola
> lettura come archivio del pilota.

# Transparency Monitor — open data

Feed open data dell**Osservatorio della Pubblicità a valore legale (PVL) e delle sezioni «Amministrazione
trasparente»** delle pubbliche amministrazioni italiane. Questo repository è **il riferimento**: ogni numero
pubblicato dagli osservatori è rigenerabile da qui.

Codice e metodo: https://github.com/mxmap-it/monitoraggio-pvl-e-amministrazione-trasparente (METODO.md,
versionato: ogni run cita la versione del metodo e il commit del codice).

## Struttura

- `runs/<run_id>/` — un dataset per giro di misura, **immutabile** una volta chiuso; ogni directory ha
  `manifest.json` (sha256 di ogni file, versione dello schema e del metodo, conteggi). Correzioni = nuovo
  `run_id` (es. `2026-12r1`), mai riscrittura.
- `schemas/` — schemi JSON versionati (semver) dei dati pubblicati.
- `series/` — serie storiche longitudinali per ente e per CIG, ricostruibili dai run.
- `changes/` — registro dei cambiamenti: diff di ogni run rispetto al precedente.
- `LATEST` — run_id dell ultimo run pubblicato (puntatore, mai una copia).
- [`indicepa-expand.md`](indicepa-expand.md) — enti fuori IndicePA che dovrebbero esserci, e perché: dati in
  `runs/indicepa-expand-extension-2026-11/` e istruzioni di riproduzione.

## Licenza

Dati **CC BY 4.0** (https://creativecommons.org/licenses/by/4.0/deed.it) — citare «Transparency Monitor».

## Avvertenza

`runs/2026-11-pilot` è il **pilota** del metodo 1.2.0 su un campione di 223 enti scelto per la diagnosi della
beta: serve a validare il metodo, **non** descrive l universo delle PA italiane.
