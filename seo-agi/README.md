# seo-agi -- The Beefy SEO Skill

Claude Code skill for Generative Engine Optimization. Writes pages that rank on Google AND get cited by LLMs (ChatGPT, Perplexity, Claude, Gemini).

Not a generic SEO prompt. This is a framework that enforces:
- **500-token chunk architecture** optimized for Google AI retrieval and LLM citation
- **The Reddit Test** -- would a knowledgeable practitioner upvote this, or call it AI slop?
- **Verification tags** -- `{{VERIFY}}`, `{{RESEARCH NEEDED}}`, `{{SOURCE NEEDED}}` for every claim
- **"Not For You" blocks** -- honest sections competitors would never publish
- **Information gain** -- content that can't be found by reading the top 10 Google results
- **Real HTML tables** -- never bullet-point simulations
- **7 Google AI Search signals** -- Gecko, Jetstream, BM25, PCTR, Freshness, Boost/Bury
- **SEAT signals** -- Semantic + E-E-A-T + Entity/Knowledge Graph optimization
- **Live competitive data** from DataForSEO, Google Search Console, Ahrefs MCP, SEMRush MCP

## Install

### Claude Code

```bash
claude install-skill gbessoni/seo-agi
```

### OpenClaw

Add to your `.claude/settings.json`:

```json
{
  "skills": ["gbessoni/seo-agi"]
}
```

Or clone directly:

```bash
git clone https://github.com/gbessoni/seo-agi.git ~/.claude/skills/seo-agi
```

## Configure (optional but recommended)

```bash
mkdir -p ~/.config/seo-agi
cat > ~/.config/seo-agi/.env << 'EOF'
# DataForSEO (sign up at dataforseo.com -- $0.01 per SERP query)
DATAFORSEO_LOGIN=your_login
DATAFORSEO_PASSWORD=your_password

# Google Search Console (optional)
GSC_SERVICE_ACCOUNT_PATH=/path/to/service-account.json
EOF
```

**No API keys?** The skill still works. It falls back to:
1. Ahrefs MCP tools (if connected)
2. SEMRush MCP tools (if connected)
3. WebSearch as last resort

With API keys, you get live SERP analysis, competitor content parsing, keyword volumes, and PAA data that feed directly into the writing framework.

## Usage

```
Write a beefy SEO page for "airport parking JFK"
```

```
Rewrite this page for SEO: https://example.com/parking
```

```
Create 5 location pages for "car detailing" in NYC, LA, Chicago, Miami, Houston
```

```
Research "best project management tools" -- just the data
```

## What makes this different

Most SEO skills generate generic content that reads like the first page of Google rewritten. This one:

1. **Pulls real competitive data** before writing (SERP results, competitor word counts, heading structures, PAA questions, keyword volumes)
2. **Structures content for AI retrieval** -- 500-token chunks that Google's AI and LLMs can extract, summarize, and cite
3. **Enforces quality gates** -- Reddit Test, Prove-It Details, Information Gain Test, Not For You block
4. **Tags every claim** -- `{{VERIFY: Garage daily rate $20 | County Parking Rates PDF}}` so human editors know what to check
5. **Optimizes for GEO** -- Generative Engine Optimization, not just traditional SEO. Pages that get cited by ChatGPT, Perplexity, and Claude, not just ranked by Google.

## The framework is a living document

The SKILL.md gets updated weekly with new vertical-specific instructions, quality gates, and optimization patterns. The data layer (scripts/) provides the competitive intelligence. Together they produce pages that a knowledgeable practitioner would upvote, not dismiss.

## Testing

```bash
# Unit tests (no API keys needed)
python3 tests/test_env.py
python3 tests/test_serp_analyze.py
python3 tests/test_dataforseo.py

# Mock mode (uses fixture data, runs full pipeline)
python3 scripts/research.py "airport parking JFK" --mock --output=compact
```

## License

MIT
