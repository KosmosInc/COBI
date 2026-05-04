# COBI Landing Page

Premium static landing page for COBI, built from the provided brand book and logo assets.

## Brand Direction Extracted

- Core idea: "Your business backbone, powered by AI."
- Tagline: "Build with intelligence."
- Visual tone: deep dark premium base, Soft White typography, Warm Copper and Intelligent Violet accents, structured grids, connected systems, infinity-inspired COBI mark, and calm executive diagrams.
- Voice: intelligent, clear, calm, practical, confident without hype, warm without sounding casual.
- Typography: the brand book specifies Hero for major titles and Poppins for headers, body, buttons, and labels. Hero font files were not provided, so the CSS prioritizes `Hero` if installed and falls back to Poppins, Satoshi, Inter, and system sans fonts. Poppins is loaded from Google Fonts with a system fallback.

## Page Structure

1. Hero with primary tagline, positioning copy, CTAs, and COBI connected-system visual.
2. Problem section focused on scattered tools, manual workarounds, unclear ownership, and limited visibility.
3. Solution section showing movement from fragmented operations to one operating backbone.
4. Service cards for what COBI builds.
5. Discover to Scale engagement model.
6. Business outcomes section.
7. Audience qualification section.
8. Differentiator section.
9. Lead generation form with backend integration comments.
10. Footer with logo, navigation, and contact placeholders.

## Files

- `index.html` - semantic landing page markup and SEO metadata.
- `styles.css` - responsive brand system, layout, components, and motion.
- `script.js` - mobile navigation, reveal transitions, current year, and placeholder form handling.
- `assets/` - prepared web assets derived from the provided COBI logo and favicon files.

## Preview

Open `index.html` directly in a browser, or run a local static server:

```bash
python3 -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## Deployment

This is a dependency-free static site. Deploy the folder to Netlify, Vercel, Cloudflare Pages, or any static host. Use `index.html` as the entry point.

Before launch:

- Replace `hello@cobi.example` with the real COBI contact email.
- Connect the form in `index.html` / `script.js` to HubSpot, Tally, Formspree, Resend, or a serverless endpoint.
- Replace placeholder social/contact links in the footer.
- Add a production domain to Open Graph metadata if needed.
