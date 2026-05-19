# xinzuo.com.au homepage snapshot

This folder is a self-contained static snapshot of the **xinzuo.com.au** homepage, captured on 2026-05-19 for the TYICDI developer hiring task.

## What's here

- `index.html` — the rendered homepage HTML (post-JS), with all asset URLs rewritten to point at the local `./assets/` folder.
- `assets/` — all CSS, JS, images, fonts, and SVGs the page loaded.

## What's been stripped

- All tracking pixels (Meta, Google Analytics, GTM, TikTok, Bing UET, Klaviyo, Shopify Web Pixels Manager).
- All `<form action="...">` endpoints (the original is preserved in `data-snapshot-original-action` for your reference).
- All `<a href="...">` values (replaced with `#snapshot-link`; the original is in `data-snapshot-original-href`).
- These changes prevent accidental network calls to live xinzuo.com.au systems while you work.

## How to use this for the hiring task

1. Open `index.html` in any browser. (No build step. Just open the file.)
2. Identify the ONE thing you'd recommend fixing.
3. Modify the HTML / CSS / JS / assets to demonstrate your fix.
4. Take **before.png** and **after.png** screenshots so we can see the change.
5. Push your modified version to your OWN public GitHub repo (do NOT push to this snapshot repo).
6. Submit your repo URL + Loom URL + NOTE.md content via the hiring portal.

If your proposed fix is a Liquid-source change (e.g. you'd modify a snippet in `sections/header.liquid` to fix a mega-menu rendering bug), note that explicitly in your NOTE.md and write the proposed snippet as a code block — we won't deploy it ourselves but we'll read it.

## License

This snapshot is shared solely for the TYICDI developer hiring task. The original site, brand, and product imagery are © Xinzuo Australia / Told You I Could Do It. Do not redistribute, fork for commercial use, or use as a basis for any other project.
