# Xstore — e-commerce storefront (HTML, CSS, vanilla JavaScript)

A multi-page storefront I built to practise front-end work without a framework.

Pages: Home, Products, Journal, About, Contacts.

## Features
- Product listings rendered in the browser from products.json
- Product pages, category filtering, search overlay
- Shopping cart: item counter, subtotal, quantity update, remove confirmation, kept in localStorage
- Currency switcher (EGP / USD / GBP)
- Responsive layout with slide-out nav, search and cart panels
- Carousels via Splide (third-party library)

## Stack
HTML5, CSS3, vanilla JavaScript (ES6), JSON data. No build step, no framework.

## Run it
```
git clone https://github.com/Mahmoud-Hisham-131/xstore
cd xstore && python3 -m http.server
```
Then open http://localhost:8000

## Notes
Product images are hosted externally; the cart is local only, there is no backend.
