# OFFLIMIT — Storefront update

This is a simple, responsive OFFLIMIT streetwear storefront built from the HTML/CSS/JavaScript files you supplied.

## Files
- `index.html` — page structure, navigation, collections, product area, story, newsletter, cart drawer and product quick-view.
- `styles.css` — original OFFLIMIT visual system plus responsive storefront improvements.
- `script.js` — product rendering, category filters, search, product quick-view, size selection, cart quantity controls and LocalStorage cart persistence.

## Included storefront functionality
- Responsive desktop and mobile navigation
- Product catalogue with category filters and search
- Product quick-view modal
- Required size selection before adding an item
- Shopping cart with quantity increase/decrease and remove
- Cart persistence using browser LocalStorage
- ZAR currency formatting
- Newsletter preview form

## Important: demo storefront only
The listed products and prices are sample content. Replace the names, descriptions, sizes and prices in `script.js` with your real catalogue before publishing.

This is a front-end storefront only. Checkout is intentionally not presented as live: no payment provider, order database, inventory backend, customer accounts or newsletter service is connected. Connect and test those services before accepting real orders or collecting customer information.

## Image assets
Keep your existing brand and product images in the same folder as `index.html`:
- `offlimit-wordmark.png`
- `offlimit-symbol.png`
- `product-1.jpg` through `product-6.jpg`

If a product image is missing, the storefront displays a simple fallback graphic. Replace the temporary product images with owned/licensed product photography.

## Deploy to GitHub / Vercel
1. Back up the current repository.
2. Replace the repository's `index.html`, `styles.css` and `script.js` with these versions.
3. Keep the image assets in the same folder as `index.html`.
4. Commit and push the changes.
5. Let Vercel deploy the update, then test on desktop and mobile.

The uploaded source is a static HTML/CSS/JS project, so this update preserves that architecture rather than converting it to Next.js.
