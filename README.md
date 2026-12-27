# Trip & Road-Trip Planner Skill

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

An [Agent Skill](https://agentskills.io) for planning, stress-testing, replanning, and tracking multi-day trips and self-drive road trips—with zero required API keys, portable offline exports, and formula-safe Google Sheets synchronization.

## What It Does

### 5 Operating Modes

| Mode | Example Trigger | Behavior |
| :--- | :--- | :--- |
| **Plan** | *"Plan a 7-day self-drive road trip through…"* | Gathers missing intake slots → proposes 2 distinct route options → builds a daylight-paced itinerary with live-verified logistics, booking countdown, and reliability-graded budget. |
| **Audit / Verify** | *"Audit my 10-day itinerary / trip sheet"* | Treats your route as the baseline; stress-tests driving times, sunset margins, seasonal closures, booking gaps, and budget realism, proposing targeted fixes without breaking what works. |
| **Gap Filler** | *"We have 2–3 free hours near X"* | Returns 2–3 nearby options with real travel time, opening-hour verification, turn-back time, and destination-only map links. |
| **Live Replan** | *"Storm warning tomorrow / road closed"* | Rebuilds only affected days using built-in buffers, backup activities, and official local advisories while flagging cascading lodging/booking impacts. |
| **Sheet Sync** | *"Mark hotel X booked and update my budget"* | Inspects existing formulas first, then applies narrow reconciled updates across linked tabs without overwriting formulas or formatting. |

### 5 Operational Reality Checks

1. **Daylight & verified drive times** — Web-searches actual driving/transit times, caps daily driving (`≤ 4–5 hrs`, or `≤ 3–4 hrs` in winter/mountains), checks exact sunrise/sunset for travel dates, and adds realistic pickup/parking/weather buffers.
2. **Seasonal closures & official sources** — Separates short-range forecasts from historical climatology, verifies passes/park gates/opening hours live, and surfaces authoritative local road/weather portals.
3. **Dated reservation & prep countdown** — Works backward from departure and visa deadlines with cancellation windows and hold/release cutoffs.
4. **Corridor logistics** — Flags sparse fuel/EV stretches, last major supermarkets, payment/PIN quirks, parking apps/tolls, cross-border rules, and timezone changes.
5. **Pacing, backups & reliability grading** — Pairs one named **anchor** with one named **backup** per day, adds conditional skip rules, and tags figures as `verified`, `reference (~)`, or `estimate (≈)`.

### Portable Deliverables (On Request)

- **Offline KML (`.kml`)** — Importable into Organic Maps or Google My Maps, organized by day/category.
- **Calendar Reminders (`.ics`)** — All-day advance booking deadlines with dual `-P7D`/`-P1D` alarms plus floating local-time on-trip reminders.
- **Single-File Interactive HTML (`trip.html`)** — Map-first Leaflet + CARTO tile guide with day filter, timeline, booking countdown, budget rollup, destination-only Google/Apple Maps deep links, print stylesheet, and offline fallback.

### Safe Google Sheets Sync

Designed to work alongside a `gsheets` CLI skill: reads formulas first (`--value-render-option FORMULA`), updates only narrow editable cell ranges, preserves `COUNTIF` canonical status strings, and reconciles linked tabs (`Booking tracker`, `Action timeline`, `Master budget`, `Itinerary`, etc.) in a single pass.

## Repository Structure

```text
trip-planner-skill/
├── LICENSE                            # MIT + No Capture License (MITNC-1.1)
├── SKILL.md                           # Main skill instructions & workflow
├── references/
│   ├── deliverables-guide.md          # KML, ICS, and single-file HTML export specs
│   └── google-sheets-sync.md          # Formula-safe Google Sheets sync & workbook template
└── README.md
```

## Installation

### Antigravity (Global)

Clone into your global skills directory:

```bash
git clone https://github.com/bbackspace/trip-planner-skill.git ~/.gemini/skills/trip-planner
```

### Workspace / Project-Level

Clone into your project's skills directory (`.agents/skills/`):

```bash
git clone https://github.com/bbackspace/trip-planner-skill.git .agents/skills/trip-planner
```

### Customizing for Your Own Trip Sheet

If you manage your trip in Google Sheets, you can fill in the **Example Workbook Template & Formula Guards** section in [`references/google-sheets-sync.md`](./references/google-sheets-sync.md) in your local copy with your spreadsheet ID, tab names, and protected formula ranges.

## Acknowledgments

Inspired by and combining ideas from:
- [`Waybox-AI/roadtrip-skill`](https://github.com/Waybox-AI/roadtrip-skill) — road-trip feasibility discipline and safety checks
- [`skywain/trip-planner-skill`](https://github.com/skywain/trip-planner-skill) — live-verified scheduling and portable deliverables

## License

Licensed under the **MIT + No Capture License (MITNC-1.1)** (`LicenseRef-MITNC-1.1`, source-available). See [`LICENSE`](./LICENSE) for full terms.
