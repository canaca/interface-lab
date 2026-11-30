# Weekly review · 30 November 2026

This branch continues draft PR #14 (23 November, unmerged). It is a new draft that supersedes #14 if you would rather merge one pull request. It includes the 19 October through 23 November work, plus this week. It does not replace pull request #10. Nothing here is merged. `main` is unchanged. Cesar publishes.

## Keel, for a hiring manager

Keel is the piece to open for customer success or account management, next to Relay. A person can pick one of four fictional Fieldnote accounts, or write a sentence. Each draft is a week: a call, a question, and what happens if they answer, stay quiet, or name someone who can decide.

- Copperleaf Spa. Renewal in 9 days. The champion left. Call today. Hold the renewal note until someone is named. Marcus Hale and Copperleaf Spa are fictional.
- Summit Heating. Onboarding stalled. The champion left. Do not clear the quiet days with a check-in. Priya Shah is fictional.
- Atlas Movers. The admin invite was never accepted. Resend it as a task on the page. Do not mark the account healthy.
- Brightline Plumbing. Usage dropped after a second location opened. Ask who runs it. Do not offer a discount. Elena Voss is fictional.

Steps the signals did not ask for stay flagged until a person marks them checked. A dry run shows the timeline for answered, no reply, or named someone. Marking the plan stays blocked until those steps are checked and the dry run finishes. Version history shows what changed. Rollback puts the previous plan back. A check-in does not clear last touch while the champion is missing, unless the person says they spoke with someone who can decide. Snooze stays off when renewal is inside 14 days, unless the person says they will still work the account. Nothing is emailed.

The short case study at the top names the problem (renewal week is a spreadsheet), the approach, what a person still decides, and a before and after. That before and after is labeled illustrative. It is not a measured result. Concept direction. AI-assisted build (Claude, Cursor).

I chose Keel. It is the customer-success book, which is the work a hiring manager in customer success or account management would open, and it was the piece furthest from a strong product-design case. Relay, Signed to Live, Kestrel, Flare, Harbor, and Decision OS already walk a flow a person can refuse. Keel opened on a scored table. The only next step was a note. A check-in could wipe the quiet days while the champion was still gone, and a snooze worked on a renewal nine days out. There was no week, no branch, and no moment where a person marked a plan. Linden already drafts a message the page will not send. Berth already stops you when a later step is marked done first. Keel did not.

## Checks on this pass

Playwright on local Chrome, reduced motion on, at 1280×800 and 360×740. A control passed if the page changed, a file downloaded, a same-site link returned a successful status, a mailto link was a real address, or the control was already selected. States menus ran after the other controls. Each control was counted once. A control that had left the screen was opened again on a fresh page and clicked first.

**2,182 passed, 860 flagged, 0 page errors, 0 console errors, 0 broken requests.** 15 pages × 2 viewports. The flags were checked against the pages. After the Versions fix below, none of them is a control that does nothing.

| Page | Desktop passed | Mobile passed | Flagged |
|---|---:|---:|---:|
| Hub | 47 | 47 | 5 on each width |
| Valley Grid | 7 | 6 | 1 on each width |
| Kestrel | 144 | 148 | 75 desktop, 71 mobile |
| Keel | 88 | 88 | 43 on each width |
| Berth | 66 | 66 | 41 on each width |
| Linden | 99 | 99 | 58 on each width |
| Decision OS | 69 | 69 | 48 on each width |
| Harbor | 65 | 65 | 32 on each width |
| Tidewell | 27 | 39 | 16 desktop, 5 mobile |
| Relay | 60 | 59 | 29 desktop, 30 mobile |
| AgentProof | 9 | 9 | 0 |
| Estate intake | 82 | 82 | 27 on each width |
| Signed → Live | 39 | 39 | 26 on each width |
| Lab UI | 256 | 256 | 9 on each width |
| Flare | 26 | 26 | 27 on each width |
| **Total** | **1,084** | **1,098** | **860** |

The 860 flags are the same kind as last week's 126. 461 left the screen because another choice had already moved the page, and 246 of those passed when clicked alone on a fresh page. 46 were already selected. 77 only exist after an earlier step, so they are not on the first screen. 22 worked when tried on their own. Last week's 126 were mostly those two kinds. This pass lists them as flags, not as failures.

Before this pass, Keel threw on both widths: `Cannot set properties of null (setting 'hidden')`. The crawler confirmed a note after the note field was no longer in the page. Confirm now says the note field is not on screen and logs nothing. A direct run of that sequence produced no page error. Opening a next step also scrolls the note into view.

The crawler still named 18 clicks. They were checked by hand:

- **Keel Versions on the loading screen.** That click did nothing, because the version list is not on the loading screen. It now says to switch back to the live book. The empty book says to load the sample. A direct click shows that sentence. Both widths.
- **Kestrel fields whose text was already Summit.** Search and the draft had already been filled with that probe word. Filling it again does not change the page. The first fill does.
- **Relay Undo in a demo state.** That button is the toast undo, shown after a change. On the live flow, Reset layout and the template undo still put the previous state back.
- **Relay Instant text, clicked alone.** That step is already open. A real mouse click says "Editing Instant text." The crawler's synthetic click looks like a keyboard press, which moves focus and does not repeat the toast.
- **Flare Diagnosis and All checks.** Those are the tab and the filter that are already selected (`aria-selected` and `aria-checked`). Choosing them again does not change the page.

## Accuracy

Checked on the hub, every piece except the AgentProof files that belong to pull request #10, Lab UI, Estate intake, and the README.

- Role line is **Concept direction**. Tools line is **AI-assisted build (Claude, Cursor)**. On Keel those two lines are in the case study at the top and in the study at the bottom.
- No Blender claim. No claim that Cesar modeled or built the 3D scene by hand. No `/blender` files, and no page links to a `.py` build script.
- No prices on the offers. They still say "Scoped after a short discovery call." Kestrel's `$249` refund, Tidewell's fictional monthly revenue, and Flare's cost-per-lead figures are the demo subject and are labeled as demo.
- No real client names. Keel uses Fieldnote, Copperleaf Spa, Summit Heating, Atlas Movers, Brightline Plumbing, Priya Shah, Marcus Hale, and Elena Voss. All fictional. Linden still names Cesar's own GIA credentials and his time at Talisman Collection Fine Jewelers. That is his background, and the page says it is not a client engagement.
- Demo data is labeled fictional or sample. The week plan says nothing is emailed. The before and after is labeled illustrative.
- The only contact email is **cnavarro.business@gmail.com**.
- Em dashes were removed from the page copy this branch owns. Empty counts use "..." or "none" or "n/a". AgentProof's concept page still has five em dashes in the file list. That page was not edited, because pull request #10 is the signed-proof work.

## Lighthouse, axe, and 360px

Local Chrome. Lighthouse 13.6. One sequential run, then a quiet rerun of any performance score under 100 that was not already explained by the brand font. Desktop used the desktop config. Mobile used the default mobile run (slowdown 4, screen 412). The local preview server does not gzip. GitHub Pages does.

Accessibility, best practices, and SEO were **100 on every page, both widths**, including the quiet reruns. Performance, using the quiet rerun where one was needed:

| Page | Desktop | Mobile |
|---|---:|---:|
| Hub | 100 | 99 |
| Valley Grid | 100 | 100 |
| Kestrel | 100 | 96 |
| Keel | 100 | 99 |
| Berth | 100 | 100 |
| Linden | 100 | 99 |
| Decision OS | 100 | 100 |
| Harbor | 100 | 100 |
| Tidewell | 100 | 100 |
| Relay | 100 | 98 |
| AgentProof | 100 | 100 |
| Estate intake | 100 | 100 |
| Signed → Live | 100 | 100 |
| Lab UI | 100 | 99 |
| Flare | 100 | 99 |

A first desktop pass of Harbor was 82, Tidewell desktop 86, Tidewell mobile 79, Kestrel desktop 96, and Flare mobile 84. Quiet runs came back to the table. Layout shift on those quiet runs was about 0.

Decision OS mobile was 72 on the first run, and again on a quiet run, with layout shift 0.667. The import card jumped after the standing sentence and the empty import slot settled. The standing line and the import slot now keep their height. A run after that scored 100, and the shift was 0.

Kestrel's phone score stays 96. Layout shift is about 0. The largest paint is still about 2.7 seconds, which is the brand font on a longer page. Dropping the font would change the design. I did not. Desktop Kestrel is 100 on the quiet run.

axe-core 4.14 (WCAG 2 A and AA, including WCAG 2.2 AA): **0 violations** on all 15 pages, desktop and mobile. Keel's draft, the blocked check, the dry run, the marked version, the check-in sheet, the snooze sheet, and the loading screen were checked the same way: 0 violations.

360px: no page scrolls sideways, including Keel after a draft, on the dry run, and on the check-in sheet, and Tidewell with the month buttons. Controls measured on the first screen are at least 44px on both sides, aside from visually hidden labels. Tidewell's chart bars are under 44px wide on a phone, so the month buttons under the chart are the targets. They are at least 44px. On a wider screen the bars stay clickable.

## What changed, and why

Keel now starts from a week, not only from a score. Four fictional accounts sit above the book. Draft the week turns the signals into steps. Flagged steps stay marked until a person checks them. The dry run writes a timeline and does not change the book. Mark this week's plan writes the sample log, and a task if nobody answered, and can record a known champion. Versions show the diff. Rollback restores the previous sample book. Undo still walks back one step. The plan is saved in this browser under `il-keel`. Reset clears it.

The case study names what was rejected: a score that hides the five signals, and a check-in that makes a missing champion look resolved. It also says this was not tested with a success team.

The hub line for Keel now says the four accounts become a week plan and that nothing is emailed. The README row matches.

Confirm no longer throws if the note field is gone. Snooze on a near renewal and a check-in with a missing champion explain themselves on the sheet.

Buttons, selects, and text fields across the pieces are at least 44px. Visible labels that were shorter are at least 44px tall. Checkboxes and radios use a 44px box. Tidewell on a phone adds a month button for each column so the chart can be read without sideways page scroll.

## Left unfixed, and why

- **Kestrel's phone performance at 96, Relay's phone at 98, and the hub, Keel, Linden, and Lab UI at 99.** The web font. Layout shift is about 0. Dropping the brand font would change the design.
- **No sessions with real users, including no success managers.** The pages say so. The new plan makes no claim about a real book or a measured save rate.
- **AgentProof.** Not edited. Pull request #10 was not edited. Five em dashes remain on that concept page.
- **The live GitHub Pages site.** This is a draft. `main` is unchanged.

## For the résumé and LinkedIn

The short version is in `weekly-reports/2026-11-30/resume-notes.md`.

## Screenshots

Desktop is 1280px wide. Mobile is 360px wide.

- `weekly-reports/2026-11-30/shots/hub-keel-desktop.png`
- `weekly-reports/2026-11-30/shots/hub-keel-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-case-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-case-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-examples-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-examples-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-flags-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-flags-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-blocked-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-blocked-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-dry-noreply-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-dry-noreply-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-dry-replied-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-dry-replied-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-dry-named-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-dry-named-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-version-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-version-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-checkin-guard-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-checkin-guard-mobile.png`
- `weekly-reports/2026-11-30/shots/keel-snooze-guard-desktop.png`
- `weekly-reports/2026-11-30/shots/keel-snooze-guard-mobile.png`
- `weekly-reports/2026-11-30/shots/tidewell-months-desktop.png`
- `weekly-reports/2026-11-30/shots/tidewell-months-mobile.png`
