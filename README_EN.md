# KakaoPage × Comix Finder

## Update Colab and start a scan

1. Stop the old runtime and open [Colab](https://colab.research.google.com/). Choose **File → Upload notebook** and open the new `KakaoPage_Comix_Finder.ipynb`. Keep the existing Drive folder and database.
2. In the first form choose `ZIP_SOURCE = UPLOAD_FROM_COMPUTER` for the update. Choose `NEW_RUN`, set `MAX_TITLES`, review timeouts, concurrency, chapter checks and optional ranking. Choose **Runtime → Run all**, authorize Drive and select the new `KakaoPage_Comix_Finder.zip`. Future sessions can use `USE_EXISTING_DRIVE_ZIP`.
3. Check the history and category table. Use **ALL_AVAILABLE_CATEGORIES** or **CUSTOM_SELECTION**, select genres, rankings, popularity lists and collections, then edit **EXCLUDED_CATEGORIES**. Search hides rows without changing checked values. Bulk buttons change inclusions only. Click **Start scan** in the first output. The remaining cells run automatically. Keep the runtime connected.
4. Find results under `MyDrive/KakaoPage_Comix_Finder/output/runs/`. Use one runtime per database. Drive storage must be sufficient for retained exports, page data and backups.

## Sources and filters

The first cell requests `/api/gateway/view/v2/subtab/list`. The Webtoon menu is 10010 (category 10). Inspect `checkpoints/menu_response.json` for the latest raw response and the run's `categories.json` for recognized source IDs, types and request parameters. On network failure a warning identifies cached metadata. Without a usable menu a new scan stops. The live menu was inaccessible in the build environment. Verify coverage in Colab, especially new tab formats. The original adapter documents Action genre 122 with daily ranking and Male Popular screen 55 with layout and man_popular sorting. These are examples, not a current inventory.

A blocked genre also disables its rankings. Genre IDs, explicit primary labels and known excluded memberships block matching works from other lists. A popularity list cannot establish membership for unseen titles without scanning it. Ambiguous genre signals go to review. Keep `EXCLUDE_PRIMARY_ROMANCE_ONLY` enabled to allow a secondary romance tag on a core action title. Only PASS titles enter verification.

The global cap counts distinct series IDs across round-robin pages. Zero reads to exhaustion. The report counts cached pages within pages scanned. Saved SQLite pages are replayed locally, including the remainder of a partially consumed page. Previously completed sources use their cached snapshot, so new listings in the same source are not automatically detected. Failed pages are retried on the next scan. Existing title records and search results remain available.

## Run history

- `NEW_RUN` uses a new UTC folder, adding a suffix on collision. Use it to change scope or limits. The first upgrade also uses this mode because legacy checkpoints have no run manifest.
- `RESUME` restores saved options and the original run ID. Set `RESUME_ID` from history when multiple attempts are unfinished. The same run receives a fresh revision directory. Completed runs are closed. A disconnected runtime can leave status RUNNING. Verify the old runtime has stopped before resuming.
- `RETRY_ERRORS` creates a separate archive for PASS errors using the last scan's filters. `EXPORT_ONLY` snapshots the whole database. `TEST_CONNECTIONS` checks access. `RANK_POPULARITY` reads the latest completed candidate export or a legacy root file, copying input into its own archive.
- `run_manifest.json` tracks settings, status, UTC times, counts and file paths using atomic replacement. `category_discovery_report.csv` lists source IDs, page counts, raw and distinct titles, limits and errors. `popularity_ranking_errors.csv` accompanies optional ranking. Checkpoints use `checkpoints/<run-id>/checkpoint.json`. No automatic archive or backup pruning.

```text
output/runs/2026-12-13_20-30-15/
  run_manifest.json
  categories.json
  category_discovery_report.csv
  scan_report.json
  all_discovered_titles.csv
  exclusive_candidates.csv
  revision_001_a18f02/    (if resumed)
```

### 2. Comix Official Domains (`comix.li`, `comix.st`, `comix.ws` via `mycomix.info`)
- **Dynamic Official Domain Discovery & Failover**: Legacy `comix.to` redirects to `/user/domain-move`. At startup, `ComixClient` fetches and validates official HTTPS domains from `https://mycomix.info` (strictly rejecting external/untrusted/non-HTTPS URLs), saves the verified domain list to `checkpoints/comix_domains_cache.json`, probes `/home` health, and automatically fails over across `comix.li`, `comix.st`, and `comix.ws` on timeouts, connection errors, HTTP 5xx, or domain-move pages. A valid HTTP 200 search returning 0 items (`items: []`) is treated as a legitimate `NOT_FOUND` (without unnecessary failover); only when all official domains fail is the title marked `ERROR`.
- **High-Performance Search & Bounded Concurrency**: Reuses a single Playwright `Browser` + `BrowserContext` with nonessential assets blocked (`image`, `media`, `font`, `stylesheet`) and a pool of `COMIX_CONCURRENCY` (default `3`) warmed SPA worker tabs typing Hangul queries into `input[type="search"]` without reloading HTML/JS bundles. Controlled by `AdaptiveRateLimiter` (bounded slots, jittered pacing, automatic concurrency step-down on HTTP 429/503/timeout, and gradual recovery).
- **Title Detail & Chapter Language Honesty**: Keep-alive `httpx.AsyncClient` concurrently fetches `/title/{hid}` SSR JSON (`<script id="initial-data">`). Public chapter rows (`.mpage__chapters .mchap-item`) do **not** expose explicit per-chapter language tags in the UI; the checker **never** infers English from English-looking scanlation group names and classifies chapters without explicit language evidence as `LANGUAGE_UNKNOWN` (`manual_review.csv`).

---

## Standard reports in each scan folder

1. `exclusive_candidates.csv` — Titles classified as `NOT_FOUND` across official Comix domains (never overwritten by Step 11).
2. `exclusive_candidates_ranked.csv` — Output of Step 11 (`RANK_POPULARITY`), ranking unique `exclusive_candidates.csv` titles by KakaoPage view count and rating.
3. `comix_present.csv` — Titles confidently `FOUND` on Comix with chapter/group/English status metadata.
4. `comix_no_english.csv` — Titles `FOUND` where metadata positively confirms `ENGLISH_NOT_FOUND` or `NO_CHAPTERS_FOUND`.
5. `manual_review.csv` — Ambiguous genre matches (`REVIEW`), uncertain Comix matches (`POSSIBLE_MATCH`), and `LANGUAGE_UNKNOWN` / `CHAPTER_DATA_UNAVAILABLE` titles.
6. `errors.csv` — Failed requests (`ERROR`) ready for `RETRY_ERRORS`.
7. `all_discovered_titles.csv` — Complete audit log of every title in this selection.
8. `scan_report.json` — Summary counts, categories processed, duration, and discovery status.

---

## Running Automated Tests Locally

```bash
pip install -r requirements.txt
pytest -v
```
