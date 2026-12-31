# Mustard SMP store

The store page for Mustard SMP. It's one page, `index.html`, plus the pictures in `img/`. Products and prices come live from Tebex, and Tebex's own checkout takes the payment.

- **Open the store:** in `index.html`, change `OPEN=false` to `OPEN=true` and remove the `noindex` line near the top.
- **Test before it opens:** add `?test` to the end of the address. That switches the checkout on for that address only.
- **Change a price:** change it in Tebex. The page picks it up by itself.
- **Change what a product says:** the names and descriptions are in the list called `P` in `index.html`.

The token in `index.html` is Tebex's public token, which is meant to be visible. Never put the private key in this repo.
