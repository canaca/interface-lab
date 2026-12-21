# Weekly review · 14 December 2026

This branch continues draft PR #17 (7 December, unmerged). It is a new draft that supersedes #17 if you would rather merge one pull request. It includes the 19 October through 7 December work, plus this week. It does not replace pull request #10. Nothing here is merged. `main` is unchanged. Cesar publishes.

## Flare, for a hiring manager

Flare is the piece to open for martech, paid social, or a design-minded account role. An account manager at the fictional agency Mesa Local opens a book of five made-up shops. Each spike has a different cause. The page shows the rows it used, a word for confidence, and what the file did not contain. A budget move is previewed, stays inside a cap the owner set, and does not move until that owner approves. The note to the owner is five lines, in English or Spanish, and the account manager can edit it. Nothing is emailed.

- Solano Plumbing. Mateo Solano. Water heater ads. $22 to $61. The van photo is tired. High confidence.
- Rio Tile. Elena V. Floor install. $18 to $44. A required field was added to the form. The page will not ask to move budget.
- Blue Finch Roofing. Andre P. Storm repair. $31 to $70. The lead ad and the brand ad reached the same people.
- Kiln Electric. Luis M. Panel upgrade. $27 to $58. The file is missing frequency, creative age, and the CRM match. The page will not guess, and it will not ask to move budget.
- Northwind Heating. Sam T. Tune-up. $19 to $21. A quiet week. Nobody is waiting.

The short case at the top names the problem, the approach, what a person still decides, and a before and after. That before and after is labeled illustrative. It is not a measured result. Concept direction. AI-assisted build (Claude, Cursor). Those two lines stay in English when the page is in Spanish.

I chose Flare. The October strategy ranks this copilot fourth, and says it replaces Tidewell. Relay was deepened on 23 November. Keel was deepened on 30 November. Signed → Live was deepened on 7 December. Lab UI is already on the hub. Flare had been one shop and one cause since 2 November. The click-through did not show a clearly weaker piece that was broken. Tidewell stays in the repo and off the hub.

## Checks on this pass

Playwright on local Chrome, reduced motion on, at 1280×800 and 360×740. A control passed if the page changed, a file downloaded, a same-site link returned a successful status, a mailto link was a real address, or the control was already selected. States menus ran after the other controls. Each control was counted once. A control that had left the screen was opened again on a fresh page and clicked first.

The first pass, before the Relay fix, reported **1,041 passed, 676 flagged, 14 failures, 0 page errors, 0 console errors, 0 broken requests.** 15 pages × 2 viewports.

Twelve of those failures were Tidewell's month bars. A direct click on October opened the explanation. The crawler had been activating the first SVG group, not the month that was named. A corrected pass of Tidewell was **23 passed on each width, 0 failures.**

The other failure was real. **Relay "Draft the flow"** did nothing when that sentence was already the draft. It now says so. Nothing new was sent.

After the fixes and the Flare book: **1,068 passed, 738 flagged, 0 failures, 0 page errors, 0 console errors, 0 broken requests.**

| Page | Desktop passed | Mobile passed | Flagged |
|---|---:|---:|---:|
| Hub | 36 | 36 | 5 on each width |
| Valley Grid | 9 | 7 | 5 desktop, 2 mobile |
| Kestrel | 39 | 39 | 17 on each width |
| Keel | 44 | 44 | 17 on each width |
| Berth | 45 | 45 | 32 on each width |
| Linden | 46 | 46 | 41 on each width |
| Decision OS | 38 | 38 | 37 on each width |
| Harbor | 27 | 27 | 21 on each width |
| Tidewell | 23 | 23 | 22 desktop, 11 mobile |
| Relay | 66 | 66 | 61 on each width |
| AgentProof | 8 | 8 | 0 |
| Estate intake | 32 | 32 | 26 on each width |
| Signed → Live | 36 | 36 | 40 on each width |
| Lab UI | 56 | 56 | 6 on each width |
| Flare | 30 | 30 | 46 on each width |
| **Total** | **534** | **534** | **738** |

Last week's report, after the Signed → Live desk, was **1,678 passed, 482 flagged, 0 failures, 0 page errors, 0 console errors, 0 broken requests.** That crawler reached more controls inside long flows. Lab UI was 168 passed on each width there, and 56 here. The pass counts are not on the same scale. The zero-failure bar is. This week's final run is 0 failures, 0 page errors, 0 console errors, and 0 broken requests.

The 738 flags are the same kind as last week's 482. A control left the screen because another choice had already moved the page, it was already selected, or it was disabled until an earlier step. None of them is a control that does nothing. Flare's flag count is higher because opening one shop replaces the controls of the shop that was open.

No page scrolls sideways at 360px.

## Accuracy

Checked on the hub, every piece except the AgentProof files that belong to pull request #10, Lab UI, Estate intake, and the README.

- Role line is **Concept direction**. Tools line is **AI-assisted build (Claude, Cursor)**. On Flare those two lines stay in English when the page is in Spanish. They are in the case at the top and in the study at the bottom.
- No Blender claim. No claim that Cesar modeled or built the 3D scene by hand. No hands-on build or scripting claim.
- No prices on the offers. They still say "Scoped after a short discovery call." Kestrel's `$249` refund, Tidewell's fictional monthly revenue, and Flare's cost-per-lead figures are the demo subject and are labeled as demo.
- No real client names. Flare uses Mesa Local, Solano Plumbing, Rio Tile, Blue Finch Roofing, Kiln Electric, Northwind Heating, Mateo Solano, Elena V., Andre P., Luis M., Sam T., and Camila R. All fictional. Linden still names Cesar's own GIA credentials and his time at Talisman Collection Fine Jewelers. That is his background, and the page says it is not a client engagement.
- Demo data is labeled fictional or sample. The before and after is labeled illustrative. The note says nothing is emailed.
- The only contact email is **cnavarro.business@gmail.com**.
- AgentProof's concept page was not edited, because pull request #10 is the signed-proof work.

## Lighthouse, axe, and 360px

Local Chrome. Lighthouse 13.8. Desktop used a desktop run at 1280×800. Mobile used a mobile run at 360×740. The local preview server does not gzip. GitHub Pages does.

Accessibility, best practices, and SEO were **100 on every page, both widths**. Performance:

| Page | Desktop | Mobile |
|---|---:|---:|
| Hub | 100 | 99 |
| Valley Grid | 100 | 100 |
| Kestrel | 100 | 76 |
| Keel | 99 | 99 |
| Berth | 100 | 100 |
| Linden | 77 | 99 |
| Decision OS | 97 | 100 |
| Harbor | 82 | 78 |
| Tidewell | 86 | 100 |
| Relay | 100 | 98 |
| AgentProof | 100 | 100 |
| Estate intake | 100 | 100 |
| Signed → Live | 100 | 100 |
| Lab UI | 100 | 99 |
| Flare | 100 | 98 |

Flare's first desktop run was 76, with layout shift 0.938. The case study sat in view while the script filled the empty main. The main now holds its height until the script paints, and a quiet run is 100 desktop and 98 mobile. Layout shift on those runs was 0.

The low scores that stayed low on a second quiet run are Linden desktop 77, Harbor 82 and 78, Tidewell desktop 86, Kestrel's phone 76, and Decision OS desktop 97. The shift is a block settling after the first paint, the same kind of font and paint timing as the 7 December note on Kestrel. I did not change those layouts. Dropping the brand font would change the design.

axe-core 4.14 (WCAG 2 A and AA, including WCAG 2.2 AA): **0 violations** on all 15 pages, desktop and mobile. Flare's book, Kiln Electric, the changes screen, the Spanish note, and the owner view were checked the same way: 0 violations. No sideways scroll at 360px.

## What changed, and why

Flare now opens on the book, not on one canned alert. Five fictional shops. The cause changes with the shop. Solano's van photo is tired. Rio's form gained a required field, so the page will not ask to move budget. Blue Finch's lead ad and brand ad reached the same people. Kiln's file is too thin to rank a cause, so the page will not guess and will not ask to move money. Northwind is a quiet week, so a normal week is not an emergency.

Each change is previewed. A person confirms it. Undo puts it back. The budget cannot pass the cap that owner set, and it does not move until that owner approves it on the owner view. The note is five lines. English or Spanish. Copy and export work. Mark ready stays on the page. Nothing is emailed.

Relay's Draft button now says when that sentence is already the draft.

The hub line and the README row match.

## Left unfixed, and why

- **Kestrel's phone at 76, Linden desktop at 77, Harbor at 82 and 78, Tidewell desktop at 86, Decision OS desktop at 97.** A second quiet run did not move them. The brand font and a block that settles after the first paint. I did not change those layouts.
- **Relay's phone at 98, Keel and Lab UI and the hub and Flare's phone at 98 or 99.** The web font. Layout shift on Flare's runs was 0.
- **No sessions with account managers, shop owners, or Spanish-first speakers.** The page says so. The before and after makes no claim about a measured cost per lead.
- **AgentProof.** Not edited. Pull request #10 was not edited.
- **The live GitHub Pages site.** This is a draft. `main` is unchanged. Tidewell stays off the hub.

## For the résumé and LinkedIn

The short version is in `weekly-reports/2026-12-14/resume-notes.md`.

Directed the account book on the Flare ad-account copilot concept. Five fictional shops each get their own explanation when cost per lead jumps, with the rows behind it, a word for confidence, and what the file did not contain. A budget move stays inside a cap the owner set, and it does not move until that owner approves. The note to the owner is five lines, in English or Spanish, and the account manager can edit it. Concept direction. AI-assisted build (Claude, Cursor).

## Screenshots

Desktop is 1280px wide. Mobile is 360px wide.

- `weekly-reports/2026-12-14/shots/hub-flare-desktop.png`
- `weekly-reports/2026-12-14/shots/hub-flare-mobile.png`
- `weekly-reports/2026-12-14/shots/flare-book-desktop.png`
- `weekly-reports/2026-12-14/shots/flare-book-mobile.png`
- `weekly-reports/2026-12-14/shots/flare-kiln-desktop.png`
- `weekly-reports/2026-12-14/shots/flare-kiln-mobile.png`
- `weekly-reports/2026-12-14/shots/flare-changes-desktop.png`
- `weekly-reports/2026-12-14/shots/flare-changes-mobile.png`
- `weekly-reports/2026-12-14/shots/flare-note-es-desktop.png`
- `weekly-reports/2026-12-14/shots/flare-note-es-mobile.png`
