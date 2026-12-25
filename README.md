<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Only What Matters

A calmer iPhone Lock Screen: the few alerts that need you stay on top, the rest fold into a daily digest, every AI summary shows the messages behind it, and any noisy app can be quietened from the alert itself.

**Unofficial concept.** Not affiliated with, or endorsed by, Apple. No Apple logos, wallpapers or brand assets are used; the interface follows Apple's public Human Interface Guidelines. People and apps in the prototype are fictional.

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype: `index.html` |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Phones open full screen; wider screens show a phone frame.
- `app/?embed=1`: used inside the story page, which drives it through `postMessage` (same origin only).
- `app/?view=1` to `6`: opens at that screen.

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
