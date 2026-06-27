# BNI Connect — Member Data Extraction Script

A Python script (originally a Google Colab notebook) that uses [Playwright](https://playwright.dev/) to automate browser login and data extraction from BNI Connect Global's member search/network pages.

## What it does

1. Logs into `bniconnectglobal.com` with provided credentials
2. Navigates to the member search/filter page
3. Searches members by **State** (and optionally **City**)
4. Scrolls through paginated/infinite-scroll results to load all matches
5. Visits each member's individual profile page to extract additional details (address, ZIP, membership duration, social links)
6. Cleans and deduplicates the results into a pandas DataFrame
7. Exports everything to a CSV file (UTF-8 with BOM, for clean opening in Excel/Google Sheets)

## Output columns

`name`, `chapter`, `company`, `city`, `industry`, `phone`, `email`, `website`, `address`, `zip`, `membership_duration`, `facebook`, `linkedin` (empty columns are dropped automatically)

## Requirements

```bash
pip install playwright nest-asyncio pandas
playwright install chromium
playwright install-deps chromium
```

## Usage

Run the script and follow the prompts:

```bash
python web_extraction__bni_.py
```

You'll be asked for:
- BNI Connect email
- BNI Connect password (hidden input)
- State to search
- City (optional)

The script was written to run cell-by-cell in Google Colab (`getpass`, `IPython.display`, `google.colab.files` are used for credential prompts, image previews, and file download). To run it as a plain local script, you'd need to swap those for standard equivalents (e.g. `getpass.getpass` works locally too, but the Colab download step and inline image display won't run outside Colab).

## Debugging

If the scraper finds 0 members, a debug inspector section dumps:
- Screenshots taken at each step (`debug_*.png`)
- HTML structure analysis of the search results page
- Counts of expected elements (tables, member links, filter fields)

This is useful for catching cases where BNI Connect changes its page structure or selectors.

## ⚠️ Important notes

- **Check BNI Connect's Terms of Service before using this.** Automated scraping of a platform's member directory is commonly restricted by ToS, even when logging in with your own valid credentials. Confirm this is permitted before running it against production data or sharing/publishing results.
- This script handles login credentials in plaintext during runtime — never commit credentials, `.csv` outputs containing member PII, or debug HTML/screenshots to this repository. Consider adding a `.gitignore` for `*.csv`, `debug_*.png`, and `debug_*.html`.
- Selectors are tailored to BNI Connect's current page structure (as of when this was written) and may break if the site updates its UI.
- 
