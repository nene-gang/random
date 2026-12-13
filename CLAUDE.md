# Regole del repo `random`

Repo per mini siti usa e getta di eventi con amici. Un solo progetto
Cloudflare Pages servito da questo repo (deploy automatico da `main`, nessuna
build, output directory = root). Leggi `README.md` per la struttura.

## Regole base

- **Un evento = una cartella** `eventi/AAAA-MM-nome-in-kebab-case/`
  (AAAA-MM = mese dell'evento). Mai file di un evento nella root.
- Ogni evento è **autonomo**: link interni relativi (`itinerario.html`, non
  `/itinerario.html`), immagini e asset dentro la sua cartella. Niente file
  condivisi tra eventi: se serve, copia.
- Ogni evento ha un `README.md` breve: cos'è, pagine, come si usa, eventuali
  binding Cloudflare.
- **Backend solo se serve**, in `functions/api/<stessa-cartella-evento>/`.
  Dal frontend chiamalo con il percorso assoluto `/api/<cartella>/...`.
  Preferisci pagine statiche: Functions e KV solo per cose davvero condivise
  (check-in, conteggi, ecc.).
- KV: se un evento nuovo ne ha bisogno, usa un binding nuovo con nome
  dell'evento (es. `NOMEEVENTO_DATA`) e segnalo a Nene, che deve crearlo a mano
  sulla dashboard Cloudflare. Non riusare il KV di un altro evento.
- **Evento attivo**: si cambia solo in `index.html` della root, nelle due righe
  marcate `EVENTO ATTIVO` (meta refresh + script, stesso percorso).
- Quando aggiungi un evento: aggiorna `archivio.html` (in cima) e la tabella
  "Eventi" in `README.md`.
- Non cancellare né spostare eventi vecchi: restano online e riattivabili.
  Le modifiche agli eventi passati solo se richieste esplicitamente.
- Tutto il repo è pubblico sul sito: niente segreti, password, liste con
  dati personali o numeri di telefono nei file.

## Stile

- Testi del sito in italiano, tono scherzoso: sono feste tra amici.
- Mobile first: le pagine si aprono dal telefono, spesso all'aperto.
- HTML/CSS/JS semplice in file singoli, niente framework né build.
  Librerie solo da CDN (unpkg, Google Fonts) se servono davvero.

## Prima di consegnare

- Controlla che i link relativi funzionino aprendo l'evento da
  `/eventi/<cartella>/` (con lo slash finale).
- Se l'evento usa Functions, verifica che i percorsi `/api/<cartella>/...`
  nel frontend combacino con i file in `functions/api/<cartella>/`.
