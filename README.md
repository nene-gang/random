# random

Un solo sito (Cloudflare Pages, collegato a questo repo) per tutti i mini siti
usa e getta degli eventi con gli amici. Niente più repo/progetto/dominio nuovi
ogni volta: si aggiunge una cartella e si cambia l'evento attivo.

## Struttura

```
index.html            → interruttore: reindirizza all'evento attivo
archivio.html         → elenco di tutti gli eventi (anche quelli vecchi)
eventi/
  AAAA-MM-nome/       → un evento = una cartella autonoma (html, immagini, README)
functions/api/
  AAAA-MM-nome/       → backend dell'evento, solo se serve (Pages Functions)
```

## Nuovo evento

1. Crea `eventi/AAAA-MM-nome/` con dentro almeno `index.html` e un `README.md`.
2. Se servono API: `functions/api/AAAA-MM-nome/*.js` → raggiungibili su
   `/api/AAAA-MM-nome/...`.
3. Aggiungi l'evento in cima a `archivio.html`.
4. In `index.html` (root) metti il percorso del nuovo evento nelle due righe
   marcate `EVENTO ATTIVO`.
5. Commit e push su `main` → Cloudflare fa il deploy da solo.

## Riattivare un evento vecchio

Basta il punto 4 con la cartella vecchia. Tutti gli eventi restano comunque
raggiungibili direttamente su `/eventi/AAAA-MM-nome/`.

## Eventi

| Cartella | Evento | Backend |
|---|---|---|
| `2026-06-cascinar-mangiando` | Giro a tappe con tessera QR | sì (KV `CHECKINS`) |

## Cloudflare Pages

- Build command: nessuno · Output directory: `/`
- KV namespace bindings (Settings → Functions): `CHECKINS` (Cascinar Mangiando)
- Tutto il repo viene pubblicato: niente password, chiavi o dati personali nei file.
