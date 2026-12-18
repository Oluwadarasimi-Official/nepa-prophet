# NEPA Prophet ⚡

## What it does
Community power reports + light forecasts for Ilorin areas. Residents tap **Light Don Come / Light Don Go** for their area; the app shows a forecast window, reliability %, charge advice, live on/off areas, and a last-7-days pattern chart. Starter figures are labelled sample data; user reports persist in browser localStorage and update the forecast instantly.

Live demo (public, no sign-in): https://oluwadarasimi-official.github.io/nepa-prophet/

## How to run
No build step. Open `index.html` in a browser, or serve the folder:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## AI agents / tools used
This is David's reference/support build, prepared with an AI coding agent (Muse) directed by David. It is **not** the registered hackathon participant's on-site prototype — Boss Dare Kolade Israel builds his own prototype during the Kwara hackathon (recommended setup: Cline in VS Code + OpenRouter/Qwen3 Coder), and his submission README should disclose the agents/tools he actually uses there.

## Open-source disclosure
Original code in this repository, released for hackathon/demo use. No third-party code copied; fonts loaded from Google Fonts (Fraunces, Inter). Sample area data is illustrative, not official distribution-company data.

## Roadmap beyond electricity
Water supply, waste collection, flooding and fuel-availability alerts using the same community-report pattern.
