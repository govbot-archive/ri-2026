# Provenance: Rhode Island 2026 Regular Session

This repo is the archive of one finished legislative session: **Rhode Island 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-02 to 2026-06-30). It holds only that session's folder:

    country:us/state:ri/sessions/2026/

| | |
|---|---|
| Bills | 3,022: 3,011 from the source commit below + 6 from the July 2026 archive + 5 from the catch-up below |
| Files | 12,819 (12,799 when copied + 20 from the catch-up below) |
| Bills with roll-call votes | 743 |
| OpenStates' count when copied | 3,020 (API 2026-11-28) |
| Added from the July 2026 archive | 6 bills OpenStates stopped returning mid-session, from [`govbot-history/ri-legislation`](https://github.com/govbot-history/ri-legislation/tree/7adb03e5c1f286e2b881608499dd3e1dd19674ac) @ `7adb03e5` (2026-07-15): HB8032, HB8351, HB8451, HR7003, SB2753, SB2940 |
| Copied from | [`govbot-history/ri-legislation-data`](https://github.com/govbot-history/ri-legislation-data) (until 2026-11-27: `govbot-data/ri-legislation`) |
| Source commit | [`082c2e742ed855e9ab3f60a57967e4e33821d8a0`](https://github.com/govbot-history/ri-legislation-data/tree/082c2e742ed855e9ab3f60a57967e4e33821d8a0) (2026-11-25T17:56:58-06:00) |
| Copied on | 2026-11-29 |
| Catch-up correction | 2026-12-12, from [`govbot-data/ri-2026`](https://github.com/govbot-data/ri-2026) (see below) |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/ri-legislation-scraper`](https://github.com/govbot-history/ri-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/ri-legislation-data.git src
    git -C src checkout 082c2e742ed855e9ab3f60a57967e4e33821d8a0
    diff -r src/country:us/state:ri/sessions/2026 country:us/state:ri/sessions/2026   # no output: identical; "Only in" lines for the 6 July-archive bills

**The 6 July-archive bills** were in the old one-file-per-entry layout. They were converted
the way every live repo was on 2026-11-25: `backfill_logs.py` replayed the raw scrapes in
`govbot-history/ri-legislation-scraper`, so **`first_seen` = the date of the first scrape that had the item**,
then `convert_logs.py` folded the old log files into `action_logs.jsonl` / `vote_event_logs.jsonl`.

**Catch-up correction (2026-12-12).** This session was scraped once more after it was copied, on 2026-12-08.
What that scrape found that this copy lacked was added in one commit, from
[`govbot-data/ri-2026`](https://github.com/govbot-data/ri-2026) main `dbc21eec` (bill documents from its
`refs/govbot/files` at `1fddee33`). Nothing already here was changed or removed except as listed:

- 5 new bills, with their 10 documents: HR8639, HR8640, HR8641, SR3373, SR3374.
- 9 actions added to HB7183 and SB2260 (the 12-01 veto overrides); their `metadata.json` is replaced by the
  newer copy, which keeps everything this one had.
- Roll calls are unchanged by this correction.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
