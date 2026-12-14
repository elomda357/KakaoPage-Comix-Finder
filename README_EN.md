# KakaoPage × Comix Finder

[Open the current notebook in Colab](https://colab.research.google.com/github/elomda357/KakaoPage-Comix-Finder/blob/main/KakaoPage_Comix_Finder.ipynb) · [العربية](README_AR.md)

## 3.0.5 · Verified Drive exports

For Colab scans, open **My Drive → KakaoPage_Comix_Finder → finder-v3 → output → runs → UTC run ID**. A resumed attempt uses a revision subfolder. Cell 6 prints the paths and a direct folder link when Drive exposes its ID. For all eligible titles use `eligible_titles_1m_plus.csv` or, after ranking, `pass_titles_ranked.csv`. An empty exclusive list is possible when no title was verified.

Colab checks the mount and MyDrive before setup and again during export. Missing or redirected storage, incomplete files, changed headers, incorrect row counts, changed CSV values and mismatched eligible IDs stop the export. The eligible count comes from the run’s SQLite PASS records and discovery count, independent of any target limit. The manifest records the checked directory, time and CSV row counts in `export_readback`. This verifies the mounted files. Remote synchronization can be checked separately using the folder link.

If a check fails, preserve the original files. Confirm the mounted account, folder access and available space before taking further action. A paused run may have a valid archive and still be **INCOMPLETE**. The last progress display now refreshes when processing stops. Blocked items count toward terminal progress only.

## 3.0.4 · Independent Chikari and MangaDex research

**For a research-only check in Colab**, upload a copy of a small CSV through the runtime Files panel as `/content/sample.csv`. Check **RESEARCH_ONLY** in the first code cell, keep **GITHUB_LATEST_COMMIT**, choose **both**, **chikari** or **mangadex**, and run just that cell. The remaining scan cells do nothing in this mode. Download the CSV at the printed path before the runtime expires. The research workspace lives in the runtime. It does not mount Drive, create a production run or send queries to Comix.

**Local Windows usage.** Extract the inner ZIP to a new folder, enter `kakao_comix_finder` and use a Python environment with `httpx>=0.27`. For example, with a copy of a Finder export named `sample.csv` in this folder, run the following.

```powershell
python -m src.research sample.csv research-output --limit 2 --providers chikari mangadex
```

Use one or both provider names. The default is one input row, up to ten per command. A unique UTF-8 BOM CSV is created on each invocation. Repeating the command with the same workspace and page size reuses normalized responses for 24 hours and requests missing pages. Keep the workspace private. Never point it at a run directory. Research has no automatic production integration.

* **KakaoPageProvider** reads supplied metadata. Use `Korean Title` and/or `English Title`. Optional fields include `KakaoPage ID`, `KakaoPage URL`, `KakaoPage Views`, `KakaoPage Category`, `Alternative Titles`, `Author`, `Artist`, `Publication Year` and `Type`. Finder's `View Count (Normalized)` and `Source Category` are recognized. Separate multiple names with pipes, commas or semicolons. Missing source data stays blank.
* **ComixProvider** preserves input `Comix Search Status` and `Comix URL` independently. No status supplied means UNVERIFIED. No other service can change it.
* **ChikariProvider** and **MangaDexProvider** submit only the supplied title queries and aliases for lookup, then request metadata for provider IDs. Creator and date comparisons happen locally. Each service has its own status, URL, chapter coverage, count, highest English number, groups, confidence and review notes. Data attribution belongs to [Chikari](https://chikari.moe/) and [MangaDex](https://mangadex.org/). Follow the [MangaDex usage policy](https://gitlab.com/mangadex-pub/mangadex-api-docs/-/blob/main/index.md).

### How to interpret the report

Confidence is a heuristic, not a probability. Exact normalized Korean, English or alias matches start at 80, 66 or 58 points respectively. Additional evidence includes a second distinct English title (+8), matching author and artist (+12 each), publication year (+8) and type (+3). A conflicting year prevents selection. A unique candidate needs at least 75 points. Multiple candidates with matching titles always require manual review. Queries are limited to four distinct supplied names. Truncation leaves the result UNVERIFIED.

MATCHED means title identity only. NOT_FOUND means a successful empty search for the supplied queries within the provider's search scope. UNVERIFIED covers disabled providers, ambiguous editions, low confidence or a budget limit. BLOCKED indicates a refusal or policy hold. UNKNOWN indicates unreliable metadata or a transport failure. Read chapter coverage separately. A title may match while its chapter listing is incomplete.

Counts deduplicate numeric chapter numbers across scans, including zero and decimals. The highest chapter is a number, not the total. Explicit English labels are required. Provider-supplied group names are reported for English entries only. Missing language or unnumbered English rows suppress definitive counts and highest numbers. Observed English numbers is a count of distinct confirmed numbers. MangaDex external links are excluded and counted separately. Zero hosted entries does not rule out translations elsewhere. The original `src.mangadex.review` remains available for single-edition review.

### Chikari interface observations · 14 December 2026

[Search](https://chikari.moe/search?q=Green+Skin) and the [Green Skin series page](https://chikari.moe/series/green-skin) were checked while signed out. No official versioned API specification or guaranteed quota was found. The [robots policy](https://chikari.moe/robots.txt) allowed crawling at review time. [Site rules](https://chikari.moe/rules) focus on participation. These observations do not authorize bulk extraction.

| Public GET | Observed shape and handling |
|---|---|
| `/api/search?q=…&limit=10` | Array of title summaries with slug and medium. Both Korean and English queries worked. Testing page and offset repeated the first results. No reliable search cursor. A full result window or over eight distinct comic candidates requires review. |
| `/api/series/{slug}` | Series object with title, alt_titles, type, status, year and authors with author/artist roles. Summary counts and preview rows may be stale. |
| `/api/series/{slug}/chapters?limit=100&offset=0` | Object with items, total, limit, offset and scan_groups. Use item number, lang and scans[].name. Advance by rows received. Reject repeated rows, changed totals or incorrect offsets. |
| `/api/series/{slug}/chapters/{number}` | Reader metadata with page references and scan selection. Verified once for shape only. This route and the images are never fetched by the adapter. |

The research adapters use sequential requests, a minimum two-second interval and robots checks. Default budget is 30 requests per provider including robots and retries. Use `--budget` up to 100 and `--page-size` up to 100. One retry is allowed after a network timeout, a network error or a transient 502/503/504 without a server wait instruction. Rate limits persist for at least 15 minutes or the server's longer delay. Access refusals and challenges put the provider on hold. Respect holds and never switch hosts to repeat a denied request.

## 3.0.3 · Independent metadata review

**Keep Comix verification paused while access is denied.** The [Comix admin notice](https://comix.li/community/post/753) describes automated blocks. The [domain announcement](https://comix.li/community/post/13382) describes a directory, not an API grant. No documented permission for unattended Comix search was found. Access to [Browse](https://comix.li/browse) in a browser does not resolve a 403 from a script. Do not replay denials through another host or client.

The optional provider uses [MangaDex](https://mangadex.org/) metadata for one title at a time. Follow the [MangaDex API usage policy](https://gitlab.com/mangadex-pub/mangadex-api-docs/-/blob/main/index.md). Credit MangaDex and use only in eligible projects without ads or paid services. No chapter images, accounts, Drive data or project databases are involved. The production pipeline never calls this tool.

Extract the repository's inner ZIP into a fresh folder and enter `kakao_comix_finder`. In a Python environment with `httpx` installed, run the following without launching the notebook.

```sh
python -m src.mangadex "The Novel's Extra"
```

The adapter searches one page of up to 20 Korean-origin works and compares normalized titles and aliases exactly. Check the year and creators. For an ambiguous or truncated result, append `--edition UUID` using an exact candidate from that query. A single exact candidate triggers one English feed lookup automatically. No exact hit on this page cannot rule out alternate titles.

`ENGLISH_LISTED` requires an explicit English chapter record linked to that edition, a positive page count and no external redirect. The first ten returned metadata rows are checked. An external link, missing language or empty feed cannot establish absence. Even positive evidence describes MangaDex alone. This tool prints JSON with `comix_checked=false` and never updates the Comix queue. It stops on access denial, challenge, redirect or rate limiting. A transient network error or 502/503/504 allows at most one bounded retry per request.

### Comix 3.0.2 integration audit (unchanged in 3.0.3)

These are implementation assumptions observed in `src/comix.py`, not an official API contract.

| Purpose | Current requests and assumptions |
|---|---|
| Discovery and diagnostics | GET `https://mycomix.info` for links, legacy base `/home`, cached or configured origins and `/home` health probes. GET `/sitemap/index.xml` checks reachability only. With Playwright enabled the diagnostic also tries a Korean sample search. |
| Search | GET `/api/v1/manga` with `keyword`, 1-based `page`, `order[relevance]=desc`, repeated `content_rating[]` and JSON Accept header. Expects a successful JSON object with `result.items`, a title and ID (hid, hash_id or id) per item, boolean `result.meta.hasNext` and matching page if provided. No API key flow. |
| Rendered search | GET `/browse` with `q`, `sort=relevance:desc`, `page` and comma-separated `content_rating`, or a search input on that page. Still expects a matching keyword response from the same API path. The browser response listener checks keyword and path but does not enforce the same page validation. A denial must stop that request. |
| Matching | Cleaned Korean title, English title and aliases. Default two-page limit, seven-day cache and up to three detail inspections. Scores below 70 are unmatched, 70+ possible, 88+ found with corroboration below 95. Limited search coverage cannot prove global absence. |
| Details | GET supplied title path or `/title/{hid}` (optionally with slug). Expects an initial-data JSON script with queries for detail and groups, including alternative titles, creators and chapter hints. |
| Chapters | Browser opens the title page, examines up to three pages of rendered chapter rows and checks explicit language tags. No direct call to `/api/v1/manga/{hid}/chapters`. Original work language, group names and chapter numbers cannot establish translation language. A partial sample cannot prove no English chapters. |

A 403 is never a negative title match. [Cloudflare 1010](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1010/) identifies a client-signature denial. A separate JSON 403 with no challenge, authentication or rate-limit marker remains unexplained. Only resume after permitted access is confirmed.

## Start a new scan with version 3

Open the current notebook in a fresh Colab runtime, leave **GITHUB_LATEST_COMMIT** selected and choose **Runtime → Run all**. Authorize Drive. Confirm that Cell 1 prints Finder 3 and a package SHA256. Choose **NEW_RUN**, review sources and exclusions, then choose **ALL TITLES** or **SET A LIMIT** and enter a positive integer. Click **START SCAN** once. No later cell requests input.

All v3 data lives under `MyDrive/KakaoPage_Comix_Finder/finder-v3/`. Each new scan owns a fresh `database/<run-id>.db`, output folder, backups and checkpoints. Pre-v3 runs stay outside the v3 dashboard. New scans do not import titles, prior successes or pending work. FORCE_REFRESH requests a fresh catalog generation. The menu cache can be reused if the menu is unavailable and fallback is enabled.

The automatic download requests [codeload main](https://codeload.github.com/elomda357/KakaoPage-Comix-Finder/zip/refs/heads/main) with [GitHub archive](https://github.com/elomda357/KakaoPage-Comix-Finder/archive/refs/heads/main.zip) as fallback. Each address has three attempts with bounded timeouts and backoff. Setup checks the outer archive, inner ZIP, notebook consistency and required files. It uses the Git ZIP comment for the commit SHA. If unavailable, a separate API lookup can show the observed branch head. A failed API lookup does not prevent setup. Each main download is fresh. A failed download stops setup without substituting a cached package.

**USE_EXISTING_DRIVE_ZIP** reads a compatible package from `MyDrive/KakaoPage_Comix_Finder/KakaoPage_Comix_Finder.zip`. **UPLOAD_FROM_COMPUTER** accepts a local ZIP. Only the optional **GITHUB_LATEST_RELEASE** source requires a published compatible release. Public main needs no credentials. For a private repository, use a read-only Contents token via Colab Secrets named `GITHUB_TOKEN` and enable `USE_COLAB_SECRET`. Never paste tokens in a notebook.

## How the worklist is selected

A target of 300 means 300 unique eligible IDs in total across the selected categories. The scheduler alternates sources. It continues past duplicates, blocked genres, review items, missing view counts and low counts until it reaches the target or runs out of accessible pages. Discovery can therefore record more than 300 unique titles. A page cut short by the cap stays PARTIAL. The report lists the shortfall and stop reason. Memberships are retained for observed titles. An excluded feed cannot reveal unseen memberships.

The minimum is **1,000,000 views inclusive** and can be raised. `91.3만` is 913,000, `100만` is 1,000,000 and `6.7억` is 670,000,000. Listing counts take priority. Missing counts trigger bounded overview checks. Each row records raw and normalized counts, source and time. Unknowns enter review and low counts remain in the raw catalog. Neither goes to Comix. Choose optional extra metadata if you need missing descriptions and credits. Full metadata costs additional requests.

The scanner shares a paced KakaoPage client across two workers by default. A zero-based cursor, immutable page cache, SQLite transaction and per-page JSON checkpoint protect progress. Cell 3 shows a rolling display and writes details to `logs/<run-id>/finder.log`. Throttling, response times, browser rendering and Drive writes affect wall time. Colab GPUs cannot accelerate network requests.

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

To check changes, compare Drive's `checkpoints/menu.json` with the run's `categories.json`. If the API fails with no valid cache, new scans are disabled. In browser developer tools open Network → Fetch/XHR, filter `subtab/list`, reload the Webtoon page, then copy only the JSON response.

## Verification and recovery

The SQLite queue holds every qualified ID before verification. Default batches contain 32 records. Three async Comix workers share HTTP connections, adaptive pacing and up to two reusable browser pages. Searches try public JSON and use a lazy browser pool for rendering when needed. Verification also checks aliases, relevant punctuation variants and plausible detail matches. Access challenges are never solved automatically. A failed search cannot prove absence.

After the first pass, the queue continues through pending work. Transient failures receive two additional title attempts by default. The maximum can be set to 0–5. The queue stores the last error, attempt time, next retry, query, checkpoint and result. Results are FOUND, NOT_FOUND, POSSIBLE_MATCH, BLOCKED or ERROR_MAX_RETRIES. The last two outcomes are excluded from the verified count. The run summary distinguishes the percentage reaching a terminal state from the number actually verified.

### Comix access and recovery in 3.0.1

Cell 4 shows completed, verified, pending, blocked and failed counts. The existing provider requests `GET /api/v1/manga` on the selected domain. This is an observed website route without a published developer contract. A successful home page probe does not guarantee API access. A 403 establishes refusal of that request. Its cause may be unknown. The error includes the host, path, response type, challenge, authentication and rate limit indicators, and any Retry-After delay. The diagnostic omits the raw body, cookies and search terms.

* A denied search goes to **BLOCKED** for review. The queue moves on without a retry, browser replay or host switch. RESUME recognizes earlier pending HTTP 401/403 errors, keeps the previous attempt count and skips completed rows. RETRY_ERRORS excludes known denials.
* Three consecutive distinct denied searches pause verification for 15 minutes. Explicit authentication or challenge signals pause it immediately. A denied startup probe also pauses before title processing. Pending titles remain in SQLite. Export partial results, check the reported UTC time and use **RESUME** on the same ID only when access is permitted. An immediate resume honors the saved pause.
* Timeouts, ordinary 5xx responses and HTTP 429 have bounded retries with exponential backoff. The client honors Retry-After. A server wait of 60 seconds or more pauses the queue for later resume. No automatic process restarts a paused run.

Set a verification time budget in minutes if needed. Zero leaves the verification budget unlimited. A timed stop writes pending reports and an INCOMPLETE summary. For an interruption, stop the old runtime, use the same Drive, choose **RESUME** and select that v3 run ID. A hard disconnect may leave RUNNING in the dashboard. Only one session may use the same database at a time. Resume restores the saved settings and queue, skips successes and writes outputs to a new revision. An interrupted, uncommitted request may be repeated.

**RETRY_ERRORS**, **EXPORT_ONLY** and **RANK_POPULARITY** operate on independent snapshots of a selected completed v3 scan. Ranking uses saved counts. **TEST_CONNECTIONS** runs explicit service diagnostics.

## Reports

Look in `finder-v3/output/runs/<run-id>/` or the latest revision listed in `run_manifest.json`.

| File | Contents |
|---|---|
| `run_summary.json`, `scan_report.json` | Target, discovery and exclusion counts, queue outcomes, timing, completion and errors |
| `category_discovery_report.csv`, `categories.json` | Per-source progress, coverage, failures and source metadata |
| `all_discovered_titles.csv` | All inspected titles including exclusions |
| `eligible_titles_1m_plus.csv` | Unique qualified worklist |
| `excluded_below_1m_views.csv`, `view_count_unknown.csv` | BELOW_MIN_VIEW_THRESHOLD and VIEW_COUNT_UNKNOWN |
| `exclusive_candidates.csv`, `exclusive_candidates_ranked.csv` | Successful NOT_FOUND searches and their ranking |
| `pass_titles_ranked.csv`, `popularity_ranking_errors.csv` | Optional full ranking and ranking issues |
| `comix_present.csv`, `comix_no_english.csv` | Found titles and explicitly confirmed absence of English |
| `possible_matches.csv`, `manual_review.csv` | Ambiguous results and other reviews |
| `blocked_titles.csv` | Access denials for review, also listed in `manual_review.csv` |
| `pending_titles.csv`, `errors.csv` | Unfinished eligible work and exhausted failures |

FOUND describes title identity. Only explicit language evidence supports ENGLISH_CONFIRMED or NO_ENGLISH_CHAPTERS_CONFIRMED. LANGUAGE_UNKNOWN, NO_CHAPTERS_FOUND and CHAPTER_DATA_UNAVAILABLE remain separate. NOT_FOUND refers to the configured searches and does not establish exclusivity outside Comix.

## Local tests and performance

Extract the project ZIP and work in `kakao_comix_finder/` with Python 3.11+.

```bash
python -m pip install -r requirements.txt
python -m playwright install chromium
python -m pytest -q
for n in 300 1000 10000; do PYTHONPATH=. python tests/benchmark_future.py "$n"; done
```

The benchmark uses a fresh process, local SQLite, two synthetic sources, duplicates, low counts, missing listing counts and one transient failure per 100 selected titles. It exercises actual catalog, filtering, queue, checkpoint, report and ranking code. It removes network delay, browser navigation and retry sleeping. View checks include parsing, normalization and eligibility decisions within discovery. They overlap discovery and must not be added to its duration. Peak memory includes exports.

| Target | Unique inspected | Discovery IDs/s | View checks/s | Comix titles/s | Retries | Peak MiB | DB MiB | Commits |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 300 | 375 | 2,386 | 15,867 | 3,394 | 3 | 47.7 | 0.77 | 144 |
| 1,000 | 1,249 | 2,684 | 11,772 | 3,187 | 10 | 53.2 | 2.31 | 453 |
| 10,000 | 12,499 | 3,417 | 13,658 | 2,259 | 100 | 120.7 | 21.73 | 4,424 |

All three runs ended with zero pending titles and passed SQLite integrity checks. These are local processing rates. Live throughput depends on service policies, region, network latency, response formats and Drive performance.

## Finder 3.0.2

The weekday screen now follows the public dayofweek route. Today New accepts a single grouped response only when each date's declared count matches its cards. Other feeds still require pagination metadata. Reaching the global limit does not prove that every source succeeded. Check category errors separately.

The progress bar and `verified_percent` measure verified coverage. The existing `verification_percent` measures terminal queue outcomes, including denials and exhausted retries. A paused run with three blocked and 297 pending has 0% verified coverage. Wait for permitted API access before resuming. A new attempt does not backfill discovery after the target was reached.

Windows uses UTF-8 for saved JSON and closes backup database handles explicitly. For local tests use a short, fresh temporary directory, e.g. `python -m pytest --basetemp=./test-NEW-ID` with a unique unused name. Pytest clears an existing base directory. Install the requirements and Playwright Chromium first. The synthetic benchmark reports no peak memory value on Windows.
