**English** | [Українська](README.uk.md)

# Beginner University Work Shell

An interactive archive of early university and personal web development projects (2022-2023), consolidated into a single repository with a unified browsing shell. What originally lived across multiple separate repositories is now one folder, one menu, and one entry point.

### Live demo: [kaemf.github.io/Beginner-University-Work-Shell](https://kaemf.github.io/Beginner-University-Work-Shell/)

You can also open `index.html` locally from disk with no build step, no dependencies, and no server required (or run `python -m http.server 8000` for full preview mode).

```
18 projects · 50 pages · 352 files · 8 reports & 2 documents
```

---

## What's Inside

| Code | Project | Category | Notes |
|---|---|---|---|
| Lab #5 | Website Layout | HTML & CSS | 7 pages · report · Current / Original pair |
| Lab #6 | Widgets & Layout | HTML & CSS | 4 pages · report |
| Lab #7 | Seasons | HTML & CSS | report |
| Lab #8 | Five CSS Tasks | HTML & CSS | 5 pages · report |
| PR #0 | First Script | JavaScript | report · Current / Original pair |
| Lab #1 | Functions | JavaScript | 8 pages · report · browser port |
| Lab #2 | Nine Tasks | JavaScript | 10 pages · report · browser port |
| Lab #1 | Console Utility | Node.js | source only · report · browser port |
| | 7 Wonders of Ukraine | Personal | 2 documents · Current / Original pair |
| | Google & Yahoo - Button Animation | Personal | HTML & CSS animation |
| | Google Search - Page Clone | Personal | static layout clone |
| | Geometric Shapes Calculator | Personal | JS calculator |
| | List and Table | Personal | 2 semantic markup pages |
| Coursework | MarketPlace | Personal | PHP & MySQL source · two browser ports |
| | Auto-School | Personal | multi-page driving school site |
| | Scroll React Animation (SRA) | Personal | React scroll animation demo |
| | Source | Personal | archived web source demo |
| | Landing Page | Personal | static landing page |

---

## Key Features

- **Side-by-side versions:** Where a project was refactored or ported, the header toggle lets you compare **Current / Original** or **New / Original** without replacing history silently.
- **Browser ports:**
  - `previews/js-tasks/` - wraps `prompt()` and `alert()` in an inline UI while running original lab scripts unchanged.
  - `previews/nodejs-lab1/` - ports the Node.js CLI commands (`add`, `remove`, `list`, `read`, `info`) to `localStorage`.
  - `previews/marketplace/` - ports all 9 screens of the PHP + MySQL coursework app to `localStorage` with hash routing (demo login: `demo` / `demo1234`).
- **Line-ending preservation:** `.gitattributes` keeps original byte sizes intact (`* -text`) so the built-in file viewer matches the archived source files.

---

## Run Locally

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

---

## Deployment

Published via GitHub Pages at **[kaemf.github.io/Beginner-University-Work-Shell](https://kaemf.github.io/Beginner-University-Work-Shell/)** using `.github/workflows/deploy.yml` on every push to `main`.

---

## History

Background and provenance of each archived repository are documented in [HISTORY.md](HISTORY.md).

---

## License

[MIT](LICENSE) © 2022-2026 Yaroslav Volkivskyi
