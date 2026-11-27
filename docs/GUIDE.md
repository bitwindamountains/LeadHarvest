# LeadHarvest guide

Setup and reference for everything beyond the [quick start](../README.md#quick-start).

## Google Sheets setup (free, no billing)

1. In Google Cloud Console, create a project and enable the **Google Sheets API**.
2. Create a service account, then create a JSON key and save it as `secrets/service_account.json`.
3. Share your Google Sheet with the service account's email as **Editor**.
4. Copy the Sheet ID from its URL into `GOOGLE_SHEET_ID` in `.env`.
5. Run with `--to sheets`.

Each run writes to a tab named `{category} - {area}`. Columns are matched **by header name**, so clients can add, move, or reorder their own columns freely. Rows a client deletes stay deleted: LeadHarvest remembers (in `data/leads.db`) which leads it wrote to each tab and doesn't add a deleted one back. The export summary counts them.

## Optional features

**Lead scoring (always on).** Every lead gets a 0–100 score (email 30, own-domain email +10, phone 20, website 15, social profile 10, street address 10, opening hours 5) and sales flags: `no_website`, `social_only`, `no_https`, `free_email_provider`. Filter by score in the Sheet. "No website" lists sell well to web design agencies.

**Email domain check (on by default).** Emails whose domain has no mail server (no MX or A record, or a "null MX") are dropped before export. Results are cached for 30 days. Turn it off with `--no-mx` or `LH_MX_CHECK=false`.

**JavaScript sites (`--js`).** Some sites render everything with JavaScript. With `--js`, a page that is nearly empty and yielded nothing is rendered in headless Chromium, under the same robots.txt, rate-limit and SSRF rules. One-time setup:

```bash
uv sync --extra js && uv run playwright install chromium
```

**Directory adapters (`--sources directory:NAME`).** Add a public business directory you're allowed to scrape: copy `config/directories/_template.yaml`, confirm every item on its scraping checklist (the adapter refuses to load otherwise), fill in CSS selectors, then check it with `leadharvest test-adapter NAME --pages 1`. Combine sources with `--sources osm,directory:NAME`.

**Overture Maps (the default).** Install it with `uv sync --extra overture`, which adds DuckDB. When DuckDB is installed, runs that don't pass `--sources` use Overture only (its licence has no share-alike); without it they fall back to OpenStreetMap. Add OpenStreetMap with `--sources overture,osm`. Each run reads the latest monthly [Overture Maps](https://docs.overturemaps.org/guides/places/) places release for the area's bounding box, about 40 s for a city. It keeps places inside the city's boundary (from Nominatim) and above a confidence floor. Most records come from Facebook pages, so it finds far more small Philippine businesses than OpenStreetMap, often with a phone, email or Facebook link. In one Makati check there were about 800 dental clinics; 90% had a phone and half had an email. The `overture:` lists in `config/categories.yaml` map each category to Overture's taxonomy.

**HubSpot (`--to hubspot`).** Create a HubSpot private app with the `crm.objects.companies.read` and `.write` scopes and put its token in `HUBSPOT_ACCESS_TOKEN`. Companies are matched by domain (or exact name when there's no domain). Existing companies only get fields that are empty in HubSpot; your team's edits are never overwritten.

**Web UI.** A password-protected Streamlit app for non-technical users. Start a search with live progress, then work with the results:
- the run's numbers (leads, email and phone coverage, score bands) and segment counts that filter the table;
- a leads table sorted by score, with one-click email, phone and Messenger links, and leads with no way to contact them hidden by default;
- download buttons for the full list and for the segment on screen.

The sidebar lists each search once (a batch is one entry with its own page); **All runs** lists and filters every run. The open run's id is in the URL, so a run can be bookmarked. Runs keep going in the background, so you can open other pages, or close the tab and come back; **Stop run** pauses one, and Resume continues it. A paused run, for example one stopped by an Overpass error or by a server restart, gets a **Resume run** button.

```bash
uv sync --extra ui
uv run streamlit run app/streamlit_app.py      # from the repo root; needs LH_UI_PASSWORD in .env
```

Run it from the repo root so Streamlit picks up `.streamlit/config.toml`. That file sets the colour theme, hides the developer toolbar, turns off Streamlit's usage statistics and serves the UI on this computer only (`127.0.0.1`). To open it from another device, put it behind a proxy with its own sign-in first: the password check alone won't stop guessing from many sessions.

If you deploy it (e.g. Streamlit Community Cloud), put the `.env` values in the app's secrets. The SQLite file is lost when the app restarts there, so download exports right away.

## Batch mode and weekly monitoring

**Batch.** Put one job per row in a CSV (or a tab of your Google Sheet) with the columns `category`, `location`, and optionally `limit` and `sources` (`osm;directory:NAME`). Rows starting with `#` are skipped. See [config/monitor.example.csv](../config/monitor.example.csv).

```bash
uv run leadharvest batch jobs.csv --to sheets
uv run leadharvest batch --from-sheet Jobs --to sheets   # reads the "Jobs" tab of GOOGLE_SHEET_ID
```

Every row becomes a normal run. If you stop a batch with Ctrl+C or a row fails, run the same command again: completed rows are skipped and unfinished ones resume. Rows are identified by their position, so add new rows at the end. Use `--rerun` to run completed rows again.

**Monitor.** `leadharvest monitor jobs.csv --to sheets` runs the batch as fresh runs once per ISO week. It also exports the leads that the previous run of the same category and area did not have:
- **Sheets:** a `<category> - <area> - new` tab. It is a running log with a `found_on` date column, and client columns there are kept too.
- **Files:** `...-new.csv` and `...-new.xlsx`.

The first run for an area counts every lead as new.

**Website signals.** Enrichment records each site's platform in the `tech` column (WordPress, Shopify, Wix, Squarespace, Webflow, Joomla, Drupal, GoDaddy, Weebly, Blogger). Sites without a mobile viewport get the `no_mobile_viewport` flag. From the same homepage, with no extra requests:
- `stale_site`: the footer's copyright year is 3 or more years old.
- `no_analytics`: no Google Analytics, Tag Manager, Meta pixel or TikTok pixel.
- `no_online_booking`: dentists, clinics, salons, gyms, vets and car repair shops with no booking platform such as SeriousMD, NowServing, Calendly or Fresha.

Combined with `no_https` and `no_website`, these give web and marketing agencies a concrete opening line.

**Email type.** The `email_kind` column labels each main email:
- `business`: a role mailbox like info@ or appointments@, or an address named after the business.
- `personal`: looks like a person's name, such as maria.santos@ or dr.reyes@. That is personal data under RA 10173, so clients may want to filter it out.
- `unknown`: anything else.

It's a heuristic label, not verification.

**Segments.** These are the lists agencies buy:
- `no-website`
- `facebook-only`
- `website-upgrade`: no HTTPS, not mobile-friendly, or an old site.
- `no-booking`
- `business-email`: has an email that isn't a person's name.

`leadharvest export --run latest --segment no-website` writes them as extra files, for example `dentist-makati-1a2b3c4d-no-website.csv`, next to the full list. In the web UI, the **Show** picker above the results table filters to a segment and offers a CSV download of it.

**Why contact.** The `why_contact` column turns each lead's top two flags into plain words, e.g. "Only on social media, no website", a ready opening line.

**Summary.** Each CSV's `.about.txt`, each XLSX `About` sheet and a `<tab> - summary` tab in Google Sheets list the run's hit rates: with email, phone, website and social profiles, and how many leads have some way to contact them. They also count each opening, personal-name emails, duplicates merged, suppressed businesses and websites skipped by robots.txt.

### Weekly monitoring on GitHub Actions

[.github/workflows/monitor.yml](../.github/workflows/monitor.yml) runs `monitor` every Monday at 01:00 UTC (09:00 Manila) and can also be started by hand.

1. Commit your jobs as `config/monitor.csv` (copy the example).
2. Add these repository secrets (Settings → Secrets and variables → Actions):
   - `LH_USER_AGENT`
   - `GOOGLE_SHEET_ID`
   - `GOOGLE_SERVICE_ACCOUNT_JSON`: the whole JSON key file's contents
   - `LH_DB_PASSPHRASE`: a long random passphrase
3. Run the workflow once from the Actions tab.

Between runs the lead database is kept as an **encrypted** workflow artifact (AES-256 with your passphrase, kept 90 days). Artifacts of public repositories are downloadable by any signed-in GitHub user, so never remove that encryption step. A private repository is better still. If you lose the passphrase, the next run starts fresh and reports every lead as new.

## Data and attribution

Business listings come from **© OpenStreetMap contributors**, available under the [Open Database License](https://www.openstreetmap.org/copyright), and/or from **Overture Maps Foundation**, whose places data is under CDLA Permissive 2.0, Apache 2.0 or CC0 depending on the provider, with no OpenStreetMap data and no share-alike. Every export carries the attribution for the sources it used: the XLSX `About` sheet, a `.about.txt` next to each CSV, and a note on the Google Sheet's header cell. A list that mixes OpenStreetMap data in falls under the ODbL. Coverage is good in Metro Manila and thinner in the provinces.

Expect an email for only part of the leads: many small businesses publish only a Facebook page. See [Real results](../README.md#real-results), and quote clients the hit rate from your own runs.

## Operator runbook

- **Data:** everything lives in `data/` (gitignored): `leads.db`, `exports/`, and `logs/run-<id>.jsonl`.
- **Backups:** copy `data/leads.db` before upgrading. Dedupe across runs depends on it.
- **Upgrades:** run `uv lock --upgrade` monthly, then `uv run pytest`.
- **Client job checklist:** check OSM coverage for the area → `run` → review "possible duplicates" in the summary and log → spot-check 10 leads → deliver with the attribution note.
- **Removal request:** `leadharvest forget --domain their-site.com`, then remove their row from any delivered Sheet.

