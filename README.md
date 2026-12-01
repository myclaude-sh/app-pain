# App Pain

[![Available on MyClaude](https://myclaude.sh/badge/available.svg)](https://myclaude.sh/p/app-pain)

Mine app-store reviews of any iOS/Android/macOS/WordPress/Chrome app into ranked pain-point clusters with evidence quotes. No API key needed.

| | |
|---|---|
| **Category** | skills |
| **Version** | 1.0.4 |
| **Author** | [@hawkmill](https://myclaude.sh/u/hawkmill) |
| **License** | MIT |
| **Price** | Free |

## Installation

### Via MyClaude CLI
```bash
myclaude install app-pain
```

### Via Vercel Skills
```bash
npx skills add myclaude-sh/app-pain
```

### Via Claude Code Plugin System
```
/plugin marketplace add myclaude-sh/registry
/plugin install app-pain@myclaude-sh
```

## About

# App Pain — Agent Skill for app-store pain-point mining

Mine the negative reviews of **iOS, Android and macOS apps, WordPress plugins and Chrome extensions** into structured pain points — share %, severity, verbatim evidence — and compare competitors side by side. Works with Claude Code, Cursor, Codex CLI, Gemini CLI, OpenCode and any agent that reads `SKILL.md` and can run shell commands.

**Keywords**: app store reviews · review mining · competitor analysis · pain points · Claude skills · Cursor · Codex · ASO intelligence

Backed by the App Pain API over MCP. **No API key needed** to start: the keyless allowance includes unlimited cached results (124 popular apps pre-analyzed) plus a few new analyses per day.

## Example prompts

- *"What do users hate most about Duolingo, and is it getting better?"*
- *"Compare the top 4 habit tracker apps' pain points and find a product gap."*
- *"Mine the 1-star reviews of this Android app id and cluster the complaints."*

## What you get

| Tool | What it returns |
|---|---|
| `search_apps` | Android / iOS / macOS / WordPress / Chrome app IDs from a name |
| `mine_app_pain_points` | Clustered pain points: title, share % of negatives, severity 1–5, verbatim quotes |
| `get_app_reviews` | Raw reviews, 50 per page — verify every claim against the source |
| `get_pain_trend` | How complaints drift over time per app |
| `get_app_details` | Rating history and version info |

## A typical report

One comparison table (negative-review rate, each app's top pain point with share % and severity), then per-app sections with the most striking quote, a "common complaints" section across apps, and the findings unique to each app. Sample notes at the end so you know what was measured.

## Requirements

`curl` and `python3` — pre-installed on macOS and Linux; on Windows use WSL or Git Bash. Nothing else to install.

## Free tier

| | Keyless | Free key | Paid |
|---|---|---|---|
| Cached results | unlimited | unlimited | unlimited |
| New (cold) analyses | few/day | 30/mo + 10 bonus (after a 14-day Starter trial) | more |
| Get it | nothing to do | [Free key](https://hawkmill.com/#get-key) | [Paid plans](https://hawkmill.com/#pricing) |

## Need more analyses?

The skill is free and stays free — you only ever pay the App Pain API for more *new* (uncached) analyses, never for the skill. Cached results are unlimited on every tier including keyless.

- **Free key** → https://hawkmill.com/#get-key — 14-day Starter trial, then 30 cold analyses/month + 10 bonus
- **Paid plans** → https://hawkmill.com/#pricing — Starter / Pro, monthly or yearly, higher cold-analysis quotas and the `refresh` parameter

Register once, then send the key as an `x-api-key` header on the calls above (or set `APP_PAIN_API_KEY` and add `-H "x-api-key: $APP_PAIN_API_KEY"` to your curl).

Optional env: `APP_PAIN_API_KEY` (your key), `APP_PAIN_PROXY` (only if your network needs it), `APP_PAIN_MCP_URL` (override endpoint).

## Links

- API docs: https://hawkmill.com/docs
- MCP endpoint: `https://hawkmill.com/mcp`
- Official MCP Registry: `io.github.hawkmill/app-pain-api`
- Source: https://github.com/hawkmill/app-pain-skill (MIT)

## License

MIT


## Tags

`app-reviews` `market-research` `competitive-intelligence` `app-store` `claude-code` `skill`

---

*Published on [MyClaude Marketplace](https://myclaude.sh/p/app-pain) — the curated marketplace for the Claude Code ecosystem.*

*This repository is automatically mirrored from MyClaude. To publish updates, use `myclaude publish`.*
