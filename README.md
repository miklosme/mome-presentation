# Agentic AI in practice with a museum poster collection

Megyes Miklós · MOME Tech Konferencia 2026 · 2 December 2026 · Hungarian

The conference presentation is in development. The working estimate is 10–20 minutes, with the final length still to be confirmed.

Our research explores how AI agents can help process the Hungarian National Museum’s poster collection. The catalogue contains 3,346 poster records, 3,344 with scans. Only 956 records (about 29%) have a public description. Checking each scan against the catalogue and reference books takes time. Agents can do that record by record so historians can focus on questions that require their expertise. [Museum dataset notes](https://github.com/mome-margins-to-models/monorepo/blob/master/projects/nemzeti-plakatgyujtemeny/docs/DATASET.md)

## What the agents do

An agent works through a defined task in several steps. For a poster, it can read the catalogue, examine the scan, consult a reference, and return either a sourced finding or an open question. The project defines four reusable skills, each with explicit inputs, outputs, and handoffs to people. [Project map](https://github.com/mome-margins-to-models/monorepo/issues/86)

1. **Inventory.** Check which records and scans are available, flag corrupt files and duplicates, and draw a sample.
2. **Discovery.** Use real posters to ask historians what counts as evidence. Capture their answers as rules for the collection, test those rules on a 100-record pilot, and send the remaining questions back to the historians before the full run.
3. **Processing.** Apply the rules across the collection in an unattended run, keeping unresolved fields marked unknown. Group those fields into questions historians can answer once per recurring pattern, then rerun the affected records. A separate random sample of 100 profiles is reserved for expert acceptance review.
4. **Target export.** Turn the profiles into a training brief and a Krea-ready set of captioned images. The project also proposes a ComfyUI workflow that uses the profiles to choose references and select a LoRA model.

One example from the deck is a 1947 election leaflet. The catalogue leaves the title blank and lists Kende István as the creator. The scan supplies the title and two signatures, Kassó and Kaján. The imprint names Kende as the responsible publisher. Recording where each finding comes from lets a historian check it against the original.

The planned handoff report will show how many sampled profiles the historians accept, how often sourced claims cite an approved source, and how much of the collection gets a usable profile. [Presentation source notes](presentation-notes.md)

## Where to start in your own work

Pick a task you repeat across many items, such as checking catalogue entries or extracting facts from documents. Give an agent a small batch of real examples, tell it what evidence to cite, and decide which cases it should send back to you. Review the batch before expanding to more items. The first experiment can be as small as seeing whether the agent can save you time on the routine cases while surfacing the ones that need your judgment.

## In this repo

- [Final presentation](https://claude.ai/artifact/SpY1YGExVbXJofZtaSP3hv) — the slide deck for the conference talk.
- [Reference deck](<miklos - v2 - Plakát agentic discovery run (10 minutes).pptx>) — the earlier slide deck we’ll adapt for the conference.
- [Presentation source notes](presentation-notes.md) — project decisions, evidence, and material to draw on when revising the deck.
- [Event description](event-description.md) — the conference announcement and programme link.
- [Social media kit](social_media_kit/) — conference posters and promotional graphics.
