# Report – struttura

```
Report/
├── main.tex                 documento completo (si compila questo)
├── preambolo.tex            pacchetti e comandi comuni
├── bibliografia.bib         riferimenti (biblatex + biber)
├── sezioni/
│   ├── introduzione.tex     parte comune
│   ├── parte1_dominio_fisso.tex
│   ├── parte2_crescita_isotropa.tex
│   ├── parte3_crescita_anisotropa.tex
│   └── conclusioni.tex      parte comune
└── figure/
    ├── parte1/
    ├── parte2/
    └── parte3/
```

## Regole per lavorare in parallelo

- Ognuno modifica **solo il proprio file** in `sezioni/` e la propria cartella in `figure/`.
- `preambolo.tex` e `bibliografia.bib` sono condivisi: se aggiungete un pacchetto o un
  riferimento, avvisate gli altri (con git, fate pull prima di modificarli).
- Etichette con il prefisso della propria parte: `p1:`, `p2:`, `p3:`
  (es. `\label{fig:p2:rilievo}`), così non ci sono doppioni.
- Usate i comandi del preambolo (`\uu`, `\vv`, `\Dr`, ...) per avere la stessa notazione.
- `\todo{...}` scrive una nota in rosso: toglietele tutte prima della consegna.

## Compilazione

- **Report completo:** compilare `main.tex`
  (pdflatex → biber → pdflatex → pdflatex; su Overleaf è automatico).
- **Solo la propria parte:** compilare direttamente il proprio file in `sezioni/`.
  Grazie al pacchetto `subfiles` usa il preambolo del main.
  Nella compilazione separata i riferimenti alle altre parti compaiono come `??`: è normale.
