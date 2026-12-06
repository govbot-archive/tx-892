# Provenance: Texas 89th Legislature, 2nd Called Session (2025)

This repo is the archive of one finished legislative session: **Texas 89th Legislature, 2nd Called Session (2025)**
(OpenStates session id `892`, 2025-08-18 to 2025-09-18). It holds only that session's folder:

    country:us/state:tx/sessions/892/

| | |
|---|---|
| Bills | 692 |
| Bills with roll-call votes | 47 |
| Roll-call votes | 246 |
| Bills with extracted text | 692 |
| Checked against | OpenStates' bulk export (generated 2026-11-27): 692 bills, every one here; its 221 roll-call votes all match, and this repo has 25 more |
| Scraped | run [47579579365](https://github.com/govbot-archive/tx-892-scraper/actions/runs/47579579365), 2026-12-05, on Govbot's home runner (Ida): OpenStates' `tx` scraper, `bills votes` |
| Raw scrape | [`govbot-archive/tx-892-scraper`](https://github.com/govbot-archive/tx-892-scraper) @ [`67b769bd`](https://github.com/govbot-archive/tx-892-scraper/tree/67b769bdd8f464bd3c6ac6ff2fc733b228c1fb69) |
| Formatted | run [47580708590](https://github.com/govbot-archive/tx-892/actions/runs/47580708590), Govbot's formatter (`actions/format`) at [`2ae63c85`](https://github.com/chihacknight/govbot/tree/2ae63c850a0c5ea8ad389a6506f8bb1ae6a8562e) |
| Moved here | 2026-12-06: this repo from `govbot-data/tx-892`, the scraper repo from `govbot-openstates-scrapers/tx-892-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#437](https://github.com/chihacknight/govbot/pull/437)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/tx-892-scraper` and `govbot-data/tx-892`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2025-11-27 to 2026-12-05 here (below).
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.
- **Seeded first:** before the scrape, the session's bills were copied from Govbot's older repo (`govbot-history/tx-legislation-data`, see `SEED.md`), so `first_seen` there goes back to 2025-11-27. The scrape added the votes, which carry the scrape date.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
