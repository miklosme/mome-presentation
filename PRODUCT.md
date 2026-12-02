# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

A claude.ai Slides artifact: one HTML `<section>` per slide on a 1920×1080 canvas, one shared stylesheet. Presented from the browser; exportable as PPTX or PDF.

## Users

The audience of MOME Tech Konferencia 2026 (Margins2models) on 2 December 2026 in the MOME Filmstúdió: designers, design researchers, art historians, museum data curators, higher-education staff and AI developers. They watch a 20-minute talk (16:50–17:10, the last talk before Q&A) on an LED wall or large TV. They do not interact with the slides. The speaker, Megyes Miklós (MOME, researcher), presents in Hungarian.

## Product Purpose

A talk deck, "Agentic AI a gyakorlatban – esettanulmány a Magyar Nemzeti Múzeum plakátgyűjteményének feldolgozásáról". It has three jobs:

1. Explain what the project does: AI agents process the Hungarian National Museum poster collection.
2. Show how agentic tools are used to get there.
3. Persuade the audience to try agentic tools themselves, with something they can act on the next day.

Success is an audience member leaving with one concrete thing to try.

## Positioning

A real collection, shown with its real posters, and an honest account of the state of the work: the plan is finished, the run has not started, and the plan itself was made with an agent.

## Operating Context

- The deck sits inside a conference with its own visual identity (social kit in `social_media_kit/`).
- The speaker advances slides himself; speaker notes are in Hungarian.
- The last third hands the audience a public tool: Matt Pocock's wayfinder skill.

## Capabilities and Constraints

- Language: Hungarian. Glossary (confirmed 2026-12-01): a collection item is "plakát", never "tétel". Write "agent" or "agentic", never "ágens". The wayfinder terms stay in English: Ticket, Target, Fog of War. Also in use: skill fájl, handoff.
- Facts must match `README.md` and `presentation-notes.md`. Nothing has run yet; the project's own skill files are not written.
- Slide text and order may be restructured (confirmed 2026-12-01).
- Images are the museum's poster scans and crops from them. No generated imagery.

## Brand Commitments

- Stay close to the conference identity, Tech Konferencia 2026 / Margins2models (confirmed 2026-12-01).
- The cover carries the official programme title.

## Evidence on Hand

- Four poster scans from the reference deck: the 1947 election leaflet, Temesvár 1990, "Ütköző" 1953, Ödenburg 1921. Originals in `~/Data/MNM/plakatgyujtemeny_teljes/`.
- The ΟΥΤΙΣ signature crop from the Temesvár original.
- The public wayfinder `SKILL.md` (github.com/mattpocock/skills).
- Collection numbers: 3,346 records, 3,344 scans, 956 with a public description.
- Absent, never to be fabricated: run results, acceptance figures, the project's own skill files.

## Product Principles

- The poster is the evidence. Show it large enough to read.
- Say plainly what has and has not happened.
- Separate what the agent does from what the art historians decide.
- Everything the audience is asked to try must be public and usable tomorrow.

## Accessibility & Inclusion

Readable from the back of the studio: no text under 24px on the 1920×1080 canvas, and meaning never carried by colour alone.
