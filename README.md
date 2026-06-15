# Kywell Okyere Darko — Personal Portfolio Website

A personal "about me" website for **Kywell Okyere Darko**, a second-year IT student at KNUST and
aspiring software & game developer. It introduces him, lists the services he offers (building
websites for businesses), shows his work, and provides contact details.

## Live site

Once GitHub Pages is enabled for this repository, the portfolio is available at:

```
https://kywellokyeredarko18-spec.github.io/BUSSINESS-KYWELL/portfolio/
```

## How to enable GitHub Pages

1. Go to the repository on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Pick the branch (e.g. the default branch) and folder **/ (root)**, then **Save**.
4. Wait ~1 minute, then open the URL above (note the `/portfolio/` at the end).

## Files

| File | Purpose |
|------|---------|
| `index.html` | Page content (about, services, work, contact) + SEO/structured data |
| `style.css` | Modern, mobile-first responsive styling |
| `script.js` | Footer year + single-video playback behaviour |
| `assets/kywell.jpg` | Profile photo |
| `assets/battery-business-demo.mp4` | Demo of the battery business website (orientation corrected) |
| `assets/game-legend-of-kywell.mp4` | Demo of "The Legend of Kywell" game |
| `assets/*-poster.jpg` | Video poster (thumbnail) images |

## Run locally

```bash
cd portfolio
python3 -m http.server 8000
# then open http://localhost:8000
```

## Showing up on Google

The page includes a title, meta description, Open Graph tags, and Person structured data
(JSON-LD) so search engines understand who the page is about. After the site is live, you can
submit the URL in [Google Search Console](https://search.google.com/search-console) to get it
indexed faster.
