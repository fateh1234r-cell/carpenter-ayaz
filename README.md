# Carpenter Ayaz: one-page site (draft)

Plain HTML/CSS/JS, no build step. Open `index.html`, or serve the folder (`npx serve .`).
Generated from `../_build` (`node build.mjs ./clients-11-20.mjs`). Edit content in `_build/clients-11-20.mjs` and rebuild, or edit this folder by hand once the generator is retired.

## Confirm with the client
- [ ] Pitch in Hindi (per brief). Offer a Hindi version of the site?
- [ ] Opening time (Google: until 8 PM)
- [ ] Photos of furniture he has made (the teapoys especially)
- [ ] WhatsApp on 085539 37816 (assumed)
- [ ] Areas served (inferred from the address)

## Before going live
- [ ] Replace the placeholder photos in `assets/img/` with 6–10 of the client's own project photos (their Google listing already has some). Keep the file names, or update `_build/clients.mjs`.
- [ ] Delete every element marked `data-remove-before-launch` (the preview strip at the top and the "Draft: sample photos" note in Work).
- [ ] Update `CREDITS.md` once the stock photos are gone.
- [ ] Set the real domain in `<link rel="canonical">`, the `og:` tags and the JSON-LD `url` (currently `https://carpenter-ayaz.pages.dev/`).
- [ ] Optional: add a Web3Forms key in `assets/js/site-config.js` if the client also wants enquiries by email (the form currently opens WhatsApp with the details filled in).

## After launch
- [ ] Add the site link to the client's Google Business Profile.
