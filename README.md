# Rhode Island legislature: 2026 Regular Session (2026)

**A finished legislative session, archived.** 2026-01-02 to 2026-06-30.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, copied unchanged out of Govbot's older repos, when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| Its full git history | [govbot-history/ri-legislation-data](https://github.com/govbot-history/ri-legislation-data) |
| The raw scrapes it was built from | [govbot-history/ri-legislation-scraper](https://github.com/govbot-history/ri-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Layout
`country:us/state:ri/sessions/2026/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Known gaps
- Actions before 2026-01-08 carry 2026-01-08 as `first_seen`, not the date they happened: that is when Govbot's record of this session starts.
- Some bills that OpenStates stopped returning partway through the session are included here, copied from the July 2026 archive ([govbot-history/ri-legislation](https://github.com/govbot-history/ri-legislation)). Each one stops where OpenStates dropped it: anything that happened to it later is missing.
- Govbot's scrapes did not collect this session between 2026-06-03 and 2026-06-10 (it adjourned on 2026-06-30): actions from those days carry a later `first_seen`, and a step that changed again before the next scrape is missing.
- When this copy was made, OpenStates listed more bills for this session than it holds (the counts are in PROVENANCE.md).
- 5 bills (HR 8639–8641, SR 3373–3374) and the 12-01 veto-override actions (HB 7183, SB 2260) come from one catch-up scrape on 2026-12-08 (see PROVENANCE.md).

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
