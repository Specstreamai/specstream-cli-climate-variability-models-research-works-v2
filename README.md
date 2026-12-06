# Climate Variability Models Research Works v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Research Institution Publications Directory** (26,279,186 total rows across global research institution publication lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Climate Variability Models Research Works v2 2026"
```

## Sample Schema

Columns: `title`, `work_id`, `year`, `topic`, `field`, `venue`, `work_type`, `oa_status`, `citations`, `doi`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/research-institution-lists
* All 16M+ buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
