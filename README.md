# SelectTransform Playground

Interactive playground for [SelectTransform (st.js)](https://github.com/SelectTransform/st.js) — transform JSON with JSON templates.

## Prerequisites

- [Python 3](https://www.python.org/downloads/) (uses only the standard library)

## Run locally

1. Clone or open this repository.
2. From the project root, start the playground and local CORS proxy:

```bash
python proxy.py
```

3. Open **http://localhost:8765** in your browser (it may open automatically).

| Service    | URL                        |
| ---------- | -------------------------- |
| Playground | http://localhost:8765      |
| CORS proxy | http://localhost:8766      |

Press `Ctrl+C` to stop.

### Using the local CORS proxy

In the playground header, set **CORS Proxy** to **Local Proxy** so cURL requests go through `localhost:8766` and avoid browser CORS issues.

### Playground only (no proxy)

If you only need the UI:

```bash
python -m http.server 8765
```

Then open http://localhost:8765.

## Keyboard shortcuts

| Shortcut       | Action          |
| -------------- | --------------- |
| `Ctrl+Enter`   | Run transform   |
| `Ctrl+Shift+F` | Format JSON     |
| `Ctrl+S`       | Save template   |

## Project structure

```
.
├── index.html      # Playground UI
├── app.js          # App logic
├── st.js           # SelectTransform library
├── style.css       # Styles
├── templates.json  # Example / saved templates
├── proxy.py        # Local server + CORS proxy
├── api/            # Vercel serverless functions (deployed)
└── vercel.json     # Vercel config
```
