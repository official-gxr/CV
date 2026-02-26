# Personal Resume Website

Static personal resume site generated from `resume-master/resume-zh_CN.tex`.

## Local preview

Open `index.html` directly in browser, or run a local server:

```bash
cd resume-site
python3 -m http.server 8080
```

Then visit: `http://localhost:8080`

## Deploy to GitHub Pages

1. Push `resume-site` to your repository.
2. In GitHub repo settings, open **Pages**.
3. Choose deploy source:
   - `main` branch
   - folder: `/resume-site` (or set root if you move files)
4. Save and wait for the published URL.

## Files

- `index.html`: page structure and content
- `styles.css`: visual style, responsive layout, animations
