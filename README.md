# 2EU55 Scoop Bucket (Windows CLI Tools for LLM API Relays)

Windows [Scoop](https://scoop.sh/) bucket for zero-dependency LLM API relay troubleshooting and uptime inspection tools from [jvlangai.com](https://jvlangai.com/?utm_source=scoop_bucket&utm_campaign=g1030-20).

> **2026-12-12 Live Telemetry ([`alive.json`](https://jvlangai.com/assets/v2/data/alive.json))**: **776** tracked relays — **356** stable, **7** recent fluctuations, **410** consecutive unreachable, **3** insufficient evidence.  
> **Scope Notice**: Homepage reachability does **not** guarantee API call success or fund safety, and a single unreachable probe does not confirm shutdown. Always verify with a small test before topping up.

## Install on Windows (PowerShell)

```powershell
scoop bucket add 2eu55 https://github.com/2EU55/scoop-bucket
scoop install jvlang-relay-fixer
```

## Included Manifests

| Package | Version | Purpose |
| :--- | :--- | :--- |
| `jvlang-relay-fixer` | `0.1.0` | Local `/v1/responses` 400/404 fallback helper (Vercel AI SDK / LangGraph / PydanticAI), Claude Thinking signature sanitized curl, and desktop client config rules |
| `jvlang-relay` | `0.1.0` | Source archive for the Go relay uptime & quote CLI ([2EU55/jvlang-relay-go](https://github.com/2EU55/jvlang-relay-go)) |

## Direct Web Tools (Zero Key Upload)

- **Live Uptime Board**: [jvlangai.com/alive](https://jvlangai.com/alive?utm_source=scoop_bucket&utm_campaign=g1030-20)
- **Balance-to-RMB Calculator**: [jvlangai.com/guides/api-cost#calculator](https://jvlangai.com/guides/api-cost?utm_source=scoop_bucket&utm_campaign=g1030-20#calculator)
- **Multiplier & FX Auditor**: [jvlangai.com/tools/relay-rate-auditor](https://jvlangai.com/tools/relay-rate-auditor?utm_source=scoop_bucket&utm_campaign=g1030-20)
- **Workflow 404 Path Fixer (n8n / Dify / Coze)**: [jvlangai.com/tools/workflow-relay-config](https://jvlangai.com/tools/workflow-relay-config?utm_source=scoop_bucket&utm_campaign=g1030-20)
- **Remote Streamable HTTP MCP**: `https://jvlangai.com/mcp`
- **macOS / Linux Homebrew Tap**: [2EU55/homebrew-tap](https://github.com/2EU55/homebrew-tap)

## Disclosure & Contact

- `USD_CREDIT` quotes reflect platform-internal credit units rather than verified bank FX rates; sponsored placements on jvlangai.com are clearly labeled and separated from organic uptime monitoring.
- Account / Recharge Reference: [jvlangai.com/gpt-recharge](https://jvlangai.com/gpt-recharge?utm_source=scoop_bucket&utm_campaign=g1030-20) · WeChat: `Fi1oveafs` (display name `2EU5`, third character is digit `1`).
