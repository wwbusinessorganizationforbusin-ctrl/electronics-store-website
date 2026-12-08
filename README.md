# Everyday Tech — Premium Storefront

A redesigned, responsive static catalogue for GitHub Pages. The original 65 catalogue entries, product categories, image inventory, product images and enquiry-bag workflow have been retained.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload the **contents** of `electronics-store-website` to the root of your GitHub repository (so `index.html`, `assets/` and `public/` are at the repository root).
3. In GitHub, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose your main branch and `/ (root)`, then save.

The product catalogue loads from `assets/products.json`; product images are served from `public/images/` using relative paths so the site works on GitHub Pages project URLs as well as at a domain root.

## Included
- Premium responsive storefront design with desktop, tablet and mobile layouts.
- All 65 existing catalogue products and their supplied product images.
- Category browsing, live search and sorting.
- Product quick-view details.
- Enquiry bag with add/remove, persistence between visits, copy-list and clear actions.
- Supplied image inventory at `inventory.html`.
- Original product data, records and image inventory files in `assets/`.

## Important before going live
- Product prices, specifications, availability, ratings and business contact details have not been invented. Prices remain **Price on request**.
- The supplied project did not contain a WhatsApp number or payment/checkout integration. The enquiry bag is a product enquiry workflow, not a payment checkout. Add the correct business contact details and connect an authorised WhatsApp/order service before advertising direct WhatsApp ordering.
- Google Fonts are an optional enhancement; system fonts are used as fallbacks if the external font service is unavailable.
