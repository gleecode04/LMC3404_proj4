# LMC3404 Project 4 — Infographic: "Is Your Software Safe?"

Note for any agent working in this repo: `linkedin-2012-case.md` holds the **raw text** of the real-world clipping cited in the site (headline, body, fine print, sources). It's a plain reference doc, not read programmatically by the site, so if the clipping's wording needs to change, edit that file first, then copy the update into `risk-loop/index.html`'s `.clipping` block by hand. A human may also edit `linkedin-2012-case.md` directly at any time; treat their edits there as the source of truth over whatever the HTML currently says.

## Structure

- **`risk-loop/`** — the actual infographic, a static site (`index.html` + `styles.css` + `script.js`, no build step). Open `index.html` or serve the folder to view it.
- Everything else at the root is context, not shipped:
  - `essay.md` — the source essay the infographic is built from
  - `helpful_guidelines.md` — the assignment rubric
  - `professors_Feedback.md` — instructor feedback that shaped the design
  - `ideation.md` — brainstorming/planning notes
  - `linkedin-2012-case.md` — sourcing for the real-world case cited in the site (see note above)
