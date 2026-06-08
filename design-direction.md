# Design Direction
## Taste Analyzer — Final Project Site

---

## Project Mood

Wry, confident, slightly silly. The site knows what it is and doesn't over-explain. It has opinions. Think: a surprisingly profound conversation with a kid with ADHD hopped up on sugar — that's the undertone. But it also needs to function as a legible, personable case study and portfolio piece. Those two things are not contradictory. The silliness is a seasoning, not the main course. It lives in the writing, the layout decisions, the occasional unexpected color choice. It's present everywhere at a low level, occasionally louder.

---

## Visual Keywords

Bold. Punk. Slightly silly. Clean. Striking.

---

## Color Direction

Drawn directly from the Milanote command center and research map. Loud, high contrast, primary-forward. Nothing earthy or muted.

- **Bright blue** `#279AF1` — primary background, dominant canvas color
- **Hot pink** `#E8365D` — section headers, filled accent boxes, key labels
- **Black** `#000000` — card backgrounds, heavy type, borders
- **White** `#FFFFFF` — text on dark surfaces, card fills on dark sections
- **Bright green** `#4ADE80` — highlights, callout labels, small accents
- **Teal** `#4ECDC4` — secondary accent, links, interactive elements
- **Yellow-green** `#A8E063` — softer accent for secondary callouts
- **Dark navy** `#1A3A5C` — deep sections, card backgrounds needing color without brightness
- **Medium steel blue** `#2B5EA7` — midtone transitions between bright blue and darker sections
- **Blue-black** `#0D1B2A` — near-black with blue cast, alternative to pure black for borders and heavy text

**Blue range in practice:** Bright blue is the main canvas. Steel blue for subsections or card fills that need color without screaming. Dark navy for depth. Blue-black as a near-black alternative. Shift registers within one hue without jumping to a different color family.

**Usage logic:** Blue is the canvas. Black and white create primary content contrast. Hot pink handles hierarchy — section titles, key statements, anything that needs to pop. Green and teal are accents only — used sparingly so they land. No gradients. No tinted overlays. Colors are flat and committed.

**Colors to avoid:** Pastels, muted earth tones, the app's floral palette (cream, forest green, coral, terracotta, marigold). Reserve those for the app itself.

---

## Typography Direction

**Headlines:** Barlow Condensed, bold, all caps. Used large and confidently — section titles, key statements, labels. The font does visual work, not just labeling.

**Body:** Bitter, regular weight. 15–16px minimum. Line height 1.7 for longer reading sections. The slab weight holds its own against the bold color palette.

**Labels / metadata / captions:** Barlow Condensed, lighter weight, all caps, generous letter-spacing. Section tags, source labels, version numbers.

**Code / prompts:** DM Mono. Prompt examples, technical details, version labels.

Load all via Google Fonts.

---

## Layout Direction

Generous whitespace. Content broken into discrete visual chunks — never walls of text. The site should feel like something you explore rather than scroll through passively.

**Layout devices:**

- **Asymmetric grids** — not everything centered, not everything full-width. Offset columns, 60/40 splits, deliberate grid breaks.
- **Inverted boxes** — black fill with white text, blue fill with black or white text. Mix with outlined boxes (black border, white fill) to create rhythm.
- **Overlapping elements** — sparingly. A heading that bleeds into the section below, a label that sits across a card border. Never obscures content.
- **Content breaking out of its container** — minimal. A large pull quote that runs wider than the text column. A section number living in the margin. Always intentional, never confusing.
- **Diagonal section breaks** — consider for transitions between major sections. A clipped edge instead of a horizontal rule.

**Sharp corners everywhere.** No border-radius. Consistent with the app.

---

## Image / Media Direction

Mostly type-based. Imagery is minimal and functional — not decorative.

**What to include:**
- Screenshots of the app at all three screens in final state
- Process photos and sketches from the Milanote board — raw and slightly messy is fine, fits the personality
- Screenshots of the bias sorter that inspired the project
- Before/after prompt outputs showing iteration
- Early stage screenshots if available

**Tone of imagery:** Don't polish the process photos. A photo of a hand-drawn sketch on a desk is more honest and more interesting than a cleaned-up Figma mockup. The rawness of the work-in-progress material is part of the story.

---

## References

- Milanote command center and research map — color blocking, hot pink section headers, card arrangement, high contrast
- The app itself — sharp corners, inverted boxes, boxy layout, dark green on cream
- Punk zine aesthetic — confident, slightly chaotic, things arranged with intention but not precious about it
- Editorial design — content in discrete readable chunks, typography doing structural work

---

## Avoid

- Long scrolling walls of text with no visual breaks
- Generic portfolio site energy — centered hero, three equal columns, safe predictable layouts
- Rounded corners anywhere
- Gradient backgrounds
- Anything that looks like a template
- Layouts so experimental they confuse navigation or obscure content
- Overly polished or corporate — the wry, slightly silly tone should show in how things are arranged
- The app's floral color palette

---

## Notes for the Coding Agent

Build a high-contrast, editorially-laid-out project site using `#279AF1` bright blue as the dominant background, hot pink `#E8365D` for section headers and key accents, black and white for content contrast, and the blue range (`#2B5EA7`, `#1A3A5C`, `#0D1B2A`) for depth and variation.

Typography: Barlow Condensed bold all-caps for all headings, Bitter regular for body text, DM Mono for code and prompts. Load via Google Fonts.

Layout: Asymmetric grids, inverted color blocks, sharp corners throughout, generous whitespace between discrete content sections. Occasional overlapping elements and content breaking out of containers — used sparingly, never obscuring content.

Personality: Wry, slightly silly, confident. The site should feel like a surprisingly profound conversation with someone who is very enthusiastic and slightly chaotic. It also needs to function as a clear, navigable case study. Both things at once.
