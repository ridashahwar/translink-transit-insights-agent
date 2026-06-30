# TransLink Transit Insights Agent

**AI Agents: Intensive Vibe Coding Capstone Project** — Google × Kaggle 5-Day AI Agents Intensive, June 2026
**Track:** Agents for Good

A five-agent AI system that turns real TransLink GTFS transit data into plain-language insights for any Metro Vancouver neighbourhood — including a dedicated FIFA World Cup 26™ Match Day Mode.

---

## The Problem

Metro Vancouver's transit network spans 8,619 stops, 246 routes, and over 1.9 million scheduled arrivals. This data is publicly available through TransLink's GTFS feed — but it is raw, technical, and unusable by the people it is meant to serve. A newcomer comparing neighbourhoods, a resident wondering why their evening bus takes so long, or a FIFA World Cup visitor trying to reach BC Place has no practical way to interpret a GTFS file.

This project closes that gap by turning raw schedule data into a real-time, plain-language transit intelligence tool — accessible to anyone, no technical background required.

## The Solution

Type any Metro Vancouver neighbourhood name. The system:

1. **Geocodes** the location (OpenStreetMap Nominatim API)
2. **Fetches** real TransLink GTFS stop and schedule data within an 800m radius
3. **Analyzes** service frequency across five time periods (early morning, midday, rush hour, evening, overnight) and weekday vs. Saturday service ratios
4. **Evaluates** the AI-generated report against the source data, automatically retrying with a correction prompt if a discrepancy is detected
5. **Generates** a tailored, plain-language report via Gemini, emphasizing whatever the user says matters most (commute reliability, late-night/weekend service, overall connectivity, or a balanced view)

A built-in **comparison mode** lets users compare two neighbourhoods side by side, and a **FIFA World Cup 26™ Match Day Mode** surfaces verified, sourced information on road closures, station changes, and extended transit hours during the tournament (June 13 – July 7, 2026).

## Architecture

```
User Input: "How's transit in <any neighbourhood>?"
           ↓
┌─────────────────────────────────────────────┐
│  Agent 1: Geocoder                           │
│  OpenStreetMap Nominatim API                 │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  Agent 2: Data Fetcher                       │
│  Pre-processed TransLink GTFS Static Feed    │
│  (8,619 stops, 246 routes)                   │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  Agent 3: Service Analyzer                   │
│  Haversine distance + frequency calculation  │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  Agent 4: Critic / Evaluator                 │
│  Validates report numbers against source     │
│  data; triggers retry on mismatch            │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  Agent 5: Report Generator (Gemini API)      │
│  Priority-aware plain-language narrative     │
└─────────────────────────────────────────────┘
           ↓
Interactive dashboard: metrics, chart, route list, narrative
```

## Course Concepts Demonstrated

| Concept | Where Demonstrated |
|---|---|
| Multi-agent system | `index.html` — 5 distinct agent functions (`geocodePlace`, `analyzeTransitService`, `evaluateReport`, `generateVerifiedReport`, `callGemini`) |
| Tool use / external APIs | TransLink GTFS feed, OpenStreetMap Nominatim, Google Gemini API |
| Human-in-the-loop | Priority selector — user input directly changes agent output before report generation |
| Security & evaluation | `evaluateReport()` function — automated fact-checking with self-correcting retry loop |
| Vibe coding | UI built in Antigravity IDE via natural language prompts; backend logic built through conversational AI pair-programming |
| Agent Skills pattern | Modular, reusable agent functions callable independently or in combination (single vs. comparison mode) |

## Tech Stack

- **Data source:** TransLink GTFS Static Feed (official, June 2026 release)
- **Geocoding:** OpenStreetMap Nominatim API
- **AI narrative generation:** Google Gemini API (`gemini-2.5-flash-lite`)
- **Frontend:** Vanilla HTML/CSS/JavaScript + Chart.js
- **Data preprocessing:** Python (pandas) — see `/notebook`

## Setup Instructions

This project runs as a static web page that calls external APIs directly from the browser. No backend server is required.

### Prerequisites

- A free Google Gemini API key — get one at [aistudio.google.com](https://aistudio.google.com)
- A local web server (browsers block local file fetches via `file://` for security; a simple HTTP server is required)

### Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/translink-transit-insights-agent.git
   cd translink-transit-insights-agent
   ```

2. **Add your Gemini API key**

   Open `index.html` and find this line (near the `callGemini` function):
   ```javascript
   const apiKey = 'YOUR_GEMINI_API_KEY_HERE';
   ```
   Replace `'YOUR_GEMINI_API_KEY_HERE'` with your own key.

   **Do not commit your real key to a public repository.** For safer local development, consider adding a small input field that lets you paste the key at runtime instead of hardcoding it.

3. **Ensure the data files are present**

   The `/data` folder must contain:
   - `stops_export.json` — pre-processed TransLink stop and schedule data
   - `routes_lookup.json` — route ID to display name mapping

   These are generated from the official TransLink GTFS feed using the preprocessing notebook in `/notebook`. See `/notebook/README.md` for full instructions on regenerating them from a fresh GTFS feed.

4. **Run a local web server**

   ```bash
   python -m http.server 8000
   ```

5. **Open the app**

   Navigate to `http://localhost:8000/index.html` in your browser.

## Live Demo

A live, publicly hosted version (with the API key safely embedded server-side via Netlify's environment) is available at:

**[Your Netlify URL here]**

## Known Limitations

- Free-tier Gemini API rate limits (20 requests/day) may cause delays or temporary unavailability during high-traffic periods.
- The geocoding service (OpenStreetMap Nominatim) has its own fair-use rate limits; very rapid repeated queries may be throttled.
- GTFS data reflects TransLink's June 2026 published feed; transit schedules are subject to change.

## Project Context

Built as the capstone project for the **Google × Kaggle 5-Day AI Agents Intensive: Vibe Coding Course**, June 2026.

**Author:** Rida Shahwar — PMP, M.Tech Data Science
**Track:** Agents for Good

## License

This project is released for educational and portfolio purposes as part of the Google/Kaggle AI Agents Intensive capstone. TransLink GTFS data is provided under TransLink's Open Data terms of use.
