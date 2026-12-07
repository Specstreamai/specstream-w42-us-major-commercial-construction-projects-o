# US Major Commercial Construction Projects Over $1M List GitHub CLI 2026 Wave 42 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Commercial Building Permits Over 250K Directory** (1,388,727 total rows across US commercial construction permits over $250K and $1M by metro and contractor on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-commercial-permits-value-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Major Commercial Construction Projects Over $1M List GitHub CLI 2026 Wave 42"
```

## Sample Schema

Columns: `permit_number`, `metro_label`, `state_name`, `type_label`, `work_label`, `status_label`, `value_display`, `issued_date`, `contractor_label`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-commercial-permits-value-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/us-commercial-permits-value-v2-lists
* Pricing comparison (CoStar Reonomy Alternative Commercial Permits 2026): https://specstream.ai/costar-reonomy-alternative-commercial-permits-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
