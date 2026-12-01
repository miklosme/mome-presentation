# Agentic AI in practice with a museum poster collection

Megyes Miklós · MOME Tech Konferencia 2026 · 2 December 2026 · 10-minute talk in Hungarian

Our research uses AI agents to work through 3,344 poster records and scans from the Hungarian National Museum. The goal is to create evidence-backed profiles for the collection and make it usable for image-generation research. Checking every scan against the catalogue and reference books takes time. Agents can do that record by record so historians can focus on questions that require their expertise.

## What the agents do

An agent works through a defined task in several steps. For a poster, it can read the catalogue, examine the scan, consult a reference, and return either a sourced finding or an open question. Each stage has a skill file that specifies its inputs, outputs, and when to hand work back to a person.

1. **Inventory.** Check which records and scans are available, flag corrupt files and duplicates, and draw a sample.
2. **Discovery.** Use real posters to ask historians what counts as evidence. Capture their answers as rules for the collection, test those rules on a 100-record pilot, and send the remaining questions back to the historians before the full run.
3. **Processing.** Apply the rules across the collection. Use the scans and five reference works on Hungarian poster history, citing the relevant paragraph for contextual claims. Keep every record and group unresolved fields into questions historians can answer once per recurring pattern. Finish with a random sample of 100 profiles for expert review.

One example from the deck is a 1947 election leaflet. The catalogue leaves the title blank and lists Kende István as the creator. The scan supplies the title and two signatures, Kassó and Kaján. The imprint names Kende as the responsible publisher. Recording where each finding comes from lets a historian check it against the original.

The workflow is designed to produce a sourced profile for each poster and a training brief with captioned images for the LoRA team. The profiles also feed a planned ComfyUI workflow that selects reference images and calls the LoRA models.

## Where to start in your own work

Pick a task you repeat across many items, such as checking catalogue entries or extracting facts from documents. Give an agent a small batch of real examples, tell it what evidence to cite, and decide which cases it should send back to you. Review the batch before expanding to more items. The first experiment can be as small as seeing whether the agent can save you time on the routine cases while surfacing the ones that need your judgment.

## In this repo

- [Presentation deck](<miklos - v2 - Plakát agentic discovery run (10 minutes).pptx>) — the proposed workflow, examples from the collection, and points where historians review the work.
- [Event description](event-description.md) — the conference announcement and programme link.
- [Social media kit](social_media_kit/) — conference posters and promotional graphics.
