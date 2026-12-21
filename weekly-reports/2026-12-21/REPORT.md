# Weekly review · 21 December 2026

This branch continues draft PR #18 (14 December, unmerged). It is a new draft that supersedes #18 if you would rather merge one pull request. It includes the 19 October through 14 December work, plus this week. It does not replace pull request #10. Nothing here is merged. `main` is unchanged. Cesar publishes.

## Harbor, for a hiring manager

Harbor is the piece to open for CRM, sales operations, or an in-product copilot. A sales manager at fictional Northline opens four cleanup requests before a Friday forecast. Each request proposes its own change set. The old value and the new value stay in the table. A conflict waits. Closing a deal is never pre-selected. A quiet week does not invent a cleanup. Nothing is saved until a person applies it. Undo puts the deal back. Amounts are demo figures, not a forecast.

- Stalled before Friday. Quiet 21 days or more, an owner who left, and close dates that already slipped.
- Owner left the team. Jon Tate's three open deals are reassigned. Nothing is closed.
- Close dates slipped. Dates move. Summit Fitness stays a risky close and is not pre-selected.
- Quiet week. The page says there is nothing to clean up.

The short case at the top names the problem, the approach, what a person still decides, and a before and after. That before and after is labeled illustrative. It is not a measured result. Concept direction. AI-assisted build (Claude, Cursor).

I chose Harbor. Relay, Keel, Signed → Live, and Flare were already deepened. Lab UI already has fourteen working components and strong Lighthouse scores. Harbor was the thinnest hub piece: one canned cleanup, no request of its own, and the lowest combined Lighthouse scores on 14 December (82 desktop, 78 mobile). A hiring manager in this lane needs to see that the request changes the proposal, that a person still applies it, and that a quiet week is not a bulk edit.

## Checks on this pass

Playwright on local Chrome, reduced motion on, at 1280×800 and 360×740. A control passed if the page changed, a file downloaded, a same-site link returned a successful status, a mailto link was a real address, or the control was already selected. States menus ran after the other controls. Each control was counted once.

After the fixes and the Harbor desk: **1,049 passed, 425 flagged, 0 failures, 0 page errors, 0 console errors, 0 broken requests.** 15 pages × 2 viewports.

| Page | Desktop passed | Mobile passed | Flagged |
|---|---:|---:|---:|
| Hub | 37 | 37 | 23 on each width |
| Relay | 53 | 53 | 19 on each width |
| Signed → Live | 21 | 21 | 10 on each width |
| Lab UI | 72 | 72 | 40 on each width |
| Kestrel | 42 | 42 | 17 on each width |
| Valley Grid | 11 | 9 | 5 desktop, 6 mobile |
| Keel | 57 | 57 | 6 on each width |
| Berth | 35 | 35 | 24 on each width |
| Linden | 51 | 51 | 16 on each width |
| Decision OS | 43 | 43 | 3 on each width |
| Harbor | 23 | 23 | 8 on each width |
| Flare | 24 | 24 | 15 on each width |
| Tidewell | 11 | 26 | 14 on each width |
| AgentProof | 8 | 8 | 0 |
| Estate intake | 30 | 30 | 12 on each width |
| **Total** | **518** | **531** | **425** |

Last week's report was 1,068 passed and 738 flagged, with the same zero-error bar. That crawler reached more controls inside long flows. The pass counts are not on the same scale. The zero-failure bar is.

The 425 flags are the same kind as last week's 738. A control left the screen because another choice had already moved the page, it was already selected, or it was disabled until an earlier step. None of them is a control that does nothing.

The failures found on the way, and what changed:

- **Tidewell month bars on a phone.** A click on the chart hit the SVG, not the month. The chart now finds the month under the pointer. The June churn bar on a phone opens the four fictional accounts.
- **Keel and Lab UI scroll regions.** The lists can scroll, and a click now says so. Keel's empty book says to load the sample.
- **Harbor's deals table.** A click on the scroll region says the table scrolls sideways.

## Accuracy

Checked on the hub, every piece except the AgentProof files that belong to pull request #10, Lab UI, Estate intake, and the README.

- Role line is **Concept direction**. Tools line is **AI-assisted build (Claude, Cursor)**.
- No Blender claim. No claim that Cesar modeled or built the 3D scene by hand. No hands-on build or scripting claim.
- No prices on the offers. They still say "Scoped after a short discovery call." Harbor's deal amounts are labeled demo. Kestrel's `$249` refund, Tidewell's fictional monthly revenue, and Flare's cost-per-lead figures stay labeled as demo.
- No real client names. Harbor uses Northline, Lakeside Health, Brightline Co, Copperleaf Spa Group, Summit Fitness, and the other made-up companies. Linden still names Cesar's own GIA credentials and his time at Talisman Collection Fine Jewelers. That is his background, and the page says it is not a client engagement.
- Demo data is labeled fictional or sample. The before and after is labeled illustrative.
- The only contact email is **cnavarro.business@gmail.com**.
- The hub footer now reads **Upper Sac area**.
- AgentProof was not edited. Pull request #10 was not edited.

## Lighthouse, axe, and 360px

Local Chrome. Lighthouse 12.8. Desktop used a desktop run at 1280×800. Mobile used a mobile run at 360×740. The local preview server does not gzip. GitHub Pages does.

Accessibility, best practices, and SEO were **100 on every page, both widths**. Performance:

| Page | Desktop | Mobile |
|---|---:|---:|
| Hub | 99 | 94 |
| Relay | 99 | 98 |
| Signed → Live | 100 | 100 |
| Lab UI | 99 | 99 |
| Kestrel | 99 | 93 |
| Valley Grid | 99 | 99 |
| Keel | 99 | 92 |
| Berth | 100 | 100 |
| Linden | 99 | 93 |
| Decision OS | 99 | 90 |
| Harbor | 99 | 93 |
| Flare | 99 | 92 |
| Tidewell | 99 | 93 |
| AgentProof | 100 | 100 |
| Estate intake | 99 | 95 |

Harbor moved from 82 / 78 to 99 / 93. Linden desktop moved from 77 to 99. Kestrel's phone moved from 76 to 93 after the first paint stopped swapping a loading screen for the ticket. Layout shift on those Kestrel runs was 0. Relay's phone was 88 on a noisy run and 98 on two quiet runs. Hub's phone was 86, then 94 on a quiet run.

axe-core (WCAG 2 A and AA, including WCAG 2.2 AA): **0 violations** on all 15 pages, desktop and mobile. No sideways scroll at 360px.

## What changed, and why

Harbor now opens on four fictional requests, not on one canned scan. The stalled request is still there. An owner leaving only reassigns. Slipped dates do not close a deal unless a person selects that risky close. A quiet week says there is nothing to clean up. Each request names a confidence word and what the file did not contain.

Kestrel's live ticket is on screen at first paint. The loading screen is still in the States menu. Linden's KPI row keeps its height. Tidewell's phone chart opens the month under the click.

The hub line and the README row match. The hub footer reads Upper Sac area.

## Left unfixed, and why

- **Hub phone 94, Keel phone 92, Decision OS phone 90, Flare phone 92.** The web font and the first paint. Dropping the brand font would change the design.
- **No sessions with sales managers.** The page says so. The before and after makes no claim about a measured forecast.
- **AgentProof.** Not edited. Pull request #10 was not edited.
- **The live GitHub Pages site.** This is a draft. `main` is unchanged. Tidewell stays off the hub.

## For the résumé and LinkedIn

The short version is in `weekly-reports/2026-12-21/resume-notes.md`. This line is unpublished concept work.

Directed the forecast desk on the Harbor CRM copilot concept. Four fictional requests each propose their own change set, with the evidence in the table, a word for confidence, and what the file did not contain. A conflict waits, a risky close is never pre-selected, and a quiet week does not invent a cleanup. Nothing is saved until a person applies it. Concept direction. AI-assisted build (Claude, Cursor).

## Screenshots

Desktop is 1280px wide. Mobile is 360px wide.

- `weekly-reports/2026-12-21/shots/hub-desktop.png`
- `weekly-reports/2026-12-21/shots/hub-mobile.png`
- `weekly-reports/2026-12-21/shots/harbor-desktop.png`
- `weekly-reports/2026-12-21/shots/harbor-mobile.png`
- `weekly-reports/2026-12-21/shots/harbor-stalled-desktop.png`
- `weekly-reports/2026-12-21/shots/harbor-stalled-mobile.png`
- `weekly-reports/2026-12-21/shots/harbor-quiet-desktop.png`
- `weekly-reports/2026-12-21/shots/harbor-quiet-mobile.png`
