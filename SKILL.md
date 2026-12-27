---
name: trip-planner
description: Plan, stress-test, replan, and track multi-day trips and self-drive road trips with verified driving times, daylight/seasonal safety checks, booking deadlines, reliability-graded budgets, portable exports (offline KML maps, .ics reminders, interactive HTML guides), and optional live Google Sheets synchronization. Use when the user asks to plan a trip, audit or optimize an itinerary, check driving/weather feasibility, compare lodging or tour options, fill a free time gap, replan around weather/delays, export maps/calendars, or update a trip-planning Google Sheet.
---
# Trip & Road-Trip Planner

A streamlined, zero-API-key travel planning workflow combining the road-trip feasibility
discipline of `Waybox-AI/roadtrip-skill` with the live-verified scheduling and portable
deliverables of `skywain/trip-planner-skill`, wired to sync safely with Google Sheets via
the `gsheets` CLI.

## 1. Detect Mode Up Front

Pick the operating mode from the user's request (infer automatically; ask at most one short
question only when genuinely ambiguous):

| Mode | Trigger | What Runs |
| :--- | :--- | :--- |
| **Plan** | "Plan a 7-day trip to…" | Intake (missing required slots only) → 2 distinct route options → daylight-paced itinerary → live verification → booking countdown → reliability-graded budget. |
| **Audit / Verify** | User shares an existing itinerary or Google Sheet | Keep the user's route as the baseline. Stress-test driving times, daylight/sunset margins, closures, booking gaps, and budget realism; propose targeted fixes without breaking what already works. |
| **Gap Filler** | "We have 2–3 free hours near X" | Return 2–3 nearby options with real travel time, opening-hour check, turn-back time, and destination-only map links. |
| **Live Replan** | "Weather alert / missed train / road closed" | Rebuild only the affected day(s) using built-in buffers, backup activities, and official local road/weather advisories; flag cascading impacts on lodging or bookings. |
| **Sheet Sync** | "Update my trip sheet / mark X booked / add hotel…" | Read current sheet structure & formulas, apply narrow reconciled updates across all affected tabs without overwriting formulas. |

## 2. Five Operational Reality Checks (Never Skip)

Pure LLM itineraries fail on logistics, not inspiration. Enforce these five checks on every plan or audit:

1. **Plan by daylight & verified drive times, not odometer.**
   - Web-search real driving/transit times for every major leg (LLM estimates are systematically 30–50% optimistic).
   - Cap daily pure driving at **≤ 4–5 hrs** (≤ 3–4 hrs in winter, mountainous terrain, or with kids/seniors).
   - Verify sunrise/sunset for the exact travel dates and ensure arrival before dark—especially in winter/high-latitude destinations.
   - Add realistic buffers: +30 min car pickup, +15–20 min city parking, +25–40% winter/wet-road driving margin, and at least one weather/flex buffer day on multi-day outdoor trips.

2. **Verify seasonal closures, hazards & live official sources.**
   - Distinguish **short-range live forecasts** from **historical seasonal climatology**.
   - Check mountain passes, F-roads, park gates, volcanic/avalanche zones, holiday closures, and attraction opening hours via live web search before citing them.
   - Surface the authoritative local portals (e.g., for Iceland: `umferdin.is/en`, `en.vedur.is`, `safetravel.is`; for US parks: NPS / NWS / Recreation.gov).

3. **Build a dated reservation & prep countdown.**
   - Work backwards from departure and visa-filing dates into a prioritized "book by" checklist covering stays, vehicle/transfers, timed-entry tickets, guided tours, permits, visas, insurance, and gear.
   - Flag free-cancellation windows and exact hold/release cutoffs.

4. **Check corridor logistics (fuel, EV, groceries, payments, borders).**
   - Flag sparse fuel/EV charging stretches, last major supermarkets before remote regions, cashless/4-digit PIN pump quirks, parking apps/camera tolls, cross-border insurance/document rules, and timezone shifts.

5. **Enforce pacing, backups & reliability grading.**
   - **Pacing:** One named **anchor** + one named **backup** per day; include conditional skip rules ("if departing X after HH:MM, skip Y to protect Z"). Push back on Day-1 jet-lag over-scheduling and multi-city cram itineraries.
   - **Reliability tags on prices & times:** Label every figure as **`verified`** (live web/official source), **`reference (~)`** (typical published range), or **`estimate (≈)`** (derived calculation).
   - **Honesty boundaries:** Never fabricate live availability, minute-by-minute traffic, or exact live room rates; never claim a link is a held fare; never book or pay automatically.

## 3. Navigation & Link Hygiene

- Use **destination-only** map links (one per stop, preferring canonical place name + area, or exact parking lot coordinates when ambiguous). Avoid multi-waypoint route URLs, which can route drivers onto seasonally closed roads or from the wrong origin.
- For self-drive stops with separate parking and trailheads, note parking fees/apps (e.g., Parka.is / EasyPark) alongside the stop.

## 4. Portable Deliverables (On Request)

When the user asks for an offline map, calendar reminders, or shareable guide, read
[references/deliverables-guide.md](./references/deliverables-guide.md) and generate:

- **Offline KML (`.kml`)**: Importable into Organic Maps or Google My Maps with color-coded pins by day/category.
- **Calendar Reminders (`.ics`)**: Date-locked booking deadlines, visa milestones, and on-trip go/no-go reminders with dual alarms.
- **Interactive Single-File HTML (`trip.html`)**: Map-first Leaflet + CARTO tile guide with numbered stops, daily timeline, booking tracker, budget summary, one-tap map links, and offline fallback. Save as a user-facing `.html` artifact so the user can preview it directly.

## 5. Google Sheets Synchronization

When a trip-planning Google Sheet is attached or referenced:

1. Read [references/google-sheets-sync.md](./references/google-sheets-sync.md) and also activate the built-in `gsheets` skill for CLI syntax.
2. **Inspect formulas before writing** (`gsheets readonly read <ID> <RANGE> --value-render-option FORMULA`) and write only the narrowest editable cell ranges—never overwrite formula columns, total rows, or formatting.
3. **Reconcile across tabs** whenever status, spend, dates, lodging, or route legs change (e.g., booking a flight/hotel updates Booking Tracker + Action Timeline + Master Budget `Actual Booked` together).
4. **Never run destructive sheet commands** (`clear`, `delete-rows`, `delete-cols`, `delete-sheet`, `delete`) without explicit user confirmation.
5. After editing a user-provided spreadsheet, bookmark it with a `UserFacing: true` `.url.json` artifact if appropriate, and report exact tabs/cells updated plus any remaining cross-tab mismatches.