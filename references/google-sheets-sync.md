# Google Sheets Live Sync & Cross-Tab Reconciliation

Use the `gsheets` CLI (see the `gsheets` skill for full syntax) to keep a trip-planning
spreadsheet accurate without breaking formulas, dropdowns, or formatting.

## Core Safety Rules

1. **Always inspect formulas first** before writing to any sheet with summaries or totals:
   ```bash
   gsheets readonly read <SPREADSHEET_ID> "'Tab Name'!A1:J50" --value-render-option FORMULA
   ```
2. **Write narrow cell ranges only** (`gsheets mutate write` or `gsheets mutate batch` using
   the `"data"` key—never `"values"`). Never overwrite formula columns or subtotal/total rows.
3. **Preserve canonical status values** used by `COUNTIF` KPI formulas (check existing status
   formulas before updating a status column).
4. **Reconcile every linked tab** in one pass whenever a booking, date, lodging, or cost
   changes. Never leave one tab saying "Booked" while another still says "To book".
5. **Confirm before destructive ops** (`clear`, `delete-rows`, `delete-cols`, `delete-sheet`).

## Standard Cross-Tab Reconciliation Matrix

| Event | Tabs to Update Together |
| :--- | :--- |
| **Item booked** (flight, car, hotel, tour, insurance, visa slot) | 1) **Booking tracker** (Status + Supplier/Ref + notes) → 2) **Action timeline** (Status = canonical done value) → 3) **Master budget** (`Actual Booked` column + `Status`; leave formula columns untouched) → 4) **Experiences checklist** (if activity/tour). |
| **Route / day / lodging changed** | 1) **Itinerary** → 2) **Transport plan** (km, pure drive time, buffer, hazards) → 3) **Trip overview** (route summary) → 4) **Master budget** (night counts/cost estimates) → 5) **Booking tracker** & **Visa / Entry docs** (if dates/nights shift). |
| **Packing or gear acquired** | **Packing checklist** (`Packed?` / notes) → **Master budget** (actual gear spend, if tracked). |

---

## Example Workbook Template & Formula Guards

When wiring this skill to your own trip-planning Google Sheet, customize a local copy of this
section with your spreadsheet's ID, tab names, editable ranges, and protected formula cells:

- **Spreadsheet ID:** `<YOUR_SPREADSHEET_ID>`
- **Trip Window:** `<Depart City / Date> → <Destination / Dates (N nights)> → <Return Date>` (`<traveller count>`, `<dietary/pace preferences>`)
- **Budget Ceiling:** `<Target Range>` (`<Hard Ceiling>`)

### Recommended Tab Map & Formula Guards

| Tab Name | Key Editable Columns | Formula / Protected Guardrails |
| :--- | :--- | :--- |
| `Trip overview` | Summary cells (dates, travellers, route highlights, budget summary) | Keep dates, route summary, and budget callouts synced with `Master budget` & `Itinerary`. |
| `Itinerary` | Day-by-day rows (date, base, anchor, backup, drive time, notes) | Keep overnight bases aligned with `Booking tracker`, `Transport plan`, and `Visa / Entry docs` (zero night gaps). |
| `Action timeline` | Task rows: `Status` and `Dependency / note` columns | Top KPI cards commonly use `COUNTA(...)` and `COUNTIF(..., "Done" \| "In progress" \| "To do")`. **Match exact canonical status strings.** |
| `Transport plan` | Vehicle specs, daily leg distances, pure drive times, buffers, hazards | Keep cost totals in `Master budget` rather than duplicating them here. Enforce daylight-only driving & seasonal road rules. |
| `Master budget` | FX rate inputs; line-item `Est. Orig.`, `Actual Booked`, `Status`, `Notes` | **DO NOT OVERWRITE:** Category summary blocks, Budget Health blocks, FX conversion formula columns, `Variance` formulas, and `SUBTOTAL` / `GRAND TOTAL` `SUM` rows. |
| `Visa / Entry docs` | Filing timeline statuses & document checklist statuses | Keep aligned with exact flight dates, full hotel voucher coverage (zero night gaps), and consular/application deadlines. |
| `Experiences checklist` | `Booked / done?`, `Notes`, `Reference link` | Sync booked tours and timed-entry tickets with `Booking tracker`. |
| `Booking tracker` | `Status`, `Target timing / notes`, `Supplier / booking reference` | Always mirror status updates into `Action timeline` and `Master budget`. |
| `Packing checklist` | `Packed?`, `Notes` | Track seasonal gear, documents, connectivity (eSIM), payment cards/PINs, and driving permits (DL/IDP). |
| `Safety & decision` | Advisory & decision takeaways | Update local weather/road/hazard advisories when rechecked pre-departure. |
| `Official links` | Curated official URLs | Keep road conditions, weather, park/permit, and embassy/visa portal URLs up to date. |
