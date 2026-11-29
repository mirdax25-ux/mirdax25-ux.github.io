# Music platform (hub subpage)

Public music platform for **Power by Damir** (Damir Balenovic). Static site, zero dependencies, hosted on GitHub Pages.

**Live:** https://mirdax25-ux.github.io/music/ (after Pages is enabled: Settings → Pages → Deploy from branch `main` / root)

## Structure

- `index.html` — the whole site: hero (Ω / SAPERE AUDE / POWER BY DAMIR), cover gallery (28 songs), master catalog (44 songs), listen section, contact.
- Covers load as resized thumbnails directly from Google Drive (`https://drive.google.com/thumbnail?id=<FILE_ID>&sz=w600`). Nothing is stored in this repo.
- If a cover is not publicly shared yet, the card shows a platinum Ω placeholder instead of a broken image (fail-closed, no fake content).

## To light up the covers (one click)

In Google Drive, share the cover folder (`COVER_3000`) as **Anyone with the link → Viewer**. All 28 covers appear on the site automatically — no code change, no rebuild.

## Data sources

- Song list and statuses: master catalog "matični-katalog-hitova-133" (44 named songs: HIT_001–041, 131–133).
- Covers: 28 finished 3000×3000 artworks from the COVER_3000 Drive folder.

## Rules of this site

1. No fake buttons: a store link appears only after the release is actually live.
2. No credentials, tokens, or private links in this repo — ever.
3. Statuses on the public page are honest: Written / Video ready / Recorded.

Ω · SAPERE AUDE · Power by Damir
