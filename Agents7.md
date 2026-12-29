# Agents7.md — books

Ebook to text converter, Project Gutenberg scripts and a reader web app.
GitHub `veto8/books`.

## Structure
- `convert/` — Python (Poetry), `extract_text.py`, command `extract-text <file|dir> [-o out.txt]`. PDF via PyMuPDF, EPUB via ebooklib + BeautifulSoup, MOBI via `mobi`.
- `gutenberg_api/` — Bash scripts (`curl`, `jq`) for gutendex.com and gutenberg.org; endpoints in `API.md`, catalog in `catalog.csv.gz`.
- `reader/` — Phoenix 1.8 LiveView app with SQLite, port 4000. Routes `/` (catalog, `?q=`, `?lang=`) and `/read/<id>`. Phoenix rules in `reader/AGENTS.md`.
- `CORPUS.md` — list of public text corpora.
- `ask.sh` — task menu; also takes a task name (`./ask.sh search`).
- `pages/public/` — project website; keep in sync with the README.

## Known problems
- `reader/lib/` is missing from the repo: `.gitignore` used to ignore it through `lib/` (now `/lib/`). The reader cannot start from a clone until `reader/lib/` is committed from the machine that has it.
