# Jewellery Store Frontend (HTML + Tailwind + JavaScript)

Static multi-page jewellery store demo built with:

- HTML
- Tailwind CSS (CDN)
- Vanilla JavaScript (ES modules)

## Pages

- `index.html` — catalog (search/filter/sort)
- `product.html?id=...` — product details (gallery, options, add to cart)
- `cart.html` — cart + checkout form (frontend-only)

## Data

- `products.json` — static product dataset
- Cart is stored in `localStorage`

## Run locally

The site uses `fetch()` to load `products.json`, so open it through a local server (not `file://`).

Example (Python):

```bash
python -m http.server 8080
```

Then open:

- `http://127.0.0.1:8080/index.html`

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. In GitHub: **Settings → Pages**.
3. Under **Build and deployment**, select:
   - **Source:** Deploy from a branch
   - **Branch:** `main` (or `master`) / **Folder:** `/ (root)`
4. Save. After it builds, your site will be available at the Pages URL.

