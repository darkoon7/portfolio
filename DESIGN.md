---
name: Brahim Halali Portfolio
description: A tiled station hall in cobalt on tin-glaze white, walked panel by panel.
colors:
  cobalt: "#1B3A8C"
  cobalt-mid: "#2D50A6"
  cobalt-wash: "#B9C8EA"
  wash-soft: "#DCE4F4"
  tin-glaze: "#F3F4F1"
  glaze-deep: "#E4E7E6"
  mustard: "#D4A12A"
typography:
  display:
    fontFamily: "Marcellus, Times New Roman, serif"
    fontSize: "clamp(2.8rem, 5.6vw, 5.4rem)"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "0.03em"
  headline:
    fontFamily: "Marcellus, Times New Roman, serif"
    fontSize: "clamp(1.9rem, 3.2vw, 2.75rem)"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "0.04em"
  title:
    fontFamily: "Marcellus, Times New Roman, serif"
    fontSize: "1.45rem"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: "0.04em"
  body:
    fontFamily: "Alegreya Sans, Segoe UI, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.55
    fontFeature: "lnum, tnum"
  label:
    fontFamily: "Marcellus, Times New Roman, serif"
    fontSize: "0.95rem"
    fontWeight: 400
    letterSpacing: "0.08em"
rounded:
  button: "10px"
  nav: "8px"
  cartouche: "28px / 50%"
spacing:
  tile: "64px"
  tile-mobile: "48px"
  half-tile: "32px"
components:
  button-primary:
    backgroundColor: "{colors.cobalt}"
    textColor: "{colors.tin-glaze}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "14px 22px"
  button-primary-hover:
    backgroundColor: "{colors.cobalt-mid}"
  button-secondary:
    backgroundColor: "{colors.tin-glaze}"
    textColor: "{colors.cobalt}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "14px 22px"
  button-secondary-hover:
    backgroundColor: "{colors.cobalt}"
    textColor: "{colors.tin-glaze}"
  panel:
    backgroundColor: "{colors.tin-glaze}"
    textColor: "{colors.cobalt}"
  panel-hover:
    backgroundColor: "{colors.wash-soft}"
---

# Design System: Brahim Halali Portfolio

## Overview

**Creative North Star: The Tiled Station Hall.** The page is a wall of tin-glazed tiles. Brahim's story is told as framed narrative panels you walk past in order, separated by repeating azulejo border bands, with captions set in roman capitals inside cartouches. Cobalt does all the work on a cool glaze white; nothing is black. Anti-references: the dark neon developer portfolio and the white résumé template.

## Colors

### Primary
- **Cobalt** (#1B3A8C): all text, frames, solid buttons. The ink of the whole wall.
- **Cobalt Mid** (#2D50A6): secondary text, hover fill for solid buttons.

### Neutral
- **Tin Glaze** (#F3F4F1): page ground and panel faces. Cool, never cream.
- **Cobalt Wash** (#B9C8EA) and **Wash Soft** (#DCE4F4): inner fillets, grout seams, glazed (hovered) panel faces.

### Tertiary
- **Mustard** (#D4A12A): only inside border frames: cartouche inner rings, the "Right now" board frame, focus rings, hovered panel corners.

### Named Rules
**The Mustard Frame Rule.** Mustard never fills an area or sets text; it lives only as a ring inside a frame or a focus outline.
**The No Black Rule.** Cobalt is the darkest value on the page. Photography is fired into cobalt (grayscale, screen-blended on cobalt) and shows true colour only on hover.

## Typography

Marcellus (flared roman, uppercase, positive tracking) for every heading, label and button; Alegreya Sans for reading text with lining tabular numerals so metrics align. Display max ~5.4rem; body measure capped at 65ch.

## Layout

Everything snaps to a 64px tile (48px under 920px); grout seams draw that grid across the page ground. Desktop: a sticky 4-tile left rail (monogram cartouche, framed nav tiles, "Right now" board) beside the wall. Under 920px the rail becomes a sticky top band with horizontally scrolling nav. Panels stack to one column under 620px. Gaps between panels are half a tile.

## Elevation & Depth

Flat. Depth comes from framing, not shadow: a 2px cobalt border, a 6px glaze gap, a second 2px cobalt ring, and a 1px wash fillet inside. The only shadow is a small soft drop under a hovered skill tile.

## Shapes

Square tile panels with drawn corner ornaments. Rounded only where the world rounds: buttons (10px), nav tiles (8px), cartouches (elliptical ends).

## Components

- **Panel:** framed tile; on hover it glazes to Wash Soft, its corners turn mustard and lift, and every other panel on the wall fades to 72% and desaturates.
- **Cartouche:** cobalt outline with an inset mustard ring, elliptical ends; carries the name and closing heading.
- **Buttons:** framed tiles with a double inset line; secondary inverts to solid cobalt on hover, primary lightens to Cobalt Mid; arrows slide 5px.
- **Border band:** a repeating SVG azulejo tile (rosette plus corner quarter-circles meeting across seams), revealed left to right on load.
- **Glazed photo:** real image fired into cobalt with grout seams over it; true colour on hover or focus.
- **Figures grid:** metrics in a ruled tile grid; each cell inverts to cobalt on hover.
- **Awaiting tile:** dashed white panel for content not yet painted (the next internship).

## Do's and Don'ts

- Do keep every surface in cobalt and glaze, with mustard only inside frames.
- Do snap new sections to whole tiles and separate major sections with the border band.
- Do label demonstration material honestly (the demo photo uses the pretrained model).
- Don't put labels or eyebrows above headings; dates and meta go below.
- Don't introduce black, gradients, glass, or a second accent colour.
- Don't draw fake painted scenes in SVG; real painted tile art would need raster assets.
