# ThingStudioWeb

The landing page for [ThingStudio](https://github.com/mkarliner/ThingStudio), served by GitHub Pages at
https://thingstudio.net/. One static page, no build step: what's in this repo is what's served.

- `index.html`: the page. Styles inline.
- `fonts/`: the three typefaces (latin subsets, SIL OFL; licences beside them), served from here rather than
  Google Fonts so a visit makes no third-party request for type (2026-11-08).
- `hero-blink.mp4`: the hero video (24 s loop, no sound), from the Pi Pico Blink walkthrough: the flow built
  in ThingStudio Web v0.16.1 at 2x speed, then deployed in real time with the board view enlarged. The full
  walkthrough is at web.thingstudio.net/videos/. Masters are in Mike's Pictures/ThingStudioVideos.
- `hero-blink-poster.jpg`: a frame near the end, LED on; shown before it plays and when reduced motion is set.
- `editor-flow.png`: the old hero screenshot (v0.8.0, a sensor flow), no longer used by the page.
- `editor-tour.png`: the labelled editor tour, linked from the hero video's caption; copied from the product
  repo's `docs/user-guide/images/editor-parts.png`.
- `og.png`: the 1200x630 link-preview image for Hackaday.io, the fediverse and LinkedIn.
- `favicon.svg`: the tab icon.
- `editor.png`: the old full-window screenshot, no longer used by the page.
- `CNAME`: the custom domain, `thingstudio.net` (canonical; www redirects to it).
- `.nojekyll`: tells Pages to serve the files as they are.

The user guide is a separate Pages site, docs.thingstudio.net, published from the product repo.

## Where the words come from

The copy is drafted in the ThingStudioMarketing repo (`drafts/landing-page.md`) and follows its rules: every
claim is checked against the product's code and docs first, and no board is called supported until it has been
tested. Change the words there first, then here.

## Setting up Pages (once)

1. Push this repo to GitHub as a public repo.
2. Settings → Pages: source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. DNS for thingstudio.net: `www` as a CNAME record to `mkarliner.github.io`. For the bare domain as well, add
   GitHub's Pages A records for `thingstudio.net`; GitHub then redirects it to `www`.
4. Back in Settings → Pages, once the domain check passes, tick "Enforce HTTPS".

## Going live

Live. The GUI nodes were left out while provisional (Mike, 2026-10-26); since 2026-11-16 the page mentions them
as early-stage, in the Flows row (Mike).
