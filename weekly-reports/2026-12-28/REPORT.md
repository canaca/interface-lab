# Weekly review · 28 December 2026

This is a new draft off current `main` (PR #20, commit 755ad19a). It does not replace pull request #10. Nothing here is merged. `main` is unchanged. Cesar publishes.

## Berth, for a hiring manager

Berth is the piece to open for SaaS onboarding or customer success, next to Signed → Live. Signed → Live is the shop owner's phone. Berth is the success manager's book for fictional Fieldnote.

Six fictional accounts. The desk names who acts next: the client, or the success manager. A blocked step keeps its reason. A client-owned step stays with the client. The manager can record that the client finished it. The page does not mark that step done as if the manager did the work. A nudge stays a task. Nothing is emailed.

- Summit Heating. Priya Shah. The admin never accepted the invite. The client acts next. 43 days in this sample.
- Copperleaf Spa. Elena Voss. Nobody named the day-to-day owner. The client acts next.
- Atlas Movers. Priya Shah. Kickoff is not on the calendar. Priya acts next.
- Brightline Plumbing and Keystone Rehab are on track.
- Granite Legal has finished all five steps. Nobody is waiting.

The short case at the top names the problem, the approach, what a person still decides, and a before and after. That before and after is labeled illustrative. It is not a measured result. Concept direction. AI-assisted build (Claude, Cursor).

I chose Berth. The October ranked pieces are already on the hub: Relay, Signed → Live, Lab UI, and Flare. Later weeks deepened Keel, Harbor, and those ranked pieces. Berth was the thinner onboarding book. A hiring manager in this lane needs to see who has to move, and that a client step is not ticked off as if the team did it. Lighthouse was already 100 on Berth before this change, so the choice is the job lane and the missing desk, not a broken score.

## Checks on this pass

Playwright on local Chrome, reduced motion on, at 1280×800 and 360×740. Each visible control was opened on a fresh page and used. A control passed if the page changed, a file downloaded, a same-site link returned a successful status, a mailto link was a real address, or the control was already selected. Undo that starts disabled was flagged, not failed. States menus ran after the other controls.

### Before the fixes

**1,092 tested, 1,082 passed, 8 flagged, 2 failures, 0 page errors, 0 console errors.** 15 pages × 2 viewports.

| Page | Desktop passed | Mobile passed | Failures |
|---|---:|---:|---:|
| Hub | 25 | 25 | 0 |
| Relay | 39 | 39 | 0 |
| Signed → Live | 26 | 26 | 0 |
| Lab UI | 144 | 144 | 0 |
| Kestrel | 34 | 34 | 0 |
| Valley Grid | 10 | 8 | 0 |
| Keel | 44 | 44 | 1 on each width |
| Berth | 44 | 44 | 0 |
| Linden | 44 | 44 | 0 |
| Decision OS | 17 | 17 | 0 |
| Harbor | 21 | 21 | 0 |
| Flare | 29 | 29 | 0 |
| Tidewell | 20 | 32 | 0 |
| AgentProof | 9 | 9 | 0 |
| Estate intake | 30 | 30 | 0 |
| **Total** | **536** | **546** | **2** |

The two failures were the same control. **Keel Versions** did nothing on the live book until a week had been drafted. It now says there is no version yet, and that a person marks the plan after the draft. Nothing is emailed.

The 8 flags are Undo buttons that start disabled until a change is logged. Lab UI, Keel, Berth, and Linden. They are not dead controls.

A second workflow pass covered the hub inquiry, Relay's draft and versions, Signed → Live language, Keel's week plan, Berth's filter, mark done, undo, export, and reset, Linden search, Decision OS import and export, Harbor, Flare, Tidewell's June bar, Kestrel, Valley Grid empty state, and Estate intake.

### After the fixes and the Berth desk

**1,102 tested, 1,094 passed, 8 flagged, 0 failures, 0 page errors, 0 console errors.** Berth went from 45 controls on each width to 50, because the desk rows are controls.

| Page | Desktop passed | Mobile passed | Failures |
|---|---:|---:|---:|
| Hub | 25 | 25 | 0 |
| Relay | 39 | 39 | 0 |
| Signed → Live | 26 | 26 | 0 |
| Lab UI | 144 | 144 | 0 |
| Kestrel | 34 | 34 | 0 |
| Valley Grid | 10 | 8 | 0 |
| Keel | 45 | 45 | 0 |
| Berth | 49 | 49 | 0 |
| Linden | 44 | 44 | 0 |
| Decision OS | 17 | 17 | 0 |
| Harbor | 21 | 21 | 0 |
| Flare | 29 | 29 | 0 |
| Tidewell | 20 | 32 | 0 |
| AgentProof | 9 | 9 | 0 |
| Estate intake | 30 | 30 | 0 |
| **Total** | **542** | **552** | **0** |

The workflow pass after the change: **39 passed, 0 failures.** That includes the Berth desk and Tidewell's June bar.

## Accuracy

Checked on the hub, every piece except the AgentProof files that belong to pull request #10, Lab UI, Estate intake, and the README.

- Role line is **Concept direction**. Tools line is **AI-assisted build (Claude, Cursor)**.
- The hub headline said "I design and build interfaces." That read as a hands-on build claim. It now reads **Concept interfaces you can try for yourself.**
- No Blender claim. No claim that Cesar modeled or built the 3D scene by hand. No hands-on scripting claim.
- No prices on the offers. They still say "Scoped after a short discovery call." Harbor's deal amounts, Kestrel's `$249` refund, Tidewell's fictional monthly revenue, and Flare's cost-per-lead figures stay labeled as demo.
- No real client names. Berth uses Fieldnote, Summit Heating, Brightline Plumbing, Atlas Movers, Keystone Rehab, Granite Legal, Copperleaf Spa, Priya Shah, and Elena Voss. All fictional. Linden still names Cesar's own GIA credentials and his time at Talisman Collection Fine Jewelers. That is his background, and the page says it is not a client engagement.
- Demo data is labeled fictional or sample. The Berth before and after is labeled illustrative. The desk says the days are in this sample.
- The only contact email is **cnavarro.business@gmail.com**.
- AgentProof was not edited. Pull request #10 was not edited.

## Lighthouse, axe, and 360px

Local Chrome. Lighthouse 13.9. Desktop used a desktop run at 1280×800. Mobile used a mobile run at 360×740. The local preview server does not gzip. GitHub Pages does.

Accessibility, best practices, and SEO were **100 on every page, both widths**, before and after.

Performance before, after the Keel and hub fixes and before the Berth desk:

| Page | Desktop | Mobile |
|---|---:|---:|
| Hub | 100 | 99 |
| Relay | 100 | 98 |
| Signed → Live | 100 | 100 |
| Lab UI | 100 | 99 |
| Kestrel | 100 | 99 |
| Valley Grid | 100 | 100 |
| Keel | 99 | 99 |
| Berth | 100 | 100 |
| Linden | 100 | 99 |
| Decision OS | 100 | 100 |
| Harbor | 100 | 99 |
| Flare | 100 | 98 |
| Tidewell | 100 | 100 |
| AgentProof | 100 | 100 |
| Estate intake | 100 | 100 |

Performance after the Berth desk. A first Tidewell desktop run was 86 and a first Decision OS desktop run was 97, both with layout shift. Quiet reruns came back to 100, and the shift was 0. Those two pages were not edited. The table uses the quiet rerun.

| Page | Desktop | Mobile |
|---|---:|---:|
| Hub | 100 | 99 |
| Relay | 100 | 98 |
| Signed → Live | 100 | 100 |
| Lab UI | 100 | 99 |
| Kestrel | 100 | 99 |
| Valley Grid | 100 | 100 |
| Keel | 99 | 99 |
| Berth | 100 | 97 |
| Linden | 100 | 99 |
| Decision OS | 100 | 100 |
| Harbor | 100 | 99 |
| Flare | 100 | 98 |
| Tidewell | 100 | 100 |
| AgentProof | 100 | 100 |
| Estate intake | 100 | 100 |

Berth's phone moved from 100 to 97. Layout shift on that run was 0. The largest paint is the new case. A quiet rerun stayed 97.

axe-core (WCAG 2 A and AA, including WCAG 2.2 AA): **0 violations** on all 15 pages, desktop and mobile, before and after. No serious or critical issues.

360px: no page scrolls sideways. Before this pass, Valley Grid's States menu and Film mode ran past the right edge and were clipped. They now wrap and stay on screen. Relay's flow canvas, Keel's account table, and Harbor's deals table still extend past 360px inside their own sideways scroll. The page itself does not. A click on those regions says they scroll.

## What changed, and why

Keel Versions now answers before a draft.

The hub headline no longer says Cesar builds the interfaces.

Valley Grid on a phone keeps States, All work, and Film mode on screen.

Berth now opens with the case, then a desk that names who acts next. Opening a row opens that account. A client-owned step says Record client finished, and the confirm sheet says the client still has to do the step. The list shows the sample days and who acts next.

The hub line and the README row match.

## Left unfixed, and why

- **Berth phone 97, Relay phone 98, Flare phone 98, and several phones at 99.** The web font and the first paint. Dropping the brand font would change the design.
- **Relay, Keel, and Harbor sideways regions at 360px.** The page does not scroll sideways. The inner table or canvas does, and the page says so.
- **No sessions with success managers.** The page says so. The before and after makes no claim about a measured time-to-value.
- **AgentProof.** Not edited. Pull request #10 was not edited.
- **The live GitHub Pages site.** This is a draft. `main` is unchanged. Tidewell stays off the hub.

## For the résumé and LinkedIn

The short version is in `weekly-reports/2026-12-28/resume-notes.md`. This line is unpublished concept work.

Directed the who-acts-next desk on the Berth onboarding concept. Six fictional Fieldnote accounts. The desk names whether the client or the success manager acts next. A client-owned step stays with the client until a person records that they finished it. A nudge stays a task. Nothing is emailed. Concept direction. AI-assisted build (Claude, Cursor).

## Screenshots

Desktop is 1280px wide. Mobile is 360px wide.

- `weekly-reports/2026-12-28/shots/hub-desktop.png`
- `weekly-reports/2026-12-28/shots/hub-mobile.png`
- `weekly-reports/2026-12-28/shots/berth-desktop.png`
- `weekly-reports/2026-12-28/shots/berth-mobile.png`
- `weekly-reports/2026-12-28/shots/berth-desk-desktop.png`
- `weekly-reports/2026-12-28/shots/berth-desk-mobile.png`
- `weekly-reports/2026-12-28/shots/berth-client-desktop.png`
- `weekly-reports/2026-12-28/shots/berth-client-mobile.png`
- `weekly-reports/2026-12-28/shots/keel-versions-desktop.png`
- `weekly-reports/2026-12-28/shots/keel-versions-mobile.png`
- `weekly-reports/2026-12-28/shots/valley-desktop.png`
- `weekly-reports/2026-12-28/shots/valley-mobile.png`
