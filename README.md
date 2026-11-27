# Kloud Kart SQL Gym

A practice site for the SQL concepts in the DE03 Kloud Kart lab. A real PostgreSQL database
runs inside the browser, loaded with a small, made-up copy of the Kloud Kart tables. It has 25
lessons with runnable examples and exercises that check your answers.

Open `index.html` through a web server (for example GitHub Pages). It does not work when
double-clicked as a file, because browsers block a local page from loading the engine files
beside it.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The site: lessons, practice data and the interface |
| `pglite.wasm` | The PostgreSQL engine compiled for the browser ([PGlite](https://github.com/electric-sql/pglite) 0.3.16, Apache 2.0) |
| `pglite-fs.wasm` | PGlite's file-system bundle (its `pglite.data`, renamed) |

All data in the site is invented. Progress and drafts are saved in the visitor's own browser.
