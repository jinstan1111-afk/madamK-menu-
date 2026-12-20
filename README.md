# Madam Kart Crafts menu website

## Included
- Mobile-friendly pastel lavender/pink menu.
- Reads menu rows from the Google Sheet configured in `index.html`.
- Shows rows where Status is `Show` (or `Available`).
- Category filters, cart, quantity changes and automatic total.
- Send-order button opens Telegram share with an order draft. Customer still needs to press Send.

## Google Sheet columns
The first tab must be named `Sheet1`, with columns:
A: Menu Name | B: Category | C: Price | D: Photo URL | E: Status

Use `Drink` or `Dessert` in Category. Use `Show` to display a product and `Hide` to hide it.
Put a direct image URL in Photo if you want a picture; leave blank otherwise.

## Important setup before publishing
1. Confirm Google Sheets > Share > General access is `Anyone with the link` (Viewer).
2. In `index.html`, replace `madamkartcrafts` in `TELEGRAM_USERNAME` with the exact Telegram username for the shop, without @, if it is different.
3. Test the menu in a browser after publishing.

## Publish
Upload `index.html` to a new GitHub repository. In repository Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save. GitHub Pages is free for public repositories, subject to GitHub's current terms and limits.

## Limitations
- This is a static menu and cart. It does not store orders in a private admin dashboard or automatically send Telegram messages.
- Google Sheets supplies the public menu data. Do not put private customer information in the public sheet.
- The app expects the first sheet tab to be named `Sheet1`.
