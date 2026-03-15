## Cursor Cloud specific instructions

This is a simple static HTML website ("Müzik Dükkanım" — a Turkish music instrument shop). It has no build system, no package manager, no backend, no tests, and no linter.

### Running the site

Serve the files with any static HTTP server from the repo root:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/index.html` in a browser.

### Key notes

- All CSS/JS dependencies (Bootstrap 4.6.1, jQuery 3.5.1) are loaded from `cdn.jsdelivr.net` — internet access is required.
- There are no install steps, no `node_modules`, and no build commands.
- The site consists of 3 HTML pages (`index.html`, `products.html`, `about-us.html`) and 3 product images.
- No automated tests or lint checks exist in this repository.
