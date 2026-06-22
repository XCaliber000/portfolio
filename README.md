# XCaliber — AI Filmmaker Portfolio

Single self-contained page (`index.html`) plus `assets/` (4 web-optimized clips + posters).
No build step, no dependencies. Works opened directly or hosted.

## Files
- `index.html` — the page
- `assets/clips/*.mp4` — web versions of your 4 picks (lazy-load on click)
- `assets/posters/*.jpg` — thumbnails (the page loads only these up front, ~0.5 MB total)
- `resume/` — the resume source, the docx/pdf build scripts

## Preview locally
Just double-click `index.html`, or serve the folder:
```
cd /Users/tahaesa/clawd/xcaliber-portfolio && python3 -m http.server 8765
```
Then open http://localhost:8765

## Option 1 — Standalone site (gets its own URL for the resume)
Easiest, no command line:
1. Go to https://app.netlify.com/drop
2. Drag the whole `xcaliber-portfolio` folder onto the page.
3. It returns a live URL (e.g. `your-name.netlify.app`). Put that URL on the resume.

Or with Vercel (needs a free account):
```
cd /Users/tahaesa/clawd/xcaliber-portfolio && npx vercel deploy --prod
```

## Option 2 — As a page on runtitan.io
Copy the page and assets into the RunTitan site under a `/portfolio` route:
```
mkdir -p /Users/tahaesa/clawd/runtitan-site/portfolio
cp -R /Users/tahaesa/clawd/xcaliber-portfolio/index.html /Users/tahaesa/clawd/xcaliber-portfolio/assets /Users/tahaesa/clawd/runtitan-site/portfolio/
```
Then deploy runtitan-site as you normally do. It will live at `runtitan.io/portfolio`.

## Swapping a clip
1. Drop a new web-friendly mp4 in `assets/clips/` and a poster jpg in `assets/posters/`.
2. In `index.html`, find the matching `<figure class="clip">` (or the hero `<video>`) and update the `poster=` and `<source src=>` paths + the caption.

## Notes
- The 260K X post is embedded live via X's widget; a text link shows if the widget is blocked.
- Clips are 1080p H.264 (~14–28 MB each) and only load when clicked, so the page opens fast.
