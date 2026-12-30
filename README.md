# Laya Alankara store dashboard

Password-protected sales, shipping and profit dashboard (Shopify + Wix orders, Delhivery shipments; snapshot of 31 Dec 2026).

`index.html` holds the dashboard and its data encrypted with AES-256-GCM (key derived from the password with PBKDF2-SHA256). Nothing readable is stored in this repo; the page decrypts in the browser after the password is entered.
