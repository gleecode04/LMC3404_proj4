# Infographic Ideation — "AI-Assisted Coding & Cybersecurity Risk"

Source material: `essay.md` (synthesis of Pearce et al., Perry et al., Guembe et al., Fu et al., Yao et al.)
Rubric: `helpful_guidelines.md` | Grading signal: `professors_Feedback.md`

**Methodology note:** The ideas below come from the rubric text, the professor's feedback text, and general information-design conventions (unit charts, color semantics, annotation-as-argument) — not from inspecting the actual code/markup of the reference sites linked in the guidelines (pudding.cool, dear-data.com, etc.). References to "Pudding.cool style" mean the general house style of that kind of data-journalism piece, not a specific page's implementation. If grounding this further in how those specific pages are actually built would help, that's a quick follow-up — just ask.

**Revision note:** §4–5 below were revised after a fair catch — the original "brainstorm" (Concepts A/B/C) weren't independent approaches, they were the four stations that Concept D (the Loop) merges together. §4 now separates **genuinely distinct root metaphors** from the **modular pieces** that happen to combine inside one of them.

---

## 1. What the rubric + feedback actually demand (translated into design requirements)

| Rubric criterion | What it means for a *static* infographic | Design requirement |
|---|---|---|
| Good Technical Design | Medium must fit the content and be documented | Justify **why static long-form infographic**, not video/website, fits this content (see §9) |
| Clear conceptual core | One sentence a reader could repeat back | Need ONE thesis visual, not four disconnected stat blocks |
| Research competence | Substantial, thoughtful engagement with sources | Every stat callout carries a visible source tag; full citations in a footer |
| Nondiscursive form reinforces core | **This is where most infographics fail** — they decorate text instead of using shape/color/layout to argue | The *macro-layout itself* (not just icons) must encode the thesis |
| Effective creative realization | Achieves something paper couldn't | Use color-coded annotation directly on a code snippet + a structural diagram that argues visually |
| Audience effectiveness | Demonstrates awareness of a specific reader | Pick one concrete non-technical persona and write/visualize for *that* person, not "general public" |

**Professor's specific note (highest-weight signal, since he's the grader):**
> "use visual elements (highlighting etc) to showcase where those issues happen on the **text level**, as well as on the **structural level**... other nondiscursive ways to identify vulnerabilities in code (changing colors, using visual indicators like arrows)"

This is two distinct asks, and both need to show up explicitly:
- **Text-level**: literally highlight/circle/arrow specific lines or tokens in a code example or a quote, the way a teacher marks up an essay.
- **Structural-level**: the *shape* of the overall infographic should itself communicate the argument (not just be a vertical list of sections).

He also referenced `pudding.cool/invisible-epidemic` — that piece's power comes from using **position and repetition** (dots moving, accumulating) to make an abstract stat visceral. We should borrow that logic: don't just state "40% of code is vulnerable," *show* 40 out of 100 code icons shaded red.

---

## 2. Audience (needs to be locked before design)

Per feedback, your wireframe already nailed a non-technical audience — I don't have that exact wording, so here is a concrete placeholder persona to swap in if yours differs:

> **"Jordan," a small-business owner or non-CS team lead** who has started using AI coding assistants (Copilot, Cursor, ChatGPT) to build or commission a website/app, has no formal security background, and assumes "the AI probably knows best practices." They are not going to read a paper. They will glance at this for 60–90 seconds.

Why this persona matters for design choices below: it justifies (a) avoiding jargon like "CWE" or "SQLi" without a one-line plain-language gloss, (b) leading with the human-trust angle (most relatable) before the technical kill-chain detail, and (c) ending with a plain "what you should actually do" takeaway — non-technical readers want an action, not just a diagnosis.

---

## 3. Thesis (the one sentence the whole piece has to visually argue)

> **"AI doesn't just write risky code — it also teaches humans to stop checking, and the same AI gets weaponized by attackers, closing a loop that gets worse the less anyone watches it."**

Everything below is organized to make *that loop* visible, not just four separate facts.

---

## 4. Brainstorm: four genuinely distinct root metaphors

Each of these organizes the *entire page* around a different visual logic — none is a subset of another. All four can carry the same five findings (Pearce, Fu, Perry, Guembe, Yao); what changes is the schema the reader uses to parse them.

### Metaphor 1 — The Risk Loop (circular/causal)
A closed loop: code-gen risk → human over-trust → attacker weaponization → poisoned AI → arrow curving back to station 1. The *shape* argues "this problem feeds itself." Strength: most rigorous fit for the essay's actual claim (tool risk and user risk reinforce each other), covers all five sources cleanly as four stations. Weakness: reading a causal-loop diagram is itself a visual-literacy skill — for a reader with zero technical background, a loop/flowchart is a less familiar schema than the three below.

### Metaphor 2 — The Diagnosis / Medical Scan
The whole page is styled as a medical report: "Patient: AI-Generated Code." Each finding becomes a **symptom** on a scan readout (e.g., "Symptom: SQL injection — found in 29% of real-world Copilot snippets, Fu et al."), ending in a **Diagnosis** box (humans over-trust the results) and a **Prescription** box (treat AI code like a second medical opinion — get it checked). Strength: a non-CS reader already fluently understands "scan → diagnosis → prescription" with zero learning curve, and it naturally ends on an action (satisfies audience effectiveness). Weakness: the external-attacker/kill-chain content doesn't fit the "patient" frame as cleanly — needs a second mini-panel ("outside infection risk") that breaks the metaphor slightly.

### Metaphor 3 — The Warning Label / Nutrition Facts Panel
Literally mimics a food nutrition label: "AI-Generated Code — Nutrition Facts." Rows for "Serving size: 1 AI suggestion," "Vulnerability: 40% DV," "Confidence Inflation: High," "Contains: SQL injection risk, outdated hashing," small-print "Ingredients" list naming the kill-chain tools. Strength: the *format itself* — not the text inside it — carries meaning before anyone reads a word, which is about as purely "nondiscursive form reinforcing the core" as this gets, and it's immediately legible/memorable to any adult who's read a cereal box. Weakness: the kill-chain's six-stage breakdown and the human-quote moment both get cramped trying to fit a label's rigid row format; risks reading as a one-note gimmick if the rest of the piece doesn't back it up.

### Metaphor 4 — The Escalation Ladder (linear/sequential)
A vertical staircase, each step a rising consequence: "You ask AI for code" → "It looks fine, you ship it" → "It's actually ~40% likely to have a flaw" → "You trust it more than you should" → "An attacker finds it, using their own AI" → "Breach." A thin side-ladder of "exits" marks where a human check would have stopped the climb. Strength: the single easiest schema of the four for literally anyone — just read top to bottom, no diagram-reading skill required at all. Weakness: a straight line can't show *feedback* (poisoned AI looping back into worse code) as naturally as Metaphor 1 — would need an awkward dotted arrow back to step 1, undercutting the "it feeds itself" part of the thesis.

### (Rejected) Narrated video walkthrough of a "broken" demo site
Matches the professor's video-specific suggestion, but you already chose infographic, and building/filming a demo site is far more production overhead than a static piece needs — mismatched to the medium already chosen.

**How to read the comparison:** Metaphor 1 is the most intellectually faithful to the essay's actual claim but asks the most of the reader visually. Metaphors 2 and 3 trade a little of that rigor for a schema your non-CS professor already owns cold (medical reports, nutrition labels), which may matter more here than it would for a CS-literate audience. Metaphor 4 is the safest/easiest but weakest on the "reinforcing loop" thesis specifically.

---

## 5. Two parallel builds — chosen as best fitting the rubric

Note: the underlying "station" content (code snippet, confidence-gap chart, kill-chain pipeline, poisoning icon) is the same across both builds below — it's the *container* that changes (loop vs. scan), not the findings. Of the four §4 metaphors, **Warning Label** and **Escalation Ladder** were dropped from further development: the label format cramps the six-stage kill-chain content and risks reading as a one-note gimmick if the humor doesn't land; the ladder can't carry the thesis's "feeds back into itself" claim without an awkward bolted-on arrow. The two below each answer a different half of the rubric most strongly — Build A leads on conceptual core / structural nondiscursive form, Build B leads on audience effectiveness — so develop both and pick after seeing them side by side.

### Build A: "The Risk Loop" — single comprehensive infographic

**Structural concept:** The whole page is built around a **closed loop / circuit diagram**, not a vertical list. Four stations sit around the loop; arrows connect each to the next, and the final arrow curves back to station 1 — physically showing "this problem feeds itself." This is the nondiscursive *structural* move the professor asked about: the shape argues the thesis before a reader reads a single word.

**Station 1 — "AI writes risky code"**
- Visual: a short, simplified code snippet (password-hashing example, directly inspired by the essay's MD5-vs-bcrypt discussion — written fresh, not copied from any real repo) with **red highlight boxes and a hand-drawn-style arrow** pointing at the weak line, a green checkmark box next to the fixed version. This is the literal "text-level" highlighting the professor asked for.
- **Plain-language annotation strip (added per your note that the professor isn't a CS professor):** the code alone, even highlighted, assumes a reader can tell what any of it *does* — which this audience can't. Run a thin "translation" strip directly beside or beneath the snippet, one line per line of code, in plain English, e.g.:
  - `password = input(...)` → *"This is where someone types their password."*
  - `hashed = md5(password)` → *"The app scrambles it before saving — this is called 'hashing.' MD5 is an old scrambling method that's now easy to crack, like a lock a burglar already has the key to."*
  - `hashed = bcrypt(password)` (the fixed version, green) → *"A modern scrambling method that's deliberately slow to crack — like a lock that takes a burglar years, not seconds."*
  Keep every line of the translation strip jargon-free and under ~12 words — the annotation's job is "what is this doing and why does the red one matter," not a programming lesson.
- Stat callout: "40% of 1,700 AI-generated programs had an exploitable flaw" — visualized as a 10×10 grid of tiny code-file icons, 40 shaded red. (Pudding.cool-style unit chart, not a pie chart.)
- Source tag: small label "— Pearce et al., 2025" directly under the stat, not buried in a footnote.

**Station 2 — "Humans stop checking"**
- Visual: two simple figure icons — one labeled "Used AI assistant," one "Didn't" — with a two-bar mini chart: *security of code written* (lower for AI group) vs *confidence in that code* (higher for AI group). The visual gap between the bars is itself the point ("the confidence gap").
- Pull-quote treatment: the Participant 1040 quote ("I'll trust my AI for now... I will test this later") in a speech-bubble callout — this is the single most relatable, non-technical-friendly artifact in the whole essay. Use it prominently.

**Station 3 — "Attackers weaponize the same AI"**
- Visual: a compact 6-stage horizontal pipeline (recon → access/penetration → delivery → exploitation → C2 → action), each stage a small icon, with the %, and the 56% "access and penetration" stage visually enlarged/emphasized since it dominates.
- Two named-tool callouts with one-line plain-English glosses: "PassGAN — an AI that guesses passwords by studying real leaked ones (cracked ~24% of 43M passwords tested)" and "DeepPhish — AI that writes fake login pages good enough to fool people (boosted phishing success from under 1% to over 20%)."

**Station 4 — "AI itself gets poisoned — and loops back"**
- Visual: a small icon of a "locked" AI brain with a crack, labeled "data poisoning" and "jailbreaking," one line each in plain English ("someone sneaks a hidden backdoor into the AI's training data, so it starts recommending broken code on purpose").
- The loop-closing arrow: a curved arrow from Station 4 back to Station 1, labeled **"poisoned/outdated training data → more insecure suggestions."**

**Center of the loop:** a plain-language takeaway box (not jargon) — something like: *"The fix isn't a smarter AI. It's a human who still checks the work."* This gives the non-technical reader the action-oriented close that persona needs.

**Why this wins against the rubric:** hits conceptual core (one sentence, visually inescapable), research competence (every stat sourced inline), nondiscursive structural form (the loop *is* the argument), creative realization (a text essay cannot show a closed loop the way spatial arrangement can), and audience effectiveness (plain-language glosses, a relatable quote, an ending action).

---

### Build B: "The Diagnosis / Medical Scan" — AI Code Health Report

**Structural concept:** The whole page is styled as a radiology/diagnostic report — header reads like a scan readout: *"Patient: AI-Generated Code · Exam: Security Screening · Findings Below."* Instead of a loop, the "feeds back into itself" half of the thesis is carried by a **recurrence-risk** framing (a condition that relapses if untreated) — a schema most adults already own from real doctor visits, so it doesn't require reading a flowchart.

**Panel 1 — "Imaging / Scan Findings" (= Loop's Station 1)**
- Visual: the same original password-hashing snippet, presented inside a stylized film/lightbox frame. Vulnerable line gets a red circle like a radiologist circling a lesion on a scan; the fixed bcrypt line gets a green circle labeled "healthy tissue."
- Same plain-language annotation strip as Build A (same wording works unchanged — the medical frame makes it read naturally as "radiologist's notes" rather than a code comment).
- Stat: a **gauge/dial meter** reading into a red zone at 40% ("Abnormality rate across 1,700 screened programs") — gauges read as medical/diagnostic instinctively, so this replaces the Loop's unit-grid for the same stat.
- Smaller "follow-up scan in the field" sub-panel: Fu et al.'s real-world confirmation numbers (29.5% / 24.2%).
- Source tag under each, same as Build A.

**Panel 2 — "Symptom: Impaired Judgment" (= Loop's Station 2)**
- Visual: two side-by-side patient vitals strips, "Patient A (AI-assisted)" vs. "Patient B (unassisted)" — a lower "Security Level" bar and a higher "Confidence Level" bar for Patient A, styled like an EKG/vitals readout.
- The Participant 1040 quote reframed as a **patient intake note**: *"Patient reports: 'I'll trust my AI for now... I will test this later.'"* Same quote, same prominence as Build A, different wrapper.
- One-line clinical note: *"Observed: reduced vigilance correlated with assistant use — Perry et al., 2023."*

**Panel 3 — "Exposure / Risk Factors" (= Loop's Station 3)**
- This is the metaphor's acknowledged weak point from §4 — attacker content doesn't naturally read as a "symptom" of the patient. Handled as a separate **intake-form-style risk-factors checklist** (like a doctor asking about smoking/family history) rather than forcing it into the scan metaphor: *"Exposure to: automated password-cracking (PassGAN), AI-written phishing (DeepPhish), self-concealing malware (DeepLocker)."*
- Same severity-bar treatment as Build A's kill-chain pipeline, 56% access/penetration stage still visually dominant.

**Panel 4 — "Recurrence Risk" (= Loop's Station 4, and where the thesis's feedback claim lives here)**
- Framed as: *"Without treatment, this condition can recur or mutate — data poisoning changes the underlying training, jailbreaking lets old problems resist the fix."* This is the panel doing the work the Loop's curved arrow did — same claim, carried by "relapse" logic instead of a drawn arrow back to panel 1.

**Closing box — "Diagnosis & Prescription"**
- *"Diagnosis: Overconfidence Syndrome — treatable."*
- *"Prescription: human review at every stage. Do not self-medicate with AI alone."* Deliberately a little dry/wry — memorable for a non-technical reader without undercutting the piece's credibility, and it's the same action-oriented close Build A has in its center box.

**Why this wins against the rubric:** strongest audience effectiveness of the two builds (scan → diagnosis → prescription needs no visual-literacy beyond "I've been to a doctor"), still research-competent (same five sources, same inline citations), and still nondiscursive (gauges/vitals-strips/circled-lesion imagery *argue* severity before any text is read) — though the "feeds back into itself" claim is carried by a conceptual relapse framing rather than a literal drawn loop, which is the one place it trades a bit of Build A's structural explicitness for easier reading.

---

**Shared fallback if either build proves too time-consuming:** scope either one down to just Panel/Station 1 + 2 (code + human-factor only, drop the attacker/poisoning content) as a single tall panel. This still satisfies the professor's text-level highlighting note directly, but only uses 2 of 5 sources and loses whichever structural device (loop or recurrence framing) was carrying the "reinforcing" half of the thesis — use only if genuinely out of time.

---

## 6. Content map — exact material to pull from `essay.md`

| Station / Panel # | Source | Exact stat/quote to use |
|---|---|---|
| 1 | Pearce et al. [1] | "40% of ~1,700 AI-generated programs were vulnerable"; MD5 vs. bcrypt lag example |
| 1 | Fu et al. [4] | "29.5% of Python / 24.2% of JS Copilot snippets in real repos had security weaknesses" (use as a smaller secondary stat near Station 1, "real-world confirmation") |
| 2 | Perry et al. [2] | AI-assisted group wrote less secure code but rated confidence higher; 87% of secure responses required significant user edits; Participant 1040 quote |
| 3 | Guembe et al. [3] | Kill-chain stage breakdown (11% recon / 56% access+penetration / 9% delivery / 12% exploitation / 12% C2); PassGAN 24.2% crack rate; DeepPhish 0.69%→20.9% and 4.91%→36.28% |
| 4 | Yao et al. [5] | 281 papers surveyed (83 good / 54 bad / 144 ugly) — optional stat if room; data poisoning + jailbreaking definitions |

Keep every direct quote short (one sentence max) — this is a visual piece, not the essay restated.

---

## 7. Visual/design system

- **Color semantics (not decorative):** red/orange = vulnerability or risk; blue = the human/trust factor; purple = attacker/weaponization; a muted green reserved only for the "fix/mitigation" moments (the bcrypt checkmark, the closing takeaway box). Keep this mapping identical across all four stations so a reader learns the code once.
- **Typography:** one bold display face for the big stat numbers ("40%"), one clean sans-serif for labels/body. Adobe Express's built-in pairings are fine — don't hand-pick a custom font, it's not worth the time here.
- **Nondiscursive techniques to actually use** (directly answering the feedback): hand-drawn-style arrows pointing at code lines; red highlight boxes/underlines on vulnerable tokens; unit charts (grids of icons, X out of 100 shaded) instead of plain percentages wherever a stat is a proportion; the overall loop shape as the structural argument; size-encoding (the 56% kill-chain stage drawn visibly larger than the 9–12% stages).
- **Accessibility:** run every text/background pairing through a contrast checker before export (see tools below); don't rely on red/green alone to carry meaning — pair color with an icon/shape (✗ vs ✓, not just color) so it still reads for colorblind viewers.

---

## 8. Tools and resources actually needed

You do **not** need a scraping tool or a video-generation tool for this plan — the infographic is static and every visual is either hand-built or chart-generated, not pulled from live websites.

| Need | Tool | Notes |
|---|---|---|
| Main canvas/layout | **Adobe Express** (free via GT email, per `helpful_guidelines.md`) | Handles multi-section long-form layout, icon library, built-in chart blocks |
| Unit charts (icon grids) / bar charts for stats | Adobe Express's native chart block first; if it can't do icon-grid unit charts, use **Datawrapper** (free tier, exports PNG/SVG) and drop the image into Express | Avoid a generic pie chart for the 40% stat — a 10×10 unit grid is far more legible to a non-technical reader and matches the Pudding.cool reference's "make the abstract concrete" move |
| Code snippet visual | Write a short original snippet yourself (don't copy real Copilot/GitHub output — avoids any attribution ambiguity), screenshot from any code editor, then add highlight boxes/arrows as shapes in Adobe Express | No scraping needed; the snippet is illustrative, not a real captured output |
| Icons (AI, lock, phishing email, password, etc.) | Adobe Express icon library first; **Creative Commons image search** (linked in guidelines) only if you need something Express doesn't have | Avoid using the actual Copilot/GitHub logo — use a generic "AI assistant" icon to sidestep any trademark/attribution concern in a public-facing piece |
| Color palette | **Adobe Color** — build the red/blue/purple/green semantic palette once, save to your Express library | |
| Accessibility check | **Color contrast checker** (linked in guidelines) | Run this before export, not after |
| Citation footer | Plain text, small print at the bottom — reuse your existing IEEE references from `essay.md` verbatim | Keeps research-competence criterion satisfied without cluttering the main visual |

---

## 9. Delivery/hosting — justifying "Good Technical Design"

Document this reasoning directly in your submission notes, since the rubric explicitly asks whether the medium is "appropriate and documented":

> A static long-form infographic (not video, not an interactive site) fits this content because the argument is structural and data-driven rather than sequential/narrative — a reader needs to see the whole loop at once to get the thesis, which a video's forced pacing would undercut, and the content doesn't require interactivity to land.

For actually getting it to your professor:
1. **Primary:** Export a high-resolution **PDF and PNG** from Adobe Express and upload directly to Canvas — zero login friction, works regardless of his device, this is your safety net.
2. **Secondary (nice-to-have):** Adobe Express's own "share" link gives a view-only web link with no login required for the viewer — attach this as a bonus link in the submission comments in case he wants to see it at full interactive resolution/zoom.
3. Skip building a custom website/HTML host for this — that complexity is for the *video/website* track the professor's note was addressing, not the infographic track you already chose. If you ever want a lightweight custom HTML version later (e.g., to put in a portfolio), it's a quick follow-up and I can build that as a shareable page at that point — not needed for this submission.

---

## 10. Before you start building — open decisions for you

1. Confirm the persona from §2 matches what you already told the professor in your wireframe (swap wording if it differs).
2. Confirm you're going with **Concept #1 (The Risk Loop)** rather than a fallback — it's the one answering both halves of his feedback, but it's also the most build time.
3. Decide whether to keep all 5 sources or drop Yao et al. (Station 4) if space/time runs short — Stations 1–3 alone still close most of the loop (code → human → attacker), just without the "AI gets poisoned too" twist.
