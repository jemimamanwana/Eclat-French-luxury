# Grace & Glamour

Website for Grace & Glamour — wigs, necklaces, men's jewellery, rings and bracelets.

Open `index.html` in a browser to view the site (no build step).

## Pages
- `index.html` — home (full-screen hero, transparent menu)
- `shop.html?c=<category>` — one shop page for every category:
  `wigs`, `necklaces`, `mens` (with `mens-bracelets`, `mens-necklaces`), `rings`, `bracelets`
- `product.html?id=<product id>` — product page with quantity and **Add to Bag**
- `checkout.html` — details → delivery → payment → Place Order (sends the order on WhatsApp)
- `contact.html` — contact details and a form that opens WhatsApp
- `jewellery.html`, `wigs.html` — old links, they redirect to the shop

## Editing products and prices
Everything is in `products.js`. Photos are in `images/`.
Prices are currently hidden (confirmed on WhatsApp). To show them, add a `price` to each product
(e.g. `180` shows as `P180.00`) and set `SHOW_PRICES = true` at the top of `main.js`.
A category with no products shows a "coming soon" message automatically.

## Editing delivery, payment and contact details
At the top of `main.js`: `WA_NUMBER`, `PHONE_DISPLAY`, `EMAIL`, `DELIVERY` (options and fees) and `PAYMENT` (methods).
