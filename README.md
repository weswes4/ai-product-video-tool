# AI Product Video Tool — Scene-Template Engine

**Turning a seller's product data into batches of short videos with exact names, exact prices, and one fixed store identity.**

I'm Wesam, an independent builder in Egypt. This repository is the public showcase for a tool I'm actively building for online sellers. The production code and product specifications live in private repositories; this page shows what the idea is, how it works, and what has already been proven.

## The problem

Online sellers need many short product and offer videos — one per product, across a whole catalog. Their options today are bad in opposite ways:

- **Generative video models** garble text and invent details. A wrong price or a misspelled product name makes the video unusable for commerce.
- **Making each video by hand** does not scale to a catalog of dozens or hundreds of products.

What sellers actually need is the opposite of creative randomness: **the same trusted design, filled with their exact data, repeated reliably.**

## How it works

The architecture is deliberately *not* "AI writes video code from scratch":

1. **Scene templates** — a library of prebuilt, tested scenes (title, points list, number/price, closing, and more in development), each with defined content slots.
2. **AI director** — the model acts as a director: it selects templates from the library and fills their slots with the seller's data. It outputs a structured plan, never free-form video code. See [`examples/director-plan.example.json`](examples/director-plan.example.json).
3. **Validation layer** — every director plan is checked before rendering: known templates only, required slots filled, text-length limits, scene durations. Invalid plans are rejected with readable errors, so bad output is stopped before it is rendered.
4. **Rendering** — validated plans are rendered with Remotion into finished videos.

In the product form now in development, the seller will define their own product fields (one minimum, no imposed schema), choose a template, and receive a batch of vertical 9:16 videos with exact data and a consistent store identity. English-speaking sellers are the first market; Arabic RTL support — already proven below — is the second phase of the same engine.

## Proof of concept

This is proven, not just planned. Four Arabic RTL scene templates rendered **two different 15-second videos** from director plans alone, with **zero scene-code changes** between them — only the plan changed:

| Padel tournament announcement | Children's fractions lesson |
| --- | --- |
| ![Padel announcement frame](assets/poc-padel-frame.png) | ![Fractions lesson frame](assets/poc-education-frame.png) |
| [▶ Watch the video](assets/poc-padel-announcement.mp4) | [▶ Watch the video](assets/poc-fractions-lesson.mp4) |

- Correct Arabic letterforms and RTL layout, verified frame by frame.
- The plan validator passed both real plans and caught a deliberately broken plan with six clear errors before rendering.
- Note: this proof of concept is landscape 16:9 and non-commercial; the vertical 9:16 seller pack is the product form now in development, not yet shown here.
- The event details in the padel video and the example plan are demo data for a fictional event, not a real announcement.
- Honest limit: in this proof of concept the director plans were written by hand to simulate exactly what the model will output. Wiring a real model in as the director is the next step — see below.

## Status

- ✅ Scene-template engine and plan validator proven (above)
- ✅ Product direction and specifications defined; experimental seller-facing page in development
- 🔨 Building toward the first seller sample: a pack of vertical product videos rendered in bulk from product data
- 🔜 Real AI director, template library expansion, voiceover

## Why Grok

I want to build the next stage with Grok:

- **Grok as the director model** — structured plan generation is exactly the kind of reliable, schema-bound reasoning this architecture depends on.
- **Grok Build** — to expand the tested template library faster, with the same validation discipline.
- **Grok API** — text, image, and voice endpoints for product assets and voiceover in the same account and usage pool.

## About me

Independent builder in Egypt, working on Arabic-first and English-first AI tools. I also maintain WIA, a private Arabic architectural-specification assistant built around governed, knowledge-driven agents — the same discipline (strict rules, validation before execution) shapes this project.

- GitHub: [@weswes4](https://github.com/weswes4)
- X: [@weswes12](https://x.com/weswes12)

---

*Showcase repository only — no production code, customer data, or product specifications are published here. All rights reserved.*
