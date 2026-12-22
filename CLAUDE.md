# Deutsch A1 – rules for Claude

Bennett's A1 German course. See README.md for what each page is and what works where.

- Code: https://github.com/BennettHenzeler/german-a1 (branch `main`, local copy `~/Projects/german-a1`, kept out of iCloud Drive on purpose). Website: https://bennetthenzeler.github.io/german-a1/ via `.github/workflows/pages.yml`.
- Artifacts: Bennett in München https://claude.ai/artifact/ST4TAh8wdt2LyNxLUxmmLe (id ce17ee6e-509a-4313-b389-cf55d4587d13, public, runtime contract 0.2.111 because it embeds Wortfaden) and Wortfaden https://claude.ai/artifact/SWYferCcQtFKpXYrX5p7ft (id ce948d0b-7c9a-48ff-ac13-c4d5d94305bf; capabilities sample, db, user; saved words in `data/users/<id>`).
- This repository is the source. The HTML copies in iCloud `German Language/` are older working copies.
- When republishing an artifact from `public/index.html`, publish the same file: the web-only parts (manifest links, service worker, the Wortfaden fallback) are harmless inside Claude. Republish only when Bennett asks.
- The textbook PDFs must never be committed (copyright). `.gitignore` excludes `*.pdf` and `*.xlsx`.
- Ask Bennett before creating repositories, pushing, or publishing anything.

## Bennett in München (`public/index.html`)
- One page, one `<script>`, hash routes: `#map` (start), `#ep1`–`#ep14` (stations), `#cp1`–`#cp4` (checkpoints), `#woerter` (Grammar words), `#wort` (Wortfaden embed or link), `#spick`, `#nomen`, `#regeln`.
- Content lives in `STATIONS`, `EP[n]` (scene, idea, core with figure placeholders like `PERFFIG`, mistakes, `ex`, speak, drill, turn), `CP`, `WORDS` (grammar terms in learning order, each tied to a station), `CHAPTERS` (book chapter → station).
- Exercise formats: fill `[q, hint, answers, wide]` (two blanks: answers is a list of lists), mc `[q, options, correctIndex, why]`, order `[tokens, answers, verb, punct]`. Vary the position of the right option.
- Progress is `localStorage` key `alex-muenchen-v1` as `{e<station>:{<setIndex>:1}}`. Only ever append exercise sets to the end of a station's `ex`, so existing progress keeps pointing at the right sets.
- New figure placeholder: add it to both the `FIGS` map and the regex in `renderEpisode`.
- Colours: der blue, die pink, das green, plural purple, Akkusativ orange, Dativ teal, the red thread is the accent.
- Testing: headless WebKit via a small Swift program (load the page, run JS that fills exercises and reads `localStorage`, take a screenshot) at 1000 px and 390 px, light and dark.
