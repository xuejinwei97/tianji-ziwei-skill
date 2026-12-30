# tianji-ziwei-skill

[![CI](https://github.com/xuejinwei97/tianji-ziwei-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/xuejinwei97/tianji-ziwei-skill/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6.svg)](./tsconfig.json)
[![Listed in Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/badge.svg)](https://github.com/Sagargupta16/awesome-mcp-servers)
[![Glama MCP Server](https://glama.ai/mcp/servers/xuejinwei97/tianji-ziwei-skill/badges/score.svg)](https://glama.ai/mcp/servers/xuejinwei97/tianji-ziwei-skill)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-xuejinwei97-tianji-ziwei-skill-f6c096cb/badge.svg)](https://www.tensorblock.co/mcp/servers/github-xuejinwei97-tianji-ziwei-skill-f6c096cb)

[中文文档](./README.md) | [English Web App](https://tianji-ziwei-a26.pages.dev/en/) | [2027 Forecast](https://tianji-ziwei-a26.pages.dev/en/2027/) | [繁體中文](https://tianji-ziwei-a26.pages.dev/zh-tw/) | [Daily SVG Badge](https://tianji-ziwei-a26.pages.dev/embed/) | [Afdian Support](https://afdian.com/a/tianjistudio) | [Pricing](https://tianji-ziwei-a26.pages.dev/en/pricing/) | [llms.txt](https://tianji-ziwei-a26.pages.dev/llms.txt)

> ⭐ Find this deterministic calendar/chart engine useful? Please **Star** the repo! You can also support development via [Afdian](https://afdian.com/a/tianjistudio) (sponsorship & AI reading credit packs).

A deterministic, strict-TypeScript **3-Layer Ziwei Doushu (紫微斗数) chart engine** and **Tianji Yangzhai (《天纪》阳宅) 64-hexagram lookup** CLI, SDK, **Zero-Install Remote Streamable HTTP MCP Server (Port 443)**, **A2A 1.0 Agent Endpoint**, **Zero-Dependency STDIO MCP Server**, **Native DeepSeek Harness (DSH / Cordis) Plugin**, and cross-agent Skill (compatible with **Cherry Studio, Claude Desktop, Claude Code, Cursor, Windsurf, LobeHub, Open WebUI, DeepChat, DeepSeek Harness, Cline, Codex, Antigravity, and OpenClaw**).

### Live Dynamic SVG Widget Preview (Auto-Updated Daily, Zero API Key)

[![Tianji Ziwei Daily Pillar (EN Light)](https://tianji-ziwei-a26.pages.dev/api/badge/daily.svg?lang=en&theme=light)](https://tianji-ziwei-a26.pages.dev/embed/)
[![Tianji Ziwei Daily Pillar (ZH Dark)](https://tianji-ziwei-a26.pages.dev/api/badge/daily.svg)](https://tianji-ziwei-a26.pages.dev/embed/)

> 🎨 Customize language (`en` / `zh-tw` / `zh-cn`) and theme (`dark` / `light`) for your GitHub Profile README at [tianji-ziwei-a26.pages.dev/embed/](https://tianji-ziwei-a26.pages.dev/embed/).

## 2027 Fire Goat (Ding Wei) Authoritative Almanac

- **Reference Table (Calendar, Four Transformations, Tai Sui & 1986–1991 China DST)**: [docs/2027-fire-goat-almanac-en.md](./docs/2027-fire-goat-almanac-en.md) · [中文版](./docs/2027-almanac-zh.md)
- **Live Interactive Tools**: [2027 Zodiac Ranking](https://tianji-ziwei-a26.pages.dev/en/2027-ranking/) · [2027 Tai Sui Clashing Signs](https://tianji-ziwei-a26.pages.dev/en/2027-tai-sui/) · [2027 Forecast](https://tianji-ziwei-a26.pages.dev/en/2027/) · [January 2027 Horoscope](https://tianji-ziwei-a26.pages.dev/en/2027/january/)

## Try Free Live Web Tools

Zero install, no sign-up required — instant browser-side deterministic charts & calculators in English, Traditional Chinese, and Simplified Chinese:

| Portal / Tool | What It Does | Free Live Link |
| --- | --- | --- |
| **English Interactive Chart** | 3-Layer Zi Wei Dou Shu chart & AI reading | [tianji-ziwei-a26.pages.dev/en/](https://tianji-ziwei-a26.pages.dev/en/) |
| **2027 Fire-Goat Forecast** | 2027 Ding-Wei annual Four Transformations focus | [tianji-ziwei-a26.pages.dev/en/2027/](https://tianji-ziwei-a26.pages.dev/en/2027/) |
| **Feng Shui 64-Hexagram** | Family role × room direction King Wen hexagram lookup | [tianji-ziwei-a26.pages.dev/en/fengshui/](https://tianji-ziwei-a26.pages.dev/en/fengshui/) |
| **繁體中文 (TW / HK / SG)** | 線上免費排盤、[2027 運勢](https://tianji-ziwei-a26.pages.dev/zh-tw/2027/)、[陽宅 64 卦](https://tianji-ziwei-a26.pages.dev/zh-tw/yangzhai/)、[雙人合盤](https://tianji-ziwei-a26.pages.dev/zh-tw/hepan/) | [tianji-ziwei-a26.pages.dev/zh-tw/](https://tianji-ziwei-a26.pages.dev/zh-tw/) |
| **简体中文主站** | 在线排盘、[2027 运势](https://tianji-ziwei-a26.pages.dev/2027/)、[阳宅 64 卦](https://tianji-ziwei-a26.pages.dev/yangzhai/)、[合盘](https://tianji-ziwei-a26.pages.dev/hepan/) | [tianji-ziwei-a26.pages.dev](https://tianji-ziwei-a26.pages.dev) |
| **Embed Studio & Public JSON API** | Daily SVG badges, Notion 2027 widget & zero-auth JSON API docs | [tianji-ziwei-a26.pages.dev/embed/](https://tianji-ziwei-a26.pages.dev/embed/) |

## Zero-Install Remote MCP (Streamable HTTP, Port 443)

Connect immediately with zero local installation, no API key, and no authentication required. Hosted over HTTPS port 443 using the MCP Streamable HTTP transport (zero-LLM deterministic computation exposing `analyze_ziwei_chart`, `analyze_yangzhai_hexagram`, and `get_2027_annual_focus`):

- **Remote MCP Endpoint**: `https://tianji-ziwei-a26.pages.dev/mcp` (`POST`, Streamable HTTP, Port 443, No Auth)
- **A2A v1.0 / v0.3 Endpoint**: `https://tianji-ziwei-a26.pages.dev/a2a` ([Agent Card](https://tianji-ziwei-a26.pages.dev/.well-known/agent-card.json))
- **Official MCP Registry**: `io.github.xuejinwei97/tianji-ziwei-skill`

### Cherry Studio / Cursor / Windsurf / LobeHub / Open WebUI

```json
{
  "mcpServers": {
    "tianji-ziwei": {
      "type": "streamable-http",
      "url": "https://tianji-ziwei-a26.pages.dev/mcp"
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http tianji-ziwei https://tianji-ziwei-a26.pages.dev/mcp
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "tianji-ziwei": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tianji-ziwei-a26.pages.dev/mcp"]
    }
  }
}
```

### Quick `curl` Verification

```bash
curl -sS -X POST "https://tianji-ziwei-a26.pages.dev/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_2027_annual_focus","arguments":{"birthYear":1995}}}'
```

## Zero-Auth Public JSON API (Port 443, CORS `*`, Zero-LLM)

Call deterministic Chinese lunar calendar, 2027 Ding-Wei (Fire Goat) annual profile, and zodiac compatibility endpoints directly from browsers, bots, or scripts with zero authentication and `Access-Control-Allow-Origin: *`:

- **2027 Lunar & Tai Sui Profile**: `GET https://tianji-ziwei-a26.pages.dev/api/v1/2027?birthDate=1994-06-15&lang=en` (supports `lang=en|zh-tw|zh-cn|ja`; handles Lunar New Year rollover, Gan-Zhi, NaYin, Tai Sui relation, and 2027 Four Transformations)
- **2027 Zodiac Compatibility**: `GET https://tianji-ziwei-a26.pages.dev/api/v1/compatibility?a=dragon&b=goat&lang=en` (supports all 12 zodiac slugs and `lang=en|zh-tw|zh-cn|ja`; returns deterministic 2027 score, partnership dynamics, and communication guardrails)
- **Machine-Readable Discovery**: [OpenAPI 3.1 (`openapi.json`)](https://tianji-ziwei-a26.pages.dev/openapi.json) · [RFC 9727 API Catalog (`/.well-known/api-catalog`)](https://tianji-ziwei-a26.pages.dev/.well-known/api-catalog) · [Interactive Docs & Embed Studio (`/embed/`)](https://tianji-ziwei-a26.pages.dev/embed/)

```bash
# 2027 Ding-Wei lunar profile, Tai Sui & Four Transformations JSON
curl -sS "https://tianji-ziwei-a26.pages.dev/api/v1/2027?birthDate=1994-06-15&lang=en"

# 2027 zodiac compatibility JSON (Dragon x Goat)
curl -sS "https://tianji-ziwei-a26.pages.dev/api/v1/compatibility?a=dragon&b=goat&lang=en"
```

## Glama MCP Server

`tianji-ziwei-skill` is listed on the [Glama MCP Server directory](https://glama.ai/mcp/servers/xuejinwei97/tianji-ziwei-skill) (and as a hosted [Glama MCP Connector](https://glama.ai/mcp/connectors/io.github.xuejinwei97/tianji-ziwei-skill)), so you can explore and try it before installing:

<a href="https://glama.ai/mcp/servers/xuejinwei97/tianji-ziwei-skill">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/xuejinwei97/tianji-ziwei-skill/badge" alt="Tianji Ziwei MCP server" />
</a>

Visit the [Glama MCP Server listing](https://glama.ai/mcp/servers/xuejinwei97/tianji-ziwei-skill) to:

- browse the server's tools and check its quality score
- test the server online using [MCP Inspector](https://glama.ai/mcp/inspector)

## Why Use This Skill?

LLMs frequently hallucinate Ziwei Doushu charts and Yangzhai hexagrams when computing mentally. `tianji-ziwei-skill` replaces guesswork with deterministic JSON:

- **Orthodox Lunar New Year Boundary (`yearDivide: 'normal'`, `horoscopeDivide: 'normal'`)**: Switches years on Lunar Jan 1 (正月初一), not Lichun (立春).
- **Calibrated 《紫微斗数全书》 Brightness Table**: Covers all 14 major stars plus 文昌, 文曲, 火星, 铃星, 擎羊, and 陀罗.
- **Strict Early-Zi (`0`, 00:00–00:59) vs Late-Zi (`12`, 23:00–23:59)**: Cleanly separates same-day early-Zi and next-day late-Zi (`dayDivide: 'forward'`).
- **China 1986–1991 Historical DST Detector**: Emits explicit `calendarWarnings` whenever a birth date falls inside Mainland China's historical DST windows.
- **Lossless 3-Layer Overlay**: Outputs all 12 palaces across **Natal × Decadal × Yearly** layers for any target year(s) (e.g. `2026,2027`), including empty-palace borrowed stars (`borrowedStars`) and multi-layer sihua `overlapHotspots`.
- **Deterministic 8×8 = 64 Yangzhai Hexagram Matrix**: Maps family role (upper trigram) × direction (lower trigram) to the exact King Wen hexagram, `isProperPosition`, and Ziwei earthly branch cross-reference (`正南=午宫`, etc.).

## Quickstart

```bash
# Install as an Agent Skill via skills.sh (Claude Code / Codex / Cursor / Antigravity / OpenClaw)
npx skills add xuejinwei97/tianji-ziwei-skill

# Or clone & build the CLI / TypeScript SDK
git clone https://github.com/xuejinwei97/tianji-ziwei-skill.git
cd tianji-ziwei-skill
npm install && npm run build

# 3-layer Ziwei chart for 2026 & 2027
node dist/cli.js chart --date 1997-01-21 --hour 6 --gender female --year 2026,2027

# Yangzhai 64-hexagram lookup
node dist/cli.js yangzhai --role 二女 --direction 正南
```

## MCP Server (Claude Desktop / Cursor / Windsurf / Cline)

Includes a **zero-extra-dependency STDIO MCP Server** (JSON-RPC 2.0, protocol `2024-11-05`) exposing 2 local deterministic read-only tools:

- `ziwei_chart`: Lossless 3-layer Ziwei Doushu overlay (`date`, `hour` or `clockHour`, `gender`, `years`, optional `calendar: "solar" | "lunar"`) with Lunar New Year rollover, Early/Late Zi separation, China 1986–1991 DST warnings, calibrated brightness, borrowed stars, and overlap hotspots.
- `yangzhai_hexagram`: Deterministic 《天纪》 Yangzhai 64-hexagram lookup (`role`, `direction`) with proper-position status and Ziwei earthly-branch cross-reference.

### Option A: Zero-Login via GitHub `npx`

```json
{
  "mcpServers": {
    "tianji-ziwei": {
      "command": "npx",
      "args": ["-y", "-p", "github:xuejinwei97/tianji-ziwei-skill", "tianji-ziwei-mcp"]
    }
  }
}
```

### Option B: Local Build (`node dist/mcp.js`)

```json
{
  "mcpServers": {
    "tianji-ziwei": {
      "command": "node",
      "args": ["/absolute/path/to/tianji-ziwei-skill/dist/mcp.js"]
    }
  }
}
```

## DeepSeek Harness (DSH / Cordis) Native Plugin

Declares `dsh.bundle.patch` ([`cordis.patch.yml`](./cordis.patch.yml)) and ships a zero-extra-runtime-dependency Cordis plugin adapter (`src/dsh-plugin.ts`, exported at `tianji-ziwei-skill/dsh-plugin`) that registers `ziwei_chart`, `yangzhai_hexagram`, and the bundled `SKILL.md` directly into DSH:

```bash
dsh plugin --profile web add "github:xuejinwei97/tianji-ziwei-skill"
```

Restart `dsh --profile web` after installation, or mount it programmatically in any Cordis host:

```ts
import { apply } from 'tianji-ziwei-skill/dsh-plugin';

apply(ctx, { compactOutput: true, registerSkill: true });
```

## Agent Skill Integration

Install into your agent skills directory so Claude Code, Codex, Cursor, Antigravity, or OpenClaw automatically loads [`SKILL.md`](./SKILL.md):

```bash
git clone https://github.com/xuejinwei97/tianji-ziwei-skill.git ~/.agents/skills/tianji-ziwei
cd ~/.agents/skills/tianji-ziwei && npm install && npm run build
```

## Embed Dynamic Daily Pillar Badge & Notion 2027 Widget

### 1. GitHub Profile README Daily Pillar SVG Badge

Display the live daily Chinese Heavenly Stem & Earthly Branch pillar, solar term, and dominant Five Element as a deterministic SVG widget—no API key required, updated daily, with `?lang=zh-cn|zh-tw|en` and `?theme=dark|light`. Interactive configurator: [tianji-ziwei-a26.pages.dev/embed/](https://tianji-ziwei-a26.pages.dev/embed/).

```markdown
<!-- English, Dark theme -->
[![Tianji Ziwei Daily Pillar](https://tianji-ziwei-a26.pages.dev/api/badge/daily.svg?lang=en)](https://tianji-ziwei-a26.pages.dev/embed/)

<!-- Default (Simplified Chinese, Dark theme) -->
[![Tianji Ziwei Daily Pillar](https://tianji-ziwei-a26.pages.dev/api/badge/daily.svg)](https://tianji-ziwei-a26.pages.dev/embed/)
```

### 2. Notion / Blog Interactive 2027 Widget (`/embed/2027-widget/`)

Zero-dependency interactive 2027 Chinese lunar zodiac & Tai Sui lookup widget built for Notion pages, dashboards, and blogs (`theme=dark|light`, `lang=en|zh-tw|zh-cn|ja`):

- **Notion one-step embed**: Type `/embed` in any Notion page and paste `https://tianji-ziwei-a26.pages.dev/embed/2027-widget/?theme=dark&lang=en`.
- **Blog / HTML `<iframe>` embed**:

```html
<iframe
  src="https://tianji-ziwei-a26.pages.dev/embed/2027-widget/?theme=dark&lang=en"
  width="100%"
  height="360"
  style="border:0;border-radius:16px;overflow:hidden;"
  loading="lazy"
  title="Tianji Ziwei 2027 Interactive Widget"
></iframe>
```

## Live Web Tools & 5-Language Global Matrix (1,509 Sitemap URLs)

| Language / Category | Tool | URL |
| --- | --- | --- |
| **English** | Zi Wei Dou Shu Interactive Chart & Reading | https://tianji-ziwei-a26.pages.dev/en/ |
| **English** | 2027 Ding-Wei (Fire Goat) Yearly Forecast | https://tianji-ziwei-a26.pages.dev/en/2027/ |
| **English** | Feng Shui / Yangzhai 64-Hexagram Lookup | https://tianji-ziwei-a26.pages.dev/en/fengshui/ |
| **日本語 (Japanese)** | 天紀・紫微斗数 2027年無料計算・陽宅64卦ハブ | https://tianji-ziwei-a26.pages.dev/ja/ |
| **日本語 (Japanese)** | 2027年（丁未）十二支・年運計算 | https://tianji-ziwei-a26.pages.dev/ja/2027/ |
| **日本語 (Japanese)** | 陽宅64卦・間取り方位診断 | https://tianji-ziwei-a26.pages.dev/ja/fengshui/ |
| **한국어 (Korean)** | 천기·자미두수 2027 정미년 무료 운세 & 양택 64괘 허브 | https://tianji-ziwei-a26.pages.dev/ko/ |
| **한국어 (Korean)** | 2027 정미년 12띠 무료 운세 계산 | https://tianji-ziwei-a26.pages.dev/ko/2027/ |
| **한국어 (Korean)** | 양택 64괘 풍수 방위 진단 | https://tianji-ziwei-a26.pages.dev/ko/fengshui/ |
| **Traditional Chinese (繁體中文)** | 線上免費紫微排盤 | https://tianji-ziwei-a26.pages.dev/zh-tw/ |
| **Traditional Chinese (繁體中文)** | 2027 丁未年流年運勢速測 | https://tianji-ziwei-a26.pages.dev/zh-tw/2027/ |
| **Traditional Chinese (繁體中文)** | 《天紀》陽宅 64 卦方位自測 | https://tianji-ziwei-a26.pages.dev/zh-tw/yangzhai/ |
| **Traditional Chinese (繁體中文)** | 2027 紫微雙人合盤速測 | https://tianji-ziwei-a26.pages.dev/zh-tw/hepan/ |
| **Simplified Chinese (简体中文)** | 在线交互排盘与解盘 | https://tianji-ziwei-a26.pages.dev |
| **Simplified Chinese (简体中文)** | 2027 丁未年紫微运势签速测 | https://tianji-ziwei-a26.pages.dev/2027/ |
| **Simplified Chinese (简体中文)** | 《天纪》阳宅 64 卦方位自测 | https://tianji-ziwei-a26.pages.dev/yangzhai/ |
| **Simplified Chinese (简体中文)** | 2027 紫微双人合盘速测 | https://tianji-ziwei-a26.pages.dev/hepan/ |
| **Simplified Chinese (简体中文)** | 紫微星曜与格局百科 | https://tianji-ziwei-a26.pages.dev/baike/ |
| **Developer & GEO** | Widget, Public JSON API & SVG Badge Studio | https://tianji-ziwei-a26.pages.dev/embed/ |
| **Developer & GEO** | OpenAPI 3.1 Spec & RFC 9727 API Catalog | https://tianji-ziwei-a26.pages.dev/.well-known/api-catalog |
| **Developer & GEO** | Machine-Readable Reference (`llms.txt`) | https://tianji-ziwei-a26.pages.dev/llms.txt |

## Contact

- **Official Email**: [jinwei.xue1112@gmail.com](mailto:jinwei.xue1112@gmail.com)
- **GitHub Issues**: https://github.com/xuejinwei97/tianji-ziwei-skill/issues

## License

[MIT](./LICENSE) © 2026 xuejinwei97
