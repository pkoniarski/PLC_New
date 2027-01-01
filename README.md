PLC Process — Using the PLC Ops Board
Jan 1, 2027 · @Paul
1. What this document is
This is the standing operating procedure for running Troop 0800’s PLC with the PLC Ops Board app. It names who does what, when they do it, and which screen of the app they open. Read it end to end before your first PLC meeting as SPL or ASPL; after that, section 8 (cheat sheet) is enough for week-to-week use.
The app lives at the troop’s GitHub Pages URL and runs as an installable PWA on any phone. One person — the SPL, acting as the “keeper of the plan” — holds the master copy. Everyone else views, comments, and reviews from the shared Google Calendar the SPL publishes to. The app is a drafting tool; the Google Calendar is the broadcast channel.
2. Roles & responsibilities
Role
Does what in the app
Access
SPL (keeper of the plan)
Runs the Meeting Builder live during PLC, pushes .ics to the shared Google Calendar, exports JSON backups to the troop Drive folder after each meeting
Full edit on the master phone
ASPL
Co-drafts during PLC; can restore a JSON backup on their own phone to build an alternative draft for PLC to compare
Full edit on own phone
Patrol Leaders
Bring ideas for their patrols; vote on themes, games, and trips during PLC; browse Library and Trips between meetings to suggest items
View-only on own phone is fine
Scribe
Captures notes from PLC in the Meeting Builder’s theme and challenge slots; fills in the Trip slot when the PLC picks an outing
Full edit on own phone
Scoutmaster
Reviews the published Google Calendar; flags concerns before the troop sees the .ics
Subscribes to the Google Calendar only — does not edit the app
Advancement chair / committee
Subscribe to the Google Calendar to coordinate merit badge nights, court of honor dates
Subscribe to the Google Calendar only
Parents
Subscribe to the Google Calendar
Subscribe to the Google Calendar only

Everyone with edit access agrees on one rule: the SPL’s device is the source of truth. If anyone else drafts changes, they back up their JSON and hand it to the SPL to merge — the app does not sync automatically across phones.
3. Before the PLC meeting (SPL prep, 20–30 min)
Run this prep the evening before the PLC meets. It puts skeletons in the calendar so the meeting focuses on content, not logistics.
Open the Plan tab, set the start date to the next troop meeting, pick 12 weeks. Tap Auto-fill dates so every week has a Tuesday date.
Set the week types for fixed events: Court of Honor weeks, campout weekends, PLC weeks. Leave troop meetings as Troop Meeting.
Open Events → Troop 0800. Review the next 6 weeks of cached events. If any are confirmed (e.g. a scheduled campout or merit badge day), tap → to week on the event card and add it to the matching week. This auto-fills the theme and date.
Open Events → SDIC Council. Scan for council dates the troop cares about (camporees, NYLT, OA weekends, summer camp). Schedule the relevant ones to weeks the same way.
Open Trips. Star 2–3 hikes and 1–2 campgrounds the PLC hasn’t done yet — these become fresh ideas to suggest during the meeting.
Open Share with PLC. Tap Backup plan (.json) and drop the file in the troop Drive folder so ASPL and PLs can pre-load it if they want to review.
Done. You’ve walked in with a scaffold, not a blank page.
4. During the PLC meeting (the script)
The SPL drives the app on one phone, ideally cast to a TV or laptop so every PL can see the same screen. Budget 45–60 min for a 4–6 week drafting session.
Opening (5 min) — Open the app, go to Home, tap Shortcuts → Ceremony. The PLC picks an opening prayer (tap Next/Prev or Random). The Scribe reads it aloud.
Review the plan in place (10 min) — Open Plan → Calendar. Walk through the next 6–8 weeks with the PLs. For each week:
Confirm the date and type are right.
Read the theme. If blank, ask the PL whose patrol leads that week for a suggestion.
If the week is a troop meeting and has no slots filled, tap To builder to open the Meeting Builder pre-loaded for that week.
Fill each troop meeting (25–35 min) — In Plan → Meeting Builder, work slot by slot. For each of the 7 slots (Opening Prayer, Gear of Month, Featured Skill, Game, Team-Building, 10-Min Challenge, Closing Prayer):
Tap 🎲 Roll for a random suggestion, or use the dropdown to pick from the full library.
Discuss with the PLs. If everyone likes it, tap the 🔓 lock icon → it turns gold (🔒).
If the PLC wants something else, leave it unlocked and roll again, or pick from the dropdown.
When a slot is locked, it survives future rolls of other slots — so you can “Roll unlocked” to re-try everything else without losing what you’ve settled.
When all 7 slots feel right, pick the week from the Save draft to week dropdown at the bottom and tap Save to selected week. The week’s card in Calendar now shows the slot summaries.
Repeat for each troop meeting in the drafting window.
Pick outings (5–10 min) — Open Trips. Scroll to starred trips or pick new ones. For each trip the PLC commits to, tap its → to week dropdown and pick the campout/hike week. The app sets the theme and type automatically.
Check the council calendar (3 min) — Open Events → SDIC Council. Skim for conflicts with the weeks you just planned (NYLT, OA weekend, summer camp). If anything conflicts, adjust the week date or move the troop activity.
Closing (2 min) — Open Shortcuts → Ceremony, flip to Closing Prayer tab, PLC picks one. Scribe reads it. Meeting ends.
5. After the PLC meeting (publish & broadcast)
Run this within 24 hours of the PLC so people can plan around the calendar.
Back up the plan. Home → 🤝 Share with PLC → ⬇ Backup plan (.json). The file saves as plc-plan-YYYY-MM-DD.json. Drop it in the troop’s Drive folder under PLC Ops → Backups. Name retains the date, so the folder becomes a version history.
Export the .ics. Same sheet, tap ⬇ Download plc-plan.ics. The file contains every week that has a type set.
Push to Google Calendar. Same sheet, tap Open GCal Import (opens Google Calendar’s import page in a new tab). Choose the plc-plan.ics file. For Add to calendar, pick Troop 0800 PLC Plan (or whatever you named the shared calendar during setup). Tap Import. Google processes in 30–60 seconds.
Notify the troop. Post in the troop chat: “PLC plan updated through [last week date]. Check the calendar.” Link to the Google Calendar’s public URL if you have one.
Flag the SM. If the PLC made any calls that need adult confirmation (new campout location, merit badge counselor, budget), tag the SM in the chat with the specific week date.
Why .ics re-imports don’t duplicate: every event carries a stable UID, so Google Calendar matches and updates existing entries instead of making copies. You can re-import the same .ics after every PLC and the shared calendar stays clean.
If you change the plan mid-week (weather cancellation, schedule swap), repeat steps 1–4. The backup JSON is the audit trail; the shared calendar is the broadcast.
6. Running the troop meeting with the app
Tuesday at CVPC, 6:30 PM. The SPL (or the PL on duty) has the app open on their phone. Cast to the church’s TV if possible.
Open on Home. The Up Next card shows this week’s meeting with its theme. Tap the week card to see the planned slots.
Walk the agenda:
Opening Prayer — read from the week’s slot. If the slot is empty, tap Shortcuts → Ceremony and pick one live.
Gear of the Month — hold up the physical item (or photo). Read the “Why it’s great” line from the Library. One minute.
Featured Skill — run the skill as the PLC planned it. Patrols rotate through stations if there are multiple.
Game / Activity — run the game. The app has the rules in the description.
Team-Building — run the team-building challenge.
10-Min Challenge — end-of-meeting skill relay between patrols.
Closing Prayer — read from the week’s slot.
Quick swaps mid-meeting. If something isn’t working (the game falls flat, the skill runs short), open Home → Quick draws. Tap the 🎲 next to Game, Skill, or Team-builder — you get a fresh suggestion without losing the rest of the plan. The quick-draw picks don’t overwrite your calendar; they’re just ideas on the fly.
After the meeting, the Scribe logs attendance in whatever system the troop already uses (Scoutbook). If the meeting went differently from plan, the SPL edits the week’s theme in Plan → Calendar to match what actually happened — future .ics exports then carry the accurate record.
7. Ongoing upkeep
Cadence
Who
What
After every PLC
SPL
Back up JSON to Drive; export .ics; import to shared Google Calendar
Monthly
SPL
Try the Troop 0800 🔄 Refresh feed button. If it fails (likely CORS), download the raw .ics and rebuild the app with fresh data
Monthly
SPL
Scroll Trips and Library; tidy favorites — unstar anything the troop has done or ruled out
Each quarter
SPL + Scribe
Review the last 12 weeks’ planned vs actual themes; update slot labels if repeated deviations suggest a better default
At SPL handover
outgoing SPL
Hand the next SPL the current JSON backup, walk them through sections 3–5, share the GitHub Pages URL and the shared Google Calendar’s admin access
Yearly
SPL
If the council URL or the troop’s advancements ID changes (renumbered, new charter), tell Claude — the app needs a rebuild with the new .ics endpoint
As needed
Anyone
When the app is updated (new version from Claude), the SPL uploads the new index.html to the GitHub repo; everyone else opens the app to get the update

Data hygiene: the backup JSON contains the plan, favorites, the current draft, and settings — nothing sensitive. It’s safe to share in any troop channel.
8. Quick reference cheat sheet
8. Quick reference cheat sheet
I want to...
Tap this
Add a new week to the plan
Plan → Calendar → change weeks dropdown, Apply
Fill a meeting’s agenda
Plan → Meeting Builder → Roll / pick / lock, then Save to selected week
Reuse an old meeting
Plan → Calendar → the week → To builder
Drop a council event into a week
Events → SDIC Council → event card → → to week dropdown → Add
Drop a troop-calendar event into a week
Events → Troop 0800 → event card → → to week dropdown → Add
Star a hike for later
Trips → trail → ☆
See all my starred trips
Trips → ⭐ Favs
Find a specific game
Library → Games tab → search
Get a random icebreaker mid-meeting
Home → Quick draws row for Game → 🎲
Show the opening prayer
Home → Shortcuts → 🗭 Ceremony
Show this month’s gear
Home → Shortcuts → 🎒 Gear of Month
Back up the plan
Home → 🤝 Share with PLC → ⬇ Backup plan (.json)
Restore a teammate’s backup
Home → 🤝 Share with PLC → ⬆ Restore plan (.json)
Push plan to Google Calendar
Home → 🤝 Share with PLC → ⬇ Download plc-plan.ics, then Open GCal Import
Add one week as a Google event
Plan → the week → 📅 Google
Export one week as .ics
Plan → the week → ⬇ .ics
See only PLC events from troop calendar
Events → Troop 0800 → PLC chip
View past events
Events → ◷ Show past events

9. Troubleshooting
9. Troubleshooting
Problem
First thing to try
Changes didn’t save across phones
Expected — the app doesn’t sync. Back up JSON, share the file, each person Restores
“Saved” indicator shows amber but changes vanished
Private browsing mode blocks localStorage. Reopen in a regular tab or the installed PWA
PWA won’t install on iPhone
Must open in Safari, not Chrome. Tap Share → Add to Home Screen
PWA won’t install on Android
Chrome ⋮ menu → Install app. If missing, the URL is probably file:// or http — needs https (GitHub Pages is fine)
App is blank after install
Close it fully (swipe away from app switcher) and reopen. The service worker needs one reload to take hold
App shows old version after SPL updated GitHub
On each phone: close the app fully, reopen. Service worker refreshes on next launch. If still stuck, delete and reinstall
Refresh Troop 0800 feed fails
Normal — scouting.org doesn’t send CORS headers. Download the raw .ics from the link button; send it to Claude to rebake into the app
Google Calendar shows duplicate events after re-import
Shouldn’t happen — UIDs are stable. If it does, delete the newer batch and re-import; make sure you kept the same backup JSON on this device between exports
Timed events import to Google Calendar at wrong hour
The troop .ics events carry UTC timestamps. If Google shows them 7–8 hours off, check your Google Calendar timezone is set to America/Los_Angeles
Can’t find an event I added yesterday
Events → tap ◷ Show past events. Or check it was saved to the right week in Plan → Calendar
Restore (.json) fails
File must be a plan exported by this app. If it came from a different source or was edited by hand, it won’t load
Need to start over
Home → Share → Backup (save current state first, just in case), then Plan → Calendar → Clear all

If something breaks that this table doesn’t cover, screenshot it and send it to Claude — the app is a single HTML file, so fixes usually turn around in a few minutes.
