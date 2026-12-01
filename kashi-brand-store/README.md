# Kashi Brand Store

An isolated hybrid storefront prototype for Kashi Brand (own products + affiliate recommendations).

## Current status
- Responsive storefront, collection navigation, search and category filters.
- Demo product cards only. Prices, photos, WhatsApp checkout and affiliate tracking links are placeholders and must be configured before public sales.
- Own-product checkout is not yet connected to a real order database or WhatsApp number.
- Affiliate products do not earn commission until approved program tracking links are added.

## Deployment
This project is isolated in the `kashi-brand-store/` folder on the `kashi-brand-store` branch of the existing GitHub repository. To deploy separately, create a NEW Cloudflare Worker connected to this branch and set the project root/build output to `kashi-brand-store` (static assets). Do not change the existing Kashi Growth Academy Worker.

## Next required business details
1. WhatsApp Business number with country code.
2. Logo (optional; text logo is used for now).
3. Real product photos, names, prices and stock.
4. Approved affiliate URLs for products to be recommended.
5. Decide if own-product orders should be sent to WhatsApp first or stored in a proper admin dashboard/database.

Never add API keys or passwords to frontend files.
