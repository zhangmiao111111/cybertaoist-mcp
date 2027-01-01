# CyberTaoist MCP Server

Remote, stateless **Model Context Protocol (MCP)** server for deterministic traditional Chinese calendar, 24 Solar Terms (1900–2050), True Solar Time (longitude + Equation of Time), and Four Pillars (BaZi) natal chart calculations — powered by [CyberTaoist](https://cybertaoist.com).

- **Remote Endpoint (Streamable HTTP):** `https://cybertaoist.com/api/mcp`
- **Authentication:** None required (read-only, stateless, no personal data stored)
- **Interactive Web Calculator:** [cybertaoist.com/bazi](https://cybertaoist.com/bazi?utm_source=github&utm_medium=mcp&utm_campaign=cybertaoist_mcp)
- **Open Solar-Year Dataset (1900–2100 CC0):** [cybertaoist.com/bazi/data/solar-year-boundaries](https://cybertaoist.com/bazi/data/solar-year-boundaries)
- **Privacy Policy:** [cybertaoist.com/legal/privacy](https://cybertaoist.com/legal/privacy) · **Support:** [cybertaoist.com/legal/plugin-support](https://cybertaoist.com/legal/plugin-support)

## Tools

All four tools are read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`):

| Tool | Description |
|---|---|
| `calculate_true_solar_time` | Converts local civil date/time, longitude, and effective UTC offset (including DST) into approximate True Solar Time with day-rollover handling. |
| `calculate_bazi_chart` | Computes traditional Four Pillars (Year/Month/Day/Hour), Day Master, Li Chun solar-year boundary, and weighted Five Elements. Supports date-only provisional charts when birth time is unknown. |
| `get_chinese_calendar_day` | Returns lunisolar date, Heavenly Stems & Earthly Branches, active Solar Term, Day Officer, and 28 Mansions for 1950–2050. |
| `list_solar_terms` | Lists all 24 Chinese Solar Terms with exact UTC+08:00 timestamps for any Gregorian year from 1900 to 2050. |

## Quick Connect

### Generic MCP Client (`mcp.json`)

```json
{
  "mcpServers": {
    "cybertaoist": {
      "type": "streamable-http",
      "url": "https://cybertaoist.com/api/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http cybertaoist https://cybertaoist.com/api/mcp
```

### ChatGPT / Codex / Cursor / Windsurf

Add `https://cybertaoist.com/api/mcp` as a remote Streamable HTTP MCP server (no API key or OAuth required).

## Glama MCP Directory & Online Testing

[![CyberTaoist MCP Server](https://glama.ai/mcp/connectors/io.github.zhangmiao111111/cybertaoist-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.zhangmiao111111/cybertaoist-mcp)

View the verified [CyberTaoist listing on Glama](https://glama.ai/mcp/connectors/io.github.zhangmiao111111/cybertaoist-mcp) to:

- Browse all exposed MCP tools and inspect the connector quality score
- Test `https://cybertaoist.com/api/mcp` directly in your browser with [MCP Inspector](https://glama.ai/mcp/inspector)

## Related Open-Source Repositories

- [zhangmiao111111/true-solar-time-bazi](https://github.com/zhangmiao111111/true-solar-time-bazi) — Zero-dependency MIT TypeScript True Solar Time converter
- [zhangmiao111111/chinese-solar-year-boundaries](https://github.com/zhangmiao111111/chinese-solar-year-boundaries) — 201-year CC0 Li Chun vs. Lunar New Year UTC dataset

## Cultural Context Notice

Chinese almanac and BaZi calculations are provided as deterministic cultural and calendrical references, not scientific predictions or medical, legal, or financial advice.

## Related CyberTaoist Open Data & Research

- **Official Site & Free True Solar Time BaZi Calculator**: https://cybertaoist.com/bazi
- **Research Essay — The Three-Boundary Problem in Digital BaZi**: https://cybertaoist.com/essays/three-boundary-problem-bazi
- **Research Essay — 2027 Fire Goat (Ding-Wei) Playbook**: https://cybertaoist.com/essays/2027-fire-goat-ding-wei-playbook
- **1900–2100 Li Chun vs. Lunar New Year CC0 Dataset**: https://github.com/zhangmiao111111/chinese-solar-year-boundaries
- **Standalone TypeScript True Solar Time Library (MIT)**: https://github.com/zhangmiao111111/true-solar-time-bazi
