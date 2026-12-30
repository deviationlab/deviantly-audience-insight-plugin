# Deviantly – Audience Insight for Claude

**Hear what your audience actually says in real TikTok and YouTube comments.**

Deviantly Audience Insight mines real short-form video comments to build evidence-backed audience signals, group praise and objections, rank top customer pain points, and extract genuine buyer-intent phrases for product and ad messaging.

[Website](https://deviantly.ai) · [Open the app](https://app.deviantly.ai) · [Plans](https://deviantly.ai/pricing) · [Docs](https://mcp.deviantly.ai/docs) · [Support](https://deviantly.ai/claude/support) · [Privacy](https://deviantly.ai/privacy)

## What you can do

| Skill | Use it to | Try asking |
| --- | --- | --- |
| `audience-profile` | Summarize observed languages, countries, platform split, and engagement from real comments | *"Build an audience profile for 'skincare' viewers in the United States over the last 30 days."* |
| `mine-comments` | Group top-liked comments into praise, complaints, repeated questions, and objections | *"Mine top comments on 'matcha' videos in the United States and group them by praise, complaints, and questions."* |
| `find-pain-points` | Rank recurring frustrations and friction points weighted by likes and replies | *"Find and rank the biggest viewer frustrations around 'hair' products in the United States."* |
| `winning-messages` | Extract real purchase-intent comments and turn buyer wording into messaging angles | *"Pull real buying-intent comments about 'skincare' in the United States and suggest 4 winning ad angles."* |

### Example prompts

- Build an evidence-backed audience profile for "skincare" in the United States over the last 30 days.
- Mine comments about "matcha" in the United States and separate praise, complaints, questions, and buying objections.
- Rank the biggest customer pain points in "hair" comments weighted by likes and replies.
- Extract genuine buyer-intent comments (asking for link, price, restock, or brand) and draft 4 persuasive hooks.

## Who it is for

Marketers, product managers, copywriters, ecommerce brands, agencies, and creators doing voice-of-customer research.

## How to use

1. Enable **Deviantly – Audience Insight** in Claude's Plugins or Connectors view (or install in Claude Code with `/plugin install deviantly-audience-insight --marketplace deviationlab/deviantly-audience-insight-plugin`) and sign in with your Deviantly account via OAuth.
2. Free accounts include 5 data lookups per day, resetting at 00:00 UTC; see [Plans](https://deviantly.ai/pricing) for higher limits.
3. Ask about any topic, niche, or specific video ID in plain language.

## Good to know

- Country filters use full English country names (such as `United States` or `Vietnam`) rather than ISO-2 codes.
- Audience profiles report only observed comment metadata (languages, countries, platform split, likes, and real quotes)—never fabricated age, gender, or income demographics.
- Comment coverage currently spans public TikTok and YouTube comments.

## Data and privacy

- **Zero local code execution**: This plugin contains only Markdown skills and JSON configuration—no binaries, scripts, or hardcoded API keys.
- **Hosted service**: The plugin connects to `https://mcp.deviantly.ai/mcp/audience-insight` via OAuth. It reads public comment data available to your Deviantly account and sends your research questions to that service.
- **Read-only research**: All research tools are read-only; the only write action is an optional user-initiated feedback report. The plugin stores nothing locally and does not access your local files, email, or other accounts.
- [Privacy Policy](https://deviantly.ai/privacy) · [Support](https://deviantly.ai/claude/support)

## License

MIT License — see [LICENSE](LICENSE).
