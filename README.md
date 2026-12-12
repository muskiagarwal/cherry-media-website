# Cherry Media House website

A static site: open `index.html` in a browser, or host the folder anywhere.

## Put it online
- Netlify: drag this folder onto app.netlify.com/drop for an instant live link.
- Vercel: import the folder or repo as a static project (no build step).
- GitHub Pages: push the folder to a repo, then Settings > Pages > Deploy from branch, root folder.

## Swap in client photos
Each client tile shows a coloured slot with initials. Replace the slot with an `<img>` in the
`T` (work grid) and `Q` (client cards) lists inside the script at the bottom of `index.html`.

Libraries load from CDNs: GSAP 3.12.5 with ScrollTrigger, and Lenis 1.1.13 for smooth scroll.
Fonts: Instrument Serif, DM Mono, Mynerve and Liu Jian Mao Cao from Google Fonts.
