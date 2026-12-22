# Deutsch A1: Bennett in München

An A1 German course along one red line, built for the *Netzwerk neu* A1.1 and A1.2 books.

- **Website:** https://bennetthenzeler.github.io/german-a1/ (installable: Share → Add to Home Screen on iPhone, or Install in Chrome)
- **Live version inside Claude:** https://claude.ai/artifact/ST4TAh8wdt2LyNxLUxmmLe
- **Wortfaden (word lookup) inside Claude:** https://claude.ai/artifact/SWYferCcQtFKpXYrX5p7ft

## What's in it

| Page | Web address | What it is |
| --- | --- | --- |
| `public/index.html` | `/german-a1/` | **Bennett in München**: 14 stations in learning order, each with a scene, one idea, classic mistakes, exercises, speaking drills and a writing task. Plus four checkpoints, Grammar words, Spickzettel, Nomen-Trainer, gender rules and "My teacher just did …". |
| `public/wortfaden/index.html` | `/german-a1/wortfaden/` | **Wortfaden**: type a German word to get its meaning, gender, plural, noun and verb forms and example sentences. |
| `public/roter-faden/index.html` | `/german-a1/roter-faden/` | **Der rote Faden A1**: the first one-page overview of all A1 rules. |
| `public/manifest.webmanifest`, `public/icons/` | | Makes the course installable as an app. |
| `public/sw.js` | | Keeps a copy so the course works offline. |
| `.github/workflows/pages.yml` | | Publishes `public/` to GitHub Pages on every push to `main`. |

## What works where

| | Inside Claude (artifact links) | On the website |
| --- | --- | --- |
| Stations, exercises, all tools | ✓ | ✓ |
| Progress (finished sets, notes) | saved in that browser | saved in that browser |
| Looking up new words in Wortfaden | ✓ (asks Claude) | only the 3 built-in examples; the "Look up a word" tab links to the Claude version |
| Works offline | no | ✓ after the first visit |

Progress is stored in the browser (`localStorage`), so the website and the Claude version each keep their own progress.

## Editing

Each page is one self-contained HTML file. Edit it directly, open it in a browser to check, then commit and push: the website updates about a minute later. To update the Claude versions too, republish the artifacts with the same file.

To test offline and install locally: `cd public && python3 -m http.server 8765`, then open http://localhost:8765/.

The textbooks (PDF) are not in this repository: they are copyrighted.
