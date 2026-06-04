# ft2-font

The **FastTracker II** font — rebuilt from the original bitmaps. Web fonts (WOFF2 / WOFF / TTF) for the small and big FT2 GUI fonts.

## Why this exists

The "Fasttracker II" fonts floating around the web are incomplete. Most ship **lowercase only**, missing uppercase, digits, punctuation and the Nordic characters entirely.

These are built straight from FastTracker II's own bitmap font data, so the glyph shapes, the proportional spacing, and even the font's little quirks are all there.

## Proof Gallery

<table>
	<tr>
		<td width="50%"><strong>Small Font Proof</strong></td>
		<td width="50%"><strong>Big Font Proof</strong></td>
	</tr>
	<tr>
		<td><img src="samples/proof_small.png" alt="FastTracker II small font proof" /></td>
		<td><img src="samples/proof_big.png" alt="FastTracker II big font proof" /></td>
	</tr>
</table>

## Quick Web Use

```css
@font-face {
  font-family: "FastTracker II";
  src:
    url("./fonts/FastTrackerII.woff2") format("woff2"),
    url("./fonts/FastTrackerII.woff") format("woff"),
    url("./fonts/FastTrackerII.ttf") format("truetype");
  font-style: normal;
  font-weight: 400;
}

@font-face {
  font-family: "FastTracker II Big";
  src:
    url("./fonts/FastTrackerII-Big.woff2") format("woff2"),
    url("./fonts/FastTrackerII-Big.woff") format("woff"),
    url("./fonts/FastTrackerII-Big.ttf") format("truetype");
  font-style: normal;
  font-weight: 400;
}
```

For crisp pixel rendering, use integer multiples of native size:

- Small font: 10, 20, 30 px, ...
- Big font: 20, 40, 60 px, ...

## Faithful quirks (preserved on purpose)

- **`~` is whitespace in the small font.** Slot `0x7E` is blank and 7px wide —
  a _wide_ space. FT2 renders `~` as blank, so it stays blank here rather than
  getting a made-up tilde glyph.
- **The big font is its own beast.** Its `~` _is_ a real drawn tilde, while
  `_` (`0x5F`) is the blank slot instead. Same lineage, different art — both
  reproduced as drawn.
- **Nordic characters.** FT2 stores text as codepage 850 and masks bytes with
  `& 0x7F`, tucking the Nordic letters into the low glyph slots. They're
  exposed here at their true Unicode codepoints: the small font has all ten —
  `ä å Ä Å æ Æ ö Ö ø Ø` — while the big font only ever drew six —
  `ä å Ä Å ö Ö` — so that's all it ships.
- **`^` in the small font** is the original solid-block glyph, kept as-is.

## Credits & lineage

- **FastTracker II** was written by Vogue and Mr. H of **Triton** — the demo group that became **Starbreeze Studios**, where I spend well over a decade making video games next to Vogue and Lizardking.
- The bitmap data and width tables were recovered from
  **[ft2-clone](https://github.com/8bitbubsy/ft2-clone)** by **Olav Sørensen
  (8bitbubsy)**, a meticulous port of the original FT2 with permission to use a
  BSD-3-Clause license. Huge thanks!

## License

BSD-3-Clause (see [`LICENSE`](LICENSE)), matching the upstream ft2-clone source
the glyph data derives from. Original glyph data © 2016–2026 Olav Sørensen;
please keep the attribution above intact in redistributions.
