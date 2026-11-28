# Abusekho Village — one-page website

A static, single-file site (`index.html`) for Abusekho Village: private accommodation and wedding & event venue hire.

## Editing placeholders
Search `index.html` for `REPLACE` to find everything that needs real details:
- Email, phone and WhatsApp number (Contact section). WhatsApp links use `https://wa.me/<country code + number, digits only>`.
- Location and hours.
- Tagline, descriptions and the About story.

## Adding photos later
The illustrated blocks (`.arch` in the hero, `.panel` in Stay and Weddings) stand in for photos. Replace each one with an image, for example:

```html
<img class="arch" src="images/hero.jpg" alt="The village at sunset" style="object-fit:cover">
```

## Deploying
Nothing needs building. Upload `index.html` to any static host (GitHub Pages, Netlify, Cloudflare Pages) or open it directly in a browser.
