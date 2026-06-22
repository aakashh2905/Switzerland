<div align="center">

# Switzerland Public Procurement Dataset

**A focused, structured collection of Swiss tender notices for procurement research and data analysis.**

16,874 records · 10,219 unique tender IDs · 15 sectors · JSONL

[Explore the data](#repository-layout) · [Understand the schema](#record-structure) · [Start analysing](#quick-start)

</div>

## Why this repository exists

Swiss procurement notices span different authorities, sectors, and source formats. This repository brings a substantial historical collection into a consistent JSONL structure so that users can search and analyse the data without first building a normalization pipeline.

The collection is useful for:

- suppliers researching public-sector demand in Switzerland;
- analysts studying purchasers, sectors, CPV codes, and procurement activity;
- data teams building search, classification, or alerting prototypes;
- researchers experimenting with information extraction from tender text.

This is a historical dataset, not a live tender feed. Always verify deadlines and official requirements with the original procurement authority before acting on a notice.

## Dataset at a glance

| Attribute | Value |
|---|---:|
| Country | Switzerland |
| Format | JSON Lines (`.jsonl`) |
| Dataset files | 27 |
| Total records | 16,874 |
| Unique `TOT_ID` values | 10,219 |
| Sector labels | 15 |
| Published-date coverage | 8 December 2020 to 24 December 2025 |
| Latest file snapshot | 27 December 2025 |
| JSON validation | All rows parsed successfully during the June 2026 review |

The collection is smaller than the other country repositories, but it is not blank or disposable. It contains valid records across 15 sectors. The difference between total rows and unique IDs is caused by overlapping snapshots.

## Repository layout

All datasets are stored on the default branch. Files follow this convention:

```text
dataset_CH_<sector-index>_<YYYYMMDD_HHMMSS>.jsonl
```

For example:

```text
dataset_CH_1_20251227_110414.jsonl
```

The timestamp identifies when that snapshot was generated. Use the `Sector` field inside each record as the authoritative category label; the numeric sector index is an internal file grouping.

The collection covers agriculture and food, IT, construction, defence and security, education, environment, finance, materials, mining, power and energy, printing and publishing, research, technology and equipment, transport, and other services.

## Record structure

Each line is an independent JSON object with three top-level properties:

```json
{
  "instruction": "Extraction and classification task",
  "input": "Original tender text",
  "output": {
    "TOT_ID": "131448350",
    "Tender_Notice_No": "806015-2025",
    "Country": "Switzerland",
    "Purchaser_Name": "PROCUREMENT DEPARTMENT FOR THE CITY OF BERN",
    "Summary": "Flood protection building materials",
    "Description": "Tender description",
    "Published_Date": "2025-12-04",
    "Closing_Date": "2026-01-20",
    "Competition": "ICB",
    "Financier_Name": "Self Financed",
    "CPV": "45000000,14500000,44900000,44921300",
    "Sector": "Mining and Ores",
    "Sub_Sector": "Construction Work",
    "More_Details": "https://tendersontime.com/register/"
  }
}
```

Common optional fields include `Tender_Value`, `Currency`, and `USD_Tender_Value`. Monetary value coverage is limited in this repository, so analytical workflows should treat those fields as optional.

## Quick start

The following Python example loads every snapshot and keeps the latest occurrence of each `TOT_ID`:

```python
from pathlib import Path
import json


def snapshot_time(path: Path) -> tuple[str, str]:
    return tuple(path.stem.rsplit("_", 2)[1:])


latest_by_id = {}

for path in sorted(Path(".").glob("dataset_CH_*.jsonl"), key=snapshot_time):
    with path.open(encoding="utf-8") as source:
        for line in source:
            row = json.loads(line)
            tender = row["output"]
            tender["_source_file"] = path.name
            latest_by_id[tender["TOT_ID"]] = tender

print(f"{len(latest_by_id):,} unique tenders loaded")
```

To inspect normalized records with `jq`:

```bash
jq -c '.output' dataset_CH_*.jsonl | head
```

## Data quality notes

- All 16,874 non-empty rows are valid JSON.
- Snapshot overlap creates 6,655 repeated `TOT_ID` occurrences.
- `TOT_ID` is the recommended deduplication key.
- Tender values are rarely available; do not use missing values as zero.
- Descriptions may contain HTML entities inherited from source notices.
- Dates are stored as `YYYY-MM-DD` strings.
- A `More_Details` link may lead to a registration or access page rather than directly to the contracting authority.

For production use, normalize HTML entities, parse dates explicitly, retain the source filename, and verify important records against an official source.

## About TendersOnTime

[TendersOnTime](https://www.tendersontime.com) helps organizations discover public procurement opportunities across markets and sectors. This repository offers a structured sample of that work for Switzerland.

- [Browse current Switzerland tenders](https://www.tendersontime.com/switzerland-tenders/)
- [Explore tenders by country](https://www.tendersontime.com/tendersby/country/)
- [Subscription options](https://www.tendersontime.com/subscribe/)
- [Contact the team](https://www.tendersontime.com/contact/)

## Usage and responsibility

Before redistributing or using this dataset commercially, review the [TendersOnTime Terms & Conditions](https://www.tendersontime.com/terms/) and [Privacy Policy](https://www.tendersontime.com/privacy/). This repository does not grant rights beyond those terms.

Tender information changes. Confirm eligibility, deadlines, values, documents, and submission instructions with the relevant official authority.

## Contributing

If you find malformed JSON, an incorrect classification, a duplicate that cannot be explained by snapshot overlap, or a documentation issue, open a GitHub issue with the filename and `TOT_ID`. Avoid posting confidential or account-specific information.

---

Maintained by [TendersOnTime](https://www.tendersontime.com) · Documentation refreshed 22 June 2026
