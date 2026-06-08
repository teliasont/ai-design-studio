# CLAUDE.md
## Project Brief for Coding Agent

---

## What This Is

A GitHub Pages project site for an AI+Design course final project. The site functions simultaneously as a research dashboard, process documentation, case study, and portfolio piece.

The final product being documented is a working web tool called Taste Analyzer, deployed at https://taste-analyzer.netlify.app. The site explains what it is, how it was built, what was learned, and why it matters.

---

## Key Files to Read First

1. `project-interview.md` — the complete project story in the student's own words. Source of truth for all written content on the site. Do not invent content that isn't in this file.
2. `design-direction.md` — full visual direction including color palette, typography, layout devices, and a direct brief at the bottom titled "Notes for the Coding Agent." Follow it precisely.

---

## Site Structure

Six sections, in this order:

1. **Landing** — project title at scale, one-sentence summary, direct link to live app
2. **The Question** — inquiry question, why it mattered, the starting point
3. **Research** — sources, what was found, synthesis, how it changed thinking
4. **Process** — prompt engineering iterations, build decisions, pivots, what failed
5. **The Tool** — what it is, how it works, screenshots, live link
6. **Reflection** — click moment, then vs. now, what's next

One HTML file (`index.html`) is the minimum. Multi-page is allowed but not required.

---

## Design Rules — Non-Negotiable

- **No border-radius anywhere.** Sharp corners on everything.
- **No gradients.** Flat color only.
- **No rounded anything.** This includes buttons, cards, inputs, images.
- **Typography:** Barlow Condensed (bold, all caps) for all headings. Bitter (regular) for body text. DM Mono for code and prompts. Load via Google Fonts.
- **Primary palette:** `#279AF1` bright blue (dominant canvas), `#E8365D` hot pink (section headers, key accents), `#000000` black, `#FFFFFF` white.
- **Extended palette:** `#4ADE80` green, `#4ECDC4` teal, `#A8E063` yellow-green, `#2B5EA7` steel blue, `#1A3A5C` dark navy, `#0D1B2A` blue-black.
- **Layout:** Asymmetric grids, inverted color blocks, generous whitespace. Not everything centered. Not everything full-width.
- **Personality:** Wry, slightly silly, confident. Not generic portfolio energy. Not a template.

---

## Content Rules

- Pull all written content from `project-interview.md`. Do not paraphrase or invent.
- Prompt examples and version history come from the process section of the interview.
- Images go in `/images`. Use whatever is present — do not reference images that don't exist.
- If content for a section is missing, use a clearly labeled placeholder rather than inventing something.

---

## What This Site Is Not

- Not a generic portfolio template
- Not a long scroll of text with no visual breaks
- Not corporate or overly polished
- Not the app itself — the app is at taste-analyzer.netlify.app, this site talks about it

---

## Live Links

- App: https://taste-analyzer.netlify.app
- GitHub repo (app): https://github.com/teliasont/taste-analyzer 
- Milanote board: https://app.milanote.com/1Wi9N01iBa3KDK?p=2mVWYvnvGuG 

---

## Deployment

GitHub Pages from the `main` branch. The live URL will be at `https://teliasont.github.io/ai-design-studio/`. Keep all file paths relative so nothing breaks on deployment.
