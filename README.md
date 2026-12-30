# Northline — E-Commerce Storefront

A self-contained, dependency-free e-commerce frontend built with plain HTML, CSS, and JavaScript.

## Files

- `index.html` — the complete storefront (markup, styles, product data, and app logic in one file).

## How to Run

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- **Product catalog** — 8 products across 4 categories (Audio, Workspace, Home, Wearables) with original inline SVG artwork, so it works fully offline.
- **Search & filter** — live keyword search, category filter pills, and sorting by featured, price, or rating.
- **Shopping cart** — add items, adjust quantities, remove items, and see live subtotal, shipping, and total.
- **Shipping rule** — free shipping on orders of $100 or more, otherwise $9 flat shipping.
- **Persistence** — cart contents are saved in `localStorage` and restored on reload.
- **Demo checkout** — name, email, and address form that generates a confirmation with an order number; no real payments are processed.
- **Responsive & accessible** — mobile-friendly layout, ARIA labels, Escape key to close dialogs, and toast feedback.

## Customization

Edit the `PRODUCTS` array inside the `<script>` tag of `index.html` to change items, prices, categories, descriptions, or artwork. Adjust `FREE_SHIPPING_THRESHOLD` and `SHIPPING_COST` to change shipping rules.
