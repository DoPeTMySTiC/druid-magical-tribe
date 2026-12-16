# Anya Besaraba — Lightkeeper preview (NOT published)

Consent evidence: John asked to honour Anya Besaraba / DJ Giggles, Lightkeeper · Honorary, Siberia, with photo and name on site + social promotion; honorary mention, not signed collective membership; she will see everything before publishing and have final say. Anya replied 2026-12-16 17:19: "yea sure".

## Current site state
- `index.html` section `#artists`: heading "The Skyholders"; lede already explains Lightkeepers are honorary mentions, not signed members.
- Cards currently: CyBeRpRiEsT, kalikripa / Manas Krishna, Myrto Kozpani, Pedro Oxyo. No Anya card.
- Existing photo asset present but unused in HTML: `assets/anya-besaraba-giggles.jpg` (1368×912 JPEG) — DJ under glowing canopy at night.
- Translation dictionary already contains: "Siberia" → "Σιβηρία"; "DJ Giggles — from Siberia." → "DJ Giggles — από τη Σιβηρία."

## Proposed insertion (after Skyholders grid, before Gatherings section)
Separate "Lightkeepers" subheading so Anya is not presented as Skyholder/co-founder/signed member:

```html
<h3>Lightkeepers</h3>
<div class="artists">
  <article class="artist"><img class="photo" src="assets/anya-besaraba-giggles.jpg" alt="Anya Besaraba / DJ Giggles playing under a glowing canopy"><p class="where">Siberia</p><h3>Anya Besaraba / DJ Giggles</h3><p>DJ Giggles — from Siberia.</p><span class="tag">Lightkeeper · Honorary</span></article>
</div>
```

Add Greek dictionary entry: "Lightkeeper · Honorary" → "Lightkeeper · Τιμητική αναφορά". "Lightkeepers" heading already translated in existing strings context; add if needed: "Lightkeepers" → "Lightkeepers".

## Hold
Do NOT publish until John approves this exact preview and Anya has seen it / final say, per John's message.

## For Anya — fork / changes before publishing
Preview page: `anya-preview.html` on branch `anya-lightkeeper-preview` (not merged, not published on main site).
Fork this repository, edit `anya-preview.html` (and/or these notes) in your fork, then open a Pull Request back to `DoPeTMySTiC/druid-magical-tribe` targeting branch `anya-lightkeeper-preview` — or simply reply with changes. Nothing goes live until you approve the final version.
