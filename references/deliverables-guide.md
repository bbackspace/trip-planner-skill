# Portable Trip Deliverables Guide

Use this reference when the user asks to export an itinerary as an offline map (`.kml`),
deadline reminders (`.ics`), or an interactive single-file HTML trip guide.

## 1. Offline KML Map (Organic Maps / Google My Maps)

Generate standard KML 2.2 organized into `<Folder>` elements by day or category (Lodging,
Attractions, Groceries/Fuel, Emergency/Airports). Remember KML coordinate order is
**`longitude,latitude,0`** (lon first, lat second!).

```python
import html
from pathlib import Path

def write_kml(trip_name: str, folders: dict[str, list[dict]], out_path: str) -> None:
    """folders: {folder_name: [{"name": str, "lat": float, "lon": float, "desc": str}]}"""
    lines = [
        '<?xml version="1.0" encoding="UTF-8"?>',
        '<kml xmlns="http://www.opengis.net/kml/2.2">',
        f'  <Document><name>{html.escape(trip_name)}</name>',
    ]
    for folder_name, stops in folders.items():
        lines.append(f'    <Folder><name>{html.escape(folder_name)}</name>')
        for s in stops:
            lines.extend([
                '      <Placemark>',
                f'        <name>{html.escape(s["name"])}</name>',
                f'        <description>{html.escape(s.get("desc", ""))}</description>',
                f'        <Point><coordinates>{s["lon"]},{s["lat"]},0</coordinates></Point>',
                '      </Placemark>',
            ])
        lines.append('    </Folder>')
    lines.extend(['  </Document>', '</kml>'])
    Path(out_path).write_text('\n'.join(lines), encoding='utf-8')
```

Validate before delivering: parse with `xml.etree.ElementTree.parse(out_path)` and verify
all coordinates fall within the destination's bounding box.

## 2. Booking & Gate Reminders (`.ics`)

Use floating all-day `VALUE=DATE` events for advance booking deadlines (with dual
`VALARM` reminders: `-P7D` and `-P1D`) and floating local timestamps (`YYYYMMDDTHHMMSS`
without trailing `Z`) for on-trip check-in/tour gates so reminders fire in local trip time.

```python
from datetime import date, timedelta
from pathlib import Path
import uuid

def write_ics(cal_name: str, events: list[dict], out_path: str) -> None:
    """events: [{"date": "YYYY-MM-DD", "summary": str, "description": str, "location": str}]"""
    lines = [
        "BEGIN:VCALENDAR",
        "VERSION:2.0",
        "PRODID:-//Antigravity//Trip Planner//EN",
        f"X-WR-CALNAME:{cal_name}",
    ]
    for ev in events:
        d0 = date.fromisoformat(ev["date"])
        d1 = d0 + timedelta(days=1)
        desc = ev.get("description", "").replace("\n", "\\n").replace(",", "\\,")
        summary = ev["summary"].replace(",", "\\,")
        lines.extend([
            "BEGIN:VEVENT",
            f"UID:{uuid.uuid4()}@trip-planner",
            f"DTSTART;VALUE=DATE:{d0.strftime('%Y%m%d')}",
            f"DTEND;VALUE=DATE:{d1.strftime('%Y%m%d')}",
            f"SUMMARY:{summary}",
            f"DESCRIPTION:{desc}",
            f"LOCATION:{ev.get('location', '')}",
            "BEGIN:VALARM",
            "TRIGGER:-P7D",
            "ACTION:DISPLAY",
            f"DESCRIPTION:7 days left: {summary}",
            "END:VALARM",
            "BEGIN:VALARM",
            "TRIGGER:-P1D",
            "ACTION:DISPLAY",
            f"DESCRIPTION:Due tomorrow: {summary}",
            "END:VALARM",
            "END:VEVENT",
        ])
    lines.append("END:VCALENDAR")
    Path(out_path).write_text("\r\n".join(lines) + "\r\n", encoding="utf-8")
```

## 3. Single-File Interactive HTML Guide (`trip.html`)

When building a shareable/offline-friendly HTML trip dashboard:

1. **Separate data from presentation**: write a clean `tripData.json` first (days, stops with
   verified `lat`/`lon`, distances, drive times, weather/daylight notes, bookings, budget with
   reliability tags, safety alerts), then embed it into a single self-contained HTML artifact.
2. **Map layer**: use **Leaflet + CARTO Voyager/Positron tiles** (avoid Google Maps iframes,
   which fail in restricted environments). Add graceful offline fallback so the full daily
   timeline, navigation deep links, bookings, and budget remain readable without cell service.
3. **One-tap destination-only nav buttons** per stop:
   - Google Maps: `https://www.google.com/maps/search/?api=1&query=<lat>,<lon>` (or URL-encoded canonical place name + city)
   - Apple Maps: `https://maps.apple.com/?daddr=<lat>,<lon>&dirflg=d`
4. **Tabs/Sections**:
   - Interactive Route Map + Day Filter
   - Day-by-Day Timeline (Anchor, Backup, Drive Time, Daylight Window, Conditional Skip Rule, Hazards)
   - Booking & Prep Countdown (grouped by Essential / Recommended / Optional with status badges)
   - Budget Rollup (Estimated vs. Actual Booked + reliability tag per row)
   - Safety & Official Links card + print stylesheet (`@media print`)
5. **Footer disclaimer**: note that hours, weather, road closures, and prices change dynamically
   and must be re-confirmed via official local sources before departure.
