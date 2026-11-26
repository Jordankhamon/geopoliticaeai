# Geopolitica e IA — presentazione di classe

Sito della presentazione su geopolitica attuale e intelligenza artificiale (novembre 2026).

## Demo interattiva: come "pensa" una rete neurale

**[Apri la demo](https://jordankhamon.github.io/geopoliticaeai/)** — `index.html`

Disegni uno **0** o un **1** su una griglia 16×16 e una rete neurale (256 ingressi →
16 neuroni nascosti → 2 uscite) ti dice cosa hai disegnato, con la sicurezza.
Nella stessa pagina puoi:

- vedere la rete accendersi, connessione dopo connessione;
- **allenarla** (una epoca alla volta o in continuo) e osservare loss e accuratezza;
- **romperla** con "Reset pesi casuali" e vederla reimparare;
- **modificare i pesi a mano**: clicchi un neurone nascosto e ridipingi la sua
  mappa dei pesi, cambi soglia (bias) e pesi verso le uscite;
- insegnarle il tuo modo di scrivere con "Aggiungi come 0 / 1".

Un solo file HTML, CSS e JS inline: nessuna dipendenza esterna, nessuna CDN,
funziona anche offline (basta scaricare `index.html` e aprirlo).

## Presentazione

`Geopolitica_e_IA_2026.pptx` — 29 slide, ~330 animazioni e transizioni.

**Parte 1 — Politica:** Trump e il MAGA · dazi e sanzioni come arma economica ·
perché Israele è centrale · la guerra in Iran · la Russia e l'Europa ·
gli attacchi ibridi · la vecchia strategia USA verso la Cina.

**Parte 2 — Intelligenza artificiale:** magia o stregoneria? · come imparano ·
perché gli USA sono avanti · Palantir · cosa fanno i cinesi ·
Cina / USA / Europa a che livello sono · perché le PS5 sono sold out
(la memoria HBM se la prende l'IA) · argomenti extra.

La slide "Demo dal vivo" linka questo sito.

## Cartelle

| Percorso | Contenuto |
|---|---|
| `index.html` | la demo (è quella online) |
| `rete_neurale/` | stessa demo + screenshot, per il collegamento relativo del .pptx |
| `Geopolitica_e_IA_2026.pptx` | la presentazione |
