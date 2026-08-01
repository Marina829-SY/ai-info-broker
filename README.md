# AI Info Broker

AI Info Broker is a small daily briefing generator. It collects public AI, technology, finance, and policy signals from configured RSS/public sources, ranks them by keyword relevance, and generates Markdown and Word (`.docx`) briefings named by date.

The project is designed for personal information curation workflows: collect, filter, summarize, and archive one document per day.

## What it does

- Generates one daily Chinese briefing for a target date.
- Saves Markdown and Word files with date-based names.
- Supports RSS/public feed sources.
- Supports optional manual links for important items.
- Can run locally or through GitHub Actions.
- Does not require social-media login.

## What it does not do

- It does not scrape private timelines from X/Twitter, Instagram, or YouTube.
- It does not bypass login, paywalls, anti-bot systems, or platform terms.
- It does not provide financial advice. Market content is informational only.

For social platforms, use official APIs, exports, or public pages where permitted.

## Install

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e .
```

## Run

Generate yesterday's briefing:

```bash
python -m ai_info_broker.cli
```

Generate a specific date:

```bash
python -m ai_info_broker.cli --date 2026-07-30
```

Use a custom output directory:

```bash
python -m ai_info_broker.cli --output-dir reports
```

Outputs:

```text
reports/YYYY-MM-DD_每日AI与高价值信息简报.docx
reports/markdown/YYYY-MM-DD_每日AI与高价值信息简报.md
```

## Configure Sources

Edit `config/sources.example.yml`, then copy it to `config/sources.local.yml` for private local changes.

```bash
copy config\sources.example.yml config\sources.local.yml
python -m ai_info_broker.cli --config config\sources.local.yml
```

## GitHub Actions

The included workflow runs daily and uploads the generated files as workflow artifacts.

If you want the workflow to commit daily reports back into the repository, change the workflow permissions and add a commit step. For public repos, consider whether generated reports should be committed or kept as artifacts only.

## Reliability Notes

Broad "latest news" search requires either:

- configured RSS/public feeds,
- an external search/news API,
- or a human-curated source list.

This project intentionally uses transparent source lists by default. That makes it reproducible and safer to open source.

## License

MIT
