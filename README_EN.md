# KakaoPage × Comix Finder

[Open the current notebook in Colab](https://colab.research.google.com/github/elomda357/KakaoPage-Comix-Finder/blob/main/KakaoPage_Comix_Finder.ipynb) · [العربية](README_AR.md)

## Start a scan

1. Open the link above in a fresh runtime. Leave `ZIP_SOURCE` on **GITHUB_LATEST_COMMIT**. Choose **Runtime → Run all** and authorize Google Drive when prompted. Keep your existing Drive folder. An older notebook saved to Drive will still contain its older startup logic.
2. In the first output, choose **NEW_RUN**. Search by English, Korean or ID. Choose **ALL_AVAILABLE_CATEGORIES** or **CUSTOM_SELECTION**, then review **EXCLUDED_CATEGORIES**. The bulk actions change inclusions only. Defaults in the example menu exclude Romance Fantasy, Romance and BL. Edit them freely.
3. Set **MAX_TITLES** (0 for all), optional **FORCE_REFRESH**, filtering, timeouts, delays and ranking. Click **START SCAN** once. Only menu metadata and saved history are needed to show the dashboard. Dependencies, browser setup, connectivity tests and title processing follow confirmation. Other cells require no prompts. Keep Colab connected and run one session per database.
4. Open `MyDrive/KakaoPage_Comix_Finder/output/runs/<UTC run ID>/`. Check category errors, pending counts and stage timings before interpreting results.

## Cell 3 progress and recovery

The live display shows recent requests, zero-based pages, saved unique titles, detail progress and filtering. The full trace is in `logs/finder.log`. Request counts include retries in this attempt. The catalog page can differ from the API page because an audience layout precedes its ranking feed. A question mark means the server did not supply a page count.

For new scans, **Fetch missing details** is on by default. Each title missing a synopsis can require both overview and about. At the default 0.7 seconds between starts, 5,000 titles can take about 117 minutes for details alone. Turning this option off saves those requests but can reduce metadata for filtering and matching. Popularity ranking remains separate. The dashboard controls discovery pacing in seconds (0.7–60). In `config/settings.yaml`, see `kakaopage.request_delay_seconds`, `timeout_seconds` (20 per HTTP operation) and `max_pages_per_category` (0 for no page cap). A positive page cap can leave sources PARTIAL.

Transient failures get at most three retries (2, 4, 8 seconds, extended for Retry-After). A server wait over 120 seconds or five consecutive transient title-detail failures pauses discovery. Wait for the indicated cooldown or service recovery before resuming. An invalid or repeated page is reported as ERROR. COMPLETE refers to catalog coverage. Detail failures are counted separately.

After an interruption, stop the old runtime, open the updated notebook, keep **GITHUB_LATEST_COMMIT**, choose **RESUME** and the original run ID, then confirm **START SCAN**. Use the same Drive and SQLite database. SQLite commits title membership and cursor together. The page checkpoint `discovery.json` mirrors these cursors. Resumed checkpoints use a separate revision folder. Completed categories are skipped. A partial page replays from its saved offset. Older runs may repeat detail calls for titles without a synopsis because previous versions did not record those successes.

## Package sources

| Source | Behavior |
|---|---|
| GITHUB_LATEST_COMMIT | Resolve main to its exact commit and download the GitHub repository archive. No release required. |
| GITHUB_LATEST_RELEASE | Resolve the latest published release tag to a commit. A missing release or inaccessible tag stops setup. |
| USE_EXISTING_DRIVE_ZIP | Read the compatible package at `MyDrive/KakaoPage_Comix_Finder/KakaoPage_Comix_Finder.zip`. |
| UPLOAD_FROM_COMPUTER | Use a compatible ZIP from the first-cell picker for this runtime. |

GitHub packages are cached per SHA under `/content/finder-runtime`. Each setup rechecks the ref. Download failures are reported without substituting a Drive ZIP. The loader checks archive integrity, paths, expected modules and notebook consistency. It extracts into a fresh runtime directory. Only missing or incompatible dependencies are installed. The manifest records source, SHA, commit date, package hash, version and settings. Local ZIPs have no inferred Git SHA.

Public access needs no token. For a private repository, use a read-only Contents token in the environment variable `GITHUB_TOKEN` or a Colab Secret named `GITHUB_TOKEN` with notebook access and enable `USE_COLAB_SECRET`. Never paste credentials into a notebook or share request headers. Run only code from a repository you trust.

## Webtoon inventory

The KakaoPage menu response at **2026-12-13 21:47:24 KST** contains 19 screens in `result.menu[uid=10010].screen_list`. These labels come from `translate_property.title.en` and the original titles. The table is a snapshot. The scanner reads the menu on each setup, uses a translation dictionary only for missing labels and displays `NEEDS_REVIEW` for uncertain translations. A cached fallback is announced and can be disabled with `ALLOW_CACHED_MENU_ON_ERROR`.

| English | 한국어 | Screen ID | Source | API type |
|---|---|---:|---|---|
| Spotlight | 지금핫한 | 51 | collection | SUBTAB |
| Daily | 요일 | 52 | collection | DAY_OF_WEEK |
| KAKAO WEBTOON | 카카오웹툰 | 188 | collection | SUBTAB |
| Rankings | 실시간 랭킹 | 93 | ranking | RANKING |
| Just Dropped | 오늘신작 | 53 | collection | TODAY_NEW |
| Book | 만화 | 104 | collection | SUBTAB |
| Manga Rankings | 만화 랭킹 | 184 | ranking | RANKING_THEME |
| Free Ongoing | 연재무료 | 86 | collection | SUBTAB |
| Liked by men | 남성인기 | 55 | popularity | SUBTAB |
| Complete Edition | 완전판 | 83 | collection | SUBTAB |
| Fantasy | 판타지 | 59 | ranking | RANKING |
| Martial Arts | 무협 | 62 | ranking | RANKING |
| Action | 액션 | 61 | ranking | RANKING |
| Drama | 드라마 | 60 | ranking | RANKING |
| Liked by women | 여성인기 | 54 | popularity | SUBTAB |
| Romance Fantasy | 로판 | 56 | ranking | RANKING |
| Romance | 로맨스 | 57 | ranking | RANKING |
| BL | BL | 58 | collection | SUBTAB |
| All Comics | 장르전체 | 82 | genre | GENRE |

The provider calls screen 104 “Book” inside Webtoons. The separate Books menu 10016, Web Novels 10011 and Recommendations 10000 are excluded. The latter contains look-alike screens 48 and 50. Screen IDs and genre subcategory IDs belong to different namespaces. Screen 55 occurs once. The former adapter presented the layout and the Male Popular feed as separate checkboxes. Each current menu screen gets one selector, and its endpoint and source key appear in the report. Distinct requests sharing a label retain separate identities. Duplicate metadata for the same identity is retained as aliases.

The screen list does not supply every pagination parameter. For landing screens, the scanner uses an anonymous Chromium session after confirmation to read the selected screen's public first page and reuse its matching Webtoon route. Featured SUBTABs use layout cards. Audience feeds can include an additional paginated ranking. An unavailable or unrecognized response is reported as an error. The menu snapshot confirms labels and IDs. Live title endpoints, including audience sorts, still require verification in the target region. The age-restricted Complete Edition screen may require account access. The scanner does not use private browser cookies.

To check changes, compare Drive's `checkpoints/menu_response.json` with the run's `categories.json`. If the API fails with no valid cache, new scans are disabled. In browser developer tools open Network → Fetch/XHR, filter `subtab/list`, reload the Webtoon page, then copy only the JSON response.

## Limits, recovery and filtering

- A source yields one distinct title before another source takes a turn. The cap counts unique series IDs across all sources, including previously known titles in the current selection. Page counts include local replays. The report lists cached pages separately. Each cursor stores its page, offset and pagination token. Sources are marked COMPLETE, PARTIAL, NOT_STARTED or ERROR. A title can have multiple memberships.
- Use **NEW_RUN** with a higher limit or a different selection to expand coverage. Previously unstarted sources get priority. **FORCE_REFRESH** starts a new cache generation for selected sources, retaining prior pages, memberships and title records. Refresh checks for new listings. Successful Comix and popularity results remain reusable.
- Exclusions override both selection modes. Known blocked memberships and matching primary genre metadata are checked after discovery. A blocked list cannot reveal unseen memberships without being fetched. **EXCLUDE_PRIMARY_ROMANCE_ONLY** controls secondary romance tags independently. Only PASS titles are verified. Ambiguous titles stay in review.
- **RESUME** restores the saved settings, run ID and directory of an interrupted run. Select the appropriate entry in the first dashboard. A hard disconnect can leave RUNNING status. Stop that runtime first. Resumed exports go into a new revision. Completed runs are closed.
- **RETRY_ERRORS** retries only failed PASS searches. **RANK_POPULARITY** uses the selected or latest completed full scan, reuses successes and processes pending or retryable failures without Comix or discovery. A legacy archive with only an exclusive CSV can only rank those saved candidates. **EXPORT_ONLY** snapshots the database. **TEST_CONNECTIONS** runs diagnostics.
- Each run uses a UTC timestamp with a collision suffix when needed. The SQLite database, old outputs, backups, logs and checkpoints remain in place. New checkpoints use `checkpoints/<run-id>/checkpoint.json` and `popularity.json`. Keep enough Drive space for archives and backups.

## Popularity and language

Ranking is on by default. `pass_titles_ranked.csv` accounts for every PASS title, including FOUND, NOT_FOUND and ERROR. `exclusive_candidates_ranked.csv` remains the NOT_FOUND subset. A separate popularity limit of zero processes all pending titles. An explicit limit leaves extra entries PENDING. Outcomes distinguish SUCCESS (a view count, including zero), NOT_AVAILABLE, RETRYABLE_ERROR and PERMANENT_ERROR. Missing counts stay blank. See `popularity_ranking_errors.csv` and the final report for totals. Up to four paced workers share the HTTP client. SQLite writes happen on one thread.

FOUND means a title match. LANGUAGE_CONFIRMED requires an explicit English chapter tag. Missing or incomplete evidence stays LANGUAGE_UNKNOWN. NO_CHAPTERS_FOUND and explicitly non-English results are distinct. A network failure yields ERROR, never a negative search result.

```text
output/runs/2026-12-13_20-30-15/
  run_manifest.json
  categories.json
  category_discovery_report.csv
  scan_report.json
  all_discovered_titles.csv
  pass_titles_ranked.csv
  exclusive_candidates_ranked.csv
  popularity_ranking_errors.csv
  revision_001_a18f02/    (when resumed)
```

## Comix Official Domains (`comix.li`, `comix.st`, `comix.ws` via `mycomix.info`)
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

## Validation and profiling

Extract the application ZIP and run these commands from `kakao_comix_finder/` with Python 3.11+.

```bash
python -m pip install -r requirements.txt
python -m playwright install chromium
python -m pytest -q
```

The offline tests exercise the browser pool in Chromium and simulate Colab, Drive, GitHub and service responses. Inspect `stage_seconds` in the manifest and final report for elapsed seconds across attempts. In one simulated 20-title run with a disconnect after export, discovery took 0.297 s, verification 0.073 s, export 0.046 s and popularity 0.053 s. The simulation injected 4 ms per KakaoPage call and 5 ms per Comix search. Reusing the 20 discovery overviews avoided 20 extra requests. These measurements describe the test fixture. Live latency, throttling and Drive I/O vary.
