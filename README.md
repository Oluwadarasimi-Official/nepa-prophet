# NEPA Prophet ⚡

**Stop guessing. Start planning.**

Community-reported electricity status, reliability and plain-language light
forecasts for Ilorin areas: Tanke, GRA, Challenge, Unity, Basin, Sango, Fate,
Oloje, Adewole, Ipata. No account or login. Mobile-first, big tap targets,
plain English, built for low-end Android phones with weak data.

Live demo (public, no sign-in):
```
https://oluwadarasimi-official.github.io/nepa-prophet/
```
GitHub:
```
https://github.com/Oluwadarasimi-Official/nepa-prophet
```

## What it does

- **Home / Live Board** — search, each area showing Light On (green) /
  Light Off (red) / No recent report (grey), "last reported X minutes ago",
  and a reliability badge. Includes a **Worst areas this week** view
  (lowest reliability, last 7 days, sample-labelled, with confidence) that a
  distribution company or state team could use to see where community-reported
  supply looks weakest.
- **Report** — area selector plus two huge Light On / Light Off buttons.
  Saves area + timestamp, confirms, updates the board immediately.
  Spam guard: one report per device per area every 10 minutes.
- **Area Detail** — forecast card (next likely window + practical tip),
  reliability % with Poor/Fair/Good, 7-day pattern heat strip by hour,
  recent reports, Report button.
- **Compare areas** ("Moving? Check the light first.") — ranked reliability
  over the longest available window (up to 30 days), best/worst-first toggle,
  any two areas side by side (reliability %, average hours of light per day,
  best/worst hours, hour-by-hour strip, plain-language verdict).
- **About** — how it works in 3 steps, honesty note, roadmap.

## Honesty rules built in

- Community-reported estimate, **not official outage information** — shown
  wherever it matters.
- Starter figures are **Sample data**, labelled everywhere seeded data is
  used, and never presented as real statistics.
- Areas are approximate: power cuts follow feeders and transformers rather
  than neighbourhood names, so one street can differ from the next.
- A confident forecast window is only shown at **Medium confidence or
  better** (at least 10 reports over at least 3 days). Below that the app
  shows an "Early estimate" instead of a confident window.
- Every forecast/compare figure shows confidence plus
  "Based on N reports over D days."

## How the forecast works

Data model: `areas(id, name)`;
`reports(id, area_id, status on/off, created_at, device_id, is_sample)`.
`device_id` is an anonymous random id, never personal data. Seeded rows are
`is_sample: true` (30 days of sample reports per area, different patterns:
one reliable, some mostly evenings, some poor). User reports persist in
browser localStorage in this static build.

Time: timestamps are stored in **UTC**; every hour-of-day pattern,
"today/tomorrow" and "X minutes ago" is computed in **Africa/Lagos time
(WAT, UTC+1)**.

- **Current status:** conflicts resolved by majority in the last 60 minutes;
  otherwise the latest report within 3 hours; older = No recent report.
- **Reliability:** estimated share of hours with light over the last 7 days
  (>=70% Good, 45–69% Fair, <45% Poor).
- **Pattern:** for each hour 0–23, share of days light was on, last 7 days.
- **Forecast window:** next upcoming block of hours with historical on-share
  >= 60% → "Light likely H:00-H:00"; inside such a block → "Light likely
  until H:00"; none → "No strong pattern yet."
- **Confidence (forecast):** Low = fewer than 10 reports or fewer than 3 days
  ("Early estimate"); Medium = 10–49 reports over at least 3 days;
  High = 50+ reports over at least 5 days.
- **Confidence (compare):** Low = under 20 reports or under 7 days;
  High = 100+ reports over 21+ days; otherwise Medium.
- **Tips:** on now = "Light is on - charge now"; window soon = "Charge
  devices when light comes"; poor reliability = "Consider a power bank or
  generator plan tonight."
- No reports at all → "No reports yet. Be the first to report."

## How to run

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How to test it (step by step)

1. Open the live demo on a phone (or shrink the browser to ~360px wide).
   Check the Live Board: 10 areas, status colours, "last reported … ago",
   reliability badges, Sample data labels, Worst areas this week.
2. Search "Basin" — only Basin should remain. Clear the search.
3. Tap an area (e.g. Tanke): forecast window + tip, confidence,
   "Based on N reports over D days", 7-day hour strip, recent reports.
4. Go to Report, pick your area, tap Light On: you should land on the area
   page with a thank-you confirmation and updated status.
5. Report again for the same area within 10 minutes: the friendly
   fair-use message should appear instead of saving a second report.
6. Open Compare: toggle best/worst first; pick Tanke vs GRA and read the
   side-by-side figures, hour strips, confidence and verdict.
7. Open About: 3 steps, honesty note (sample data, feeders/transformers,
   not official), Govern angle, roadmap.
8. Reload the page: your report should still be there (localStorage).

## AI agents / tools used

This is David's reference/support build, prepared with an AI coding agent
(Muse) directed by David. It is **not** the registered hackathon
participant's on-site prototype — Boss Dare Kolade Israel builds his own
prototype during the Kwara hackathon, and his submission README should
disclose the agents/tools he actually uses there. Check the official rules
or ask a mentor for scoring and tool details. Per the organisers' setup
guide, participant AI credits cover Cline/OpenRouter use at the hackathon.

## Open-source disclosure

Original code in this repository. No third-party code copied; system fonts
only, no external requests, so it stays fast on weak data. Sample area data
is illustrative, not official distribution-company data.

## Roadmap

Finer areas (street / transformer level), then the same community-report
pattern for water supply, waste collection, flooding and fuel queues.
