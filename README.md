# Lead Extractor

Lead Extractor helps sales teams find businesses, review their websites, and prepare outreach for approval. For example, a restaurant software team can research cafés in a new market, compare their ordering channels, and export a shortlist.

This project adapts [Sellbird](https://github.com/ethanplusai/sellbird) at revision b9787e4. Changes dated 16 December 2026 add sitemap discovery, duplicate page filtering and summaries for larger sites in the trainer. The Codex integration prefers the executable in the project virtual environment.

## Run locally

From the project directory on macOS or Linux with Python 3.12 installed, run

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
cp .env.example .env
sellbird setup
sellbird dashboard
```

Open the private dashboard link printed in your terminal. Use Discover to choose a region and business category. Check the provider cost before starting a search. Review companies before connecting a mailbox or creating a campaign.

## Private configuration

Use your own credentials and keep email approval enabled during testing. Keep OAuth files, dashboard links, training output and prospect records private. The primary mailbox refresh token is stored locally in a JSON file. Use a dedicated test account.

See the [upstream guide](SELLBIRD.md) for provider setup and CLI options. This distribution retains the [AGPL-3.0-only license](LICENSE) and [copyright notices](NOTICE).

## Prospect reports

Use separate CSVs for [client outlets](templates/client-candidates.csv) and [channel partners](templates/channel-partner-candidates.csv). Save populated copies outside the repository. Both templates include the company, contact name, professional phone, work email, country, business activity and source URL.

Check that each source ties the phone and email to the named person. Record hospitality operations for outlets and relevant implementation or distribution experience for partners. A directory listing alone does not establish product fit or email deliverability.

These templates are for research. Map the work email column to `email` before using Sellbird's CSV importer.

## Check Gmail connectivity

After configuring a Gmail account, run `sellbird gmail test` to check the authorized mailbox without sending a message. Gmail accepting a send request does not confirm inbox delivery. Check with the recipient before retrying.

See the [Antigravity handover](ANTIGRAVITY_HANDOVER.md) for the trial status and remaining checks.
