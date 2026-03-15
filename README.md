# Plex Archive Explorer

A browser-based explorer for your Plex media library database. Drop your local Plex SQLite file onto the page and browse, filter, and explore your entire collection — no server, no upload, no account.

![Plex Archive Explorer](https://img.shields.io/badge/plex-archive%20explorer-e8a838?style=flat-square&labelColor=111111)
![SQLite](https://img.shields.io/badge/sqlite-wasm-e8a838?style=flat-square&labelColor=111111)
![No backend](https://img.shields.io/badge/backend-none-e8a838?style=flat-square&labelColor=111111)

---

## Privacy First

Your database never leaves your machine. Everything runs in-browser via [sql.js](https://github.com/sql-js/sql.js/) (SQLite compiled to WebAssembly). There is no server, no analytics, no upload of any kind.

---

## Features

### Library
- Browse your full Plex library — movies, shows, episodes, music
- Sort by title, type, year, genre, rating, date added, or runtime
- **Chip-based filters** — click `+ Add Filter` to filter by any combination of:
  - Media type, genre, release year, rating, date added, runtime
  - Actor, director, or writer (with autocomplete)
- Active filters shown as dismissible chips; clear individually or all at once

### History
- Full viewing history with date watched, title, series, and type
- Same filter system — filter history by person, type, or year watched
- Search across title and series name

### Insights
- Auto-generated stat cards: total runtime, content breakdown, top genres, top years, rating distribution, most active viewing months

### Detail Modal
- Opens on any row click
- **Episode breadcrumb** — shows `Series › Season N › Episode N` with a clickable link to the show
- Poster art (walks up to show level if episode-level art isn't available)
- Metadata: year, rating, duration, dates, release
- Genre tags and external links (IMDb, TVDB, TMDB, MusicBrainz)
- Cast & crew — clickable pills that apply a person filter on the library
- Viewing history for that title
- Related titles and same-season siblings

---

## Usage

### Option 1 — Open directly
Just open `index.html` in any modern browser. No build step, no dependencies to install.

### Option 2 — Host statically
Drop the file onto [Netlify Drop](https://app.netlify.com/drop), GitHub Pages, or any static host.

### Finding your Plex database
Instructions provided on main page. Alternatively:

| Platform | Path |
|----------|------|
| **macOS** | `~/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db` |
| **Windows** | `%LOCALAPPDATA%\Plex Media Server\Plug-in Support\Databases\com.plexapp.plugins.library.db` |
| **Linux** | `$PLEX_HOME/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db` |
| **NAS (Synology)** | `/volume1/Plex/Library/Application Support/Plex Media Server/Plug-in Support/Databases/` |

> **Tip:** Copy the `.db` file to your desktop before opening it — Plex may have a lock on it while running.

---

## Browser Compatibility

Works in any modern browser with WebAssembly support (Chrome, Firefox, Safari, Edge). No extensions or plugins required.

---

## Tech Stack

| | |
|---|---|
| **Database engine** | [sql.js](https://github.com/sql-js/sql.js/) 1.10.2 — SQLite compiled to WASM |
| **Fonts** | Playfair Display · IBM Plex Mono · IBM Plex Sans (Google Fonts) |
| **Dependencies** | None beyond the above CDN resources |
| **Framework** | Vanilla JS |

---

## Screenshot

---

## License

MIT
