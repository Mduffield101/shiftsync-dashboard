# Dashboard content — snapshot 2026-07-16

All copy on the page must be plain English for a non-developer owner. Ticket codes (A-6, #22) may appear as small reference chips, never as the explanation itself.

## Header
- Title: "ShiftSync — Project Command Centre". Subtitle: "Your fatigue-and-recovery app for shift workers".
- Freshness stamp: "Data as of 16 July 2026 — refreshed by Claude each working session". If snapshot >7 days old when viewed (JS date check), show an amber "this snapshot is getting stale" banner.

## Journey / timeline (3 stages, current = stage 1)
1. **On your phone (now)** — "The app runs with your real rota, your real fatigue curve, on your own iPhone. Free, private, just you." Gate to next: works flawlessly across a real run of night shifts + you actually use it for 2 weeks.
2. **Small trial with colleagues** — "5–10 fellow trainees use it. Needs proper sign-in, a real database, a consent pack, and an always-on server first — no shortcuts with other people's health data." Gate: security + privacy checklist all green.
3. **App Store** — "Public release as a wellness app. The regulatory homework and Apple's review process live here."

## Progress
- Phase 1 build: 10 of 17 work items done (as of 16 Jul). Recent wins, plain: "The score no longer gets confused by leave days" / "Your rota can't be wiped by a glitchy feed" / "Every change is now auto-checked before it lands" / "The app can now talk to a real server, remember you, and stay locked to your private network" / "Server remembers everything across restarts + a written recipe for running it".
- What's next in the build queue: the check-in screen, notifications, and the dashboard tiles inside the app.

## DECISIONS — open, clickable (each gets option buttons → GitHub receipt)
D-APPLE · **Pay Apple's £79/$99 yearly developer fee now, or wait?**
  Context: free installs from the Mac stop working every 7 days (2-min reinstall). Paying removes that and is required anyway before the colleague trial.
  Impact strip: Now = no weekly reinstall chore, ~£79/yr starts today. Wait = plan's default; pay at trial prep.
  Options: "Pay now" / "Wait until trial prep (plan's default)" / "Ask me again after 2 weeks of real use"
D-FEEDS · **Ask two colleagues for copies of their rota links now?**
  Context: the app is only tested against YOUR rota's shape. Other people's rotas may format things differently; getting two examples early is the cheapest insurance, and it has the longest lead time of anything on the board.
  Impact: Now = protects the trial from day-one breakage. Later = risk of surprises during the trial.
  Options: "Done — I've asked them" / "I'll ask this week" / "Park until trial prep"
D-HEALTHKIT · **The Apple Health step needs a 10-minute check at your Mac.**
  Context: reading your sleep from Apple Watch may or may not work with a free Apple account — nobody can tell without trying it in Xcode once. The answer decides whether sleep-reading is built this phase or after the paid account.
  Options: "Let's check it together next session" / "Park sleep-reading for now (schedule-based estimates still work)"
D-INSTALL · **Get the app onto your iPhone.**
  Context: everything is code-ready; the install itself needs you and your phone at the Mac (~20 min).
  Options: "Next session — let's do it" / "This weekend" / "I'll tell you when"
D-SERVER · **When the app works end-to-end, I rent the small always-on server (~£4/mo) without asking again — OK?** (This is a Claude question, not from the plan.)
  Context: your MacBook sleeps when closed — useless during your night shifts. The plan already says rent one; this just pre-authorises the moment.
  Options: "Yes, go ahead when ready" / "No — ask me at the time"

## DECISIONS — locked (grey, no buttons; shown for confidence)
- Where the app's engine lives: your Mac while building, then a small rented server (decided 13 Jul).
- Proper push notifications before any colleague trial (decided 13 Jul).
- The in-app timeline gets built properly before the trial measures it (decided 13 Jul).
- Database choice + crash reporting: settled by the plan; nothing for you to do.

## DECISIONS — not ready yet (grey with unlock condition)
- "Extend the routine beyond night shifts?" — unlocks after 2 weeks of your own real use; the answer should come from your usage evidence, not a hunch.
- "The regulatory question (is this a medical device?)" — homework starts at trial prep; the answer shapes the App Store version.

## Waiting-on-you summary strip (top of page)
Count of open decisions + oldest one's age in days.

## Notes to Claude (the extra feature)
Free-text box + "Send to Claude" → GitHub receipt with label note-for-claude, title "Note: <first 60 chars>". Explainer: "Anything you jot here reaches me at the start of my next session — ideas, worries, 'why does X do Y?', anything."

## GitHub receipt mechanics
- Button → open in new tab: https://github.com/Mduffield101/ShiftSync/issues/new?labels=matt-decision&title=<urlencoded "Decision D-APPLE: Pay now">&body=<urlencoded body>
- Body template: "Decision: <id> — <question>\nChosen: <option>\nClicked: <ISO date from JS>\nSource: dashboard v<version>"
- Notes use labels=note-for-claude.
- After clicking, page marks that card "Sent — Claude will confirm next session" (saved in browser storage so it survives reopening; keyed per decision id; a "undo/clear" link per card).
- Footer note: "Buttons open GitHub with the note pre-written — just press the green button there. Signed-in on this device is all you need."
