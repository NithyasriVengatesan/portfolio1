# Nithyasri P.V. — Portfolio

A responsive personal portfolio built with plain HTML, CSS, and vanilla JavaScript.

## Run locally

No build step or package installation is required.

1. Extract the ZIP.
2. Open `index.html` in a browser, or run a local server from this folder:

   ```bash
   python3 -m http.server 8000
   ```

3. Visit `http://localhost:8000`.

## Project structure

```text
portfolio/
├── index.html
├── style.css
├── main.js
├── profile-photo.jpg
├── images/
│   └── portrait-garden.jpg
├── resume.pdf
└── README.md
```

## Notes

- All local asset links use relative paths.
- The résumé buttons link to `./resume.pdf` and download the included PDF.
- Portfolio details are based on the supplied résumé.
- The two supplied photos are included in the project.
- Fonts are loaded from Google Fonts; the site otherwise has no external library dependencies.
