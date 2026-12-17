# openelections-sources-ne
Official results files from Nebraska jurisdictions

## Layout
- `2006`–`2016/`: flat year folders of files collected in 2020 (legacy layout)
- `2018`–`2026/`: collected December 2026 in `{year}/{primary|general}/`
  - Filenames: `{County}_{year}{election}_{original name}.pdf`
  - `*_statehosted.pdf` files were retrieved from the state's per-county official results portal
    (countyelectionresults.nebraska.gov/election_files/{County}/...) because the county's own site
    does not publish that election; the files themselves are county-produced results.

## Coverage (2018–2026, primary + general; 930 slots)
- 59 counties: complete 10/10; 799 of 930 slots have at least one results file
- Every county except Arthur and Douglas has at least one file
- 161 slots have a genuine precinct-level file; most other slots hold the county's aggregate
  "Summary Results Report" (county-level totals); 7 slots hold scanner/machine "Detail Results"
  exports which are neither (`machine-detail`)

## MANIFEST.csv columns
`county, year, election, file, bytes, source (county_site|state_hosted), source_url,
official_status, detail_level, text_extracted`
- `official_status`: `official` (marked official or the county's canvassed results), `unofficial`
  (the county's own page labels it unofficial — 138 files; for ~127 slots the unofficial version
  is the only one the county posted), `unstated` (published without a label; treat as official)
- `detail_level`: `precinct-level` (tables by precinct), `county-level` (countywide totals,
  the typical "Summary Results Report"), `machine-detail` (scanner export keyed by machine,
  not by precinct), `unknown` (could not be verified)
- `text_extracted`: whether the file yielded a text layer when classified (scans are no);
  classifications for scanned files came from OCR of pages 1–3
- Remaining 130 gaps fall into these causes:
  - Election not yet posted by the county as of 2026-12-17 (several 2026 primaries/general)
  - County never published files for those years on its own site (e.g., Antelope, Jefferson/Otoe pre-2020, Johnson, Thayer, Scotts Bluff 2018, Sheridan 2024)
  - County publishes no result files at all online: Arthur, Blaine* (filled from state portal), Hamilton* (filled), Banner (only forms), Dawson (links to state portal — filled from there)
  - Vendor-portal-only results with no static files: Cass (Clarity ENR), Sarpy (Angular app; 2026 general saved), Hamilton
  - Network-blocked, unretrievable from this environment:
    - Douglas — votedouglascounty-ne.gov unreachable (connection never answers; douglascounty-ne.gov 403)
    - Lancaster 2018 — app.lincoln.ne.gov (city of Lincoln server) behind a Cloudflare browser challenge
  - Adams pre-2026 lives in a Laserfiche archive (imaging.adamscounty.org) requiring an interactive browser session
- Sources: `MANIFEST.csv` — one row per file with `source` (county_site | state_hosted) and `source_url`.
