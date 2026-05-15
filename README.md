<h1 align="center">🧪 Awesome Connected Things Security — Preview</h1>
<p align="center"><i>Redesign sandbox for <a href="https://github.com/V33RU/awesome-connected-things-sec">awesome-connected-things-sec</a></i></p>

<p align="center">
  <a href="https://v33ru.github.io/awesome-connected-things-sec-preview/"><b>🌐 Live Site →</b></a>
</p>

---

## What is this?

A staging ground for redesigning the main awesome-list repo as a proper documentation site.
If the design works here, it gets ported back to [V33RU/awesome-connected-things-sec](https://github.com/V33RU/awesome-connected-things-sec).

## Stack

- **[MkDocs Material](https://squidfunk.github.io/mkdocs-material/)** — site generator
- **GitHub Pages** — hosting
- **GitHub Actions** — auto-deploy on push to `main`

## Local preview

```bash
pip install -r requirements.txt
mkdocs serve
# open http://localhost:8000
```

## Structure

```
docs/
├── index.md              # Landing page
├── start-here/           # Curated learning paths
├── hardware/             # UART, JTAG, SWD, ...
├── wireless/             # BLE, Zigbee, LoRa, ...
├── firmware/
├── industrial/
├── automotive/
└── stylesheets/extra.css # Custom theme
```

## Status

🚧 Work in progress. Once the design is approved, content will be ported from the main repo.
