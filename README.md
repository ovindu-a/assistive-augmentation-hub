# Assistive Augmentation Hub — website source

Single-page website for the Assistive Augmentation Hub for Disability Innovation (Sri Lanka).

## Files
- `index.html` — the whole site: HTML, CSS and a small script for the "Larger text" toggle. No build step, no dependencies.
  Fonts load from Google Fonts (Atkinson Hyperlegible for body text, Bricolage Grotesque for headings).
- `images/people/` — team photos, 192×192 JPEG. Anyone without a photo shows initials.
- `preview/` — screenshots of the page on desktop and mobile.

## Editing
Open `index.html` in any text editor. Colours and fonts are set once at the top of the `<style>` block (`:root` tokens);
light and dark themes are both defined there. Each page section is a `<section>` with an id:
`about`, `focus`, `flagship`, `projects`, `people`, `network`, `involve`.

## Hosting
Upload `index.html` and the `images/` folder to any static host, e.g.:
- GitHub Pages: push to a repo, enable Pages, add a CNAME for your domain.
- Netlify / Cloudflare Pages: drag and drop the folder.
- A university web server: copy the files into the public web directory.
Then point assistiveaugmentation.org (and .lk) at the host.
