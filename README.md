# LeadHarvest

[![CI](https://github.com/bitwindamountains/LeadHarvest/actions/workflows/ci.yml/badge.svg)](https://github.com/bitwindamountains/LeadHarvest/actions/workflows/ci.yml)

Type "dental clinics in Makati" and get a clean, deduplicated, enriched lead list in CSV, Excel, or Google Sheets in minutes, collected politely and legally.

LeadHarvest is a Python command-line tool with an optional web UI that:

1. **Finds businesses** by category and location from OpenStreetMap and/or Overture Maps (both free, open data).
2. **Enriches** each one from its *own* website: emails, extra phone numbers, and social profiles, including schema.org data. It obeys robots.txt and rate limits.
3. **Cleans** the data: E.164 phone numbers, normalized URLs, and deduplication that won't merge a chain's branches just because they share a hotline.
4. **Scores and exports** to CSV, XLSX, a Google Sheet or HubSpot. Re-exporting updates existing rows and never touches the client's own columns ("Status", "Notes", ...).

It is not a cold-email tool, never logs in anywhere, and never evades blocks.

![A finished run in the web UI: 100 dental clinics in Makati, 76 with an email and 98 with a phone, with segment counts and a score histogram](docs/images/run-page.webp)

## Walkthrough

**1. Describe the search.** A category, a place, how many leads and where to export them. The panel explains what happens next.

![New search: dental clinics in Makati, 100 leads, export to CSV and Excel](docs/images/new-search.webp)

**2. Read the results.** How many leads have an email or phone, the sales openings found, and the score spread (shown above). The leads table is sorted best first:

![The leads table: business, score, sales openings, email and phone (masked here), sorted best first](docs/images/leads-table.webp)

**3. Come back to any run.** Every run with its search, status and lead count, ready to reopen or export again.

![All runs table with dates, searches, statuses and lead counts](docs/images/all-runs.webp)

*Screenshots from a real run, with every email and phone masked.*

## Real results

Hit rates from live runs with the default source (Overture Maps), enriching each lead from its own website. Emails are kept only if their domain can receive mail; that is a domain check, not proof the mailbox exists.

| Run | Leads | Email | Phone | Website | Facebook | Some way to contact |
|---|---|---|---|---|---|---|
| Dental clinics, Makati (`--limit 100`, Oct 2026) | 100 | 76% | 98% | 46% | 100% | 100% |
| Hotels, Argao, Cebu (Oct 2026) | 17 | 53% | 88% | 35% | 100% | 100% |

Smaller towns and other categories will differ; many Philippine small businesses list only a Facebook page. Quote clients the rates from your own runs.

A few rows of the Makati results (redacted; exports keep phones in E.164, e.g. `+639221234567`). Each lead also carries its address, coordinates, Facebook and Instagram links, website platform, opening hours and flags:

| business_name | score | why_contact | email | phone | website |
|---|---|---|---|---|---|
| Dental World Manila | 95 | No online booking | o•••@d•••.com.ph | +63 922 ••• •••• | dentalworld.com.ph |
| Bel-Air Dental Care | 95 | Website isn't secure (no HTTPS); no online booking | c•••@b•••.com | +63 908 ••• •••• | belairdentalcareclinic.com |
| Dior San Buena Dental Care | 95 | Website isn't mobile-friendly; no online booking | s•••@d•••.com | +63 917 ••• •••• | diordentalcare.com |
| Avm Ortho Incorporated | 70 | Only on social media, no website | a•••@p•••.net | +63 917 ••• •••• | |
| New You Dental Clinic | 70 | Only on social media, no website; uses a free email address | n•••@g•••.com | +63 995 ••• •••• | |

54 of the 100 had no website, the list web design agencies buy.

## Quick start

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
cp .env.example .env            # then set LH_USER_AGENT to your real contact email
uv run leadharvest categories
uv run leadharvest run --category dentist --location "Makati, Philippines" --limit 100 --to csv,xlsx
```

Files land in `data/exports/`. Open the `.xlsx` in Excel. Excel mangles `+63…` phone numbers in CSV files.

### Commands

| Command | What it does |
|---|---|
| `run --category X --location "Y" [--limit N] [--to csv,xlsx,sheets,hubspot] [--sources osm,overture,directory:NAME] [--js] [--no-mx]` | Full run: search, clean, enrich, score, export |
| `search --category X --location "Y" [--sources ...]` | Search only; continue later with `resume` |
| `resume [--run ID] [--force]` | Continue an interrupted or partial run from its last step. A run still marked running is refused; `--force` takes it over after a crash |
| `enrich [--run ID] [--retry-failed] [--refresh-days N]` | (Re-)enrich a run's leads |
| `export [--run ID] --to sheets,csv` | Export again, e.g. to refresh a client Sheet |
| `runs` | List recent runs |
| `categories` | List categories (edit `config/categories.yaml` to add more) |
| `adapters` / `test-adapter NAME [--pages 1]` | List directory adapters / print 5 parsed records from one |
| `batch jobs.csv` / `batch --from-sheet TAB` | Many categories × locations; re-run the same command to resume |
| `monitor jobs.csv --to sheets` | Weekly refresh: fresh runs each ISO week plus a "New since last run" export |
| `forget --domain x.com` / `--phone` / `--email` | Delete a business and suppress it from all future runs |
| `dedupe [--apply]` | List stored leads that are one place listed twice (close name within 100 m); `--apply` merges each into the older lead |
| `purge --not-seen-days 180` | Retention: delete leads not seen for N days |

`--run` accepts a full id, the 8-character prefix shown in output, or `latest` (the default).

Press **Ctrl+C** at any time. The run is marked `partial`, and `leadharvest resume` continues it without re-fetching finished work.

## More features

Details for each are in the [guide](docs/GUIDE.md).

- **Lead scoring and sales flags:** a 0–100 score per lead, plus openings such as `no_website`, `no_https`, `no_online_booking` and `stale_site`, turned into a plain-words `why_contact` line
- **Segments:** ready-made lists such as `no-website` and `facebook-only`, as extra export files or a filter in the web UI
- **Email domain check:** emails whose domain can't receive mail are dropped before export
- **Google Sheets and HubSpot export** that keeps the client's own columns and edits
- **Web UI** (Streamlit, password-protected) with live progress, stop and resume
- **Batch runs and weekly monitoring** on GitHub Actions, with a "new since last run" export
- **JavaScript-rendered sites** (`--js`) and custom **directory adapters**, under the same politeness rules
- **Privacy tools:** `forget` and `purge` for removal requests and retention under the Philippine Data Privacy Act (RA 10173)

## How it stays polite and legal

- Honest User-Agent with a contact address. The tool refuses to run with the placeholder.
- robots.txt is checked per origin, at every redirect hop, following RFC 9309.
- At least 2 s between requests to the same host, at most 5 concurrent requests, and `Retry-After` is honored. A host that keeps answering 403/429 is skipped for the rest of the run.
- Never fetches private/internal network addresses (SSRF guard).
- No CAPTCHA solving, proxies, logins, or social-network scraping. Cloudflare-protected emails are left alone and only counted.
- B2B only: published business contact details. `forget` and `purge` support removal requests and retention under the Philippine Data Privacy Act (RA 10173).

If your clients send email to these leads, they must follow anti-spam law (CAN-SPAM in the US, the Spam Act 2003 in Australia, and others).

## Tech stack

| Part | Technology |
| --- | --- |
| CLI and pipeline | Python 3.12, Typer, httpx, BeautifulSoup and lxml, phonenumbers, dnspython, Pydantic |
| Data | SQLite (run state, dedupe, suppression), Overture Maps via DuckDB, OpenStreetMap (Overpass, Nominatim) |
| Exports | openpyxl, gspread (Google Sheets), HubSpot API |
| Web UI | Streamlit |
| Quality | pytest (286 offline tests in CI), Ruff, GitHub Actions |

## Development

```bash
uv run pytest                    # 286 offline tests; they never touch the network
uv run pytest -m live            # opt-in smoke test against real OSM (needs .env)
uv run ruff check . && uv run ruff format --check .
```

## Documentation

- [Guide](docs/GUIDE.md): Google Sheets setup, optional features, batch and monitoring, attribution, operator runbook
- [Web UI design rules](docs/UI.md)
- [Changelog](CHANGELOG.md)
- [Development notes](docs/dev-notes/): the original blueprint, planning documents and progress log

Business listings: © OpenStreetMap contributors (ODbL) and/or Overture Maps Foundation. Every export carries the attribution for the sources it used.
