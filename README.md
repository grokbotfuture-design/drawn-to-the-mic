# Drawn to the MIC — website preview

Static preview of the Drawn to the MIC site (artist interviews on X Spaces, live Wednesdays at 9 PM PT, relaunching Wed Jan 13, 2027). Host: @Dogame___.

This is a preview build. Pages carry `<meta name="robots" content="noindex, nofollow">` so search engines skip them for now.

## Pages
- `index.html` redirects to `dir6/index.html` (home page)
- `ep_silo/`, `ep_denise/`, `ep_dom/`, `ep_mek/` episode pages
- `assets/` fonts, images, shared CSS

## Custom domain (later)
When dogame.art is ready: add a `CNAME` file containing `dogame.art`, then set the DNS records at the domain registrar (A records for the apex to GitHub Pages, and a CNAME for `www` to `<account>.github.io`), and turn on "Enforce HTTPS" in the repo's Pages settings.
