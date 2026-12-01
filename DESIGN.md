---
name: "Agentic AI a gyakorlatban: Szál"
description: "A 14-slide conference deck on one 1920×1080 canvas, drawn as threads leaving an embroidery band."
colors:
  agent-finding: "#FF8A3D"
  human-voice: "#B2D9FF"
  thread-pink: "#E86BD6"
  thread-sky: "#8FD3FF"
  ground: "#050609"
  cream: "#F0EBE0"
  ink: "#F5F5F7"
  soft: "#C9CCD6"
  mute: "#8C919E"
  human-voice-on-cream: "#12407A"
  mute-on-cream: "#3A3D47"
typography:
  display-number:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "200px"
    fontWeight: 300
    lineHeight: 1
    letterSpacing: "-4px"
    fontVariation: "'wdth' 125"
  display:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "96px"
    fontWeight: 300
    lineHeight: 1.02
    letterSpacing: "-1.2px"
    fontVariation: "'wdth' 125"
  headline:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "60px"
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: "-0.6px"
    fontVariation: "'wdth' 125"
  title:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.1
    fontVariation: "'wdth' 125"
  lead:
    fontFamily: "Hanken Grotesk, Arial, sans-serif"
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.2
  body:
    fontFamily: "Hanken Grotesk, Arial, sans-serif"
    fontSize: "32px"
    fontWeight: 400
    lineHeight: 1.3
  body-strong:
    fontFamily: "Hanken Grotesk, Arial, sans-serif"
    fontSize: "32px"
    fontWeight: 600
    lineHeight: 1.3
  voice:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "40px"
    fontWeight: 400
    lineHeight: 1.14
  voice-display:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "96px"
    fontWeight: 400
    lineHeight: 1.02
  quote:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "48px"
    fontWeight: 400
    lineHeight: 1.16
  label:
    fontFamily: "DM Mono, Courier New, monospace"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: "2.6px"
  code:
    fontFamily: "DM Mono, Courier New, monospace"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.3
rounded:
  ring: "10px"
  qr-plate: "8px"
spacing:
  band: "120px"
  margin-left: "184px"
  margin-right: "64px"
  image-inset: "48px"
  title-top: "88px"
  gap-s: "10px"
  gap-m: "22px"
components:
  slide:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    width: "1920px"
    height: "1080px"
  slide-statement:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ground}"
    typography: "{typography.display}"
  band:
    width: "{spacing.band}"
    height: "1080px"
  slide-title:
    textColor: "{colors.ink}"
    typography: "{typography.headline}"
  voice-line:
    textColor: "{colors.human-voice}"
    typography: "{typography.voice}"
  voice-line-on-cream:
    textColor: "{colors.human-voice-on-cream}"
  field-label:
    textColor: "{colors.mute}"
    typography: "{typography.label}"
  field-label-agent:
    textColor: "{colors.agent-finding}"
    typography: "{typography.label}"
  field-label-voice:
    textColor: "{colors.human-voice}"
    typography: "{typography.label}"
  page-number:
    textColor: "{colors.mute}"
    typography: "{typography.label}"
  page-number-on-cream:
    textColor: "{colors.mute-on-cream}"
  finding-ring:
    rounded: "{rounded.ring}"
  qr-plate:
    backgroundColor: "{colors.cream}"
    rounded: "{rounded.qr-plate}"
    padding: "24px"
    size: "400px"
---

# Design System: Agentic AI a gyakorlatban

## Overview

**Creative North Star: "Szál (the thread)"**

Every slide replays the conference picture of MOME Tech Konferencia 2026 / Margins2models with the talk's own content. A cream embroidery band stands at the left edge and is the collection. Threads leave it, pass labelled knots (the agent's work) and end at a poster, a ring, or a named destination. The slide's argument is read along the thread from left to right.

The deck stays close to the conference identity on the owner's instruction. The band is cut from the conference poster and cleaned. Archivo at expanded width stands in for the conference's wide grotesque, Instrument Serif italic for its "Margins2models" italic, DM Mono for its tracked mono line. The ground is near-black, the type is light and wide, and there is a great deal of empty dark space around each drawing.

Structure is carried by thread, knot and ring. There are no cards, panels or boxes. Museum poster scans are the only imagery, shown large enough to read and never decorated. The deck is one fixed size (1920×1080) for an LED wall; it is not a responsive surface.

**Key Characteristics:**
- An embroidery band 120px wide at the left edge of all 14 slides.
- One iridescent thread gradient, cream to orange to pink to blue, fixed to the canvas.
- Orange marks what the agent finds; pale blue serif italic is the human voice.
- Posters at near full slide height, square-cornered and unframed.
- One cream slide that inverts the ground for the plainest statement in the talk.
- No motion: nothing animates, and slides change without a transition.

## Colors

A near-black ground and a cream collection, with two meaning-bearing accents and one gradient that joins them. The names below are the stylesheet's own.

### Primary
- **Agent finding** (`agent-finding`): what the agent finds or where it is now. Rings on a poster, the short thick lead-in where a thread lands on a poster, the "now" knot on the map, the frame of the signature enlargement, and the ÁGENS and MOST labels.

### Secondary
- **Human voice** (`human-voice`): the speaker's own sentence and every question handed to art historians. Always set in serif italic. Also the open ring that ends a thread in a question, the loops hanging from the agent's thread, and the SZAKÉRTŐK label.
- **Human voice on cream** (`human-voice-on-cream`): the same role on the cream slide.

### Tertiary
- **Thread pink** and **Thread sky** (`thread-pink`, `thread-sky`): never used alone. They are the two far stops of the thread gradient: cream at 0, agent-finding at 0.3, thread-pink at 0.62, thread-sky at 1, running from x 120 to x 1900 in canvas coordinates.

### Neutral
- **Ground** (`ground`): slide background, and the fill of every hollow knot so the thread does not show through it.
- **Cream** (`cream`): the collection. The band, filled knots, destination rings, quoted English text, the QR plate, and the ground of the statement slide.
- **Ink** (`ink`): titles, lead text, names, bold terms.
- **Soft** (`soft`): body text.
- **Mute** (`mute`): tracked mono labels, code paths, page numbers. **Mute on cream** (`mute-on-cream`) is the page number on the cream slide.

### Named Rules
**The Two Voices Rule.** Orange belongs to the agent and pale blue to people. Neither is used for decoration, emphasis or a third meaning.

**The Never Colour Alone Rule.** Each colour role has a second signal. Blue text is always serif italic; a question is an open ring where a finding is a filled knot or a rectangle on the poster; agent and expert rows are named in words.

**The Fixed Gradient Rule.** The gradient is anchored to the canvas, not to each path, so a thread is cream at the band, orange about a third of the way across and blue only at the far right. A short thread stays warm.

## Typography

**Display Font:** Archivo at width 125 (with Arial, sans-serif)
**Body Font:** Hanken Grotesk (with Arial, sans-serif)
**Voice Font:** Instrument Serif (with Georgia, serif)
**Label/Mono Font:** DM Mono (with Courier New, monospace)

**Character:** Light, wide grotesque titles set large and quiet, against a narrow serif italic that speaks in the first person. The contrast in width between the two is the pairing. The expanded width comes from the font request in `deck.json` (`wdth` 125, weights 300 to 600); the stylesheet sets no stretch property.

### Hierarchy
- **Display number** (300, 200px, 1): one number in the whole deck, the 29%.
- **Display** (300, 96px, 1.02 to 1.04, -1.2px): the cover title and the cream statement.
- **Headline** (300, 60px, 1.1, -0.6px): the slide title, one per slide, at left 184 top 88. Widths in use: 1560, 900, 560.
- **Title** (400, 40px, 1.1): names of stations, destinations and steps, and the value read from the poster.
- **Lead** (Hanken Grotesk 400, 40px, 1.2): the one sentence a slide must land in plain type.
- **Body** (400, 32px, 1.3, soft) and **Body strong** (600, 32px, ink): explanation and short labels.
- **Voice** (Instrument Serif italic, 40px, 1.14, human-voice): the speaker's line, usually low on the slide. **Voice display** (96px, 1.02) when the question is the slide. On cream it is 60px.
- **Quote** (Instrument Serif regular, 48px, 1.16, cream): quoted English source text, upright so it is not mistaken for the speaker.
- **Label** (DM Mono 400, 24px, 2.6px tracking, typed in capitals, mute): catalogue field names, captions under a poster, legends, row names, page numbers. Weight 500 when coloured orange or blue.
- **Code** (DM Mono 400, 24px, no tracking, mute): file paths, skill names, URLs.

### Named Rules
**The Seven Sizes Rule.** Text is 200, 96, 60, 48, 40, 32 or 24px. Nothing is smaller than 24px. Two elements in the build sit off this ramp (the cover subtitle at 44px, the answers on the loop slide at 36px); they are not sizes to reuse.

**The Four Families Rule.** The slide format allows four font families and the deck uses all four. A new role takes an existing family.

**The Italic Is A Person Rule.** Serif italic is only ever a human speaking or asking. Quoted documents are upright serif; everything the deck states as fact is grotesque.

## Layout

One canvas, 1920×1080, absolutely positioned. No grid framework and no breakpoints.

- **Band:** x 0 to 120, full height, first element of every slide. Threads start at x 120.
- **Margins:** content starts at x 184 and ends at x 1856. Images start at y 48 and may run to y 1032.
- **Title:** left 184, top 88. The cover has no slide title; its column starts at top 262.
- **Page number:** left 184, top 1014, on every slide except the cover (01 to 13).
- **Image side:** posters sit on the right, text and thread on the left. Sizes in use: 702×984 and 651×984 (tall), 1000×699 and 900×637 (wide), 880×623 on the cover.
- **Stations:** four knots at x 520, 850, 1180, 1510 (pitch 330). The name sits above the thread and the description below, both starting 9 to 11px left of the knot centre.
- **Closing line:** the voice or lead sentence sits low, between top 822 and 890.
- **Text gaps:** 10px between a label and its value, 22px between a lead and its body.
- **Stacking:** the format has no z-index, so order in the source is order on screen: band, threads, images, text. On the leaflet slide the poster and its rings come before the threads so the lead-ins draw over the poster.

Density is low. A slide carries one drawing, one title and at most a few short blocks of text; the dark space around them is part of the look.

## Elevation & Depth

Flat. There are no shadows, no layered surfaces and no translucency. The only blur in the deck is the small white glow where a thread leaves the band (a 4.5px white point over an 11px point blurred by 5). Depth is not a device here; position along the thread does that work.

## Shapes

Lines and circles on a flat ground.

- **Threads** are round-capped strokes, straight or in slow S-curves. Widths: 3px where several threads run together, 4px for a single main thread, 5px for the orange lead-in onto a poster and for the counted threads on the scale slide.
- **Knots** are circles of 10 to 11px radius; a terminal knot is 15px.
- **Rings on posters** are rectangles with a 5px orange stroke and softly rounded corners (10px), sized to the exact region they cite.
- **Images** are square-cornered, unframed and uncropped by any shape. The one framed image is the signature enlargement, which carries the orange ring because it is the finding.
- **The QR plate** is the only filled rectangle (cream, 8px corners, 24px padding). It exists because a QR code needs a light quiet zone.
- **Rules:** one slide groups stations with 2px horizontal rules in cream and blue. This is the only use.

## Components

### Embroidery band
The collection. A raster cut from the conference poster and cleaned, 120×1080, flush left, cream motif on the ground. The cream slide uses the dark-on-cream version. It is an `<img>`, never a CSS background.

### Thread
A path that begins at x 120 on the band and carries the slide's argument to the right. Stroked with the fixed gradient. Each thread begins with the white glow point at x 121.
- **Motion:** none. Every thread is static, and slides change without a transition (decided 2026-12-01: the thread reveal was distracting).
- **Variants:** dashed (14 12) for work designed but not yet written; dotted (2 16, in soft and mute, no gradient) for the fog ahead on the map; solid pale blue for a thread that leaves the agent's work and goes to a question; dim grey (`#6B6F7B`) for the counted threads that stop short on the scale slide.
- **Ids:** every slide's gradient, clip and glow filter carry that slide's id as a suffix.

### Knots and endings
- **Knot** (cream disc, radius 10 to 11): a step the agent does.
- **Question ring** (ground fill, 4px human-voice stroke, radius 10 to 11): a question for people. A thread that ends in one stops there.
- **Unwritten knot** (ground fill, 4px cream stroke, radius 12, on a dashed thread): designed but not yet written.
- **Now** (orange disc radius 13 inside a 3px orange ring radius 26): where the work stands.
- **Destination** (cream dot radius 9 inside a 4px cream ring radius 26): the named end of a route.
- **Loop** (3px human-voice teardrop hanging from a question ring): the round trip to the art historians and back.
- **On cream:** filled knots are ground-coloured discs of radius 15, open ones are radius 13 with a 4px ground stroke, and the thread turns dotted (4 12) after the last closed knot.

### Finding ring
An orange rectangle placed over the exact part of a poster that supports a claim, joined to its thread by a 5px orange lead-in from the poster's edge. One ring per cited region.

### Catalogue row
A thread with one knot at x 500. Left of the knot: the field name as a label with the catalogue's old value under it in grey. Right of the knot: the value read from the poster, in Title type, sitting on the thread. The thread then runs on to the ring that proves it.

### Station
A knot with its name above the thread in Title type and one or two lines of body below. A mono code line may sit under the name.

### Poster and caption
A scan at the right edge with a mono label under or beside it (year, then the title in Hungarian quotation marks), then body text, then a voice line if the poster raises a question.

### Statement slide
Cream ground, dark band, ground-coloured Display type. Used once, for the sentence that nothing has run yet.

## Do's and Don'ts

### Do:
- **Do** start every thread at the band (x 120) and end it at something: a poster, a ring, a knot or a named destination.
- **Do** keep orange for the agent and pale blue serif italic for people, and give each a second signal in shape or type.
- **Do** show posters large, square-cornered and whole, with the orange ring sized to the region it cites.
- **Do** use an open blue ring for a question handed to art historians and a hollow cream knot on a dashed thread for work that is designed but not written.
- **Do** keep text on the seven sizes and at 24px or larger.
- **Do** give each new slide's SVG gradient and filter ids the slide's own suffix.
- **Do** keep content between x 184 and x 1856.

### Don't:
- **Don't** add cards, panels, boxes or filled containers. The QR plate is the single exception.
- **Don't** use clip-path, masks, CSS background images, z-index, attribute selectors or nested rules; the slide format forbids them.
- **Don't** add a fifth font family.
- **Don't** add any animation or slide transition.
- **Don't** add shadows, glows or blur beyond the point where a thread leaves the band.
- **Don't** use generated imagery or decorate a scan. Images are the museum's poster scans and crops from them.
- **Don't** set a second cream slide; the inversion works because it happens once.
- **Don't** put a mono line above a slide title. Titles stand alone at the top; labels name fields, captions and rows.
- **Don't** design for other sizes. There is one canvas.
