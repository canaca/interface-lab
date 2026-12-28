# Interface Lab

Concept prototypes directed by Cesar Navarro. October 2026 concept work. He set the problem, the user, and the flow. AI-assisted build (Claude, Cursor).

Every piece here runs in the browser. Click, drag, approve, undo, and see what happens. All demo data is fictional.

![Relay speed-to-lead builder](img/relay.jpg)

| Piece | Label | What it shows |
| --- | --- | --- |
| [Relay](relay/) | Concept · October 2026 | Speed-to-lead builder. Four fictional examples, or a sentence you write, draft a flow with timing, channel, and a reply, no-reply, or booked branch. Steps the sentence never mentioned stay flagged. A dry run shows the timeline. A person approves before the demo marks a version live. Version history shows a diff, and rollback puts the previous version back. Nothing is sent. |
| [Signed → Live](signed/) | Concept · October 2026 | A phone flow for a fictional agency client, from a signed contract to a first ad, in English and Spanish. The desk shows who acts next, can open that phone, and leaves a reminder in their language. The agency cannot mark the owner's step done. Not Berth |
| [Lab UI](lab-ui/) | Concept · October 2026 | The shared system behind the pieces: tokens with checked contrast, components taken from real use, and an accessibility audit. A Figma mirror is planned and is not built. No 3D |
| [Kestrel Agent Console](kestrel/) | Concept · October 2026 | An AI agent handles a refund ticket. A person approves the money, the email, and a WhatsApp or Messenger reply in English or Spanish. Fictional customers |
| [Valley Grid Operations](valley-grid/) | Concept · October 2026 | Investigate an equipment alert, from alert to crew sent ([case study](valley-grid/CASE-STUDY.md)). Concept direction. AI-assisted build (Claude, Cursor). The 3D scene runs in the browser and loads when you ask, so the alert panel is ready first |
| [Keel Account Health](keel/) | Concept · October 2026 | A customer-success book for fictional Fieldnote: health from five visible signals, and a week plan for four accounts. Flagged steps, a dry run, and a person marks the plan. Nothing is emailed. |
| [Berth Onboarding](berth/) | Concept · October 2026 | Six fictional accounts. The desk names who acts next. A client-owned step stays with the client until a person records that they finished it. Nothing is emailed |
| [Linden Client Book](linden/) | Concept · October 2026 | A daily client list for a fictional boutique: who needs a follow-up and why, what they like, and a draft that never sends |
| [Harbor CRM Copilot](harbor-copilot/) | Concept · October 2026 | Four fictional cleanup requests before a forecast. Diffs stay in the table, conflicts wait, and a person applies. Demo amounts. Undo at every level. |
| [Decision OS](decision-os/) | Concept · October 2026 | Import a fictional sample export and see where everything stands. Not connected to an account. Not a shipped product |
| [Flare](flare/) | Concept · October 2026 | Ad account copilot for a fictional agency. Five made-up shops. Each spike has its own cause, with the rows behind it and what the file could not check. A budget move stays inside the owner's cap and waits for that owner. English and Spanish. Made-up numbers. No 3D |
| [Tidewell Revenue Pulse](tidewell/) | Concept · October 2026 | Still in the repo at `tidewell/`. Not on the hub. Why a fictional month of revenue changed, down to four accounts and a win-back task. Not a finance claim |
| [Estate jewelry intake](estate-intake/) | Concept · November 2026 | A jeweler reviews a scripted draft for a fictional ring. The page does not look at a photo. Not an appraisal, a grade, or a value. Linked from the hub as a concept outside the featured set |

Each page has its own case study at the bottom, and a States menu to see empty, loading, and error states.

## How these were made

**Role:** Concept direction.

**Tools:** AI-assisted build (Claude, Cursor).

Cesar Navarro set the problem, user, flow, and design decisions, and reviewed every state. The code and the Valley Grid 3D scene were generated with those tools under his direction. He did not model the scene by hand. Three.js runs only on Valley Grid, and only after you load the model. No build step. Each piece is one file. Lab UI is the shared system extracted from the pieces. It is not a Figma library.

## Everything works

Every button, filter, and form on every piece does something with demo data:

- Approvals, applied changes, tasks, imports, and flow edits are saved in the browser (localStorage keys start with `il-`). Each piece has a **Reset demo** or **Start over** control to clear them.
- Undo is offered after every change that matters.
- Export buttons download CSV files. Copy buttons write to the clipboard.
- Search, filters, and sort re-render right away and show a "No matches" message when nothing fits.
- Forms check their fields and show the error next to the field.

## Site address

Link previews (Open Graph and Twitter) use `https://canaca.github.io/interface-lab/`. If the repo or GitHub username changes, update `canaca` and `/interface-lab/` in the meta tags of each page. The preview image is `og-image.png` (1200×630) and the icon is `favicon.svg`.

This repository is a draft candidate. Publishing to GitHub Pages is Cesar's decision.

## Contact form setup

The hub has a step-by-step contact form. It works on GitHub Pages with no server.

1. Make a free form at formspree.io (or any service that accepts JSON posts).
2. In `index.html`, find the config block near the bottom and paste the form URL into `FORM_ENDPOINT`.
3. Optional: paste a booking link (like Calendly) into `BOOKING_URL`. Strong-fit leads see a "Book a call" button.

If `FORM_ENDPOINT` is empty or the post fails, the form opens the visitor's email app with their answers filled in, addressed to cnavarro.business@gmail.com.

## Run it

Open `index.html`, or turn on GitHub Pages (Settings > Pages > Deploy from branch > main) only after Cesar approves a publish.

All data in these demos is fictional.

Contact: cnavarro.business@gmail.com
