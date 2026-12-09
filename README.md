# Teoh Tze Chian Portfolio Website

The portfolio is now hosted on **Cloudflare Workers** at https://portfolio.teoh-0827.workers.dev.

The GitHub Pages entry points redirect to the matching Cloudflare pages, preserving query strings and section links. This repository retains the original website files and history as a backup.

The current portfolio source is in the Sites project. To publish changes to the live site, redeploy its `dist/` directory to the `portfolio` Cloudflare Worker.

Sites project ID: `appgprj_6ae7f85bbd4c8191a3c63ac8c6fef9eb`.

Original migration source: commit `95039f95254c3b3e1e5832d056f78d8782f096de`.

Static multi-page portfolio website with a rugged Rust Console Edition-inspired visual direction.

## Structure

- `index.html` — homepage with short project highlight cards
- `projects/*.html` — dedicated project case-study pages
- `style.css` — responsive styling and visual direction
- `script.js` — mobile nav and reveal animation
- `assets/*-promo.png` — portfolio-friendly project visuals used across the site

## Customise before publishing

1. Replace placeholder contact links in the Contact section.
2. Confirm whether the public name should be **Teoh Tze Chian** or **Teoh Tze Chain**.
3. Add Rust Console Edition responsibilities only if they are safe and approved to disclose.
4. Replace PDF slide screenshots with higher-quality official/project screenshots if available and allowed.
