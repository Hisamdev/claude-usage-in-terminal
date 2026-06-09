# Claude Code Status Line — Token & Cost Display

Shows live token usage, session cost, and rate-limit reset times in the Claude Code status bar.

## What it looks like

```
In: 39475 | Out: 133 | 20% used | $8.847 | 5h: 17:00 UTC (16%) | 7d: 2026-06-10 04:00 UTC (75%)
```

| Field | Meaning |
|---|---|
| `In` | Total input tokens in the current context window |
| `Out` | Output tokens from the last response |
| `% used` | Context window consumption |
| `$` | Cumulative session cost (USD) |
| `5h` | 5-hour rate-limit window reset time + usage % |
| `7d` | 7-day rate-limit window reset time + usage % |

Rate-limit fields only appear on plans that have them (e.g. Claude Max). Cost and token fields always show.

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- `jq` — install with `brew install jq` (macOS) or `apt install jq` (Linux)

## Setup

Add the `statusLine` block to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "input=$(cat); echo \"$input\" | jq -r '\"In: \" + (.context_window.total_input_tokens // 0 | tostring) + \" | Out: \" + (.context_window.total_output_tokens // 0 | tostring) + \" | \" + (.context_window.used_percentage // 0 | floor | tostring) + \"% used\" + (if .cost.total_cost_usd then \" | $\" + (.cost.total_cost_usd | tostring | .[0:5]) else \"\" end) + (if .rate_limits.five_hour then \" | 5h: \" + (.rate_limits.five_hour.resets_at | todate | split(\"T\")[1] | split(\":\")[0:2] | join(\":\")) + \" UTC (\" + (.rate_limits.five_hour.used_percentage // 0 | floor | tostring) + \"%)\" else \"\" end) + (if .rate_limits.seven_day then \" | 7d: \" + (.rate_limits.seven_day.resets_at | todate | split(\"T\") | .[0] + \" \" + (.[1] | split(\":\")[0:2] | join(\":\"))) + \" UTC (\" + (.rate_limits.seven_day.used_percentage // 0 | floor | tostring) + \"%)\" else \"\" end)'"
  }
}
```

If you already have a `settings.json`, merge the `statusLine` key into your existing object — don't replace the whole file.

Restart Claude Code after saving. The status line updates automatically after each response.
