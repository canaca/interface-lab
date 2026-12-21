# Weekly review · 7 December 2026

This branch continues draft PR #16 (30 November, unmerged). It is a new draft that supersedes #16 if you would rather merge one pull request. It includes the 19 October through 30 November work, plus this week. It does not replace pull request #10. Nothing here is merged. `main` is unchanged. Cesar publishes.

## Signed → Live, for a hiring manager

Signed → Live is the piece to open for onboarding, implementation, or customer success. A shop owner finishes five steps on a phone, in English or Spanish. The agency desk shows who is stuck, for how many days, and who acts next.

The owner still marks access, the calendar, the photos, and the first ad. The agency cannot mark those done. A reminder stays on the page, written for that step, in the owner's language. Nothing is texted or emailed.

- Rio Tile. Elena V. Just signed. The owner acts next. Spanish.
- Blue Finch Roofing. Andre P. Stuck on access for 6 days. The login is with his brother. Open his phone and the reason is on the step.
- Kiln Electric. Luis M. Texting registration is with the carrier. The reminder says the wait usually takes days, in Spanish.
- Cactus & Clay. Noor S. Two job photos in. Five are needed.
- Northwind Heating. Sam T. Through the first ad in this sample. Nobody is waiting.

The short case study at the top names the problem, the approach, what a person still decides, and a before and after. That before and after is labeled illustrative. It is not a measured result. Concept direction. AI-assisted build (Claude, Cursor).

I chose Signed → Live. The October strategy ranks it second, and it is the piece for onboarding and customer success: mobile, English and Spanish, and a desk that shows who is blocked. Relay was deepened on 23 November. Keel was deepened on 30 November. Signed already had the five steps, but the desk did not say who acts next, it could not open that person's phone, and the reminder was the same sentence for every shop. A hiring manager in this lane needs to see the blocker, who has to move, and that the agency does not tick the owner's step off for them.

## Checks on this pass

Playwright on local Chrome, reduced motion on, at 1280×800 and 360×740. A control passed if the page changed, a file downloaded, a same-site link returned a successful status, a mailto link was a real address, or the control was already selected. States menus ran after the other controls. Each control was counted once. A control that had left the screen was opened again on a fresh page and clicked first.

Before the fixes, on the 30 November branch: **1,597 passed, 430 flagged, 13 failures, 0 page errors, 0 console errors, 0 broken requests.** 15 pages × 2 viewports.

After the fixes and the Signed → Live desk: **1,678 passed, 482 flagged, 0 failures, 0 page errors, 0 console errors, 0 broken requests.**

| Page | Desktop passed | Mobile passed | Flagged |
|---|---:|---:|---:|
| Hub | 38 | 38 | 3 on each width |
| Valley Grid | 16 | 8 | 7 desktop, 1 mobile |
| Kestrel | 68 | 68 | 24 on each width |
| Keel | 61 | 61 | 10 on each width |
| Berth | 58 | 58 | 26 on each width |
| Linden | 61 | 61 | 8 on each width |
| Decision OS | 33 | 33 | 28 on each width |
| Harbor | 33 | 33 | 12 on each width |
| Tidewell | 21 | 24 | 12 desktop, 11 mobile |
| Relay | 111 | 111 | 19 on each width |
| AgentProof | 9 | 9 | 0 |
| Estate intake | 46 | 46 | 9 on each width |
| Signed → Live | 91 | 91 | 59 on each width |
| Lab UI | 168 | 168 | 14 on each width |
| Flare | 28 | 27 | 13 desktop, 14 mobile |
| **Total** | **842** | **836** | **482** |

Last week's report was 2,182 passed and 860 flagged, with 0 page errors, 0 console errors, and 0 broken requests. That crawler reached more controls inside long flows and listed more flags. This week's before and after use one crawler, so the rise from 1,597 to 1,678 is this week's work. Signed went from 58 passed on each width to 91. The zero-error bar from last week still holds.

The 482 flags are the same kind as last week's 860. 426 left the screen because another choice had already moved the page. 129 of those passed when clicked alone on a fresh page. 295 only exist after an earlier step, so they are not on the first screen. 22 were already selected. 34 were disabled until an earlier step. None of them is a control that does nothing.

The 13 failures on the first pass, and what changed:

- **Keel Show changes.** The diff was already on the page, so the click did nothing. It now says those changes are already listed.
- **Relay Dry run.** The dry run was already open. It now says so. Nothing was sent.
- **Tidewell churn on a phone.** The chart column was not a reliable target at 360px. A button, "See the accounts behind churn," opens the four fictional June accounts.
- **Valley Grid Film mode and Play, desktop.** After the 3D model loaded, the render loop kept the page too busy to take a click, and Film mode hid its own button. With reduced motion, the scene holds still until Play or Film mode. A click starts the film and says so. The phone layout does not load the model.
- **Skip links on Lab UI, Flare, and Estate intake.** They sat above the page as a large box, so a click never landed. They are now a one-pixel target until focused. Tab, then Enter, moves to the content. Linden and Berth already changed the address. Their targets can now take focus.
- **Signed photo placeholders.** Opening another client's phone used the letters "a" and "b" as image addresses, which 404'd. Sample photos are drawings on the page. That was 12 broken requests on each width. It is 0 now.

## Accuracy

Checked on the hub, every piece except the AgentProof files that belong to pull request #10, Lab UI, Estate intake, and the README.

- Role line is **Concept direction**. Tools line is **AI-assisted build (Claude, Cursor)**. On Signed → Live those two lines stay in English when the page is in Spanish. They are in the case study at the top and in the study at the bottom.
- No Blender claim. No claim that Cesar modeled or built the 3D scene by hand. No hands-on build or scripting claim. No claim that he writes case studies for clients.
- No prices on the offers. They still say "Scoped after a short discovery call." Kestrel's `$249` refund, Tidewell's fictional monthly revenue, and Flare's cost-per-lead figures are the demo subject and are labeled as demo.
- No real client names. Signed → Live uses Mesa Local, Rio Tile, Blue Finch Roofing, Kiln Electric, Cactus & Clay, Northwind Heating, Elena V., Andre P., Luis M., Noor S., and Sam T. All fictional. Linden still names Cesar's own GIA credentials and his time at Talisman Collection Fine Jewelers. That is his background, and the page says it is not a client engagement.
- Demo data is labeled fictional or sample. The reminder says nothing is texted. The before and after is labeled illustrative.
- The only contact email is **cnavarro.business@gmail.com**.
- AgentProof's concept page still has five em dashes in the file list. That page was not edited, because pull request #10 is the signed-proof work.

## Lighthouse, axe, and 360px

Local Chrome. Lighthouse 13.7. Desktop used a desktop run at 1280×800. Mobile used a mobile run at 360×740. The local preview server does not gzip. GitHub Pages does.

Accessibility, best practices, and SEO were **100 on every page, both widths**. Performance:

| Page | Desktop | Mobile |
|---|---:|---:|
| Hub | 100 | 99 |
| Valley Grid | 100 | 100 |
| Kestrel | 100 | 83 |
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

A first mobile pass of the hub was 93, Linden desktop 77, and Linden mobile 89, with layout shift from the brand font arriving late and reflowing the page. The hub and Linden now ask the browser not to swap the font in after the first paint. Quiet runs came back to the table, and the shift was 0. The brand font still loads when it is in time. Signed → Live is 100 and 100. Layout shift on those runs was 0.

Kestrel's phone score stays 83 on a second run. Layout shift is 0.314. The header row settles when the brand font loads, and the cards below it move up. I did not change Kestrel's layout. Last week's quiet run of that page was 96, with shift about 0. Dropping the brand font would change the design. I did not.

Relay's phone stays 98, and Keel, Lab UI, and Flare stay 99. That is the same font timing as the last report. Layout shift on those runs was about 0.

axe-core 4.14 (WCAG 2 A and AA, including WCAG 2.2 AA): **0 violations** on all 15 pages, desktop and mobile. Signed → Live's steps, the desk, another client's phone, and the Spanish reminder were checked the same way: 0 violations. The selected shop on the desk had light text on a cream button. That line is now dark. No sideways scroll at 360px.

## What changed, and why

Signed → Live now starts from the case, not only from the phone. The desk names who acts next: the owner, the carrier, or nobody. Who acts next explains why. Open their phone shows that client's steps. Mark this step done for them does not change the step. It says the owner still has to do it, or that marking a carrier wait done would hide the wait. Leave a reminder writes the next step in the client's language and shows it before it stays on the page. Show the steps lists where to share Facebook access, and says this page does not open Facebook. The whole page still switches between English and Spanish. The role and tools lines stay in English.

The hub line and the README row match.

Show changes on Keel, the dry-run guard on Relay, and the June accounts on a phone now answer when they are already open. Skip links on Lab UI, Flare, and Estate intake are hidden until focused. Linden and Berth's skip targets can take focus. With reduced motion, Valley Grid's 3D scene holds still until Play or Film mode, so those buttons can be clicked after the model loads.

## Left unfixed, and why

- **Kestrel's phone performance at 83.** The brand font changes the header row. Layout shift is 0.314. I did not change that layout.
- **Relay's phone at 98, and Keel, Lab UI, and Flare at 99.** The web font. Layout shift is about 0.
- **No sessions with real owners, including no Spanish-first speakers.** The page says so. The before and after makes no claim about a measured activation rate.
- **AgentProof.** Not edited. Pull request #10 was not edited. Five em dashes remain on that concept page.
- **The live GitHub Pages site.** This is a draft. `main` is unchanged.

## For the résumé and LinkedIn

The short version is in `weekly-reports/2026-12-07/resume-notes.md`.

## Screenshots

Desktop is 1280px wide. Mobile is 360px wide.

- `weekly-reports/2026-12-07/shots/hub-signed-desktop.png`
- `weekly-reports/2026-12-07/shots/hub-signed-mobile.png`
- `weekly-reports/2026-12-07/shots/signed-case-desktop.png`
- `weekly-reports/2026-12-07/shots/signed-case-mobile.png`
- `weekly-reports/2026-12-07/shots/signed-steps-desktop.png`
- `weekly-reports/2026-12-07/shots/signed-steps-mobile.png`
- `weekly-reports/2026-12-07/shots/signed-desk-desktop.png`
- `weekly-reports/2026-12-07/shots/signed-desk-mobile.png`
- `weekly-reports/2026-12-07/shots/signed-phone-desktop.png`
- `weekly-reports/2026-12-07/shots/signed-phone-mobile.png`
- `weekly-reports/2026-12-07/shots/signed-reminder-desktop.png`
- `weekly-reports/2026-12-07/shots/signed-reminder-mobile.png`
