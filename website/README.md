# Gaming Monitor Intel — website

Static scaffold for future public intel. No build step required for local preview.

## Preview

Open `index.html` in a browser, or from repo root:

```bash
python3 -m http.server 8080 --directory website
```

Then visit `http://localhost:8080`.

## Layout

| Path | Purpose |
|------|---------|
| `index.html` | Home + report index |
| `css/style.css` | Theme and layout |
| `reports/` | One HTML file per published intel piece (optional; can link to markdown later) |

## Publishing flow

1. Content approves a report in `../intel/published/`.
2. Web developer adds a matching page under `reports/` and updates `index.html`.
3. Deploy via your host (GitHub Pages, Netlify, S3, etc.) — configure separately.
