# MEA: storefront design sample

A static HTML/CSS/JS sample of the MEA e-commerce site, made to show the client before the real build.
Dark theme, MEA wordmark, typography and feel drawn from the SAK reference, page layout from the Lira reference.

## Preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Pages

| Page | What it shows |
| --- | --- |
| `index.html` | Shop-first homepage: hero slideshow, shop by category, Winter Edit banner, New Arrivals with tabs, fabrics, best sellers, our story, join the family |
| `shop.html` | Collection page: banner, sticky toolbar (filters drawer, sort, 2/3/4 column toggle), collection tabs. Supports `?c=new|bestseller|everyday|evening|sale` and `?fabric=Velvet` |
| `product.html?id=…` | Gallery with zoom, per-product options (shirt/pants size, lengths, fabric, dupatta with price add-ons), Add to bag (opens the bag), Buy it now, WhatsApp order, size guide, accordions, related products |
| `checkout.html` | One-page checkout: contact, delivery, shipping, Bank Transfer (only), order summary and confirmation with bank details (demo, nothing is sent) |

Shared on every page: announcement marquee, category menu (New In, Everyday, Evening, Fabrics, Sale) with mega menus on desktop and a full-screen menu with sub-panels on phones, live search, quick shop panel (the + on every product card), bag drawer with a free-delivery meter, WhatsApp button.

Motion: smooth inertia scrolling ([Lenis](https://github.com/darkroomengineering/lenis), bundled in `js/vendor/`), gentle parallax on hero and campaign photos, staggered fade-ins, page fade transitions, and a header that tucks away on scroll-down. All of it switches off for visitors who prefer reduced motion.

## Files

- `css/style.css`: all styles; colours and fonts are CSS variables at the top
- `js/app.js`: header/footer, cart, search and page logic
- `js/products.js`: sample catalogue (25 products)
- `js/vendor/lenis.min.js`: smooth-scroll library (MIT)
- `js/logo.js`, `assets/img/mea-logo.svg`: MEA wordmark vectorised from the supplied logo
- `assets/products/`: product photos

## Editing product options

Each product in `js/products.js` has an `options` list; every entry becomes one selector on the product page, in that order. Leave it empty (`[]`) for a product with no choices. Instructions and examples are at the top of that file.

```js
{ "name": "Shirt size", "type": "size",   "guide": "shirt", "values": ["S", "M", "L"] }
{ "name": "Pants size", "type": "size",   "guide": "pants", "values": ["XS", "S", "M"] }
{ "name": "Fabric",     "type": "fabric", "values": ["Karandi", { "label": "Raw Silk", "add": 4000 }] }
```

## ⚠️ Before launch

- **Product names, descriptions and photos are placeholders taken from sakatelier.com and lirastudioofficial.com** for this demo only. Replace them with MEA's own catalogue and photography.
- Placeholder contact details, WhatsApp number (`WHATSAPP` in `js/app.js`), social links and "As Seen On" handles.
- Checkout, accounts, policy pages and journal are stubs (they show a toast).
- Size-guide measurements and the demo fabric choices/add-on prices are placeholders; replace with MEA's own.
