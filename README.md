# Appunti di Meccanica Quantistica

Appunti in LaTeX del corso di Meccanica Quantistica della laurea triennale in Fisica, Università di Pisa, a.a. 2026/2027.

Le fonti principali sono le lezioni del corso e L. E. Ballentine, *Quantum Mechanics: A Modern Development* (World Scientific).

Il PDF compilato si trova in [`build/`](build/).

**[Apri il PDF](build/MQ.pdf)**

## Contenuti

1. **Prerequisiti matematici**
2. **Formulazione della meccanica quantistica**: stati puri, distribuzioni di probabilità, matrici densità, probabilità condizionata
3. **Cinematica e dinamica**: gruppo di Galileo, operatori delle variabili dinamiche, equazioni del moto e rappresentazioni, simmetrie e leggi di conservazione, fase di Berry
4. **Rappresentazione in coordinate**: equazione di Schrödinger, flusso di probabilità, principio di indeterminazione, integrale sui cammini, spazio delle fasi
5. **Sistemi interagenti**: base composta, matrici densità ridotte
6. **Momento angolare**: autovalori e autovettori, momento angolare orbitale, spin, rotazioni finite, composizione di momenti angolari, teorema di Wigner-Eckart
7. **Problemi**: oscillatore armonico, buche di potenziale, tunneling, potenziale radiale e atomo d'idrogeno, compitino del 18 dicembre 2026

**Appendici**: coefficienti di Clebsch-Gordan, funzioni speciali

## Struttura

| File | Contenuto |
| --- | --- |
| `MQ.tex` | Documento principale |
| `preambolo_MQ.tex` | Pacchetti, comandi e impostazioni |
| `Appendice_Clebsch-Gordan.tex` | Appendice A |
| `Appendice_Funzioni_Speciali.tex` | Appendice B |
| `build/` | Output della compilazione |

## Compilazione

Serve una distribuzione TeX (TeX Live o MacTeX) con `latexmk`:

```bash
latexmk -pdf -outdir=build MQ.tex
```

## Avvertenze

Gli appunti sono in aggiornamento, non sono materiale ufficiale del corso e possono contenere errori. Segnalazioni e correzioni sono ben accette tramite mail.
