Ad page (300 x 250) for Cloudflare Pages

1) Open index.html and paste your Adstarra 300x250 banner code where it says so.
2) Cloudflare dashboard > Workers & Pages > Create > Pages > Upload assets > drag this folder.
3) Copy the address it gives you (https://something.pages.dev).
4) In the app, open src/adconfig.js and put that address in AD_URL. Build the app again.

The app loads this page once and keeps it, so nothing hits your own server.
