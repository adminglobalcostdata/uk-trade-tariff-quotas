# UK Tariff Quotas 2026 - 779 quotas with volumes

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/uk-trade-tariff-quotas) ![Licence](https://img.shields.io/badge/licence-Open_Government_Licence_v3.0-blue) ![Records](https://img.shields.io/badge/records-779-green)

Search 779 UK tariff quotas for 2026 from the HMRC Trade Tariff: order number, volume, balance, status, validity, origin areas and commodity codes. Embedded data, pay per record.

## What you get
- **779 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [UK Tariff Quotas 2026 - 779 quotas with volumes on Apify](https://apify.com/phonic_lily/uk-trade-tariff-quotas).

## One record
```json
{
  "order_number": "050007",
  "quota_definition_sid": 28555,
  "initial_volume": 2000.0,
  "balance": 0.0,
  "measurement_unit": "Kilogram (kg)",
  "monetary_unit": null,
  "status": "Exhausted",
  "validity_start_date": "2026-01-01",
  "validity_end_date": "2026-12-31",
  "last_allocation_date": "2026-05-20",
  "description": null,
  "geographical_areas": [
    "ERGA OMNES"
  ]
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/uk-trade-tariff-quotas').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~uk-trade-tariff-quotas/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `order_number` | Quota order number. |
| `quota_definition_sid` | Quota definition id. |
| `initial_volume` | Initial volume. |
| `balance` | Remaining balance. |
| `measurement_unit` | Unit. |
| `monetary_unit` | Monetary unit, null if none. |
| `status` | Open, Exhausted, Suspended or Critical. |
| `validity_start_date` | Start date (YYYY-MM-DD). |
| `validity_end_date` | End date (YYYY-MM-DD). |
| `last_allocation_date` | Last allocation date, null if none. |
| `description` | Description, null if none. |
| `geographical_areas` | Origin areas. |
| `headings` | HS headings covered. |
| `commodity_codes` | Commodity codes covered. |

## Data, licence and attribution
HM Revenue & Customs UK Integrated Online Tariff (Trade Tariff API v2), fetched 2026-07-30; the host states 'All content is available under the Open Government Licence v3.0'. Dates truncated to YYYY-MM-DD, volumes converted to numbers. HMRC states the service is for reference only and UK legislation prevails. The separate UK tariff measures file (data.api.trade.gov.uk, no licence displayed) is NOT included. Null means the source gives no value; it is never 0.

**Licence:** Open Government Licence v3.0

**Attribution:** Contains public sector information licensed under the Open Government Licence v3.0. Source: HM Revenue & Customs, UK Integrated Online Tariff (Trade Tariff API v2).

Snapshot date: 2026-07-30. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/uk-trade-tariff-quotas.html](https://adminglobalcostdata.github.io/datasets/uk-trade-tariff-quotas.html).

Same theme:
- [EU TARIC Tariff Measures - 162k duties by HS code](https://github.com/adminglobalcostdata/eu-taric-tariff-measures)
- [US HTS Tariff - 14,300 codes with duty rates](https://github.com/adminglobalcostdata/us-hts-tariff)
- [Canada Customs Tariff: 12,463 Items & Rates](https://github.com/adminglobalcostdata/ca-customs-tariff)
- [Australia Working Tariff: 5,735 Codes & Rates](https://github.com/adminglobalcostdata/au-working-tariff)
- [HS Code Concordance - US, EU, Canada, Australia](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
- [HS Code Duties and Trade Flows: US EU CA AU](https://github.com/adminglobalcostdata/hs-code-duties-and-trade-flows)
