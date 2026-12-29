# Lead Extractor

Lead Extractor is a local-first B2B lead discovery, website intelligence, and outbound email platform built on [Sellbird](https://github.com/ethanplusai/sellbird) (revision `b9787e4`). It helps sales teams find target businesses, inspect their websites for buying signals, identify decision-makers, verify email addresses, and prepare personalized outreach drafts that wait for human approval by default.

It runs locally on your machine using your existing Claude Code or ChatGPT Codex CLI subscription instead of per-token model API billing, and stores pipeline state in a local SQLite database (`data/sellbird.db`).

---

## What It Does

Lead Extractor runs an end-to-end prospecting and outreach pipeline—or lets you stop after verification to export clean prospect lists:

1. **Train on your product (`train`)** — Crawls your website, learns your positioning, pricing, ICP, and objection handling, and writes local knowledge files (`sellbird.local.yaml`, `skills/product_knowledge.md`, `skills/competitive_intel.md`).
2. **Confirm signals (`signals`)** — Lets you explicitly approve which of the 29 buying signals to collect (free homepage/careers/tech checks vs. paid search-rank signals).
3. **Discover businesses (`discover`)** — Finds companies matching your ICP via OpenStreetMap (free, no account) or optional providers (TinyFish, DataForSEO, Serper, Scavio), showing cost estimates before spending.
4. **Profile & enrich (`profile` / `run`)** — Reads each company's website for confirmed signals, identifies decision-makers on the site, learns the company's email pattern, and verifies an address (Reoon, ZeroBounce, Hunter). Unverified addresses are marked `guess` and never emailed.
5. **Draft & approve (`outbox` / `dashboard`)** — Drafts tailored emails and follow-ups. By default (`require_approval: true`), nothing leaves without your explicit approval, and a deterministic pre-send gate checks merge tags, length, links, deliverability, and suppression lists.
6. **Send & handle replies (`run`)** — Sends via Gmail, Microsoft 365, SMTP, or Instantly within daily caps, warmup ramps, and recipient office hours, then classifies replies and drafts responses for review.

### Customizations Over Upstream Sellbird

Compared to upstream Sellbird `b9787e4`, Lead Extractor adds:

- **Expanded website training (`sellbird/trainer.py`)**:
  - Seeds `FallbackCrawler` with internal paths from `/sitemap.xml`.
  - Strips repeated site-wide boilerplate lines on large sites while preserving `/` and `/purchasePlans`.
  - Distills large crawls into a structured multi-batch digest when deduplicated site text exceeds single-prompt limits.
- **Virtualenv Codex resolution (`sellbird/codex.py`)**: Prefers a `codex` executable inside the active Python environment's `bin/` directory when present.
- **Separated prospect research templates (`templates/`)**: Provides standalone CSV templates for [client outlets](templates/client-candidates.csv) and [channel partners](templates/channel-partner-candidates.csv) alongside `.gitignore` rules for private reports and OAuth files.

---

## Prerequisites

- **Python 3.11 or newer** (Python 3.12+ recommended; on macOS, the built-in `python3` may be 3.9, so install Python 3.12+ via Homebrew if needed).
- **An AI CLI subscription** (no per-token LLM API key):
  - **Claude Pro / Max** with the Claude Code CLI signed in (`claude login`), **or**
  - **ChatGPT Plus / Pro / Business** with `@openai/codex@0.159.3` signed in (`codex login` on macOS/Linux; see [Codex setup](docs/codex.md)).
- **A sending mailbox** (Gmail / Google Workspace, Microsoft 365, SMTP, or Instantly) for outreach, ideally on a warmed secondary domain.
- **Optional API keys in `.env`**:
  - **Email verification** (strongly recommended for sending): Reoon (`REOON_API_KEY`), ZeroBounce (`ZEROBOUNCE_API_KEY`), and/or Hunter (`HUNTER_API_KEY`).
  - **Discovery beyond OpenStreetMap**: DataForSEO, Serper, Scavio, or TinyFish.
  - **Deep JS-rendered training crawls**: Cloudflare Browser Rendering (`CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`).

---

## Installation & Quick Start

Clone the repository, create a virtual environment, and install the package in editable mode:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
cp .env.example .env
```

If `python3` on macOS points to Python 3.9, use `python3.12 -m venv .venv` (or `python3.13`).

Next, configure your environment and launch the setup/dashboard:

```sh
# 1. Edit .env with your mailbox and optional verifier/discovery keys
$EDITOR .env

# 2. Run the interactive setup wizard (or train directly from a URL)
sellbird setup
sellbird train https://your-company.com

# 3. Confirm free signals to collect
sellbird signals --confirm free

# 4. Find businesses (defaults to free OpenStreetMap)
sellbird discover --estimate
sellbird discover

# 5. Open the local web dashboard and/or start the pipeline loop
sellbird dashboard
sellbird run
```

See [SELLBIRD.md](SELLBIRD.md) and [docs/docker.md](docs/docker.md) for Docker usage on Linux.

---

## How to Use Lead Extractor

### 1. Train on Your Product & Configure ICP

Run `sellbird train <url>` to crawl your site (up to 100 pages by default) and generate your local product profile:

```sh
sellbird train https://your-company.com
# Or use Codex explicitly:
sellbird train https://your-company.com --provider codex --model gpt-5.5
```

This writes `sellbird.local.yaml`, `skills/product_knowledge.md`, and `skills/competitive_intel.md` (all gitignored). Whenever `sellbird.local.yaml` exists, it overrides `sellbird.yaml`. Review the generated `product`, `product.offer`, `icp`, `channels.email`, and `compliance.postal_address` fields before outreach.

To enforce custom copy rules instead of the built-in email structure, point `writer.email_rules` in `sellbird.local.yaml` to a markdown file such as `skills/email_rules.md` (gitignored).

### 2. Confirm Signals & Discover Prospects

Review and approve signals before running discovery or profiling:

```sh
sellbird signals                       # View the 29-signal catalog
sellbird signals --confirm free        # Confirm all 26 free signals
sellbird signals --confirm SERP_RANK   # Opt into a paid signal explicitly
```

Search for matching businesses:

```sh
sellbird discover --providers          # List discovery providers and pricing
sellbird discover --estimate           # Estimate spend without running queries
sellbird discover                      # Run with OpenStreetMap (free)
sellbird discover --city "Austin, TX;Denver, CO" --limit 50
sellbird discover --provider serper --preset hiring
sellbird profile                       # Read discovered websites (free)
```

### 3. Work With Prospect CSVs (Research, Import, Export)

**Research templates:** Use separate CSVs for [client outlets](templates/client-candidates.csv) and [channel partners](templates/channel-partner-candidates.csv), and save populated files outside the repository (or in gitignored paths such as `Recaho-Prospects/`). Both templates use:

`Company name,Contact person name,Contact person phone no.,Contact person email,Country,What the company does,Source`

- Verify from public sources that the phone number and work email belong to the named person.
- Record hospitality operations for client outlets and relevant POS/payment/ERP/IT implementation or distribution experience for channel partners.
- Before importing a research CSV into Sellbird, rename or map the work email column header to `email`.

**Importing & exporting in Sellbird:**

```sh
sellbird import people.csv --dry-run   # Preview import counts
sellbird import people.csv             # Import and verify addresses (emails nobody)
sellbird export --out prospects.csv    # Export deliverable prospects (verified, risky)
sellbird export --all --out raw.csv    # Raw inspection export (not for outreach)
sellbird companies                     # Export company register with fit scores
```

### 4. Connect & Test Your Mailbox

Configure one primary provider in `.env` and `sellbird.local.yaml` (`gmail`, `microsoft`, `smtp`, or `instantly`), then test it without sending outreach:

```sh
sellbird gmail auth        # One-time Gmail OAuth (stores refresh token locally)
sellbird gmail test        # Verify Gmail connectivity without sending

sellbird microsoft auth    # One-time Microsoft 365 OAuth
sellbird microsoft test    # Verify Microsoft 365 connectivity

sellbird warmup            # Check SPF/DKIM/DMARC, domain age, and warmup readiness
```

Note that `sellbird gmail test` only confirms mailbox authorization; it does not confirm inbox placement or campaign readiness. You can also manage multiple sending inboxes with `sellbird inboxes list|connect|test|pause|resume|cap|use`.

### 5. Review, Approve, and Run Outreach

Open the web dashboard or use the CLI outbox to inspect drafts before anything sends:

```sh
sellbird dashboard             # Starts local UI on http://127.0.0.1:5555 with unlock token
sellbird dashboard --url       # Print the tokenized dashboard URL
sellbird outbox                # List drafts waiting for approval
sellbird outbox --approve ID   # Approve a single draft
sellbird run                   # Start the 15-minute heartbeat loop
```

Emergency & safety controls:

```sh
sellbird sending pause         # Immediately halt all outgoing mail
sellbird sending resume        # Resume sending
sellbird suppressions add example.com   # Block an address or domain permanently
sellbird status --check        # Inspect pipeline state and verify brain config
```

### 6. Connect Your Coding Agent (Optional MCP)

Expose read/drafting/status tools to Claude Code, Claude Desktop, or Codex:

```sh
sellbird connect               # Configure detected agents interactively
```

Your coding agent uses a restricted token (`data/agent-token`) and cannot approve emails, resume sending, start paid discovery, or change settings. See [docs/agent-app.md](docs/agent-app.md).

---

## CLI Command Reference

| Command | Purpose |
|---|---|
| `sellbird setup` | Interactive setup wizard |
| `sellbird train <url>` | Crawl a website and generate local product/ICP config |
| `sellbird signals` | Review, confirm, or reject buying signals |
| `sellbird discover` | Find businesses matching your ICP (`--providers`, `--estimate`, `--city`, `--preset`) |
| `sellbird profile` | Scrape discovered company websites for free signals |
| `sellbird import <file.csv>` | Import prospects from CSV and verify addresses |
| `sellbird export` | Export deliverable prospects to CSV (`--min-score`, `--status`, `--all`) |
| `sellbird companies` | Export full company register with fit scores and skip reasons |
| `sellbird dashboard` | Launch the local web UI (`127.0.0.1:5555`) |
| `sellbird outbox` | Review, approve, or reject queued emails |
| `sellbird run` | Start the autonomous pipeline heartbeat loop |
| `sellbird status [--check]` | Show pipeline status and validate brain configuration |
| `sellbird usage` | Show Claude/Codex quota and token usage |
| `sellbird gmail auth\|test` | Authorize and verify a Gmail mailbox |
| `sellbird microsoft auth\|test` | Authorize and verify a Microsoft 365 mailbox |
| `sellbird inboxes ...` | Manage additional sending inboxes |
| `sellbird warmup` | Check DNS records and mailbox warmup readiness |
| `sellbird precleared-key` | Obtain a free Precleared compliance-check key |
| `sellbird sending pause\|resume\|status` | Global kill switch for all outgoing email |
| `sellbird suppressions` | Manage the do-not-email address/domain list |
| `sellbird leads` / `mentions` / `social` | Manage inbound leads, brand mentions, and social drafts |
| `sellbird connect` | Register the Sellbird MCP server with local AI agents |

---

## Private Files & Safety Defaults

Keep these rules in mind when running or updating the repository:

- **Keep approval on during testing**: Maintain `channels.email.require_approval: true` until you have inspected drafts and verified deliverability on a test mailbox.
- **Never commit secrets or lead data**: `.env`, `data/` (SQLite DB, dashboard/agent tokens, OAuth tokens like `data/gmail_token.json`), `client_secret*.json`, `sellbird.local.yaml`, `skills/product_knowledge.md`, `skills/competitive_intel.md`, `skills/email_rules.md`, and local prospect CSVs are gitignored and must remain out of Git.
- **Localhost-only dashboard**: `sellbird dashboard` binds to loopback (`127.0.0.1`) and requires the bearer token stored in `data/dashboard-token`.

---

## Project Status (Updated 29 Dec 2026)

- **Repository scope:** This private repository tracks source code, docs, blank templates (`templates/`), and [`ANTIGRAVITY_HANDOVER.md`](ANTIGRAVITY_HANDOVER.md). All runtime state (`data/*.attempt`, `data/sellbird.db`, OAuth tokens, local config, and prospect spreadsheets) stays in the local workspace outside Git.
- **Outreach completed (16–29 Dec 2026):** **82** `.attempt` logs recorded (**79** prospect outreach emails across international channel partners, India direct clients, EDC/payment partners, and Mumbai direct clients, plus **3** delivery tests/trials).
- **Remaining / next up:** **30** researched Business Central partners ready for outreach when approved, plus **10** imported `guess` prospects in `data/sellbird.db` awaiting an email verification key (Reoon, ZeroBounce, or Hunter) for campaign sending.

---

## Documentation & Attribution

- **Upstream guide**: [SELLBIRD.md](SELLBIRD.md)
- **Detailed docs**: [Configuration & commands](docs/configuration.md) · [Signals & pipeline](docs/signals-and-pipeline.md) · [Approval & sending](docs/approval-and-sending.md) · [Dashboard & storage](docs/dashboard.md) · [Codex setup](docs/codex.md) · [Deliverability](docs/deliverability.md)
- **Operations handover**: [ANTIGRAVITY_HANDOVER.md](ANTIGRAVITY_HANDOVER.md)
- **License & notices**: Retains the upstream [AGPL-3.0-only license](LICENSE) and [copyright notices](NOTICE).
