# FindStyle: Menswear Storefront (Front-End Demo)

Live demo: https://nassim-dev1.github.io/findstyle-ecommerce/

![FindStyle home page on desktop](screenshots/home-desktop.jpg)
![FindStyle shop page on desktop](screenshots/shop-desktop.jpg)
![Cart drawer open on the Black Jeans product page](screenshots/cart-desktop.jpg)
![FindStyle home page on mobile](screenshots/home-mobile.jpg)

FindStyle is a static menswear storefront built with HTML, CSS and vanilla JavaScript. It has four pages: home, shop, collections and product detail.

**Demo notice:** this is a front-end demo. All products, prices, ratings and reviews are fictional. There is no backend, payment processing or order system; checkout opens WhatsApp with a pre-filled message.

## Features

- Four pages: home, shop, collections and product detail.
- 52 products across jeans and pants, jackets, shirts, T-shirts and shoes.
- 12 styled looks, split into Classic and Casual, with a "Shop This Look" panel that lists each piece.
- Cart drawer with quantity controls, item removal and a running total.
- Free-shipping progress bar with a $60 threshold.
- "Complete Your Look" suggestions in the cart for items not already added.
- WhatsApp checkout with a pre-filled order message.
- Wishlist stored in the browser, with a "Saved" filter on the shop page.
- Live search with a results dropdown, and the same search filters the shop grid.
- Category filters and sorting by price and rating.
- Recently viewed products on the product page (last six).
- Quick-add size buttons on product cards.
- Cart, wishlist and recently viewed data persist in localStorage.
- Scroll and entrance animations with GSAP and Lenis.

## Tech

- HTML5, CSS and vanilla JavaScript.
- No framework, no build step and no package manager.
- GSAP 3.12.7, ScrollTrigger and Lenis 1.1.18 loaded from jsDelivr.
- Google Fonts: Playfair Display, Plus Jakarta Sans and Cormorant Garamond.
- Browser localStorage for the cart, wishlist and recently viewed products.
- Static hosting; `wrangler.jsonc` is included for a Cloudflare Pages deployment.

## Run locally

- Open `index.html` in a browser, or
- In VS Code, install the Live Server extension, right-click `index.html` and choose "Open with Live Server".

No install or build command is needed.

## Structure

- `index.html` — home page: hero, two collection cards, product rows (Best Sellers, Shoes, T-shirts, Pants, Jackets, Shirts), community section and newsletter form.
- `shop.html` — full catalog with search, category filters and sorting; the grid is rendered by JavaScript.
- `collections.html` — 12 outfit cards with a "Shop This Look" panel.
- `product.html` — product detail with gallery, size selection, related products and recently viewed.
- `products.js` — data for 52 products and 12 outfits.
- `script.js` — cart, wishlist, search, filters, sorting, recently viewed, WhatsApp checkout and animations.
- `style.css` — all styles and responsive layout.
- `favicon.svg` — site icon.
- `robots.txt`, `sitemap.xml` — crawler metadata.
- `llms.txt` — plain-text site summary for AI agents.
- `wrangler.jsonc` — Cloudflare Pages configuration.
- `img/` — product and page images.
- `.gitignore` — ignored local folders and files.
- `.assetsignore` — files excluded from the Cloudflare deployment.

## Credits

- Fonts: Google Fonts (Playfair Display, Plus Jakarta Sans, Cormorant Garamond).
- Animation libraries: GSAP and Lenis.

## Future ideas

- DZD currency option.
- Image compression.
- Product-specific meta tags on `product.html`.
- Split `script.js` into modules.

## Contact

- Email: nassim1dev@gmail.com
- Instagram: [@nassim1dev](https://www.instagram.com/nassim1dev)
