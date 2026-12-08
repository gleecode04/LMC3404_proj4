# LMC3404 Project 4 — Infographic: "Is Your Software Safe?"

Note for any agent working in this repo: `site-text.md` and `linkedin-2012-case.md` hold **raw text**, not generated output. Neither is read programmatically by the site; they're plain reference docs. If wording needs to change, edit the relevant `.md` file first, then copy the update into `risk-loop/index.html` by hand. A human may edit either file directly at any time; treat their edits there as the source of truth over whatever the HTML currently says.

## Structure

- **`risk-loop/`** — the actual infographic, a static site (`index.html` + `styles.css` + `script.js`, no build step). Open `index.html` or serve the folder to view it.
- Everything else at the root is context, not shipped:
  - `essay.md` — the source essay the infographic is built from
  - `helpful_guidelines.md` — the assignment rubric
  - `professors_Feedback.md` — instructor feedback that shaped the design
  - `ideation.md` — brainstorming/planning notes
  - `site-text.md` — the full text content of `risk-loop/index.html`, extracted section by section (see note above)
  - `linkedin-2012-case.md` — sourcing for the real-world case cited in the site (see note above)
