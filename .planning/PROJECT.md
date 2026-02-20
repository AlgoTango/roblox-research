# Roblox Idea Generator

## What This Is

A local-first web application that helps Roblox developers discover game opportunities through data-driven trend analysis, competitive intelligence, and AI-powered research. It combines real-time Roblox platform data, social media signals, and analytics into a unified research hub — then generates detailed, actionable game specs that can be fed directly to Claude Code or other AI agents to build new Roblox games.

## Core Value

Developers can identify high-opportunity game concepts backed by real market data and generate Roblox-native build specs that an AI agent can execute — eliminating the gap between "what should I build?" and "here's the full blueprint."

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Trend dashboard with auto-updating Roblox game data (player counts, visits, likes, trending scores)
- [ ] Browse → Research → Generate pipeline for deep-diving into game opportunities
- [ ] Genre Opportunity Scoring — score genres by saturation, growth trajectory, competition density, and entry difficulty
- [ ] Cultural Moment Radar — correlate social media trends (Reddit, YouTube, Twitter/X, TikTok) with Roblox engagement spikes
- [ ] Competitor Teardown reports — full breakdown of any game's core loop, monetization strategy, retention hooks, player sentiment, and exploitable weak points
- [ ] Dual-mode spec generation: quick idea briefs AND detailed Roblox-native build specs
- [ ] Detailed markdown spec output with Luau code architecture, Roblox service patterns (DataStore, MarketplaceService, etc.), asset lists, and game pass/dev product strategies
- [ ] Claude Code CLI integration — webapp orchestrates `claude -p` commands using the user's subscription
- [ ] MCP integration layer — backend connects to 12+ MCP servers for data gathering (Brave Search, Playwright, Reddit, YouTube, Roblox Open Cloud, etc.)
- [ ] Device-genre pairing intelligence — surface which game types perform best on mobile vs PC vs console vs VR
- [ ] Local encrypted storage for user settings and research history
- [ ] SQLite database for persisting scraped game data, trend snapshots, and research artifacts

### Out of Scope

- OAuth with claude.ai — Anthropic banned subscription OAuth in third-party apps (Feb 2026). Using Claude Code CLI wrapper instead.
- Separate Anthropic API key billing — user wants to leverage existing Claude Code subscription, not pay per-token API usage
- Public hosting / multi-tenant SaaS — local-first tool, possibly shareable later but not a hosted service
- Real-time collaborative features — single-user tool
- Mobile app — web-first, desktop browser
- In-app Roblox Studio integration — specs are exported as markdown files, not injected into Studio directly (though Roblox Studio MCP is available for future integration)

## Context

### Roblox Platform (2025-2026)
- 151.5M peak DAU (Q3 2025), 127M average DAU
- Creator payouts exceeded $1.5B in 2025 (up from $923M in 2024)
- 4M+ active developers contributing to published experiences
- Top 1,000 creators averaged $1.3M annually
- Users 13+ grew from 40M to 101M between Q3 2023 and Q3 2025 — older users bring higher ARPU and demand for more complex games

### Ecosystem Gaps This Tool Fills
1. **No pre-launch market research tool** — all existing analytics are backwards-looking (RoMonitor, Rotrends, UGC Insight track existing games, not opportunities)
2. **No genre-level opportunity scoring** — tools show what's popular but don't assess market saturation or entry difficulty
3. **No mechanic-level analysis** — existing tools track CCU/visits but not which specific mechanics correlate with engagement
4. **No cross-platform trend correlation** — no tool connects social media cultural moments with Roblox engagement
5. **No programmatic chart access** — Roblox removed the public games list API; community workaround is Rolimons API
6. **No keyword/search intent data** — Roblox's internal search data is not exposed to developers

### Data Sources Available
- **Roblox Public API**: `games.roblox.com/v1/games?universeIds=...` (game details, player counts, visits, likes — no auth)
- **Rolimons API**: `api.rolimons.com/games/v1/gamelist` (ranked game lists — 1 req/min rate limit)
- **Roblox Charts**: `roblox.com/charts` (Top Playing, Trending, Top Rated, Top Earning, Up-and-Coming — web scraping required)
- **Rotrends**: 100K+ games with daily trending data, estimated revenue, keyword analysis
- **UGC Insight**: Genre intelligence, chart rankings, daily picks, engagement metrics
- **Reddit**: r/roblox (2.6M members), r/robloxgamedev (132K), r/RobloxDev (220K)
- **YouTube**: Roblox gaming content creators, trend review videos
- **Roblox DevForum**: Developer discussions, tool announcements, community sentiment

### Competitive Landscape
- **Ludo.ai** — AI-powered game research tool with "Top Charts Blender" and market analysis. Generic (not Roblox-specific). SaaS pricing.
- **Rotrends** — Roblox analytics platform. Data-focused, no AI research layer, no spec generation.
- **UGC Insight** — Roblox market intelligence. Similar to Rotrends, free, no AI layer.
- **RoMonitor Stats** — Browser extension overlaying analytics on Roblox pages. No ideation features.
- **Perchance Roblox generators** — Random idea generators with no data backing. Toy-level.

### MCP Stack (Researched & Validated)

**Core (Free, No API Keys)**
| MCP Server | Purpose |
|---|---|
| Anthropic Filesystem | Read/write research markdown files |
| Anthropic SQLite | Local game database |
| Anthropic Memory | Persistent cross-session knowledge graph |
| Anthropic Fetch | One-shot URL fetching |
| Microsoft Playwright | Full JS-rendered page scraping (Roblox pages, DevForum) |
| Context7 | Accurate library docs during development |
| Sequential Thinking | Complex multi-step research orchestration |

**Search Layer (Freemium)**
| MCP Server | Cost | Purpose |
|---|---|---|
| Brave Search | Free (2K req/month) | Primary web search |
| Tavily | Free tier | Deep research synthesis |
| YouTube Transcript | Free (no API key) | Extract video content as text |

**Social Intelligence (Free Dev Credentials)**
| MCP Server | Cost | Purpose |
|---|---|---|
| mcp-server-reddit | Free Reddit dev account | r/roblox community data |
| YouTube Data API MCP | Free Google quota | Trending game video discovery |

**Roblox-Specific**
| MCP Server | Cost | Purpose |
|---|---|---|
| Roblox Open Cloud API (custom MCP wrapper) | Free | Live game stats, publisher data |
| Official Roblox Studio MCP | Free | Future: direct Studio integration |

**Scale-Up Options (Paid, When Needed)**
| MCP Server | Cost | Trigger |
|---|---|---|
| Firecrawl | $19/month | Bulk crawling, JS-heavy sites |
| Bright Data | Usage-based (5K free/month) | Anti-bot bypass, geo-targeting |
| Exa AI | Paid | Semantic/neural search |
| Apify | Usage-based | Pre-built platform scrapers |

## Constraints

- **Auth**: Claude Code CLI wrapper only — `claude -p "prompt" --output-format json` for programmatic access. No direct API key, no OAuth.
- **Rate Limits**: Rolimons API at 1 req/min. Brave Search at 2K req/month (free tier). Reddit at ~60 req/min.
- **Data Freshness**: Roblox has no push/webhook API for game data. Polling required. Dashboard updates depend on scraping frequency.
- **Platform Risk**: Anthropic could restrict CLI usage in third-party wrappers in the future. Architecture should be auth-method-agnostic to allow swapping to BYOK API key if needed.
- **Local-First**: All data stored locally. No cloud services required. Must work offline for cached data (live research requires internet).

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Claude Code CLI wrapper over OAuth | Anthropic banned subscription OAuth in third-party apps (Feb 2026). CLI is official tool, still works. | — Pending |
| BYOK API key as fallback architecture | Platform risk mitigation — if CLI gets restricted, can swap to API key auth | — Pending |
| Next.js + Node.js backend | Best ecosystem for local webapp with CLI orchestration, MCP integration, and future shareability | — Pending |
| SQLite over PostgreSQL | Single-user local app — SQLite is zero-config, file-based, sufficient for this scale | — Pending |
| MCP-first data architecture | All external data access through MCP servers — makes the system extensible and allows Claude to call tools directly | — Pending |
| Dual output modes (brief + full spec) | Users need quick brainstorming AND deep build specs at different stages of the research pipeline | — Pending |

---
*Last updated: 2026-02-20 after initialization*
