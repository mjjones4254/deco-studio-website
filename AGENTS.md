# Notes for AI assistants editing this site

This is the website for Deco Studio, a decorative plaster studio based in San Diego that works across Southern California. It is a plain static site: one `index.html`, images in `img/`, no build step and no framework. Vercel deploys every commit to the main branch. Hosting settings and any redirects live in `vercel.json`.

## How the page is organized

`index.html` holds everything. Each section has a small `<style>` block right before its HTML, and all JavaScript sits in one `<script>` at the end of the body.

Sections, top to bottom (by `id`):

| id | What it is |
|---|---|
| `top` | Pinned opening screen; three photos wipe in as you scroll |
| `intro` | Statement paragraph whose words darken on scroll |
| `finishes` | Full-screen stacked finish photos (rendered from the `FS` array) |
| `work` | Sideways-scrolling project strip and photo viewer (rendered from the `G` array) |
| `clients` | Who we work with: designers, contractors, homeowners |
| `services` | Service lists (rendered from the `S` array) |
| `explore` | Interactive plaster texture panel (rendered from the `F` array) |
| `trade` | Floor plan that draws itself, plus the plans-to-bid steps (`T` array) |
| `process` | Video that expands to full screen behind the four process steps |
| `about` | Studio bio, credentials and service area |
| `faq` | Questions and answers |
| `contact` | Inquiry form |

Most content lives in those arrays at the top of the script. To add a project to the work strip, add a line to `G` with the image file name (without `.webp`), a title and a category.

## Images

- Put new photos in `img/` as `.webp`, about 1400–2200 px on the long side, under about 600 KB each.
- Use short lowercase file names with hyphens, such as `kitchen-hood-del-mar.webp`.
- Give every image a specific `alt` text that says what the photo shows.

## Contact form

Near the top of the script:

- `FORM_KEY` is the Web3Forms access key. Submissions are emailed to the inbox that key belongs to (david@decostudiosd.com). The key is public by design.
- If `FORM_KEY` is empty, the form opens the visitor's email app instead.
- `CONTACT_EMAIL` is the address shown on the site and used in error messages.

## Rules

- Keep it one static page with no build step unless the owner asks otherwise.
- Never invent reviews, testimonials, project details, prices or credentials. Use only what the owner provides.
- Keep the business details in `<head>` (the JSON-LD block, meta description and canonical) in sync with any change to phone, email, services or service area.
- Check every change at phone width (390 px) and desktop width (1400 px). Nothing may scroll sideways except the work strip.
- Keep the `prefers-reduced-motion` fallbacks working.
- When adding a page or section that should appear in search, update `sitemap.xml`.
