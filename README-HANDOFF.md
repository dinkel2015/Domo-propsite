# Now What? — domopodcast.com

Pitch site for **Domo**, built by Launch Pod Media. Single static page, no build
step, no dependencies. Packaged 2026-08-11.

## Deploy

Drop the folder on Vercel as a static project (no framework preset, no build
command, output = the folder itself). `vercel.json` only sets `cleanUrls` and
`trailingSlash`. Then point `domopodcast.com` at it.

```bash
vercel --prod
```

## What's in here

```
index.html                 the whole page — CSS and JS inline, no toolchain
assets/cover.jpg           880×880 hero + trailer art
assets/cover-thumb.jpg     240×240 episode-row thumbnail
assets/cover-master.png    1254×1254 original supplied cover, kept for re-exports
assets/trailer.mp3         "07312026 V1 Domo Trailer Sample.mp3", 3:11
assets/lpm-logo-white.png  Launch Pod Media mark (banner + footer credit)
assets/favicon.svg
robots.txt                 Disallow: / — DELETE THIS AT PUBLIC LAUNCH
vercel.json
```

## Things to check before it goes to Domo

1. **The CEO-message copy is written from John's own summary, not from the
   audio.** There's no transcription tooling on this machine, so the "In the
   file — 02" card describes the message rather than quoting it: that this site
   and trailer are a demonstration rather than a pitch deck, what John has taken
   from watching Josh James build, our history with Cameron Williams and Nikki
   Walker, and John's framing of the whole thing as a love letter to Domo.
   **Read that card against what he actually recorded** — it's the one block on
   the page not sourced from a document.

   Note also: the request that produced this build said the message was "to
   Guide CX." This is the Domo trailer file, so the page is written as a message
   to Domo. If the audio really does name GUIDEcx, the audio is the problem, not
   the page.

2. **Cameron Williams and Nikki Walker are named on the page.** Both were DEI
   leaders at Domo, both were guests on our Reddit project, and both have since
   passed. The copy is deliberately plain — it states the connection and stops,
   rather than leaning on it. Before this goes to Domo, confirm that naming them
   publicly is welcome: Domo may have its own wishes here, and so may the
   families. The paragraph can be cut without touching anything around it.

3. **Calendly.** Both CTAs — "Just get the DNS" and "This is awesome, let's
   meet" — point at `https://calendly.com/dinkel`. Swap if that's not the right
   booking link.

4. **Episode dates and durations** are `TBD` placeholders. The Content Brief has
   no schedule.

5. **Subscribe links** are dashed "pending" chips, not links. The show isn't on
   any platform yet.

6. **robots.txt blocks all indexing.** Delete it when Domo is happy for the page
   to be public.

## Design provenance

Every color, the font stack, the button spec, the nav order and the footer
groups come verbatim from the Structural Spec in `Domo_Style_Brief.txt`
(computed on domo.com, 2026-08-04). Anything the style research could not
observe — hover states, the focus ring, the trailer band's glow animation, the
green checkmark swatch — is tagged `/* Inferred */` in the source.

The trailer band is the one section that borrows from the cover art rather than
domo.com: the plus-sign lattice and the concentric rings are rebuilt as inline
SVG from the supplied artwork, over Domo's own near-black `rgb(7,13,14)` with
the blue radial glow the style brief describes. Amber `rgb(255,182,86)` stays
the only CTA color sitewide.

Open Sans is pulled from Google Fonts so the page renders with the right face
off a clean machine; the declared stack still names Domo's own
`"Opensans Variablefont Wdth Wght"` first.

## The player

Custom UI built over a native `<audio>` element and progressively enhanced — if
JS fails, the browser's own controls stay visible and the file still plays. The
waveform is one SVG drawn from a deterministic envelope function and stretched
with `preserveAspectRatio="none"`, so there's no resize handler and nothing that
can overflow. Keyboard: space/enter to play, arrows to scrub, home/end to jump.
Episode-row play buttons have no audio yet — they scroll to the trailer and
start it.
