# Aminotee.github.io — working notes

Single-page portfolio for Aminotee, a jazz/lounge pianist. No build step:
`index.html` is hand-written, with media in `assets/` and `videos/`.

## Repertoire must stay in sync with the source PDF

The repertoire section in `index.html` mirrors `hotel_piano_repertoire.pdf`,
kept in the repo root as the source of truth. **They must always match.**

- When a new version of the PDF is provided, replace the copy in the repo root,
  then diff it against the site and update `index.html` so every set, song, and
  ordering matches the PDF exactly.
- When a song is added or removed on either side, apply the same change to the
  other, and report any drift found.
- Keep the six set names and their order as they appear in the PDF:
  Jazz Standards · Sentimental Classics · Smooth Lounge · Classical ·
  Andalusian & Arabic (signature) · Special Occasions.
- Update the song count in `README.md` whenever the total changes.

Current total: 62 songs.

After editing the song data in `tools/build_repertoire_pdf.py`, run:

```
python3 tools/build_repertoire_pdf.py   # regenerate the PDF
python3 tools/render_chord_links.py     # re-link song titles to their chords
python3 tools/check_sync.py             # confirm the PDF and site agree
python3 tools/build_playlist.py         # refresh the playlist import list
```

Each song has a Spotify icon and a chords link. Exact chord URLs go in the
`EXACT` map in `render_chord_links.py` — any chord site is fine (Ultimate
Guitar, Chordify, e-chords) — and verified Spotify track URLs go in `SPOTIFY`.
Songs missing from either map fall back to a search on that site, which always
resolves. Spotify's connector search often returns covers rather than the
original recording, so only add a track URL after checking the artist matches.

## Deploying

GitHub Pages serves this repo. Push to both `main` and the active working
branch; the site is live at https://aminotee.github.io.

## Video files

Clips come from an iPhone as HEVC/QuickTime, which browsers can't play. Convert
to H.264 before committing, cropping any baked-in letterboxing, and set each
`<video>` element's `style="aspect-ratio:W/H"` to the clip's real dimensions:

```
ffmpeg -i in.mp4 -vf "crop=W:H:X:Y" -c:v libx264 -crf 24 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart videos/out.mp4
```

Use `cropdetect` to find the crop box, and generate a poster frame into
`assets/<name>-poster.jpg`.

iPhone clips are often HDR (`color_transfer=arib-std-b67`) and carry the GPS
location. Tone-map HDR to bt709 (`zscale` + `tonemap=mobius`) and always pass
`-map_metadata -1`. In `index.html`, set `--ar` on the card to W divided by H:
card widths follow it so every row of clips ends level.
