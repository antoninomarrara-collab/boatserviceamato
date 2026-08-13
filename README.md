# Boat Service F.lli Amato

Sito web del cantiere nautico **Boat Service F.lli Amato** — Contrada Martello, Brucoli (SR).

Single-page application statica (HTML/CSS/JS, nessuna dipendenza) con navigazione a sidebar tra le sezioni: Home, La nostra storia, Servizi, Officina, Barche in vendita, Parco boe, Contatti.

## Struttura

```
.
├── index.html      # tutta la SPA (markup, stili e script inline)
├── sitemap.xml     # mappa del sito per i motori di ricerca
├── robots.txt      # regole di crawling + riferimento alla sitemap
├── netlify.toml    # configurazione deploy Netlify + security headers
└── README.md
```

## Sviluppo locale

Nessun build step. Basta aprire `index.html` nel browser, oppure servire la cartella:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

## Deploy

### Netlify (drag & drop)
Trascina la cartella su [app.netlify.com](https://app.netlify.com) → Sites.

### Netlify (da GitHub — consigliato)
Collega questo repository su Netlify: ogni `git push` sul branch principale ridistribuisce il sito in automatico.

### GitHub Pages (alternativa)
Settings → Pages → Deploy from branch → `main` / root.
Per il dominio personalizzato aggiungere un file `CNAME` con `boatserviceamato.it`.

## Dominio e indicizzazione

- Dominio previsto: **boatserviceamato.it**
- Dopo il deploy: registrare il sito su Google Search Console e inviare `sitemap.xml`.
- Creare la scheda su Google Business Profile (fondamentale per la ricerca locale).

## Da completare

- [ ] Sostituire l'email placeholder `INSERISCI@EMAIL.it` (2 occorrenze in `index.html`)
- [ ] Aggiungere `og-image.jpg` (1200×630) per l'anteprima social
- [ ] Testo reale della sezione "La nostra storia"
- [ ] Lavorazioni reali della sezione "Officina"
- [ ] Imbarcazioni reali (foto, prezzi, schede) nella sezione "Barche in vendita"
- [ ] Foto del cantiere
