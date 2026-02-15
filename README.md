# Lead Gen System

AI-powered lead scraping, qualification, and scoring system. Scrape thousands of leads from any industry, enrich them with emails and social data, then score and rank them by likelihood to buy.

Built to run with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) as the orchestration layer.

## Architecture

This system uses a 3-layer architecture:

1. **Directives** (`directives/`) -- Markdown SOPs that define what to do
2. **Orchestration** -- Claude Code reads directives, makes decisions, calls scripts
3. **Execution** (`execution/`) -- Deterministic Python scripts that do the work

The AI handles decision-making. The scripts handle deterministic execution. This keeps error rates low even across multi-step workflows.

## What It Does

### 1. Lead Scraping
Scrape leads from any industry/location using Apify. Supports parallel geographic partitioning for 3-4x faster scraping on large jobs (1000+ leads) at no extra cost.

### 2. Email Enrichment
Find missing emails using AnyMailFinder. Auto-selects bulk API (200+ leads) or concurrent API (<200 leads) for optimal speed.

### 3. Lead Qualification & Scoring
Two-phase system:
- **Phase 1**: Classify leads as qualified/not-qualified using deterministic rules + Claude Haiku batch classification (~$0.10)
- **Phase 2**: Enrich with website scraping, LinkedIn profiles, Instagram profiles, then score on a 100-point rubric (~$1.50-2.00)

Leads are scored across 6 categories (website need, social media gap, chatbot/booking gap, decision maker role, company size, location) and tiered as HOT/WARM/COLD.

## Prerequisites

- Python 3.10+
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- API accounts (see below)

## Setup

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/lead-gen-system.git
cd lead-gen-system
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure API keys
```bash
cp .env.example .env
# Edit .env and fill in your API keys
```

### 4. Set up Google Sheets OAuth

You need a `credentials.json` file for Google Sheets access:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select an existing one)
3. Enable the **Google Sheets API** and **Google Drive API**
4. Go to **Credentials** > **Create Credentials** > **OAuth 2.0 Client ID**
5. Choose **Desktop App** as the application type
6. Download the JSON file and save it as `credentials.json` in the project root
7. On first run, the script will open a browser window for OAuth consent -- this creates `token.json` automatically

### 5. Launch Claude Code
```bash
cd lead-gen-system
claude
```

Claude Code will read `CLAUDE.md` and understand the directive/execution architecture automatically.

## Usage

### Scrape Leads

Tell Claude Code what you need:

```
"Scrape 500 plumbers in Texas"
"Scrape 2000 dentists across the United States"
"Scrape 100 SaaS companies in New York"
```

Claude will follow `directives/scrape_leads.md`:
1. Run a test scrape (25 leads) to verify industry match
2. Run the full scrape (parallel if 1000+)
3. Upload to Google Sheets
4. Enrich missing emails

Or run scripts directly:

```bash
# Small scrape
python3 execution/scrape_apify.py --query "Plumber" --location "Texas" --max_items 500 --no-email-filter

# Large parallel scrape
python3 execution/scrape_apify_parallel.py --query "Dentist" --location "United States" --total_count 2000 --strategy regions --no-email-filter

# Upload to Google Sheets
python3 execution/update_sheet.py .tmp/leads_20250101_120000.json --sheet_name "My Leads"

# Enrich emails
python3 execution/enrich_emails.py "https://docs.google.com/spreadsheets/d/SHEET_ID/edit"
```

### Qualify & Score Leads

```
"Qualify and score the leads in this sheet: [URL]"
"Run phase 1 on this sheet to filter qualified leads"
"Score the qualified leads in this sheet"
```

Or run directly:

```bash
# Phase 1: Classify (fast, ~$0.10)
python3 execution/qualify_and_rank_leads.py --sheet_url "SHEET_URL" --phase 1

# Phase 2: Enrich + score (~$1.50-2.00)
python3 execution/qualify_and_rank_leads.py --sheet_url "SHEET_URL" --phase 2

# Both phases
python3 execution/qualify_and_rank_leads.py --sheet_url "SHEET_URL" --phase both

# Dry run on 10 rows
python3 execution/qualify_and_rank_leads.py --sheet_url "SHEET_URL" --phase both --start_row 2 --end_row 11 --dry_run
```

## API Accounts Needed

| Service | Purpose | Sign Up |
|---------|---------|---------|
| Anthropic | Lead classification + website analysis (Claude Haiku) | [console.anthropic.com](https://console.anthropic.com/) |
| Apify | Lead scraping (code_crafter/leads-finder actor) | [apify.com](https://apify.com/) |
| AnyMailFinder | Email enrichment | [anymailfinder.com](https://anymailfinder.com/) |
| Bright Data | LinkedIn + Instagram profile data | [brightdata.com](https://brightdata.com/) |
| Google Cloud | Sheets API for storing results | [console.cloud.google.com](https://console.cloud.google.com/) |

**Optional:** [OpenRouter](https://openrouter.ai/) as a fallback for Claude API calls.

## Cost Estimates

| Operation | Cost |
|-----------|------|
| Scrape 100 leads (Apify) | ~$1.50-2.00 |
| Email enrichment (AnyMailFinder) | ~$0.50 per 100 leads |
| Phase 1 qualification (Claude Haiku) | ~$0.10 |
| Phase 2 enrichment (websites + Bright Data) | ~$1.50-2.00 |
| **Total per 100 leads (scrape + qualify)** | **~$3.50-5.00** |

## File Structure

```
lead-gen-system/
├── README.md                     # This file
├── CLAUDE.md                     # Agent instructions (3-layer architecture)
├── .env.example                  # Template for API keys
├── .gitignore                    # Excludes secrets and temp files
├── requirements.txt              # Python dependencies
├── directives/
│   ├── scrape_leads.md           # Lead scraping SOP
│   └── qualify_and_rank_leads.md # Lead qualification SOP
├── execution/
│   ├── scrape_apify.py           # Single lead scraper
│   ├── scrape_apify_parallel.py  # Parallel lead scraper (1000+)
│   ├── update_sheet.py           # Google Sheets uploader
│   ├── enrich_emails.py          # Email enrichment (AnyMailFinder)
│   ├── qualify_and_rank_leads.py # Lead qualification + scoring
│   └── read_sheet.py             # Read from Google Sheets
└── .tmp/                         # Created at runtime (gitignored)
```

## License

MIT
